# 06 – Tailscale Remote Access

*Date: November 29, 2026*

## Goal

I wanted to reach my lab from anywhere, mainly to watch Jellyfin on my phone away from home, **without opening a single port** on my router.

**Tailscale** builds a private, encrypted network (a "tailnet") between my devices using WireGuard. Each device connects out to the others, so nothing has to listen on the internet. One container at home acts as a **subnet router**: it lets tailnet devices reach my whole home LAN, including things that can't run Tailscale themselves.

By the end of the day I had:

- A Tailscale subnet router in its own container at `192.168.1.14`, advertising `192.168.1.0/24`.
- `*.home.lan` names working on my phone over cellular, through Pi-hole, using split DNS.
- Jellyfin playing on my iPhone over cellular with Wi-Fi off.
- Pi-hole's upstream DNS encrypted (DNS-over-TLS to Quad9), so my ISP can't read the names my home devices look up.
- Zero port forwards on the AT&T gateway.

## Design decisions

### Subnet router instead of port forwarding

| Option | Why not / why |
|---|---|
| Port-forward Jellyfin on the router | Puts a web app straight on the internet, where every bot can scan and attack it |
| Plain WireGuard server | One UDP port forwarded and keys to manage by hand. Still a good stretch goal |
| **Tailscale subnet router** (chosen) | No open ports. Encrypted end to end. One small container exposes the whole LAN only to my own signed-in devices |

### Its own container

| Setting | Value | Why |
|---|---|---|
| CT ID / Hostname | `103` / `tailscale` | Next free ID |
| Template | `debian-13-standard` | Same base as my other containers |
| Unprivileged | Yes | This box is the doorway in from outside. If it's ever compromised, root inside it is not root on the host |
| Nesting | On | Tailscale's own Proxmox example turns it on |
| CPU / RAM / Disk | 1 core / 512 MB / 4 GB | Tailscale is one small daemon |
| Network | Static `192.168.1.14/24`, gateway `.254`, IPv6 SLAAC | A router needs a fixed address. IPv6 gives Tailscale more ways to make direct connections |
| DNS | `home.lan`, server `192.168.1.11` | Pi-hole, like every other container |

### Which account owns the tailnet

Tailscale has no password of its own. It hands sign-in to an identity provider, so **that account is effectively the key to my home network**. I compared the options:

| Option | Notes |
|---|---|
| Google | Learns only that I signed in to Tailscale, never my traffic. But it ties more of my life to Google |
| **GitHub** (chosen) | Same privacy as Google. 2FA is required. It's already my homelab identity |
| Passkey only | Can't create a new tailnet. Passkey users can only join an existing one by invite |
| Headscale / plain WireGuard | No company in the loop at all, but needs a public server or an open port. A later project |

The login provider doesn't see my traffic either way. Tailscale's coordination server sees metadata (device names, addresses, when they're online), but traffic is encrypted end to end between my devices. Changing the provider later means rebuilding the tailnet, so I picked the long-term one up front.

## 1. Create the container

Created CT 103 with the settings above, and left **Start after created** unchecked, because the next step needs the container stopped.

## 2. Pass in the TUN device

Tailscale needs a **TUN** device: a virtual network card that hands packets to a program instead of a cable. Tailscale reads them, encrypts them and sends them on. Unprivileged containers don't get `/dev/net/tun` by default.

Tailscale's current LXC guide uses Proxmox's GUI, the same way I passed the GPU into Jellyfin:

1. Log in as `root@pam` (device passthrough is root-only, like disk wiping in [doc 05](05-jellyfin.md)).
2. **CT 103 → Resources → Add → Device Passthrough**, path `/dev/net/tun`, then **Add**.
3. Start the container and check:

```bash
ls -l /dev/net/tun
# crw-rw-rw- 1 root root 10, 200 ... /dev/net/tun
```

`c` is a character device, and `10, 200` is the kernel's standard number for TUN.

## 3. Install Tailscale and sign in

I used Tailscale's apt repository instead of their `curl | sh` installer, so updates come with my normal `apt full-upgrade` routine and I can see exactly what's being installed:

```bash
apt update && apt full-upgrade -y
apt install -y curl
curl -fsSL https://pkgs.tailscale.com/stable/debian/trixie.noarmor.gpg -o /usr/share/keyrings/tailscale-archive-keyring.gpg
curl -fsSL https://pkgs.tailscale.com/stable/debian/trixie.tailscale-keyring.list -o /etc/apt/sources.list.d/tailscale.list
apt update && apt install -y tailscale
tailscale up
```

`trixie` is Debian 13's codename (`cat /etc/os-release`). `tailscale up` prints a one-time login link. Whoever opens it first adds the device to *their* tailnet, so it doesn't belong in screenshots or docs.

The admin console listed the machine with a `100.x.y.z` address. Those come from the CGNAT range, so they never clash with my `192.168.1.x` LAN. The machine's OS column showed the **Proxmox host's kernel**, which is a nice reminder that containers share the host kernel.

## 4. Turn it into a subnet router

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-tailscale.conf
sysctl -p /etc/sysctl.d/99-tailscale.conf
tailscale set --advertise-routes=192.168.1.0/24
```

- **IP forwarding** lets Linux pass packets between `tailscale0` and `eth0`. By default it drops anything not addressed to itself. The file in `/etc/sysctl.d/` makes it survive reboots.
- I **skipped IPv6 forwarding**, which Tailscale's guide also enables. Turning it on makes Linux stop accepting IPv6 router advertisements, which would drop the container's SLAAC address. I'm not routing IPv6 or running an exit node, so I don't need it.
- Tailscale **SNATs** subnet traffic by default. To Jellyfin and Pi-hole, a request from my phone looks like it came from `192.168.1.14`. They reply without knowing Tailscale exists, so the AT&T gateway needs no extra routes.

## 5. Approve the route and turn off key expiry

In the admin console, on the machine's **⋯** menu:

| Action | Why |
|---|---|
| **Edit route settings → tick 192.168.1.0/24** (exit node left off) | Any device can *claim* a route. An admin has to *approve* it, so a compromised laptop can't quietly pull my traffic through itself. It's separation of duties, as in change management |
| **Disable key expiry** (this machine only) | Device keys expire every 180 days by default. A headless router expiring while I'm away would lock me out. Phones and laptops keep expiry on |

## 6. DNS: split DNS for `home.lan`

In the admin console's **DNS** page: **Add nameserver → Custom**, `192.168.1.11`, **Restrict to domain** `home.lan`. MagicDNS stays on.

| Setting | Result |
|---|---|
| MagicDNS (`100.100.100.100`) | A small resolver built into each Tailscale client that decides where each lookup goes |
| `home.lan` → Pi-hole (split DNS) | Only home names travel to Pi-hole |
| Global nameservers: local, override off | Everything else uses the device's normal DNS, so my phone's internet doesn't depend on the lab being up |

Pi-hole only answers local clients by default. Because of SNAT, queries arrive from `.14`, so no Pi-hole change was needed.

## 7. Encrypt Pi-hole's upstream DNS

While working out the privacy side (below), I realized Pi-hole was sending lookups to Quad9 in **plain text on port 53**. My ISP could read every site name my home devices looked up. I fixed it with **unbound** on the Pi-hole container, forwarding to Quad9 over **DNS-over-TLS** (port 853).

Snapshot first (`pre-unbound` on CT 101), then:

```bash
apt install -y unbound dnsutils
cat > /etc/unbound/unbound.conf.d/pi-hole.conf <<'EOF'
server:
    interface: 127.0.0.1
    port: 5335
    do-ip6: no
    tls-cert-bundle: /etc/ssl/certs/ca-certificates.crt
    hide-identity: yes
    hide-version: yes
    qname-minimisation: yes
    prefetch: yes

forward-zone:
    name: "."
    forward-tls-upstream: yes
    forward-addr: 9.9.9.9@853#dns.quad9.net
    forward-addr: 149.112.112.112@853#dns.quad9.net
EOF
unbound-checkconf && systemctl restart unbound
dig @127.0.0.1 -p 5335 example.com +short
```

Then in Pi-hole, **Settings → DNS**: untick every preset and add the custom upstream `127.0.0.1#5335`.

| Line | Why |
|---|---|
| `interface 127.0.0.1`, `port 5335` | Only Pi-hole on the same box can use it, with no clash on port 53 |
| `tls-cert-bundle` + `#dns.quad9.net` | Checks the certificate, so nothing can impersonate Quad9 |
| Two `forward-addr` lines | Quad9's primary and secondary |

Proof it's encrypted, run right after a lookup:

```bash
dig @127.0.0.1 wikipedia.org +short && ss -tnp | grep 853
# ESTAB ... 192.168.1.11:57672  9.9.9.9:853          users:(("unbound",...))
# ESTAB ... 192.168.1.11:45976  149.112.112.112:853  users:(("unbound",...))
```

## 8. Test from outside

On my iPhone, with **Wi-Fi off** (on home Wi-Fi it would work anyway and prove nothing):

1. Installed the Tailscale app, signed in with GitHub, turned it on.
2. Firefox: `http://jellyfin.home.lan:8096` showed the Jellyfin login page.
3. Jellyfin app: server `http://jellyfin.home.lan:8096`, logged in, video played.

That's cellular, then an encrypted tunnel to CT 103, onto the LAN, with the name resolved by Pi-hole, and no open ports.

**Snapshot:** `tailscale-working` on CT 103 (no bind mount, so snapshots work here).

## Privacy: what my ISP can and can't see

AT&T is both my home internet and my cellular carrier, and I don't want them seeing what I do online. Working through that changed my plans, so I'm recording what I learned:

| Traffic | What AT&T sees |
|---|---|
| Watching Jellyfin at home | Nothing. It never leaves the LAN |
| Watching Jellyfin away over Tailscale | Encrypted packets between my phone and my house, not what I'm watching |
| Home DNS lookups (after step 7) | Encrypted connections to Quad9, not site names |
| Browsing with a commercial VPN on | An encrypted connection to the VPN provider |
| Anything the Dell downloads | **Everything**, until downloads go through a VPN (planned) |

The key point: **a VPN I host myself doesn't hide me from my ISP.** It ends at my house, and my house reaches the internet through AT&T. Hiding traffic from the ISP takes a VPN provider somewhere in the path.

For now I'm keeping NordVPN on my phone and PC. iOS runs only one VPN at a time, so I switch the phone to Tailscale when I watch Jellyfin away from home. Before Nord renews I'll speed-test it against Tailscale's **Mullvad exit-node add-on**. That would put private browsing and home access in one app, for every device. The planned `downloads` container will go through a VPN with a kill switch.

## Problems & fixes

### 1. Console login timed out

The Proxmox noVNC console rejected the password, then timed out because it never received keystrokes. **Fix:** SSH from the tower with the key I added at creation (`ssh root@192.168.1.14`). If I'm ever locked out of a container's password, `pct enter <id>` from the host gives a root shell, then run `passwd`.

### 2. SSH host-key prompt

First SSH to a new box asks to trust its key. You can verify it from the host without crossing the network: `pct exec 103 -- ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`, and compare fingerprints.

### 3. No "Subnets" badge in the console

I'd run the `sysctl` lines but not `tailscale set --advertise-routes`. The badge appears once the route is advertised, and shows a warning until it's approved.

### 4. Jellyfin app: "Could not connect to server"

I had typed `https://`. Jellyfin has no certificate yet (Phase 8), so it only speaks `http` on 8096. Plain `http` is fine here because Tailscale already encrypts everything between the phone and home.

### 5. Jellyfin asked me to log in again

Jellyfin apps save logins **per server address**. A new address (the name instead of the IP), or a new browser, counts as a new server or device. Using the name everywhere means one saved address works at home and away.

## How this maps to work

| What I did | The enterprise version |
|---|---|
| Subnet router, no inbound ports | **Zero-trust network access** (ZTNA): connect out to a broker instead of exposing services |
| Sign-in through GitHub | **SSO with an external identity provider** (Entra ID, Okta). The IdP becomes the front door |
| Advertise vs. approve routes | **Separation of duties**: requesting a change and approving it are different roles |
| Key expiry on clients, off for infrastructure | **Credential lifetime policy**: short for users, managed exceptions for service accounts |
| Split DNS for `home.lan` | **Split-horizon DNS** on corporate VPNs |
| SNAT on the subnet router | **NAT at the VPN concentrator** so internal hosts need no return routes |
| Encrypting DNS upstream | **Protecting metadata**, not just content: DNS logs reveal a lot |
| Snapshot before each risky change | **Rollback plan** as part of every change request |

## Lessons learned

- **Don't open ports when you can connect out.** Nothing at home listens on the internet.
- **The login provider is the front door.** Protect that account (strong password in Bitwarden, app-based 2FA, recovery codes saved).
- **Advertising a route isn't the same as approving it.** Good.
- **Copy guides with understanding.** I skipped the guide's IPv6 forwarding line because I knew what it would break.
- **Encryption of content isn't privacy of metadata.** DNS names leaked until I encrypted Pi-hole's upstream.
- **A self-hosted VPN doesn't hide you from your ISP.** Know what each tool actually protects.
- **Test from truly outside.** Wi-Fi off, or the test proves nothing.

## Next

- Tailscale access rules (ACLs) so only the right devices reach the Proxmox and Pi-hole admin pages.
- Invite my wife as her own tailnet user, and set up her own non-admin Jellyfin account.
- A `downloads` container that only reaches the internet through a VPN, with a kill switch.
- Speed-test NordVPN against the Mullvad add-on before Nord renews, then decide.
- **Phase 6:** Proxmox Backup Server on the Lenovo.

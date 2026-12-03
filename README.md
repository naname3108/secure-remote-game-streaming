# Securing Remote Game Streaming: Port Forwarding vs. WireGuard VPN

A hands-on network security project. I audited my own home network's remote access setup from the attacker's side of the internet, found that it was exposing far more than intended (including the router's admin login), and replaced it with a hardened WireGuard VPN. Then I proved the fix with before-and-after scans and performance tests.

**Course:** ITC 663 Network Security, Missouri State University (Fall 2026)  
**Type:** Implementation project · **Instructor:** Jason Speer  
**Full report:** [PDF](report/ITC663_Final_Project_Report.pdf) · [Word](report/ITC663_Final_Project_Report.docx)

---

## Results at a Glance

| Metric | Before | After |
|---|---|---|
| Open TCP services visible from the internet | **4** (incl. router admin) | **0** |
| Exposed UDP ports | 5 | 1 (WireGuard, silent to unauthenticated scans) |
| Router admin login reachable from internet | **Yes**, indexed on Shodan | No |
| UPnP (automatic port opening) | On in both router and Sunshine | Off |
| Added streaming latency | — | ~6–8 ms (79 ms → 85–87 ms) |
| Dropped frames | 0% | 0% |

---

## The Problem

I stream games from my home PC using **Sunshine** (host) and **Moonlight** (client). To make it work away from home, the network used **router port forwarding**, which made those services reachable by *anyone* on the internet, not just me.

## Lab Environment

| Component | Details |
|---|---|
| ISP gateway | AT&T gateway in IP Passthrough mode (ASUS router acts as the real edge firewall) |
| Router | ASUS RT-AX82U, firmware 3.0.0.4.388_25101 |
| Streaming host | Windows gaming PC running Sunshine |
| Clients | Windows laptop and Android phone running Moonlight + WireGuard |
| Outside network | T-Mobile hotspot / 5G (to test like a real external attacker) |
| Tools | Nmap 7.993, Shodan, WireGuard, Moonlight performance overlay |

## Objectives

1. Identify the attack surface created by port forwarding.
2. Implement a VPN that removes that exposure.
3. Measure whether the VPN affects streaming performance.

All three were met.

## Why WireGuard on the Router (vs. Tailscale)

- **Built in.** The ASUS firmware already includes a WireGuard server, so no extra software or third-party account was needed.
- **Protects the edge.** The VPN terminates on the router, in front of every device, not on one host.
- **Measurable.** It exposes a single UDP port that stays silent to unauthenticated traffic, which makes the before/after scans clear.

## Methodology

1. **Baseline.** Documented router and Sunshine settings, then scanned my public IP with Nmap **from an outside cellular network** and checked Shodan.
2. **VPN deployment.** Enabled the router's built-in WireGuard server and created one peer (key pair) per device.
3. **Hardening.** Disabled UPnP (router + Sunshine), port forwarding, and router WAN admin access, and enabled the login captcha.
4. **Re-test.** Re-scanned from outside with the VPN off, then confirmed streaming still works with the VPN on.

## Key Findings

1. **Router admin page exposed to the internet.** Port 8443 was open with no IP restrictions and no captcha. It was already **indexed on Shodan**, which identified the exact router model. This is the same attack surface exploited in the 2025 [GreyNoise-reported campaign](https://www.greynoise.io/blog/stealthy-backdoor-campaign-affecting-asus-routers) that backdoored thousands of ASUS routers.
2. **No source-IP restrictions** on any of the 9 port forwarding rules.
3. **UPnP enabled in both router and Sunshine.** Deleting port forwards alone would not have been enough, because Sunshine could silently reopen them.
4. **Stray rule** forwarding UDP 8000, which is not a Sunshine port.
5. **Wake-on-LAN forwarded to the LAN broadcast address**, so internet traffic could reach every device on the LAN.

<p align="center">
  <img src="screenshots/09-shodan-listing.png" width="48%" alt="Shodan listing showing the router">
  <img src="screenshots/08-router-login-exposed.png" width="48%" alt="Router login reachable from the internet">
</p>

## Before vs. After (external Nmap scans)

| Port | Before | After |
|---|---|---|
| 8443/tcp (router admin) | **open** | closed |
| 47984/tcp (Sunshine) | **open** | closed |
| 47989/tcp (Sunshine) | **open** | closed |
| 48010/tcp (Sunshine) | **open** | closed |
| 8000, 47998–48000, 48010/udp | open\|filtered | closed |
| 51820/udp (WireGuard) | — | open\|filtered |

WireGuard shows as `open|filtered` because it **does not respond to packets without a valid key**, so a scanner can't even confirm a service is there.

<p align="center">
  <img src="screenshots/06-nmap-tcp-before.png" width="48%" alt="Nmap TCP scan before">
  <img src="screenshots/19-nmap-after-hardening.png" width="48%" alt="Nmap scans after hardening">
</p>

## Streaming Performance

| Metric | Direct (before) | VPN | VPN after hardening |
|---|---|---|---|
| Avg network latency | 79 ms (±8) | 87 ms (±13) | 85 ms (±14) |
| Frames dropped | 0.00% | 0.00% | 0.00% |
| Host processing | 2.2 ms | 2.4 ms | 2.5 ms |

The VPN costs about **6–8 ms**, which is hard to notice in most games. (FPS varied with on-screen activity on an idle desktop, so it isn't a fair comparison.)

<p align="center">
  <img src="screenshots/20-streaming-after-hardening.png" width="70%" alt="Streaming through VPN with closed ports">
</p>

## Mobile Streaming

The same design works on an Android phone over 5G, using a **separate WireGuard peer per device**. That lets each device connect at the same time and be revoked independently.

<p align="center">
  <img src="screenshots/21-phone-wireguard-active.png" width="22%" alt="WireGuard on phone">
  <img src="screenshots/23-phone-streaming-over-vpn.png" width="45%" alt="Phone streaming over VPN">
</p>

## Lessons Learned

- **Test from outside.** The most serious problem, the exposed router login, only showed up when I scanned and searched the way an attacker would.
- **UPnP can quietly undo hardening.** Disabling it in every place was necessary for the fix to last.
- **Shodan does the attacker's reconnaissance for them.** Exposed devices are searchable by model.
- **One device, one key.** Per-device WireGuard peers make revocation and auditing possible.

## Connection to Course Concepts

- **Firewalls:** replaced permissive inbound exceptions with a deny-by-default posture, the same policy design practiced in the course's OPNsense, pfSense, and Windows Defender Firewall labs.
- **VPNs:** deployed and tested a WireGuard tunnel with per-device keys.
- **Secure design:** moved the trust boundary to the network edge, following zero trust principles (NIST SP 800-207).

## Future Improvements

- Delete the stored (disabled) port forwarding rules instead of only turning them off.
- Rebuild the edge on **OPNsense/pfSense with Suricata IDS** to log and alert on scans against the WireGuard port.
- Evaluate **Tailscale** for networks behind carrier-grade NAT, where no inbound port can be opened.
- Use split tunneling on mobile devices, and switch router local login to HTTPS only.

## Skills Demonstrated

`Network security assessment` · `Nmap (TCP/UDP, service detection)` · `OSINT (Shodan)` · `VPN deployment (WireGuard)` · `Firewall and router hardening` · `Attack surface reduction` · `Zero-trust principles` · `Technical writing and documentation`

## Repository Structure

```
├── README.md
├── report/
│   ├── ITC663_Final_Project_Report.pdf
│   └── ITC663_Final_Project_Report.docx
└── screenshots/          # 23 figures, numbered to match the report
```

## Ethics and Privacy

All scanning and testing were performed **only against equipment I own**. Public IPs, DDNS hostnames, account names, the WireGuard private key, and identifying certificate details are redacted in every screenshot.

---

More of my work: [naname3108.github.io](https://naname3108.github.io)

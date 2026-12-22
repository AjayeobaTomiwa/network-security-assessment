# Network Security Assessment

A review of three small lab networks: a FortiGate firewall with a web server, a wireless network, and an IPsec VPN between two campuses. I documented each one, looked for the weak points, and wrote a plan to fix them.

Final assignment for COMP-1284 (Networking for Information Security) at RRC Polytech, December 2026. Everything ran in VMware or Cisco Packet Tracer. No real network is described here, and passwords and keys are left out.

## The networks

**Firewall and web server.** A FortiGate VM protects a Linux client. The web server sits outside the firewall, which was the biggest problem I found.

![Firewall and web server diagram](diagrams/firewall-and-web-server.png)

**Site-to-site VPN.** Two Cisco routers encrypt traffic between the campuses. Normal Internet traffic stays outside the tunnel.

![Site-to-site VPN diagram](diagrams/site-to-site-vpn.png)

**Wireless.** One router with WPA2, shared by an IT laptop and an HR laptop. [See the diagram](diagrams/wireless.png).

## Main findings

| Problem | Why it matters | Fix |
|---|---|---|
| Web server is outside the firewall | Nothing filters traffic to it | Move it to a DMZ |
| One rule allows all outbound traffic | An infected PC can reach anything | Allow only what's needed |
| VPN uses IKEv1, SHA-1 and DH group 5 | Old, weak encryption settings | IKEv2, SHA-256, DH group 14 or higher |
| IT and HR share one Wi-Fi network | One infected laptop can reach the rest | Split them with VLANs |
| Logs go to one laptop with no alerts | Attacks go unnoticed | Central logging with alerts |

## Proposed design

The web server gets its own zone. If it's broken into, the firewall still stands between it and the internal network.

![Proposed DMZ design](diagrams/proposed-dmz.png)

## Full write-up

- [Assessment](docs/assessment.md): 18 findings across the three networks
- [Recommendations](docs/recommendations.md): 12 fixes in priority order, rough costs, and staff training
- [Incident response](docs/incident-response.md): steps for ransomware, phishing, viruses and denial of service

The DMZ design and the fixes are proposals. I didn't build them in the lab, and the costs are planning estimates, not quotes.

## Tools

FortiGate VM, VMware Workstation, Cisco Packet Tracer, Ubuntu with Apache, Visual Syslog Server

# Security Assessment

## Current state of the network

**Firewall and web server.** The FortiGate sends all
LAN traffic out through port2, denies everything not explicitly allowed,
and logs to a syslog server. But the web server sits on the NAT network
outside the firewall, the one policy allows every service, and logging
and backups are manual.

**Wireless.** One router serves both laptops on
10.12.103.0/24 using WPA2-Personal with AES and a shared passphrase. IT
and HR share the same network, and the router still has home-grade
defaults.

**VPN.** The VPN encrypts only campus-to-campus traffic and
keeps Internet traffic outside the tunnel, as required. It uses
lab-grade IKEv1 settings, a single pre-shared key, and one Internet link
per campus.

The improvements are numbered in the tables below: six for the
firewall lab, five for the wireless lab and seven for the VPN lab.

## Firewall lab: improvements

| **\#** | **Finding**                                                                                                        | **Why it matters**                                                                                                        | **Improvement**                                                                                                                       |
|--------|--------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| 1      | The web server is on the NAT network, not behind the firewall                                                      | Nothing inspects or filters traffic to the server. If it is compromised there is no barrier between it and anything else. | Put the server in a DMZ on its own firewall interface (see the DMZ section)                                                                       |
| 2      | One policy allows all services from LAN to Internet                                                                | Malware, data leaks and risky sites pass unfiltered, and a compromised PC can use any port to reach any site.             | Replace it with specific rules (web, DNS, NTP and named exceptions) and turn on IPS, antivirus, web filtering and application control |
| 3      | The web server uses plain HTTP                                                                                     | Anyone on the path can read or change the traffic, and browsers show warnings.                                            | Install a TLS certificate (Let's Encrypt is free) and force HTTPS                                                                     |
| 4      | Firewall administration is open to the whole LAN, uses a self-signed certificate and runs on an evaluation licence | Any LAN user can try to log in to the firewall, and there are no security updates once the evaluation ends.               | Limit admin access to trusted hosts, use strong unique passwords with MFA, buy a licence with FortiGuard updates                      |
| 5      | Logs go to one laptop with no retention or alerts                                                                  | Attacks can go unnoticed, and logs are lost if the laptop is off or compromised.                                          | Send logs to a central logging system with alerts and 90 to 365 days of retention                                                     |
| 6      | Configuration backups are unencrypted files made by hand                                                           | A backup file contains secrets and can be lost or stolen.                                                                 | Encrypt backups, schedule them, and keep a copy off the device                                                                        |

## Placing the web server (Microsoft Windows Server 2025) in the DMZ

A DMZ (demilitarized zone) is a separate network segment for servers
that the Internet needs to reach. If someone breaks into the web server,
the firewall still stands between it and the internal LAN. In the lab
the web server runs Ubuntu with Apache. The production web server is
specified as Microsoft Windows Server 2025 running IIS, so the plan
below is written for that server, and the same design applies to the lab
server.

The server gets its own firewall interface (port4 in the example) and
subnet. The firewall rules decide what can cross each boundary.

| **Direction**       | **Allowed**                                                               | **Blocked**     |
|---------------------|---------------------------------------------------------------------------|-----------------|
| **Internet to DMZ** | HTTPS (443) to the web server. HTTP (80) only to redirect to HTTPS.       | Everything else |
| **DMZ to Internet** | Windows updates and DNS                                                   | Everything else |
| **DMZ to LAN**      | Nothing                                                                   | All traffic     |
| **LAN to DMZ**      | Remote administration from the IT admin PC only, and browsing to the site | Everything else |

![Proposed design with the web server in a DMZ](../diagrams/proposed-dmz.png)

**Hardening the Windows Server 2025 web server**

- Keep Windows Update on, and leave Microsoft Defender and Windows
  Firewall enabled.

- Install only the IIS features the site needs, and use request
  filtering to limit what the site accepts.

- Allow TLS 1.2 and 1.3 only, with a valid certificate, and redirect
  HTTP to HTTPS.

- Keep the server out of the internal domain, use separate admin
  accounts, and allow remote administration only from the admin PC.

- Send its logs to the central logging system and include it in the
  backup plan.

- For the Ubuntu lab server, the equivalent steps are automatic updates,
  key-only SSH and the ufw host firewall.

## Wireless lab: improvements

| **\#** | **Finding**                                                                           | **Why it matters**                                                                        | **Improvement**                                                                                                          |
|--------|---------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| 1      | The passphrase is short, predictable and printed in the lab instructions | It is one of the first passwords an attacker would try, and anyone who knows it can join. | Use a random passphrase of 14 or more characters, kept in the password manager                                           |
| 2      | WPA2-Personal gives everyone the same password                                        | You cannot tell users apart, and a former employee still has access.                      | Move to WPA3-Personal at minimum. For a business, use WPA2/WPA3-Enterprise (802.1X) so each person logs in individually. |
| 3      | IT and HR laptops share one flat subnet                                               | HR handles sensitive data, and one infected laptop can reach every other device.          | Separate departments with VLANs or SSIDs, filter between them at the firewall, and add a guest network                   |
| 4      | Home-grade router on 2.4 GHz channel 1 only, with 5 GHz off                           | Limited capacity and interference, and no enterprise management or monitoring.            | Enterprise access points with 5 GHz enabled                                                                              |
| 5      | Default router management settings and an SSID that names the owner                   | Default admin logins are widely abused, and a named SSID helps attackers pick a target.   | Change the admin login, disable WPS and remote administration, keep firmware current                                     |

## VPN lab: improvements

The lab notes that its crypto settings were chosen for Packet Tracer
compatibility. A production VPN should use the following instead.

| **\#** | **Finding**                                                                         | **Why it matters**                                                | **Improvement**                                                                                   |
|--------|-------------------------------------------------------------------------------------|-------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| 1      | IKEv1, SHA-1 hashing and Diffie-Hellman group 5 (1536-bit)                          | Older protocol and weak algorithms that are no longer recommended | IKEv2, SHA-256 or better, DH group 14 at minimum (19 or 20 preferred)                             |
| 2      | IKE uses AES-256 but the IPsec transform set (esp-aes) defaults to 128-bit          | The data tunnel is weaker than the channel that negotiates it     | AES-256, or AES-GCM-256                                                                           |
| 3      | Perfect forward secrecy is off                                                      | If a key leaks, recorded traffic from the past can be decrypted   | Turn on PFS with group 14 or better                                                               |
| 4      | The pre-shared key follows a guessable pattern and sits in the router configuration | A weak or leaked key lets someone impersonate a campus.           | A random key of 32 or more characters in the password manager, or certificates. Rotate it yearly. |
| 5      | The ACL allows all IP traffic between the two campuses                              | A compromised PC at one campus can reach everything at the other. | Limit it to the hosts and services each campus needs                                              |
| 6      | Minimal router hardening: console password only, no SSH, no logging                 | Passwords are weakly stored and there is no audit trail.          | Strong enable secret, SSH version 2, logging to central logs, and disable unused services         |
| 7      | One ISP link and one tunnel per campus                                              | One outage cuts the campuses off from each other.                 | A second link or backup tunnel, plus tunnel monitoring                                            |

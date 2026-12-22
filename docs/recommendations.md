# Security Recommendations

## Recommended improvements

Ordered by priority. The first group is mostly configuration work and
costs little. The last column says why each one matters.

| **\#** | **Recommendation**                                                                                                 | **Why it matters**                                                                                               | **Timing**    |
|--------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|---------------|
| 1      | Move the web server into a DMZ and replace the allow-all firewall rule with specific rules                         | Keeps a compromised server away from the LAN, and stops a compromised PC from reaching any port on any site      | First 30 days |
| 2      | Change the Wi-Fi passphrase to a long random one; set strong unique passwords with MFA on the firewall and routers | The current passphrase is public and guessable, and weak admin passwords hand an attacker control of the network | First 30 days |
| 3      | Turn on HTTPS for the web server and set up automatic security updates                                             | Protects visitors from snooping and tampering, and closes known weaknesses quickly                               | First 30 days |
| 4      | Encrypted backups with an off-site copy, and a restore test                                                        | Backups are the only dependable way to recover from ransomware or a failed server                                | First 30 days |
| 5      | Approve the incident response plan and start staff security training                                               | Gives staff a clear script when something goes wrong and starts reducing phishing risk                           | First 30 days |
| 6      | Turn on firewall security profiles (IPS, antivirus, web filter, application control) with a paid subscription      | Blocks known malware, exploits and risky sites before they reach users                                           | 1 to 3 months |
| 7      | Upgrade the VPN: IKEv2, AES-256, SHA-256 or better, DH group 14+, PFS, restricted traffic, a strong key            | Removes weak cryptography and limits what a compromised campus PC can reach                                      | 1 to 3 months |
| 8      | Email filtering and anti-phishing, plus MFA for every staff account and a password manager                         | Most attacks start with a phishing email or a stolen password, and MFA means a stolen password is not enough     | 1 to 3 months |
| 9      | Endpoint protection on all PCs and servers, and central logging with alerts                                        | Stops malware on PCs and gives IT one place to see attacks                                                       | 1 to 3 months |
| 10     | Enterprise Wi-Fi with WPA3 or 802.1X, department VLANs and a guest network                                         | Gives each person their own login and keeps HR traffic apart from IT                                             | 3 to 6 months |
| 11     | Regular vulnerability scans, a yearly penetration test and a patching schedule                                     | Finds weaknesses before attackers do                                                                             | 3 to 6 months |
| 12     | A second Internet link or backup tunnel, and tunnel monitoring                                                     | Keeps the campuses connected if one link fails                                                                   | 3 to 6 months |

## Cost estimate

These are rough planning figures in Canadian dollars, before tax, for
about 50 users and 60 devices across two campuses. They could be off by
25% either way, so get quotes before budgeting. The "Rec \#" column
shows which recommendation each cost supports. Settings changes such as
firewall rules, the Wi-Fi passphrase and VPN parameters cost staff time
only and are covered by the implementation services line.

| **Item**                                                               | **What it covers**                                                                 | **Rec \#** | **One-time** | **Per year** |
|------------------------------------------------------------------------|------------------------------------------------------------------------------------|------------|--------------|--------------|
| Next-generation firewalls (one per campus) with security subscriptions | IPS, antivirus, web filtering, application control                                 | 1, 6       | \$3,000      | \$2,400      |
| Managed switches for DMZ and VLANs                                     | Two 24-port managed switches                                                       | 1, 10      | \$2,000      | \-           |
| Enterprise Wi-Fi                                                       | Six access points (three per campus) with cloud management                         | 10         | \$2,400      | \$600        |
| Email security and anti-phishing                                       | Filtering for all 50 mailboxes                                                     | 8          | \-           | \$4,000      |
| Endpoint protection (EDR)                                              | About 60 PCs and servers                                                           | 9          | \-           | \$3,600      |
| Multi-factor authentication                                            | 50 users                                                                           | 2, 8       | \-           | \$3,000      |
| Password manager                                                       | 50 users                                                                           | 2, 8       | \-           | \$2,000      |
| Backup                                                                 | Network storage plus encrypted off-site copy                                       | 4          | \$2,500      | \$1,800      |
| Central logging and alerting                                           | Open-source Wazuh on a dedicated server (no licence fee)                           | 9          | \$1,500      | \-           |
| Web server protection                                                  | Free TLS certificate; cloud DoS/web protection plan                                | 3          | \-           | \$500        |
| Security awareness training                                            | Training platform and phishing simulations, 50 users                               | 5          | \-           | \$1,500      |
| Second Internet link per campus                                        | Backup connection for the VPN                                                      | 12         | \-           | \$1,800      |
| Implementation services                                                | About 90 hours at \$120/hour (DMZ and firewall rules, VPN upgrade, Wi-Fi, logging) | 1, 2, 3, 7 | \$10,800     | \-           |
| External vulnerability scan and penetration test                       | Once a year                                                                        | 11         | \-           | \$7,500      |
| **Subtotal**                                                           |                                                                                    |            | **\$22,200** | **\$28,700** |
| Contingency (10%)                                                      | For surprises and price changes                                                    |            | \$2,220      | \$2,870      |
| **Total**                                                              |                                                                                    |            | **\$24,420** | **\$31,570** |

If the budget is tight, do recommendations 1 to 5 first. They cost
almost nothing beyond staff time and fix the most serious gaps.

## User training plan

Most attacks start with a person, not a firewall. Training teaches staff
to spot problems, avoid common mistakes and report quickly.

<table>
<colgroup>
<col style="width: 18%" />
<col style="width: 52%" />
<col style="width: 28%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Group</strong></th>
<th><strong>Topics</strong></th>
<th><strong>Format</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>All staff</strong></td>
<td><ul>
<li><p>Spotting phishing emails and fake login pages</p></li>
<li><p>Strong passwords, the password manager and MFA</p></li>
<li><p>Safe use of Wi-Fi and the VPN</p></li>
<li><p>Lost devices, USB drives and how to report an incident</p></li>
</ul></td>
<td>45-minute kickoff session, then a 10-minute online module each
month</td>
</tr>
<tr class="even">
<td><strong>HR and finance</strong></td>
<td><ul>
<li><p>Handling personal and payroll data</p></li>
<li><p>Invoice and payment fraud, and executive impersonation</p></li>
</ul></td>
<td>Extra 30-minute session twice a year</td>
</tr>
<tr class="odd">
<td><strong>IT staff</strong></td>
<td><ul>
<li><p>Running the firewall and DMZ rules and reading logs</p></li>
<li><p>Following the incident playbooks in incident-response.md</p></li>
</ul></td>
<td>Hands-on workshop, plus a practice incident twice a year</td>
</tr>
<tr class="even">
<td><strong>New hires</strong></td>
<td><ul>
<li><p>Security basics, acceptable use and reporting</p></li>
</ul></td>
<td>During the first week</td>
</tr>
</tbody>
</table>

Start with the kickoff session and a baseline phishing test in the first
month, then send a simulated phishing email each month and repeat a full
refresher every year. The goal is fewer staff clicking and more staff
reporting.

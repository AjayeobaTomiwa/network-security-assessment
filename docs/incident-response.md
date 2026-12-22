# Incident Response Procedures

These steps apply to every incident: report quickly, contain first and
investigate second, don't wipe or reinstall anything until the incident
lead says so, and write down what happened with times. The IT manager
acts as incident lead and decides on any outside communication.

## Crypto Locker (ransomware)

<table>
<colgroup>
<col style="width: 18%" />
<col style="width: 81%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Phase</strong></th>
<th><strong>Actions</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Detect</strong></td>
<td><ul>
<li><p>Files renamed with strange extensions, a ransom note on screen,
shared folders unavailable, or an endpoint protection alert</p></li>
</ul></td>
</tr>
<tr class="even">
<td><strong>Contain</strong></td>
<td><ul>
<li><p>Disconnect the affected device right away: unplug the cable and
turn off Wi-Fi. Do not power it off or wipe it.</p></li>
<li><p>Disable the user's account and block the device at the
firewall</p></li>
<li><p>Disconnect shared drives. If it is spreading, isolate the network
segment and, if needed, shut the VPN tunnel.</p></li>
<li><p>Tell the incident lead</p></li>
</ul></td>
</tr>
<tr class="odd">
<td><strong>Eradicate</strong></td>
<td><ul>
<li><p>Find the strain and the way in (phishing email, remote access,
unpatched server) from the logs</p></li>
<li><p>Rebuild affected machines from clean images instead of trying to
clean them</p></li>
<li><p>Reset passwords for affected users and all admin accounts, and
fix the entry point</p></li>
</ul></td>
</tr>
<tr class="even">
<td><strong>Recover</strong></td>
<td><ul>
<li><p>Restore from the last clean backup after confirming the backup
itself is not infected</p></li>
<li><p>Bring systems back in stages with extra monitoring</p></li>
</ul></td>
</tr>
<tr class="odd">
<td><strong>Afterward</strong></td>
<td><ul>
<li><p>Paying the ransom is a management and legal decision, not an IT
one, and it does not guarantee the data comes back</p></li>
<li><p>Report to the police and the Canadian Centre for Cyber Security,
and hold a review to update the plan</p></li>
</ul></td>
</tr>
</tbody>
</table>

## Phishing

<table>
<colgroup>
<col style="width: 18%" />
<col style="width: 81%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Phase</strong></th>
<th><strong>Actions</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Detect</strong></td>
<td><ul>
<li><p>A user reports the email, the email filter raises an alert, or
the sign-in logs show a strange login</p></li>
</ul></td>
</tr>
<tr class="even">
<td><strong>Contain</strong></td>
<td><ul>
<li><p>Nobody clicked: delete the email from all mailboxes and block the
sender and links</p></li>
<li><p>Someone clicked a link or typed a password: reset the password at
once, sign the account out everywhere, and check for forwarding rules
and recent sign-ins</p></li>
<li><p>Someone opened an attachment: treat it as a virus outbreak
(see virus outbreaks)</p></li>
</ul></td>
</tr>
<tr class="odd">
<td><strong>Eradicate</strong></td>
<td><ul>
<li><p>Remove every copy, block the domain and sender at the firewall
and email filter, and scan the user's device</p></li>
</ul></td>
</tr>
<tr class="even">
<td><strong>Recover</strong></td>
<td><ul>
<li><p>Confirm the account activity looks normal, make sure MFA is on,
and tell the affected users</p></li>
</ul></td>
</tr>
<tr class="odd">
<td><strong>Afterward</strong></td>
<td><ul>
<li><p>Share an anonymous example with staff and thank the person who
reported it. If money was involved, call the bank immediately.</p></li>
</ul></td>
</tr>
</tbody>
</table>

## Virus outbreaks

<table>
<colgroup>
<col style="width: 18%" />
<col style="width: 81%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Phase</strong></th>
<th><strong>Actions</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Detect</strong></td>
<td><ul>
<li><p>Antivirus or endpoint alerts, slow PCs, unexpected pop-ups, or
odd outbound connections in the firewall logs</p></li>
</ul></td>
</tr>
<tr class="even">
<td><strong>Contain</strong></td>
<td><ul>
<li><p>Isolate infected devices: Wi-Fi off, cable out, or quarantine in
the endpoint tool</p></li>
<li><p>Block the malicious addresses at the firewall, and pause file
sharing</p></li>
<li><p>If it is moving between campuses, pause the VPN tunnel until it
is under control</p></li>
</ul></td>
</tr>
<tr class="odd">
<td><strong>Eradicate</strong></td>
<td><ul>
<li><p>Run a full scan with up-to-date tools, and reimage any device
that cannot be confirmed clean</p></li>
<li><p>Patch the weakness it used</p></li>
</ul></td>
</tr>
<tr class="even">
<td><strong>Recover</strong></td>
<td><ul>
<li><p>Return devices only after a clean scan, watch them for 48 to 72
hours, and change passwords used on them</p></li>
</ul></td>
</tr>
<tr class="odd">
<td><strong>Afterward</strong></td>
<td><ul>
<li><p>Find the root cause, update the filters and tell users what to
look out for</p></li>
</ul></td>
</tr>
</tbody>
</table>

## Denial of service attacks

<table>
<colgroup>
<col style="width: 18%" />
<col style="width: 81%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Phase</strong></th>
<th><strong>Actions</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Detect</strong></td>
<td><ul>
<li><p>The web server is slow or down, connection counts jump in the
firewall logs, or the Internet link is full</p></li>
</ul></td>
</tr>
<tr class="even">
<td><strong>Contain</strong></td>
<td><ul>
<li><p>Check that it is an attack and not a busy day by looking at the
traffic sources in the logs</p></li>
<li><p>Turn on the firewall's DoS protection and rate limits, and block
the heaviest attacking addresses</p></li>
<li><p>Call the ISP to filter upstream, and use a cloud DoS protection
service if needed</p></li>
<li><p>With the server in a DMZ, the attack stays away from the internal
LAN</p></li>
</ul></td>
</tr>
<tr class="odd">
<td><strong>Recover</strong></td>
<td><ul>
<li><p>Remove temporary blocks gradually, check the server's health, and
confirm the site works normally</p></li>
</ul></td>
</tr>
<tr class="even">
<td><strong>Afterward</strong></td>
<td><ul>
<li><p>Record the timeline and cost, update the thresholds and decide
whether permanent DoS protection is justified</p></li>
</ul></td>
</tr>
</tbody>
</table>

## Other incidents to plan for

| **Incident**                            | **Detect**                                                                    | **Respond**                                                                                                          | **Recover and review**                                                               |
|-----------------------------------------|-------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| **Web server compromised or defaced**   | Changed pages, unknown files, odd outbound traffic from the DMZ               | Block the DMZ port on the firewall (the LAN stays safe), take a snapshot for evidence, rotate all keys and passwords | Rebuild from a clean image, restore content from backup, patch, then monitor closely |
| **Unauthorized Wi-Fi access**           | Unknown devices in the DHCP list, or an unfamiliar SSID                       | Change the passphrase, remove unknown devices, unplug any rogue access point                                         | Check what the device reached and move to per-user logins                            |
| **Lost or stolen device**               | User report                                                                   | Lock or wipe the device remotely, disable its accounts and VPN access                                                | Work out what data was on it and tell the privacy officer if needed                  |
| **VPN failure or suspected compromise** | show crypto isakmp sa shows no tunnel, or unexpected traffic between campuses | Shut the tunnel and change the pre-shared key on both routers                                                        | Bring it back up with the new key and confirm with show crypto ipsec sa              |

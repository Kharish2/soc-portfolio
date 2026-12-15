// Glossary
## Day 1: Networking basics

- IP address: A number that identifies a device on a network, like a home address. It can change when you join a different network.
- Private IP: An IP like 192.168.x.x or 10.x.x.x that works only inside a network, not on the internet.
- Public IP: The IP the internet sees. My router has it, and all my devices share it.
- IPv4 and IPv6: Two styles of IP address. IPv4 is short (192.168.1.1). IPv6 is long, with colons.
- MAC address: The hardware address of the network card, used inside the local network. Media Access Control.
- ARP: Address Resolution Protocol. It finds the MAC address for an IP address inside my own network.
- ARP table: The list of IP-to-MAC matches my laptop learned. I can see it with arp -a.
- Dynamic and static entry: A dynamic entry is learned automatically and expires. A static entry is fixed and stays.
- Unicast, multicast, broadcast: Unicast is to one device. Multicast is to a group. Broadcast is to everyone on the network.
- Port: A number that tells which program or service on a device should get the data. For example 80, 443, 53, 22.
- TCP and UDP: TCP is reliable and checks that data arrived. UDP is faster and does not check.
- Three-way handshake: How TCP starts a connection: SYN, SYN-ACK, ACK.
- Subnet and mask: A subnet is a smaller group of IPs in a network. 255.255.255.0 is /24 and gives 254 usable addresses.
- Default gateway: The router address, the door from my network to other networks.
- NAT: The router swaps my private IP for its public IP when I go to the internet.
- Hop and tracert: A hop is one router on the path. The tracert command shows each hop to a destination.

## Day 3: Windows, logs and Active Directory

- Process: Any program that is running now, for example chrome.exe.
- Service: A program that runs in the background with no window, often starting at boot.
- Parent and child process: A process started by another one. Word starting PowerShell is suspicious.
- Persistence: How an attacker comes back after a restart, using services, scheduled tasks or registry Run keys.
- Registry: A Windows database of settings. Some keys can start programs at login.
- Event ID: A number that tells what kind of event was written in the Windows log.
- 4624 and 4625: 4624 is a successful login. 4625 is a failed login.
- 7045: A new service was installed.
- Logon type: How the login happened. 2 is at the laptop, 3 is over the network, 5 is a service, 7 is unlock, 10 is remote desktop.
- Computer account: An account name ending with $. It is the computer itself, not a person.
- Brute force: Many password guesses on one account.
- Password spray: One or few passwords tried on many accounts.
- Lateral movement: The attacker moving from one machine to other machines inside the network.
- Active Directory (AD): The company's central list of users, computers and rules.
- Domain controller (DC): The server that holds AD and checks the logins.
- Kerberos: A ticket system. I log in once, then use tickets, so my password is not sent again and again.
- TGT: The first ticket, given after login. It is used to ask for tickets to other services.
- Pass-the-hash, Kerberoasting, Golden Ticket: Attacks on passwords and tickets. I only know the names for now.


## Day 4: DNS, DHCP and HTTPS

- DNS: DNS is a system that has the details of the IP address of any specific domain. The IP can be IPv4 or IPv6.
- A and AAAA record: DNS has different record types based on the type of address. A is for IPv4 and AAAA is for IPv6.
- MX record: MX record tells which server receives the mail for a domain.
- TTL: TTL tells for how much time the answer (the domain and its IP address) will be remembered.
- Cache: Cache is a temporary memory that stores data for a few minutes.
- DHCP: DHCP is a system which assigns IP addresses to devices within the network.
- Lease: A device borrows an IP address for a fixed time.
- DORA: DORA is the four stages of DHCP: Discover, Offer, Request, Acknowledge.
- HTTPS: HTTPS is Hypertext Transfer Protocol Secure. It helps keep the website secure, because the whole data flow between the endpoint and the server is encrypted.
- TLS: TLS is Transport Layer Security. It is an encryption technique for safer communication.
- Certificate: A certificate is like an ID for the website, issued by a trusted authority.
- C2: C2 is Command and Control. It is the attacker's server, and the infected laptop communicates with it so the attacker can take control of the laptop.
- DGA: DGA is Domain Generation Algorithm. Malware uses it to make many random domain names. The attacker registers only a few of them, and the malware keeps trying the names until one works to reach the C2 server.

## Day 5: Security fundamentals and attacks

- CIA: CIA is Confidentiality, Integrity and Availability. These are the three most important goals of security. If any one of them is compromised, security is breached.
- Vulnerability: A vulnerability is a weakness in a system that an attacker can exploit to get into the system.
- Risk: Risk is how likely it is that a threat uses a vulnerability, and how bad the damage would be.
- IOC: IOC is Indicator of Compromise. It is a clue that a system may be hacked, like a bad IP, a bad domain or a file hash.
- Phishing: Phishing is an attack where a fake email or message tricks the user into clicking a link, opening a file or giving a password. The file may contain malware.
- Ransomware: Ransomware attacks our system, locks it and asks for money. Availability is lost here.
- Worm: A worm is a malware that enters our system without anyone's help and spreads inside the network.
- Trojan: A trojan is a malware that comes in a file that looks valid but is bad inside.
- Brute force: Brute force is when many login attempts are made on one user ID.
- Password spray: Password spray is when the same password (or a few common ones) is tried on many user IDs.
- Kill chain: The kill chain is the steps of an attack. The earlier we break the chain, the safer our system is.
- MITRE ATT&CK: MITRE ATT&CK is a public website that lists how attackers work. It describes an attack with TTP: Tactics (the why, or goal), Techniques (the how) and Procedures (the exact implementation, like the commands, tools and malware used).

## Day 6 - Network security tools

- **Firewall** - allows or blocks traffic using rules (source, destination, port). The last rule is usually "deny all".
- **Stateless firewall** - checks every packet alone and does not remember connections.
- **Stateful firewall** - remembers active connections, so replies to allowed requests come back in.
- **NGFW (Next-Generation Firewall)** - a stateful firewall that also understands applications, inspects TLS and has IPS built in.
- **Proxy** - a middleman between users and the internet. Its logs show who visited what.
- **Forward proxy** - sits in front of users and filters their outbound web requests.
- **Reverse proxy** - sits in front of web servers. It ends TLS, shares the load and can run a WAF.
- **VPN (Virtual Private Network)** - an encrypted tunnel so staff can reach the company network from outside.
- **MFA (Multi-Factor Authentication)** - two or more proofs to log in, like a password plus a phone code.
- **MFA fatigue** - the attacker spams approval requests hoping the user taps yes.
- **Impossible travel** - the same account logs in from two far places in too short a time. The account is probably stolen.
- **SSO (Single Sign-On)** - log in once and open many apps. It should always come with MFA.
- **ZTNA (Zero Trust Network Access)** - "never trust, always verify". You get one app only, after identity and device checks.
- **VDI (Virtual Desktop Infrastructure)** - your desktop runs on a company server, so data stays off your device.
- **IDS (Intrusion Detection System)** - watches traffic and raises an alert. It does not block.
- **IPS (Intrusion Prevention System)** - sits in the path, raises the alert and blocks the traffic.
- **WAF (Web Application Firewall)** - a firewall that reads inside web requests to stop SQL injection and XSS.
- **DMZ (Demilitarized Zone)** - a separate zone for public servers, so a hacked web server does not give access to the internal network.
- **VLAN (Virtual LAN)** - splits one physical network into separate virtual networks. It limits how far ransomware spreads.
- **Flat network** - a network with no VLANs, so one infected device can reach everything.
- **IAM (Identity and Access Management)** - controls who you are and what you are allowed to do.
- **PAM (Privileged Access Management)** - protects admin accounts with a vault, approval, time-limited access and session recording.

## Day 7 - WannaCry and revision

- **Worm** - malware that spreads by itself, with no user click.
- **SMB (Server Message Block)** - the Windows file-sharing protocol. It runs over TCP port 445.
- **SMBv1** - the old version of SMB. It had a flaw that WannaCry used.
- **EternalBlue** - the exploit for the SMBv1 flaw. Microsoft's patch is MS17-010.
- **Port 445** - the file-sharing door. Block it at the firewall where it is not needed.
- **Kill switch** - a check in the malware's code that makes it stop. WannaCry stopped when its strange domain answered.
- **Sinkhole** - a server that answers for a malicious domain, so researchers can stop or watch the malware.
- **Persistence** - keeping access after a reboot, for example with a new service, scheduled task or Run key.
- **DGA (Domain Generation Algorithm)** - malware makes many random domains until one is active. That one is the C2.
- **Segmentation** - splitting a network into parts, so an infection stays small.
- **Isolate (a host)** - cut the laptop off the network without powering it off, so it cannot spread and the evidence stays.

  ## Day 8
- **Credential stuffing:** trying passwords leaked from one site on other sites.
- **MFA (Multi-Factor Authentication):** a second proof after the password. Weakest to strongest: SMS, app code, push, FIDO2 hardware key.
- **FIDO2 (Fast IDentity Online 2):** the standard behind phishing-resistant hardware security keys.
- **Stale account:** an old account nobody uses. Nobody watches it, so attackers like it.
- **SPF (Sender Policy Framework):** a DNS TXT list of servers allowed to send email for a domain.
- **DKIM (DomainKeys Identified Mail):** a digital signature on an email, checked with a public key in DNS.
- **DMARC (Domain-based Message Authentication, Reporting and Conformance):** needs SPF or DKIM to pass and align with the From domain. Policy: none, quarantine or reject.

## Day 9
- **Vulnerability:** a weakness in software.
- **Patch:** an update that fixes the weakness.
- **Patch Tuesday:** Microsoft's monthly patch day, the second Tuesday.
- **CVE (Common Vulnerabilities and Exposures):** a public ID for one flaw.
- **CVSS (Common Vulnerability Scoring System):** a 0 to 10 score for how bad a flaw is.
- **Zero-day:** a flaw attackers use before a patch exists.
- **Brute force:** guessing passwords again and again.
- **Persistence:** a way for the attacker to stay in after a reboot, for example a new service (7045, T1543.003).

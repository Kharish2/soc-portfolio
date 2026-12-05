// alert triage notes
# DNS and DHCP notes (Day 4)

## What DNS and DHCP tell a SOC analyst
DNS tells me what website a device asked for. DHCP tells me which device had an IP address at a given time. Together they help me find who did what.

## Story of Ravi's laptop (practice example)
This is a made-up example I used to practice.
1. Alert: IP 192.168.1.50 asked for a strange website.
2. DNS: the name looks random and the site is new, so it may be a C2 server.
3. DHCP: the log shows that IP belonged to Ravi's laptop at that time.
4. Next: check which program made the request. If it is confirmed, isolate the laptop and escalate.

## My nslookup result
Command: nslookup google.com
- Server: my router (private network)
- AAAA (IPv6): 2a00:1450:4019:810::200e
- A (IPv4): 142.250.202.46

Google has many servers, so the answer can be different each time.

## First checks when a laptop asks for random domains
1. Look at the domains. Are they random, and do most of them fail?
2. Find the device using DHCP.
3. Find the program that made the requests.
4. Check the age and reputation of the domains (VirusTotal).
5. Check if other laptops asked for the same domains.

I do not isolate the laptop before I confirm.

## What I learned today
DNS and DHCP are clues, not proof. Random-looking names can also be normal, for example Chrome does it at startup, so I confirm before raising an alarm. Malware usually connects outward to its C2 server, because inbound traffic is blocked by NAT and the firewall.

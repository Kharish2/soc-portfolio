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


# Phishing red flags (Day 5)

## What phishing is
Phishing is a fake email or message that tricks the user into clicking a link, opening a file or giving a password.

## Red flags I found in a spam email
1. campx.info@rupee122
2. Dear HARISH,

We hope you are doing well.

Thank you for successfully repaying your previous loan with Rupee112. We truly value the trust you placed in us and your timely repayment.

As an existing customer, you can apply again quickly, with most of your details already on record. Whenever you need funds, you can check your eligibility and apply using the link below:
the process is simple and takes only a few minutes.
3. Link that appears odd.
## Where it fits in the attac
Phishing is the delivery step of the kill chain. In ATT&CK it is Initial Access, T1566.

## What I would do as an L1 analyst
1. Do not click anything.
2. Check the sender and the links (VirusTotal for the URL).
3. Check if other users got the same email.
4. If it is bad, block the sender and report it to the team.

# Phishing red flags: reading an email header

Sample email only. All names and IPs are fictional.

## The header
Authentication-Results: spf=fail; dkim=none; dmarc=fail (p=reject)
From: support@bank.example
Reply-To: helpdesk@secure-login.example

## What I checked
1. SPF fail: the sending IP is not on the bank's approved list.
2. DKIM none: the email has no signature.
3. DMARC fail with p=reject: the receiver should refuse it.
4. Reply-To domain differs from From: replies go to the attacker.
5. Urgent subject: "verify your account now".

## Verdict
Phishing.

## What I would do as L1
Block the sender and domain, search for other recipients, and report it to L2.

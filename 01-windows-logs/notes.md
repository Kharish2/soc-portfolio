# Windows login events

## Event 4624 (successful login)
I found a Logon Type 2 event for my own account.
Type 2 means I was sitting at the laptop.

## Event 4625 (failed login)
Logon Type 2, Failure Reason: bad password.
The caller process was chrome.exe, so it was my own action, not an attacker.

## What I learned
- Look at the caller process, source address and how many failures.
- Many 4625s followed by a 4624 can mean a successful brute force.

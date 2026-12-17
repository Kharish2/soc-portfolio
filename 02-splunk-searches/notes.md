// Splunk searches
# First Splunk searches

Practice data: a fictional Windows events file with 26 events. All names and IPs are made up.

| Search | What it does |
|---|---|
| index=main | Shows all events |
| index=main EventCode=4625 | Shows failed logins (12 events) |
| index=main src_ip=203.0.113.50 | Shows everything from one IP |
| index=main user=admin \| reverse | Shows one user, oldest event first |
| index=main EventCode=7045 | Shows new services installed |

## What I found
1. 4 failed logins as admin from an outside IP in 7 seconds, then a success. That is brute force.
2. Two minutes later a service called updater was installed (7045). That is persistence.
3. print-helper was installed by it-admin with no attack before it, so it is probably normal.

## What I learned
- Field names are case-sensitive.
- Splunk has its own host field that can hide host= in the log line.
- Splunk shows the newest event first, so I use | reverse.

# Home SIEM Detection Lab

**Status:** Completed

## Goal
Detect a port scan and repeated failed logons against a Windows VM using Wazuh.

## Lab setup
|VM        | Role                          |     IP     |
|----------|-------------------------------|------------|
|Wazuh OVA | SIEM                          | 192.0.2.10 |
|Windows 11| Target, with agent and Sysmon | 192.0.2.20 |
|Kali Linux| Attacker                      | 192.0.2.30 |

## Test 1: port scan
```bash
sudo nmap -Pn -sS 192.0.2.20
```
Alert List
|  Rule  | Level |      Description       |   Source   |
|--------|-------|-------------------------|------------|
| 100101 |   10  | Lab: possible port scan | 192.0.2.30 |

Custom rule 100101 groups many blocked packets from one source

## Test 2: brute force
```bash
nxc smb 192.0.2.20 -u user -p wrong.txt
```
Logon Alerts
| Rule  |        Description      |    Account     |
|-------|-------------------------|----------------|
| 60122 |       Logon Failure     |      user      |
| 60204 | Multiple logon failures |      user      |

Single failures, then the grouped alert.

## Incident report
- **What happened:** A host at 192.0.2.30 scanned the Windows VM, then tried 15 wrong passwords for user.
- **Impact:** No successful logon from that host was found.
- **Fix:** Set an account lockout policy and limit SMB to trusted hosts.

## lessons learned
The default agent settings filtered out event 5152, so scans stayed invisible until I changed the query.

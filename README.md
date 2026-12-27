# Home SIEM Detection Lab

**Status:** Completed

## Goal
Detect a port scan and repeated failed logons against a Windows VM using Wazuh.

## Lab setup
|VM        | Role                          |     IP     |
|Wazuh OVA | SIEM                          | 192.0.2.10 |
|Windows 11| Target, with agent and Sysmon | 192.0.2.20 |
|Kali Linux| Attacker                      | 192.0.2.30 |

## Attacks and detections
| Test | Tool used | Alert / rule ID | What I saw |
|---|---|---|---|
| Port scan | Nmap | _fill in_ | _fill in_ |
| Failed-login brute force | _fill in_ | _fill in_ | _fill in_ |

## Custom rules
_Paste your rules and explain what each one catches._

## Incident report
- **What happened:**
- **How it was detected:**
- **Impact:**
- **Recommended fix:**

## Screenshots and lessons learned
_Add screenshots of your alerts and note what went wrong and how you solved it._

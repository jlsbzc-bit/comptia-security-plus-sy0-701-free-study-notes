# CompTIA Security+ (SY0-701) Ports & Protocols Cheat Sheet

Quick-reference port table for SY0-701 multiple-choice and Firewall ACL PBQ questions.

> Searchable interactive version: **[exam.0ub.com/security-plus/ports-cheat-sheet/](https://exam.0ub.com/security-plus/ports-cheat-sheet/)**

| Port | Transport | Protocol | Encrypted? | Common Exam Scenario |
| --- | --- | --- | --- | --- |
| 20 / 21 | TCP | FTP | No | Plaintext file transfer — replace with SFTP (22) or FTPS (990) |
| 22 | TCP | SSH / SFTP / SCP | Yes | Secure remote shell and encrypted file transfer |
| 23 | TCP | Telnet | No | Legacy plaintext remote CLI — disable immediately |
| 25 | TCP | SMTP | Optional (STARTTLS) | Mail transfer between servers (use 587 for authenticated submission) |
| 53 | UDP / TCP | DNS | No (use DoH 443 / DoT 853) | Domain resolution (UDP) and zone transfers (TCP) |
| 67 / 68 | UDP | DHCP | No | Dynamic IP assignment; protect with DHCP Snooping |
| 80 | TCP | HTTP | No | Unencrypted web traffic — redirect to 443 |
| 88 | TCP / UDP | Kerberos | Yes | Active Directory ticket-based authentication |
| 110 / 995 | TCP | POP3 / POP3S | No / Yes | Email retrieval (downloads mail locally) |
| 123 | UDP | NTP | No (NTS for secure) | Time sync critical for SIEM log correlation & Kerberos |
| 143 / 993 | TCP | IMAP / IMAPS | No / Yes | Email retrieval synced on server |
| 161 / 162 | UDP | SNMP | v3 only | Network monitoring (161) and traps (162) — avoid v1/v2c |
| 389 / 636 | TCP | LDAP / LDAPS | No / Yes | Directory access (Active Directory) |
| 443 | TCP | HTTPS | Yes (TLS 1.2/1.3) | Encrypted web traffic & APIs |
| 445 | TCP | SMB | SMBv3+ | Windows file shares; frequent ransomware/lateral movement target |
| 514 | UDP | Syslog | No (TLS on 6514) | Centralized log forwarding to SIEM |
| 1433 / 3306 | TCP | MS SQL / MySQL | Optional TLS | Backend databases — block direct Internet access in firewall ACLs |
| 3389 | TCP / UDP | RDP | Yes | Windows Remote Desktop — restrict behind VPN or Zero Trust proxy |

## Firewall ACL PBQ Rule-of-Thumb

1. Firewalls process rules **top-down, first-match wins**.
2. Place **most specific ALLOW rules** (e.g., Admin Subnet -> Web Server TCP 22) **above** broad DENY rules.
3. Every ACL ends with an **Implicit Deny Any/Any**.

Practice full firewall PBQ patterns at [exam.0ub.com/security-plus/pbq-practice-guide/](https://exam.0ub.com/security-plus/pbq-practice-guide/).

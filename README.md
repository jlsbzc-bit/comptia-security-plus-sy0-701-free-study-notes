# CompTIA Security+ (SY0-701) & AWS CLF-C02 Free Study Notes (2027 Edition)

Clean, open-source, exam-focused study notes and cheat sheets for **CompTIA Security+ (SY0-701)** and **AWS Certified Cloud Practitioner (CLF-C02)**.

> **Interactive Practice Quizzes & Searchable Cheat Sheets:** All topics below pair with free interactive scenario quizzes and printable cheat sheets at **[exam.0ub.com](https://exam.0ub.com/)**.

---

## Table of Contents

1. [SY0-701 Official Domain Weights](#1-sy0-701-official-domain-weights)
2. [Must-Know Ports & Protocols](#2-must-know-ports--protocols)
3. [Zero Trust vs Traditional VPN & IAM](#3-zero-trust-vs-traditional-vpn--iam)
4. [Cryptography: Symmetric vs Asymmetric vs Hashing](#4-cryptography-symmetric-vs-asymmetric-vs-hashing)
5. [NIST Incident Response 6 Phases & Risk Math](#5-nist-incident-response-6-phases--risk-math)
6. [AWS Cloud Practitioner (CLF-C02) Quick Reference](#6-aws-cloud-practitioner-clf-c02-quick-reference)
7. [Free Practice & Exam Registration Tools](#7-free-practice--exam-registration-tools)

---

## 1. SY0-701 Official Domain Weights

| Domain | Weight | Core Focus Areas |
| --- | --- | --- |
| 1. General Security Concepts | 12% | CIA triad, Zero Trust, cryptography, security controls |
| 2. Threats, Vulnerabilities & Mitigations | 22% | Social engineering, malware, SQLi/XSS/CSRF, vulnerability types |
| 3. Security Architecture | 18% | Cloud models, DMZ/network segmentation, resilience & backups |
| 4. Security Operations *(Largest)* | 28% | SIEM/SOAR, EDR, vulnerability management, NIST incident response |
| 5. Program Management & Oversight | 20% | GRC, risk math (`SLE`/`ALE`), audits, privacy & third-party risk |

- **Passing Score:** 750 / 900 | **Time Limit:** 90 minutes | **Max Questions:** 90 (including 2–5 PBQs)
- Full 7-day cram plan & interactive quiz: [CompTIA Security+ (SY0-701) Free Practice Test](https://exam.0ub.com/security-plus/)

---

## 2. Must-Know Ports & Protocols

See the full searchable table in [`ports-and-protocols.md`](./ports-and-protocols.md) or online at [SY0-701 Ports & Protocols Cheat Sheet](https://exam.0ub.com/security-plus/ports-cheat-sheet/).

| Port | Protocol | Secure / Plaintext | Exam Trigger |
| --- | --- | --- | --- |
| 22 | SSH / SFTP / SCP | Secure (Encrypted) | Secure remote admin & file transfer |
| 23 | Telnet | Plaintext (Insecure) | Replace with SSH |
| 53 | DNS | Plaintext (DNSSEC/DoH/DoT for security) | Name resolution, zone transfers (TCP 53) |
| 80 / 443 | HTTP / HTTPS | Plaintext / TLS | Web traffic; redirect 80 to 443 |
| 389 / 636 | LDAP / LDAPS | Plaintext / TLS | Directory queries (Active Directory) |
| 445 | SMB | Encrypted in SMBv3 | Windows file sharing, lateral movement |
| 3389 | RDP | Encrypted | Remote Desktop; never expose directly to Internet |

---

## 3. Zero Trust vs Traditional VPN & IAM

Modern SY0-701 questions heavily test **Zero Trust Architecture (NIST SP 800-207)**:

- **Control Plane:** Policy Engine (PE) + Policy Administrator (PA) make per-session trust decisions.
- **Data Plane:** Policy Enforcement Point (PEP) enables, monitors, and terminates connections between subject and resource.
- **Core Rule:** *Never trust, always verify* — assume breach, enforce least privilege, verify explicit identity + device posture on every request instead of trusting an internal LAN/VPN perimeter.

Deep-dive guide: [Zero Trust & IAM Cheat Sheet](https://exam.0ub.com/security-plus/zero-trust-and-iam-cheat-sheet/)

---

## 4. Cryptography: Symmetric vs Asymmetric vs Hashing

| Property | Symmetric (`AES-256`, `ChaCha20`) | Asymmetric (`RSA`, `ECC`) | Hashing (`SHA-256`, `SHA-3`) |
| --- | --- | --- | --- |
| Keys | 1 shared secret key | Public + Private key pair | None (one-way) |
| Speed | Very fast (bulk data) | Slower (key exchange & signatures) | Fast |
| Primary CIA Goal | Confidentiality | Confidentiality, Auth, Non-repudiation | Integrity |
| Digital Signature | No | Sign with **sender's private key**, verify with **sender's public key** | Hash the message first, then sign the digest |

Full cryptography comparison & PKI notes: [SY0-701 Cryptography Cheat Sheet](https://exam.0ub.com/security-plus/cryptography-cheat-sheet/)

---

## 5. NIST Incident Response 6 Phases & Risk Math

**NIST IR Lifecycle (exact exam order):**
1. **Preparation** — Playbooks, SIEM/EDR, immutable offline backups
2. **Detection & Analysis** — Triage alerts, validate IOCs, determine scope
3. **Containment** — Isolate infected hosts/VLANs (preserve volatile RAM first if forensics needed)
4. **Eradication** — Remove malware, revoke compromised credentials, patch root cause
5. **Recovery** — Restore from clean verified backups, monitor closely
6. **Lessons Learned** — Document root cause, update playbooks

**Quantitative Risk Formulas:**
- `SLE = Asset Value (AV) × Exposure Factor (EF)`
- `ALE = SLE × Annualized Rate of Occurrence (ARO)`
- Interactive calculator: [SY0-701 Risk Formulas & ALE Calculator](https://exam.0ub.com/security-plus/risk-formulas-calculator/)

---

## 6. AWS Cloud Practitioner (CLF-C02) Quick Reference

See [`aws-clf-c02-notes.md`](./aws-clf-c02-notes.md) for full notes, or drill the interactive quiz at [AWS CLF-C02 Free Practice Test](https://exam.0ub.com/aws-clf-c02/).

- **Shared Responsibility Model:** AWS = Security **OF** the Cloud (physical data centers, hardware, hypervisor, Regions/AZs). Customer = Security **IN** the Cloud (customer data, IAM, encryption, EC2 guest OS patching).
- **EC2 Pricing:** On-Demand (spiky/short-term), Savings Plans / Reserved (steady-state, up to 72% off), Spot (fault-tolerant batch jobs, up to 90% off, 2-min interruption warning), Dedicated Hosts (BYOL / strict compliance).
- Full pricing & support plan matrix: [EC2 Pricing & AWS Support Plans Cheat Sheet](https://exam.0ub.com/aws-clf-c02/ec2-pricing-support-plans/)

---

## 7. Free Practice & Exam Registration Tools

- **2027 IT & Cloud Certification Roadmap:** [exam.0ub.com/2027-it-cloud-ai-certifications-roadmap/](https://exam.0ub.com/2027-it-cloud-ai-certifications-roadmap/)
- **Interactive Practice Quizzes & Cheat Sheets:** [exam.0ub.com](https://exam.0ub.com/)
- **Exam & ID Photo Exact-KB Resizer (100% Client-Side):** Need to resize a passport, visa, or exam registration photo to exact 20KB / 50KB / 100KB limits without uploading your ID to a server? Use [resize.0ub.com](https://resize.0ub.com/).
- **Export AI Study Sessions to PDF/Word:** Archiving long ChatGPT / Claude / Gemini study threads locally? See [tools.0ub.com](https://tools.0ub.com/).

---

## License

MIT — feel free to fork, star, and adapt for your own exam prep.

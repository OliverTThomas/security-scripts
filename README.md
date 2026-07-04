# Security Scripts & Projects

A collection of security-focused projects built as part of my independent cybersecurity development. Each project was designed to deepen practical understanding of both offensive techniques and defensive detection — built in isolated lab environments and documented with real-world SOC relevance in mind.

## Projects

| Project | Description | Key Tools |
|---|---|---|
| [Keylogger](keylogger.md) | Python keylogger to understand endpoint input capture threats | Python, pynput, Parrot OS VM |
| [Password Analyser](password-analyser.md) | Password strength analysis and brute force simulator with GUI | Python, tkinter, threading |
| [Credit Card Encryption](credit-card-encryption.md) | Symmetric encryption GUI for sensitive financial data | Python, tkinter |
| [User Authentication](user-authentication.md) | Registration and login system with secure password hashing | Python, Werkzeug, bcrypt |
| [Port Scanner](port-scanner.md) | Custom TCP port scanner with banner grabbing and CSV export | Python, socket, Nmap |
| [Admin Automation](admin-automation.md) | User provisioning and system health check automation | Python, PowerShell |
| [Steganography & Wireshark](steganography-and-wireshark.md) | Data hiding in images and network traffic analysis | OpenStego, Wireshark |
| [SSL Certificate & Encryption](ssl-certificate-and-encryption.md) | Self-signed TLS certificate creation and symmetric cipher testing | OpenSSL, CryptoForge |
| [AWS Cloud Infrastructure](aws-cloud-infrastructure.md) | EC2 deployment, IAM hardening, security groups, CloudWatch monitoring | AWS, CLI, CloudWatch |
| [Cloud Malware Scanning](cloud-malware-scanning.md) | Cloud-based malware scanning platforms and Defender for Cloud | Microsoft Defender, VirusTotal |
| [CAPTCHA Authentication](captcha-authentication.md) | Image-based CAPTCHA with layered encryption access control | HTML, JavaScript |

## Purpose
All projects were built and tested in isolated environments — VMs, local lab machines, or personal systems only. The focus throughout has been on understanding how these techniques work so they can be better detected and defended against in a professional SOC context.

## MITRE ATT&CK Coverage
| Technique | ID | Project |
|---|---|---|
| Input Capture: Keylogging | T1056.001 | Keylogger |
| Brute Force | T1110 | Password Analyser, CAPTCHA |
| Valid Accounts | T1078 | User Authentication, CAPTCHA |
| Network Service Discovery | T1046 | Port Scanner |
| PowerShell | T1059.001 | Admin Automation |
| Archive Collected Data | T1560 | Credit Card Encryption |
| Obfuscated Files | T1027 | Steganography, Cloud Malware Scanning |
| Encrypted Channel | T1573 | SSL Certificate |
| Exploit Public-Facing Application | T1190 | AWS Cloud Infrastructure |
| Resource Hijacking | T1496 | AWS Cloud Infrastructure |
| Network Sniffing | T1040 | Wireshark |

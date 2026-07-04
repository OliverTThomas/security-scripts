# SSL/TLS Certificate Creation & Encryption Lab

## Overview
Two related projects covering applied cryptography — creating a self-signed SSL/TLS certificate using OpenSSL, and implementing symmetric text encryption using CryptoForge. Both projects build practical understanding of how encryption protects data in transit and at rest, which is foundational knowledge for investigating certificate-related alerts and encrypted traffic in a SOC environment.

---

## Part 1 – Self-Signed SSL/TLS Certificate (OpenSSL)

### Overview
Generated a self-signed certificate from scratch using OpenSSL — covering RSA key generation, Certificate Signing Request (CSR) creation, certificate signing, and browser import.

### Environment
- **Tool:** OpenSSL
- **OS:** Linux
- **Browser:** Chrome

### Process

**Install OpenSSL:**
```bash
sudo apt install openssl
```

**Generate RSA Private Key:**
```bash
openssl genpkey -algorithm RSA -out mysite.key
```

**Create Certificate Signing Request (CSR):**
```bash
openssl req -new -key mysite.key -out mysite.csr
```
Prompted for: Country, State, Organisation Name, Common Name (CN) / IP — at minimum the Common Name is required.

**Generate Self-Signed Certificate (valid 365 days):**
```bash
openssl x509 -req -days 365 -in mysite.csr -signkey mysite.key -out mysite.crt
```

**Verify Certificate:**
```bash
openssl x509 -in mysite.crt -text -noout
```
Outputs the certificate details including subject, issuer, validity period, and public key — confirming the CSR information was correctly embedded.

**Import to Chrome:**
Navigate to Chrome Settings → Privacy and Security → Manage Certificates → Trusted Root Certification Authorities → Import → select `mysite.crt` → restart browser.

### Key Takeaways
- Self-signed certificates provide encryption but not trust — browsers warn users because there's no third-party CA validating the identity
- The distinction between the private key (`mysite.key`) and the certificate (`mysite.crt`) is fundamental — the private key must never be shared or exposed
- Certificate validity periods, subject information, and issuer chains are all critical fields when investigating certificate-based alerts
- Attackers use self-signed certificates for C2 communication — detecting unusual certificates in TLS traffic (short validity, self-signed, suspicious CN) is a useful detection approach

### Defensive Relevance
- **T1573 – Encrypted Channel** — attackers commonly use TLS with self-signed or suspicious certificates for C2 communication
- Certificate transparency logs can be used to detect newly issued certificates for domains similar to your organisation (typosquatting)
- Understanding certificate fields (CN, SAN, issuer, validity) is essential when investigating TLS-based alerts in Sentinel or network security tools

---

## Part 2 – Symmetric Text Encryption (CryptoForge)

### Overview
Used CryptoForge to encrypt and decrypt text messages using symmetric cipher algorithms, exploring the differences between AES, 3DES, IDEA, and Blowfish.

### Environment
- **Tool:** CryptoForge Text
- **Algorithms tested:** AES, 3DES, IDEA, Blowfish

### Process
1. Launch CryptoForge Text from the application menu
2. Type a message in the editor
3. Click **Encrypt** from the toolbar
4. Enter a passphrase when prompted
5. The text is replaced with ciphertext
6. To decrypt: click **Decrypt**, enter the passphrase — plaintext is restored

### Algorithm Comparison
| Algorithm | Key Size | Notes |
|---|---|---|
| AES | 128/192/256-bit | Current standard — fast, secure, widely used |
| 3DES | 168-bit effective | Legacy — slower, being phased out |
| IDEA | 128-bit | Less common, still considered secure |
| Blowfish | 32-448-bit | Fast but block size limitations at scale |

### Key Takeaways
- AES-256 is the current industry standard for symmetric encryption — anything else in a modern system should raise questions
- The passphrase is the weakest link in symmetric encryption — a strong cipher with a weak passphrase is trivially breakable
- Symmetric encryption is fast but requires secure key exchange — this is why TLS uses asymmetric encryption (RSA/ECDH) to exchange a symmetric session key
- Understanding these algorithms informs analysis of encrypted malware, ransomware file extensions, and C2 traffic patterns

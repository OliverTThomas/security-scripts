# Credit Card Encryption – Python GUI

## Overview
Built a Python GUI application demonstrating symmetric encryption of sensitive data — in this case, a credit card number. The project was designed to understand how encryption protects data at rest, and how applications should handle sensitive financial data rather than storing it in plaintext.

## Environment
- **Language:** Python 3
- **Libraries:** tkinter (GUI), cryptography / symmetric cipher implementation

## How It Works
The application presents a clean GUI with:
- An input field for a credit card number
- An encryption key field
- Encrypt / Decrypt buttons
- An output field showing the encrypted or decrypted result

Running the script:
```bash
python3 encrypt_gui.py
```

If a path error occurs:
```bash
python3 /full/path/to/encrypt_gui.py
```

The encryption process takes the plaintext card number, applies a symmetric cipher using the provided key, and outputs the ciphertext. Decryption reverses the process using the same key — demonstrating the core principle of symmetric encryption where the same key encrypts and decrypts.

## Key Takeaways
- Symmetric encryption is fast and suitable for data at rest, but key management is the critical security challenge
- Storing encryption keys alongside encrypted data defeats the purpose entirely
- Real payment systems (PCI-DSS compliant environments) use hardware security modules (HSMs) and tokenisation rather than application-level encryption alone
- This project reinforced why plaintext storage of card data is catastrophic — even a brief window of exposure during a breach can result in financial fraud at scale

## Defensive Relevance
From a SOC perspective, data exfiltration of payment card data is a significant incident type:
- **T1560 – Archive Collected Data** — attackers encrypt stolen data before exfiltration to avoid DLP detection
- PCI-DSS environments generate specific alert types around card data access outside normal processing windows
- Understanding encryption at this level helps when analysing suspicious processes that may be encrypting data prior to exfiltration (ransomware precursor behaviour)

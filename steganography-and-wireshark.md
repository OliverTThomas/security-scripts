# Steganography & Network Traffic Analysis

## Overview
Two related projects exploring covert data techniques and network traffic analysis — both directly relevant to understanding how attackers exfiltrate data and how defenders detect it.

---

## Part 1 – Steganography with OpenStego

### What is Steganography?
Steganography is the practice of hiding data within an innocuous carrier file — in this case, hiding a secret text file inside an image. Unlike encryption which makes data unreadable, steganography makes the data invisible by concealing its existence entirely.

From a defensive perspective, steganography is used by attackers to exfiltrate data through channels that don't trigger traditional DLP rules — an image file leaving the network looks unremarkable.

### Environment
- **Tool:** OpenStego 0.8.6
- **OS:** Parrot OS (Linux)
- **Dependencies:** Java (OpenJDK 11)

### Setup
```bash
sudo apt update && sudo apt upgrade -y
java -version
sudo apt install openjdk-11-jre -y
sudo dpkg -i openstego_0.8.6-1_all.deb
sudo apt-get install -f
dpkg -l | grep openstego
java -jar /usr/share/openstego/openstego.jar
```

### Hiding Data
- **Message File:** The file to hide (e.g., `secret.txt`)
- **Cover File:** The carrier image (e.g., `cover.jpg`)
- **Output:** Stego image (`stego_image.png`) — visually identical to the original
- **Password:** AES encryption applied to the hidden data for additional security

### Extracting Data
- **Stego File:** The image containing hidden data
- **Output Folder:** Destination for the extracted file
- **Password:** Required if encryption was applied during hiding

### Key Takeaways
- Steganography is difficult to detect without specialised tools — standard DLP solutions won't flag an image with hidden content
- The combination of steganography + encryption (AES) makes detection extremely challenging
- Defenders need to consider data exfiltration via image files, particularly in environments handling sensitive data
- **T1027 – Obfuscated Files or Information** and **T1048 – Exfiltration Over Alternative Protocol** are relevant ATT&CK techniques

---

## Part 2 – Network Traffic Analysis with Wireshark

### Overview
Used Wireshark to capture and analyse live network traffic, examining packet-level detail across multiple protocols — ICMP, DNS, HTTPS, and TLS.

### Environment
- **Tool:** Wireshark
- **OS:** Windows / Parrot OS VM

### Captures Performed

#### ICMP – Ping to Google DNS
```bash
ping 8.8.8.8
```
Captured ICMP echo requests and replies. Wireshark displayed full packet breakdown:

| Field | Value |
|---|---|
| Frame Length | 126 bytes |
| Protocol | ICMP |
| Source IP | 192.168.220.129 |
| Destination IP | 192.168.220.2 |
| ICMP Type | 8 (Echo Request) |
| TTL | 128 |

#### DNS & HTTPS – Browser Traffic
Opened a browser and captured the full connection sequence:
1. DNS lookup — hostname resolved to IP
2. TCP handshake — connection established on port 443
3. TLS handshake — certificates exchanged, encryption negotiated
4. HTTPS traffic — encrypted web content transmitted

This clearly shows the layered protocol stack in action and why encrypted traffic inspection (SSL inspection) is required to see content beyond the TLS handshake.

#### Promiscuous Mode
Enabled via **Capture → Options → Promiscuous Mode**. This allows the NIC to capture all traffic on the network segment — not just traffic addressed to the local machine. Relevant for:
- Network troubleshooting
- Unknown traffic analysis
- Network forensics

#### Loopback Interface
Captured traffic on the loopback interface (`lo`) to analyse local process communication — useful for understanding how services communicate internally without network exposure.

### Key Takeaways
- Wireshark is essential for understanding what's actually happening on a network versus what should be happening
- TLS encryption hides content but not metadata — source/destination IPs, ports, packet sizes, and timing patterns are all visible and useful for detection
- Promiscuous mode captures far more traffic than expected — in a production environment this requires careful handling to avoid capturing sensitive data
- Understanding normal traffic patterns (DNS lookups, TLS handshakes) makes anomalous traffic much easier to spot in SIEM alerts

### Defensive Relevance
- **T1040 – Network Sniffing** — attackers use tools like Wireshark in promiscuous mode on compromised hosts to capture credentials and session tokens
- Detecting promiscuous mode enables on endpoints is a useful security control
- Understanding TLS handshake patterns helps when investigating suspicious encrypted traffic or C2 communication

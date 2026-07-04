# Custom TCP Port Scanner – Python

## Overview
Built a custom TCP port scanner in Python with banner grabbing capability and CSV export. The goal was to understand how port scanning works at a socket level, how services identify themselves via banners, and how attackers use this information during reconnaissance — which directly informs how I interpret network-based alerts in a SOC environment.

## Environment
- **Language:** Python 3
- **Libraries:** socket, csv, threading
- **Comparison tool:** Nmap

## Setup

```bash
mkdir ~/tcp_scanner
cd ~/tcp_scanner
# paste script into scanner.py
python3 scanner.py
```

## How It Works
The script prompts for:
- Target IP address
- Start port
- End port

For each port in range, the scanner:
1. Attempts a TCP connection via socket
2. If the connection succeeds, the port is flagged as open
3. A banner grab is attempted — sending a generic request and capturing the service response
4. Results are written to `scan_results.csv`

```bash
cat scan_results.csv
```

## Results & Validation
On my own machine, all ports returned as closed with no banner information — which is the expected result of good security hygiene (no unnecessary services running, firewall rules in place).

To validate the scanner was working correctly, I cross-referenced with Nmap:
```bash
nmap -T4 -F 8.8.8.8
```

Port 21 was tested specifically — Nmap confirmed closed, scanner confirmed closed. Output matched.

## Key Takeaways
- Port scanners are fundamental reconnaissance tools — understanding what they return helps when analysing suspicious outbound scanning activity in network logs
- Banner grabbing reveals service versions which attackers use to identify vulnerable software — this is exactly what vulnerability scanners like Nessus or Defender's vulnerability management surface
- Closed ports with no banner response give away minimal information — good default posture
- Threading significantly improves scan speed — real-world scanners like Masscan use this at scale

## Defensive Relevance
Port scanning is typically the first phase of an attack:
- **T1046 – Network Service Discovery** — scanning to identify open ports and running services
- In network logs, scanning appears as sequential connection attempts across port ranges from a single source IP in a short timeframe
- IDS/IPS rules (Snort/Suricata) detect this pattern and generate alerts — understanding what the scanner is doing makes those alerts easier to interpret and triage

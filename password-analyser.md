# Password Analyser & Brute Force Simulator – Python

## Overview
Built a Python-based password analysis and brute force simulation tool with a GUI interface. The goal was to understand password entropy, the relationship between password length and cracking difficulty, and how brute force attacks actually work under the hood — all of which directly informs how I think about authentication security and account compromise investigations.

## Environment
- **Language:** Python 3
- **Libraries:** tkinter (GUI), random, string, threading, time

## What It Does

### Password Analysis
The script takes a password input and calculates:
- Character length
- Total number of possible combinations based on the character set used
- Strength rating:
  - **Weak** — too short
  - **Moderate** — consider a longer password
  - **Strong** — good length

### Brute Force Simulation
Simulates a random brute force attack against the entered password:
- Generates random guesses from the same character set
- Tracks the number of guesses made
- Tracks time elapsed
- Updates the GUI label in real time with results

Threading is used to run the simulation in the background so the GUI doesn't freeze — this mirrors how real cracking tools maintain responsiveness while running intensive operations.

```python
CHARACTER_SET = string.ascii_letters + string.digits
CHAR_SET_SIZE = len(CHARACTER_SET)
```

For passwords longer than 6 characters, the tool warns the user that simulation time may be significant — which in itself demonstrates the exponential relationship between password length and cracking complexity.

## Key Takeaways
- A password like "HI" (2 characters) was cracked in milliseconds
- Each additional character multiplies the search space by the character set size (~62 for alphanumeric)
- A 12+ character alphanumeric password makes brute force computationally impractical without GPU acceleration and pre-computed tables
- This is why account lockout policies, MFA, and credential breach monitoring matter more than password complexity rules alone

## Defensive Relevance
From a SOC perspective, brute force attacks appear as:
- High volume of failed authentication events in short timeframes
- Multiple failed logons followed by a success (credential stuffing indicator)
- Logins from unusual IPs or geographies after multiple failures

In Microsoft Sentinel, this maps to **T1110 – Brute Force** under the MITRE ATT&CK framework, and is detectable via sign-in log analysis in Entra ID.

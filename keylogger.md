# Keylogger – Python (Ethical Hacking Lab)

## Overview
Built a basic keylogger in Python as part of my ethical hacking studies to understand how keylogging malware operates at a low level. This was developed and tested entirely within an isolated Parrot OS VM running in VMware — no live systems were used or affected.

Understanding how keyloggers work from a development perspective gives you a much clearer picture of what to look for defensively — the kind of process behaviour, file writes, and persistence mechanisms that EDR tools like Huntress or Defender flag in real environments.

## Environment
- **OS:** Parrot OS (VMware isolated VM)
- **Language:** Python 3
- **Library:** pynput

## Setup
Ran into PEP668 environment errors initially when trying to install pynput globally, which is common on newer Debian-based systems. Resolved by creating a virtual environment:

```bash
pip3 install virtualenv --break-system-packages
virtualenv myenv
source myenv/bin/activate
pip install pynput
```

Script was created using nano:
```bash
nano keylogger.py
python3 keylogger.py
```

## How It Works
The script uses the `pynput` library to listen for keyboard events in the background. Every keypress is captured and written to a log file (`advanced_keylog.txt`). The listener runs in a separate thread so it doesn't block other processes — which mirrors how real malware maintains persistence without obvious performance impact.

To stop the script:
```bash
Ctrl + C
```

To review the captured log:
```bash
cat advanced_keylog.txt
```

## Key Takeaways
- Keyloggers are surprisingly simple to build, which is why EDR behavioural detection matters more than signature scanning for this type of threat
- The `pynput` library hooks directly into OS-level input events — defenders should look for unusual processes with input device access
- Virtual environments are essential for managing Python dependencies cleanly in security lab setups
- Isolated VM testing is non-negotiable — never run offensive tools on live systems

## Defensive Relevance
From a SOC perspective, keyloggers exhibit specific behavioural indicators:
- Unusual process spawning with keyboard/input hooks
- Background file writes to obscure log files
- Persistence via startup entries or scheduled tasks
- Network exfiltration if combined with C2 functionality

Tools like Huntress EDR and Microsoft Defender for Endpoint flag these behaviours through process telemetry rather than file signatures alone.

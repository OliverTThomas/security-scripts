# Automating Admin Tasks – Python & PowerShell

## Overview
Built automation scripts for routine system administration tasks — specifically user account provisioning and system health checks. The goal was to reduce manual overhead, eliminate human error in repetitive tasks, and understand how scripted automation works in both Linux and Windows environments. This directly mirrors the kind of RMM-based automation used in managed service environments.

## Environment
- **Languages:** Python 3, PowerShell
- **OS:** Parrot OS (Linux), Windows
- **Tools:** chmod, sudo, pluma/nano

## User Provisioning – Python (Linux)

Script creates new user accounts via a GUI interface rather than manual terminal input.

```bash
chmod +x create_user_gui.py
python3 create_user_gui.py
```

The GUI prompts for:
- New username
- Password

On submission, the script executes the underlying system commands to create the account, prompting for sudo credentials where required. The new user (example: PARROT) is then visible in the system and can authenticate immediately.

This simulates the kind of automated onboarding workflow that RMM platforms like ConnectWise Automate handle at scale — instead of a technician manually running `useradd` commands for every new client user, a script handles it consistently every time.

## System Health Checks – PowerShell (Windows)

PowerShell scripts built to automate routine health monitoring:
- Disk space checks across drives
- Service status verification (running / stopped)
- Event log querying for errors and warnings
- CPU and memory utilisation snapshots

These scripts output results to a structured format for review, making it straightforward to identify issues without manually checking each system.

## Key Takeaways
- Automation eliminates the inconsistency that comes with manual processes — particularly important in MSP environments where the same task needs to run correctly across dozens of client systems
- PowerShell is the standard for Windows administration automation — understanding it at script level makes RMM-based scripting (ConnectWise Automate) much more intuitive
- chmod permissions and sudo requirements in Linux are a fundamental access control consideration — scripts should request only the privileges they need
- Error handling in automation scripts is critical — a script that silently fails is worse than one that fails loudly

## Defensive Relevance
From a SOC perspective, scripted admin tasks and automation have a dual nature:
- **T1059.001 – PowerShell** — one of the most commonly abused techniques by attackers for execution and persistence
- Legitimate admin scripts and malicious PowerShell execution can look similar in logs — understanding what legitimate automation looks like makes anomalous activity easier to identify
- Encoded PowerShell commands, unusual parent processes, and scripts running outside business hours are key indicators of abuse
- ConnectWise Automate scripts running against client endpoints leave audit trails — monitoring these for unexpected executions is part of MSP security operations

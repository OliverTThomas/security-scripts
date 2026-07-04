# User Authentication System – Python

## Overview
Built a user authentication system in Python with a GUI front end, implementing secure password hashing using the Werkzeug library. The project simulates a real registration and login portal, demonstrating how authentication systems should handle credentials securely rather than storing plaintext passwords.

## Environment
- **Language:** Python 3
- **Libraries:** Werkzeug (password hashing), tkinter (GUI), venv

## Setup

```bash
mkdir my_auth_app
cd my_auth_app
python3 -m venv venv
source venv/bin/activate
pip install werkzeug
```

Script execution:
```bash
python3 auth_gui.py
```

If running from a different directory:
```bash
mv ~/Desktop/auth_gui.py ~/my_auth_app/
python3 ~/my_auth_app/auth_gui.py
```

## How It Works
The GUI presents a register and login interface:

**Registration flow:**
1. User enters a username and password
2. Password is hashed using Werkzeug's `generate_password_hash()` — bcrypt-based by default
3. Hashed credential is stored (not plaintext)

**Login flow:**
1. User enters credentials
2. `check_password_hash()` compares the input against the stored hash
3. Authentication succeeds or fails accordingly

This mirrors how production authentication systems work — the original password is never stored, only a one-way hash. Even if the database is compromised, raw passwords are not exposed.

## Key Takeaways
- Werkzeug uses bcrypt which is intentionally slow — making brute force and rainbow table attacks computationally expensive
- Salting is handled automatically, meaning identical passwords produce different hashes
- Plaintext password storage is one of the most common and damaging security failures in real applications
- Understanding hashing at this level is directly relevant to investigating credential-based attacks in a SOC environment

## Defensive Relevance
Authentication bypass and credential theft are among the most common attack vectors investigated in SOC work:
- **T1078 – Valid Accounts** — attackers using compromised credentials appear as legitimate logins
- **T1110.002 – Password Cracking** — weak or unsalted hashes are cracked offline after database breaches
- Investigating Entra ID sign-in logs for anomalous authentication patterns is a daily task — understanding how authentication works under the hood makes that analysis sharper

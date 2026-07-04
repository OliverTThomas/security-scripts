# CAPTCHA Image Authentication – HTML & JavaScript

## Overview
Built an image-based CAPTCHA authentication system using HTML and JavaScript, demonstrating how CAPTCHA works as a bot-detection mechanism and how it can be layered with additional security controls. Extended the basic implementation with an encryption screen behind successful authentication — simulating a two-factor access control pattern.

## Environment
- **Languages:** HTML, JavaScript
- **Editor:** Notepad++ / Pluma
- **Runtime:** Browser (no server required)

## Implementation

### Setup
1. Create an HTML file named `captcha.html`
2. Paste the CAPTCHA script into the file
3. Open in a browser (drag and drop into URL bar, or double-click)

### Image-Based CAPTCHA
Initially implemented as a text CAPTCHA, then extended to use images — requiring the user to select the correct image from a set to proceed.

In the implementation:
- A grid of images is presented to the user
- The correct image (in this case, a cat) must be selected to pass authentication
- Images were downloaded locally and the script updated with correct file paths

**Correct answer:** Cat image

### "I Am Human" Button
Added a checkbox-style "I am human" verification step to simulate real CAPTCHA flows — requiring both the image selection and the human confirmation before proceeding.

### Encryption Screen Behind Authentication
Added a second layer — once CAPTCHA is passed, a message encryption screen is presented. This simulates a two-wall authentication pattern:
1. Wall 1: CAPTCHA (bot and human verification)
2. Wall 2: Encryption layer (content protection)

This mirrors how sensitive applications might gate access to encrypted content behind multiple verification steps.

## Key Takeaways
- Image CAPTCHAs are more resistant to automated solving than text CAPTCHAs — OCR tools can handle text easily, image recognition requires more sophisticated ML models
- Modern CAPTCHA solutions (reCAPTCHA v3, hCaptcha) use behavioural analysis rather than challenges — analysing mouse movements, keystrokes, and browsing patterns to determine bot probability
- CAPTCHA is a UX trade-off — high friction protects against bots but degrades legitimate user experience
- Layering controls (CAPTCHA + encryption) reflects defence-in-depth principles — multiple independent controls mean an attacker must bypass each one

## Defensive Relevance
- **T1110 – Brute Force** — CAPTCHA is a primary defence against automated credential attacks on login pages
- **T1078 – Valid Accounts** — credential stuffing attacks use automated tools against login forms; CAPTCHA significantly increases the cost of these attacks
- Understanding how CAPTCHAs work (and how they're bypassed) is useful when investigating account takeover incidents — sophisticated attackers use CAPTCHA-solving services or ML-based bypass tools

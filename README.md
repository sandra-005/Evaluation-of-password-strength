# Password Strength Testing (Node.js + zxcvbn)

## Overview
This task demonstrates how to test and evaluate password strength using Node.js, the zxcvbn library, and the Have I Been Pwned (HIBP) API.  
It analyzes test-only passwords, checks their strength, and identifies if they’ve appeared in known breaches.



## Steps Performed
1. Installed Node.js and initialized a project folder `password-tests/`.
2. Created a test file `passwords.txt` containing sample passwords in `label|password` format.
3. Wrote and executed `test_passwords.js` using the zxcvbn library.
4. Generated `results.csv` showing:
   - Strength score (0–4)
   - Estimated crack time
   - Warnings & suggestions
   - Breach count (pwned count)
5. Captured results as a screenshot and analyzed findings.


## Observation
- Short or common passwords (e.g., `123456`, `Password1`) were weak and often breached.  
- Longer, complex, or random passwords showed strong resistance to attacks.  
- Passphrases with spaces and symbols provided maximum strength.


## Result
Password strength depends mainly on length, randomness, and variety of characters.  
Using long, unique passphrases and avoiding reused passwords ensures better protection.


## Author
Sandra Sree Babu
_Forensic & Cybersecurity Enthusiast_

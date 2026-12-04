# Black-Box-Penetration-test [MedirozaHospital] 

Black-box penetration test methodology practice in a controlled learning environment. (Medirozahospital) Authorized 
Test the security of `https://medirozahospital.com` to find weaknesses an attacker could use to access patient, staff, and business data.
## Project Overview
Target Type: Web Application
Test Type: Black-Box
Duration: 5 Days
Summary
## What I Did
1. Reconnaissance
- Checked robots.txt for disallowed paths
- Checked HTTP response headers
- Checked DNS records
- Google dorking for exposed files

# 2. Patient Portal Observation
- Observed login form structure
- Tested empty login behaviour
- Observed session cookie attributes
- Checked access to restricted directories


## Tools Used
- Kali Linux
- curl
- dig
- Nmap
- WhatWeb
- Firefox Developer Tools
- SQL Injection
- Networkwalks Hash calculator
- Networkwalks Password Cracker
- JTR wordlist


*What We Did:*

*1. Reconnaissance*
Checked `robots.txt` and found hidden folders: `/patient/`, `/staff/`, `/old/`. The `/patient/` folder led us to the login page.


*2. Initial Access — Login Page*
Tested `patient/login.php`. The site gave different errors for wrong username vs wrong password, which confirmed `admin` was a real account. This is username enumeration.

We then tested for SQL injection. The payload `admin' --` broke the login query and commented out the password check. We logged in without a valid password and got access to the patient portal with 3 reports.

*3. Cracking Encrypted PDFs*
Downloaded `patient_report_1.pdf`, `2.pdf`, `3.pdf`. Extracted their hashes and cracked them with wordlists:
- Report 1: 
- Report 2: `
- Report 3: 
This proved the PDF passwords were weak and easy to guess.

We decrypted Report 3 with `qpdf` and checked its metadata with `exiftool`. It showed `Author: j.malik` and a note: _“DB backup moved to /old before site migration, do not delete”_.

*4. Deep Recon — Forgotten Backup*
That note + `robots.txt` both pointed to `/old/`. Opening `/old/` showed directory listing was enabled, and it exposed `mediroza_db_backup_2019.sql` publicly.

We downloaded the backup and read it as text. It contained two tables:
- *Staff table:* names, job titles, departments, monthly salaries
- *Shareholders table:* shareholder names, share percentage, share class

In the staff table we found *Jameel Malik — IT Systems Administrator — `j.malik`*. That linked the whole chain together: he was the PDF author who moved the backup and left the note.

*Main Findings:*
- Critical: SQL injection login bypass
- Critical: Public database backup with staff salaries and shareholder data
- Critical: Directory listing in `/old/`
- High: Weak PDF passwords and unprotected patient reports
- Medium: Username enumeration and sensitive PDF metadata

*Conclusion:*
One small leak — `robots.txt` — led to full access. The biggest risk is the exposed backup and the SQL injection. If these are fixed — remove the backup, disable directory listing, use prepared statements, use strong unique PDF passwords, and strip metadata — the site would be much safer.















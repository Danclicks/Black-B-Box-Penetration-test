# Black-Box-Penetration-test [MedirozaHospital] 

Black-box penetration test methodology practice in a controlled learning environment. (Medirozahospital) Authorized 
## Project Overview
Target Type: Web Application
Test Type: Black-Box
Duration: 5 Days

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

# 3. Reporting
- Wrote full pentest report with:
    - Executive Summary
    - Scope and Methodology
    - Findings and Proof of Exploitation
    - Risk Rating
    - Recommendations and Remediation

## Tools Used
- Kali Linux
- curl
- dig
- Nmap
- WhatWeb
- Firefox Developer Tools
- Burpsuite

# Results
- No unauthorised access was demonstrated
- No patient data was retrieved
- Access controls on restricted directories were observed working (403 / redirect to login)
- Unverified observations were documented separately in Appendix, not claimed as confirmed findings

# Key Lesson Learned
In pentesting, evidence matters more than claims.
If you cannot prove it with a screenshot / log, you do not rate it as Critical.

# Disclaimer
This repository contains methodology and reporting only.
No real patient data, credentials, backups, or sensitive files were accessed or uploaded.

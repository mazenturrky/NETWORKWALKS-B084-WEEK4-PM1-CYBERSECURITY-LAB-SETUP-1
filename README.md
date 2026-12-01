# NETWORKWALKS-B084-WEEK4-PM1-CYBERSECURITY-LAB-SETUP-1
Penetration Testing &amp; Security Assessment Report
> This repository contains the findings, evidence, risk evaluations, and remediation strategies resulting from a security assessment conducted on the target environment (`medirozahospital.com`).
> 
> 
><img width="914" height="607" alt="Screenshot_2026-12-01_08_38_07" src="https://github.com/user-attachments/assets/da3e8c9c-be79-4c50-a6d9-f214c11fbc98"
/> 
<img width="914" height="607" alt="Screenshot_2026-12-01_08_40_17" src="https://github.com/user-attachments/assets/f50f3bd8-4b75-494e-bd3a-5bffde71081a" />

> ## Executive Summary & Findings Matrix

> Vulnerability / Finding	Evidence / Observation	Impact	Risk Level
> **Weak PDF File Encryption (Password Cracking)**	Extracted password hashes from protected PDF reports (`patient_report_1.pdf`) using `networkwalks password cracker`. this successfully recovered weak credentials (`password`, `123456`, `!@#$%^`).	Unintended recipients or external attackers can access sensitive internal documents, medical disclosures, or protected patient reports.	**High**
> 
> **Domain & Infrastructure Information Disclosure**	Executed `dnsrecon` against `medirozahospital.com`. Enumeration identified active subdomains, internal IP addresses (`199.188.201.18`), mail servers, and hosting structures.	Detailed domain mapping provides external attackers with target vectors, backend IP addresses, and potentially bypassable proxy/WAF nodes.	**Medium**
> 
> **HTTP Server Header Disclosure**	Captured raw HTTP response headers using `curl website robots.txt`. The server revealed detailed platform parameters including `User-agent:` and `Disallow: /patient/ , Disallow: /staff/ , Disallow: /old/`.	Disclosing specific web server software versions simplifies targeted exploitation if unpatched vulnerabilities exist.	**Low**
> 
> **Unprotected Sensitive Endpoints**	Source code inspection of the root page (`/index.html`) revealed administrative and user entry points such as `/staff/login.php` and `/patient/login.php`.	Direct pathways to authentication portals make brute-force, credential stuffing, and login bypass attempts easier to orchestrate.	**Low**

> ## Technical Evidence & Proof of Concept
> 
> ### 1. Password Hash Recovery
> 
> Using **networkwalks hash calculater** for PDF hashes.
> <img width="1920" height="945" alt="Screenshot_2026-12-01_09_22_24" src="https://github.com/user-attachments/assets/9ebeb28b-1c7f-4903-bcc2-ab092e8e480d" />

> Using **networkwalks password cracker** for PDF password crack.
><img width="1920" height="945" alt="Screenshot_2026-12-01_09_23_26" src="https://github.com/user-attachments/assets/d04e282a-f8cf-497e-9dda-bf7e891bca12" />

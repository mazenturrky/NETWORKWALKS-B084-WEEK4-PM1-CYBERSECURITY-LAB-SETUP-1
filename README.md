# NETWORKWALKS-B084-WEEK4-PM1-CYBERSECURITY-LAB-SETUP-1
Penetration Testing &amp; Security Assessment Report
> This repository contains the findings, evidence, risk evaluations, and remediation strategies resulting from a security assessment conducted on the target environment (`medirozahospital.com`).
> 
> 
>| Vulnerability / Finding | Evidence / Observation | Impact | Risk Level |
| :--- | :--- | :--- | :--- |
| **Weak PDF File Encryption (Password Cracking)** | Extracted password hashes from protected PDF reports (`patient_report_1.pdf`) using `pdf2john`. John the Ripper successfully recovered weak credentials (`password`, `123456`, `!@#$%^`). | Unintended recipients or external attackers can access sensitive internal documents, medical disclosures, or protected patient reports. | **High** |
| **Domain & Infrastructure Information Disclosure** | Executed `dnsrecon` against `medirozahospital.com`. Enumeration identified active subdomains, internal IP addresses (`199.188.201.18`), mail servers, and hosting structures. | Detailed domain mapping provides external attackers with target vectors, backend IP addresses, and potentially bypassable proxy/WAF nodes. | **Medium** |
| **HTTP Server Header Disclosure** | Captured raw HTTP response headers using `curl -I`. The server revealed detailed platform parameters including `Server: LiteSpeed` and `X-Turbo-Charged-By: LiteSpeed`. | Disclosing specific web server software versions simplifies targeted exploitation if unpatched vulnerabilities exist. | **Low** |
| **Unprotected Sensitive Endpoints** | Source code inspection of the root page (`/index.html`) revealed administrative and user entry points such as `/staff/login.php` and `/patient/login.php`. | Direct pathways to authentication portals make brute-force, credential stuffing, and login bypass attempts easier to orchestrate. | **Low** |
> ## Technical Evidence & Proof of Concept
> ### 1. Password Hash Recovery
> Using **networkwalks hash calculater** for PDF hashes.
> Using **networkwalks password cracker** for PDF password crack.

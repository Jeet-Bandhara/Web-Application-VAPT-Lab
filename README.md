# Web Application VAPT Lab

A practical web application security testing portfolio focused on identifying, validating, documenting, and understanding common web application security weaknesses.

This repository documents hands-on security assessments performed in controlled lab environments, following the **OWASP Web Security Testing Guide (WSTG)** methodology.

## Project Overview

The objective of this project is to build practical experience in web application penetration testing through structured assessments, evidence collection, vulnerability analysis, and professional reporting.

The project currently focuses on:

- **Application 1:** OWASP Juice Shop
- **Environment:** Kali Linux with Docker
- **Testing Approach:** Manual security testing supported by automated tools
- **Methodology:** OWASP Web Security Testing Guide (WSTG)
- **Documentation:** Test objectives, methodology, observations, evidence, impact, and remediation

## Assessment Objectives

- Understand the web application's structure and attack surface.
- Assess authentication and authorization controls.
- Identify input validation and injection weaknesses.
- Review session management and security configurations.
- Assess business logic and API security.
- Validate security observations with appropriate evidence.
- Document findings with risk ratings and remediation recommendations.

## Project Structure

```text
Web-Application-VAPT-Lab/
│
├── 01-OWASP-Juice-Shop/
│   ├── 01-Footprinting/
│   ├── 02-Scanning/
│   ├── 03-Enumeration/
│   ├── 04-Vulnerability-Analysis/
│   ├── 05-Exploitation/
│   ├── 06-Post-Exploitation/
│   └── 07-Reporting/
│
├── 02-Second-Application/
│   ├── Assessments/
│   └── Reports/
│
├── Master-Tracker/
│   └── WSTG-Assessment-Tracker.xlsx
│
├── Templates/
│   ├── Finding-Template.md
│   └── Executive-Summary-Template.md
│
└── README.md
```

## Assessment Methodology

Each assessment follows a structured workflow:

| Phase | Activities |
|---|---|
| Footprinting | Understand application structure and exposed information |
| Scanning | Review application responses and security configurations |
| Enumeration | Map functionality, inputs, roles, and endpoints |
| Vulnerability Analysis | Identify potential security weaknesses |
| Validation | Verify findings safely in the controlled lab |
| Impact Assessment | Understand the potential security implications |
| Reporting | Document evidence, severity, and remediation |

## Tools & Technologies

- **Operating System:** Kali Linux
- **Lab Environment:** Docker
- **Proxy & Manual Testing:** Burp Suite
- **Web Security Scanner:** OWASP ZAP
- **Web Technology Identification:** WhatWeb, Wappalyzer
- **Network & Service Analysis:** Nmap
- **Documentation:** Markdown, Microsoft Excel

*Tools are selected according to the scope and objectives of each assessment.*

## Assessment Documentation

Each completed test will include:

1. Test ID and title
2. Objective and scope
3. Testing methodology
4. Tools used
5. Observations and results
6. Supporting screenshots or request/response evidence
7. Security impact
8. Recommended remediation
9. Final assessment status

## Progress

| Application | Status |
|---|---|
| OWASP Juice Shop | In Progress |
| Second Vulnerable Application | Planned |

Individual test results and reports will be added as assessments are completed.

## Scope & Disclaimer

All testing documented in this repository is performed against intentionally vulnerable applications in controlled lab environments.

This repository is intended for educational and professional portfolio purposes. No testing is intended against systems without explicit authorization.

## References

- [OWASP Web Security Testing Guide](https://wstg.owasp.org/)
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

**Author:** Jeet Bandhara  
**Focus Areas:** Web Application Security | VAPT | Penetration Testing | Application Security

# OWASP Juice Shop – Web Application VAPT

## 1. Overview

This project documents a structured Web Application Vulnerability Assessment and Penetration Testing (VAPT) of OWASP Juice Shop, an intentionally vulnerable web application maintained by OWASP.

The assessment focuses on identifying, analyzing, and validating web application security weaknesses through manual and tool-assisted testing.

The testing methodology is primarily based on the OWASP Web Security Testing Guide (WSTG), with relevant vulnerability categories mapped to the OWASP Top 10.

**Target Application:** OWASP Juice Shop  
**Environment:** Local Lab  
**Assessment Type:** Web Application VAPT  
**Testing Approach:** Manual and Automated  
**Methodology:** OWASP WSTG  
**Risk Classification:** OWASP Top 10

## 2. Assessment Objectives

- Understand application architecture and functionality.
- Identify application entry points and attack surfaces.
- Evaluate authentication and session management.
- Assess authorization and access control mechanisms.
- Identify common web application vulnerabilities.
- Validate security weaknesses through controlled testing.
- Analyze potential security impact.
- Provide remediation recommendations.

## 3. Testing Standards and References

| Standard | Purpose |
|---|---|
| OWASP WSTG | Primary testing methodology |
| OWASP Top 10 | Security risk classification |
| OWASP ASVS | Additional security verification reference, where relevant |

## 4. Assessment Projects

| No. | Assessment Area | Primary WSTG Mapping |
|---|---|---|
| 01 | Reconnaissance & Application Mapping | WSTG-INFO |
| 02 | Authentication Security Assessment | WSTG-ATHN |
| 03 | Session Management Assessment | WSTG-SESS |
| 04 | Authorization & Access Control | WSTG-ATHZ |
| 05 | IDOR / BOLA Assessment | WSTG-ATHZ |
| 06 | Injection Security Assessment | WSTG-INPV |
| 07 | Cross-Site Scripting Assessment | WSTG-CLNT |
| 08 | CSRF & Security Configuration | WSTG-SESS / WSTG-CONF |
| 09 | File Upload Security Assessment | WSTG-BUSL / WSTG-INPV |
| 10 | Business Logic & Workflow Assessment | WSTG-BUSL |

*Mappings are indicative. Individual test cases will use the most relevant WSTG test identifiers.*

## 5. Tools and Technologies

- Burp Suite Community
- OWASP ZAP
- Firefox Developer Tools
- Kali Linux
- Nmap (where relevant to the authorized lab scope)
- Wireshark (where relevant)

## 6. Assessment Process

Each project will follow these stages:

1. Define assessment scope and objectives.
2. Understand application functionality.
3. Identify relevant security requirements.
4. Prepare test cases based on WSTG.
5. Perform manual and automated testing.
6. Analyze and validate observations.
7. Collect supporting evidence.
8. Assess risk and potential impact.
9. Recommend remediation.
10. Document assessment results.

## 7. Individual Assessment Documentation

Each project will contain:

- Assessment objective
- Scope and prerequisites
- Technical background
- WSTG references
- OWASP Top 10 mapping, where applicable
- Test cases and methodology
- Tools used
- Expected and actual results
- Evidence and screenshots
- Validated findings
- Risk assessment
- Remediation recommendations

## 8. References

- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)

## 9. Disclaimer

This project is intended for educational purposes and authorized security testing only. All assessments are performed against a controlled local instance of OWASP Juice Shop.

All findings will be based on actual testing and verified observations. No vulnerabilities or results will be fabricated.

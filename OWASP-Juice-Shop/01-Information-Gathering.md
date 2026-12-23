## WSTG-INFORMATION GATHERING

| Field | Value |
| --- | --- |
| Test ID | WSTG-INFO-01 |
| Test Name | Fingerprint web server, framework, CMS, and third-party JS libraries |
| Objective | Identify the web server, application framework, CMS, and third-party JavaScript libraries to understand the application's technology stack and potential attack surface. |
| Testing Method | Automated |
| Tools | Whatweb, Nmap |
| Observation | Identify the web server, application framework, CMS, and third-party JavaScript libraries to understand the application's technology stack and potential attack surface |
| Security Impact |	Technology disclosure may help an attacker identify outdated components or technologies with known security weaknesses |
| Result | Application identified as OWASP Juice Shop; jQuery 2.2.4 detected; HTTP headers collected; TCP port 42000 open |
| Status | No vulnerability observed |   
| Recommendation | Keep application frameworks and third-party libraries updated. Review technology disclosures and remove unnecessary version information from public responses where appropriate |

<img width="1920" height="792" alt="{76301195-941A-4C47-9EE4-E6DDCB6341E0}" src="https://github.com/user-attachments/assets/cc70ae1e-a495-4bea-8796-6069686de4da" />

---

| Field | Value |
| --- | --- |
| Test ID | WSTG-INFO-02 |
| Test Name | Enumerate subdomains and related hosts in scope |
| Objective | Identify subdomains and related hosts associated with the target application |
| Testing Method | Automated |
| Tools | Subfinder, crt.sh |
| Observation | The application is hosted locally through Docker and is not configured with a public domain |
| Security Impact |	Subdomain enumeration was not applicable to the local lab environment |
| Result | 	No public subdomains or related hosts were assessed |
| Status | Not Applicable |   
| Recommendation | - |

---

| Field | Value |
| --- | --- |
| Test ID | WSTG-INFO-03 |
| Test Name | Perform subdomain enumeration when assessing an authorized application hosted under a public domain |
| Objective | Identify potentially sensitive information, hidden paths, and application resources disclosed through robots.txt, sitemap.xml, and metadata |
| Testing Method | Automated + Manual |
| Tools | curl |
| Observation |robots.txt disclosed /ftp. The sitemap.xml request returned HTML instead of XML. The /ftp directory was publicly accessible and displayed a directory listing containing multiple files, including potentially sensitive-looking filenames |
| Security Impact |	Public directory listing may expose internal documents or other sensitive resources and reveal application information |
| Result | 	Directory listing confirmed at /ftp; potentially sensitive files identified by filename only |
| Status | Potential Finding |   
| Recommendation | 	Disable directory listing, restrict access to sensitive directories, and ensure sensitive files are not stored in publicly accessible locations 
|

<img width="1919" height="795" alt="{3D7C8DC1-1EA3-4A3B-A5B3-E3574380728E}" src="https://github.com/user-attachments/assets/6f27b7d6-7efe-4882-b187-e968a02d92b3" />

<img width="1920" height="790" alt="{D5E865E4-1D58-4FC7-BE40-20535BBCACD1}" src="https://github.com/user-attachments/assets/05f2029e-a7c7-4ccc-9a55-95db055f5286" />

---

| Field | Value |
| --- | --- |
| Test ID | WSTG-INFO-04 |
| Test Name | Brute-force hidden directories, backup files (.bak, .old, .zip), and admin portals |
| Objective |	Identify accessible directories, backup files, and administrative paths that may expose sensitive application resources |
| Testing Method | Automated |
| Tools | Gobuster,ffuf |
| Observation | Gobuster identified multiple application paths, including /ftp, /assets, /promotion, /api, and /rest. The /ftp directory exposed a public directory listing. No backup files with the tested .bak, .old, and .zip extensions were discovered |
| Security Impact |Public directory listing may expose sensitive resources. No backup-file exposure was identified during the tested checks |
| Result | Multiple paths discovered; public directory listing confirmed at /ftp; no tested backup files found |
| Status |Completed - Potential Finding -ftp |   
| Recommendation | Disable directory listing, restrict access to sensitive directories, and remove unnecessary backup files from public locations |

<img width="1920" height="820" alt="{44F9315A-8629-459B-B106-AC27DCBFC7AC}" src="https://github.com/user-attachments/assets/950b6b62-6744-4e33-8f64-ce41765ac571" />

---

| Field | Value |
| --- | --- |
| Test ID | WSTG-INFO-05 |
| Test Name | Crawl application and inspect client-side JS files for hidden API endpoints or secretsEnumerate subdomains and related hosts in scope |
| Objective | Identify subdomains and related hosts associated with the target application	Identify application endpoints, hidden API routes, and potentially exposed sensitive information within client-side JavaScript files |
| Testing Method | Automated + Manual |
| Tools | katana , burpsuite |
| Observation | Katana v1.8.0 was used to crawl the application with JavaScript crawling enabled and a maximum depth of 3. The crawl completed successfully but discovered only one endpoint |
| Security Impact |	Hidden API endpoints or hardcoded secrets in client-side JavaScript may expose application functionality or sensitive information. |
| Result | 	One endpoint discovered by Katana. JavaScript inspection incomplete; no confirmed vulnerability identified |
| Status | Completed |   
| Recommendation | Inspect client-side JavaScript files for exposed secrets and API endpoints. Ensure sensitive information is not embedded in client-side code and enforce server-side authorization on API endpoints |

<img width="1916" height="686" alt="{408EC8B5-B75D-45CB-9CA7-2E977943A29F}" src="https://github.com/user-attachments/assets/96837f70-884b-4505-969b-8b94a59db73b" />

---





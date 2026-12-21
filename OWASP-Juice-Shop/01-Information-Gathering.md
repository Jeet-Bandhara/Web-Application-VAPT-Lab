## INFORMATION GATHERING 

| Field | Value |
| --- | --- |
| Test ID | WSTG-INFO-01 |
| Test Name | Fingerprint web server, framework, CMS, and third-party JS libraries |
| Tools | Whatweb, Nmap, Wapplyzer |
| Result | Application identified as OWASP Juice Shop; jQuery 2.2.4 detected; HTTP headers collected; TCP port 42000 open |
| Status | No vulnerability observed |   

<img width="1909" height="795" alt="{EF75F9EB-F1B1-4ADA-8170-E33DC4DD3A97}" src="https://github.com/user-attachments/assets/efc39a9c-4d6a-472c-82f2-c3875fcaf88d" />

---

| Field | Value |
| --- | --- |
| Test ID | WSTG-INFO-02 |
| Test Name | Enumerate subdomains and related hosts in scope |
| Tools | Subfinder,crt.sh |
| Result | 	Domain-based subdomain enumeration is not applicable to the loopback target |
| Status | Not applicable |

---

| Field | Value |
| --- | --- |
| Test ID | WSTG-INFO-03 |
| Test Name |Review robots.txt, sitemap.xml, and metadata for hidden paths or sensitive info |
| Tools | curl |
| Result | No sensitive information observed in the supplied output |
| Status | No vulnerability observed |   

<img width="1917" height="799" alt="{9F457C2C-8898-4296-9EA2-03D826B85C21}" src="https://github.com/user-attachments/assets/68149394-d169-42f6-af64-bd25d64fce69" />

---

| Field | Value |
| --- | --- |
| Test ID | WSTG-INFO-04 |
| Test Name |Brute-force hidden directories, backup files (.bak, .old, .zip), and admin portals |
| Tools | gobuster,ffuf |
| Result | Publicly accessible directory listing |
| Status | Vulnerability observed |   

<img width="1909" height="809" alt="{FF5C67DE-B062-4F1F-AF54-222427A9A373}" src="https://github.com/user-attachments/assets/04087fff-3c21-4dbb-9386-16ac5c830bc0" />

<img width="1920" height="801" alt="{3D40EA83-A950-47DF-9524-E43A01F142E9}" src="https://github.com/user-attachments/assets/7ff3fceb-817d-4f66-8159-3f8493634a0c" />

<img width="1920" height="793" alt="{6EBE3992-3C59-4A90-882F-6DB1B093A6AF}" src="https://github.com/user-attachments/assets/3c1c9e6d-1adf-4681-ad80-2197850890fc" />

---

| Field | Value |
| --- | --- |
| Test ID | WSTG-INFO-05 |
| Test Name |Crawl application and inspect client-side JS files for hidden API endpoints or secrets |
| Tools | katana |
| Result | None Identified |
| Status | No vulnerability observed |  

<img width="1920" height="843" alt="{82EFB303-8C1B-4394-88E3-62E563B99021}" src="https://github.com/user-attachments/assets/2f17a0a4-909d-4aaa-8806-e40e7351f15a" />

---


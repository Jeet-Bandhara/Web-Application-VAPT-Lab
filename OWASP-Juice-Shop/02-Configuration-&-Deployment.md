## WSTG-CONFIGURATION & DEPLOYMENT

| Field | Value |
| --- | --- |
| Test ID | WSTG-CONF-01 |
| Test Name | Check for missing security headers (CSP, HSTS, X-Frame-Options, X-Content-Type-Options) |
| Objective |	Identify missing or improperly configured browser security headers |
| Testing Method | Automated + Manual |
| Tools | curl, OWASP zap |
| Observation | X-Content-Type-Options: nosniff and X-Frame-Options: SAMEORIGIN are present. Content-Security-Policy and Strict-Transport-Security were not observed in the HTTP response |
| Security Impact |	Missing CSP may reduce protection against certain client-side injection attacks. Missing HSTS is relevant when the application is deployed over HTTPS |
| Result | Two tested security headers are present; CSP and HSTS were not observed |
| Status | Potential Finding |   
| Recommendation | 	Configure an appropriate CSP and enforce HTTPS with HSTS in production. Review all security headers across application responses. |

<img width="1920" height="507" alt="{B19A0289-89A6-4F70-A76B-A97BD537FFE7}" src="https://github.com/user-attachments/assets/b5628b72-5eb3-42a3-9a18-30f42482c0c9" />

---

| Field | Value |
| --- | --- |
| Test ID | WSTG-CONF-02 |
| Test Name | Scan open ports, exposed services, and unnecessary HTTP methods (PUT, DELETE, TRACE) |
| Objective | Identify exposed services and review supported HTTP methods |
| Testing Method | Automated |
| Tools | curl, nmap |
| Observation |Nmap identified TCP port 42000 as open, but could not identify the service. OPTIONS returned 204 and advertised GET, HEAD, PUT, PATCH, POST and DELETE. TRACE was not listed |
| Security Impact | Unnecessary write-capable HTTP methods may increase attack surface if authorization and endpoint restrictions are inadequate |
| Result | Port 42000 open; PUT and DELETE advertised |
| Status | Potential Finding |   
| Recommendation | Disable unnecessary HTTP methods and enforce server-side authorization for all state-changing operations |

<img width="1920" height="270" alt="{D8E179DC-963C-4471-A89E-BA4214FC271E}" src="https://github.com/user-attachments/assets/fd0652ec-206e-4585-badc-ded8dd06ede3" />

<img width="1920" height="383" alt="{26EA6916-25A7-4624-B7F1-06D99594DD03}" src="https://github.com/user-attachments/assets/5ae13651-110a-4eb0-80d7-b8808818d236" />

---

| Field | Value |
| --- | --- |
| Test ID | WSTG-CONF-03 |
| Test Name | Test for default credentials on admin panels, databases, or third-party components |
| Objective | Identify exposed administrative interfaces and check for insecure default credentials |
| Testing Method | Semi-Automated |
| Tools | Browser, burpsuite |
| Observation |	No administrative login page or exposed management interface was identified during application inspection |
| Security Impact |	Default credential exposure could allow unauthorized administrative access if such interfaces are exposed |
| Result | No admin login interface identified; default credentials testing not performed |
| Status | Not Applicable |   
| Recommendation | Keep administrative interfaces restricted and ensure default credentials are changed before deployment |

---


| Field | Value |
| --- | --- |
| Test ID | WSTG-CONF-04 |
| Test Name | Check for exposed .git directories, .env files, or misconfigured cloud storage buckets |
| Objective | Identify publicly accessible configuration files, source-control metadata and storage resources |
| Testing Method | Automated |
| Tools | ffuf, curl |
| Observation |	fuf returned HTTP 200 for multiple paths, including .git/HEAD, with identical response sizes of 9,984 bytes. Manual requests to /.git and /.env returned the Juice Shop homepage HTML |
| Security Impact |		Exposed configuration files or source-control metadata could disclose sensitive information |
| Result | No confirmed .git or .env exposure. Responses appear to be generic homepage fallbacks |
| Status | No Confirmed Finding |   
| Recommendation | 	Ensure sensitive configuration files and source-control metadata are excluded from public deployment directories |

<img width="1918" height="817" alt="{7AF50D92-533C-4C3A-99D7-A077F70BFCF1}" src="https://github.com/user-attachments/assets/31340ccf-7991-42b0-8574-d6eefcf4ccea" />

---




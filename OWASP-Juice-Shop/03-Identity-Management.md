## IDENTITY MANAGEMENT

| Field | Value |
| --- | --- |
| Test ID | WSTG-IDNT-01 |
| Test Name | Test username/email enumeration via login, registration, and forgot-password responses/timing |
| Tools | Burpsuite |
| Result | Potential email enumeration identified through duplicate-registration validation. Login enumeration was not observed. |
| Status | Vulnerability observed | 

<img width="1251" height="588" alt="{A6F0D8AA-EEFB-4974-86E4-2F31B8A2BEA2}" src="https://github.com/user-attachments/assets/872357e5-47ce-489d-88a2-1c730fe5af7a" />

<img width="1256" height="586" alt="{48D4E17C-9A25-4E84-A162-8D48EA809CA5}" src="https://github.com/user-attachments/assets/b568657b-2b7e-46b4-9c45-d4523b16ac49" />

<img width="1268" height="587" alt="{94905254-F969-41A6-A071-4D5598DF6023}" src="https://github.com/user-attachments/assets/c8b13011-7b76-42d3-889d-4837a2418868" />

<img width="1272" height="591" alt="{54CC39D5-0C8F-4409-9B3D-77CFED091EF8}" src="https://github.com/user-attachments/assets/1c824e83-a890-4338-aa2d-2a86f3cad82b" />

<img width="1261" height="600" alt="{28B468EC-2B79-4509-82FC-2BD5FE53CF80}" src="https://github.com/user-attachments/assets/0060830c-78cf-43d6-9234-c344bc441f34" />

<img width="1272" height="603" alt="{1D1AA26E-CED5-420A-8411-0224AE44375C}" src="https://github.com/user-attachments/assets/5b3a6f05-35a1-40c3-994f-4dd5b148c88c" />

---

| Field | Value |
| --- | --- |
| Test ID | WSTG-IDNT-02 |
| Test Name | Verify user registration and account provisioning flows for weak validation or role injection |
| Tools | Burpsuite |
| Result |Registration returned 201 Created. Request contained no role field. Response showed role: customer and isActive: true. |
| Status | No vulnerability observed | 

<img width="1256" height="422" alt="{D60C5F62-F674-4B16-9B4A-4B04A866F50E}" src="https://github.com/user-attachments/assets/6e765976-3c6d-4bdd-8570-0f3e5eb50636" />

---

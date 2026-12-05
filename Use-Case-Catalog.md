<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">


# Use Case Catalog (UC1–UC21): Pachaug College Information System (PaCIS)

**Document ID:** PACIS-UC-001 
**Version:** 1.0 (Draft)
**Author:** Matthew Heino  <br>
**Upstream Inputs:** PACIS-BRD-001, PACIS-OPS-001
**Downstream Documents:** PACIS-SRS-001, PACIS-QA-001  

## 1. Use Case Summary Index

| UC ID | Use Case Name | Primary Actor | Storage Engine | Traces To |
| :--- | :--- | :--- | :--- | :--- |
| **UC1** | Local Profile Setup & Login | Student (Leo) | Hive | BR-01, FR-01–FR-03 |
| *UC2–UC21* | *[Refer to full documentation for remaining use cases]* | *Various* | *SQLite / Hive* | *BR/FR Traceability* |

## 2. Detailed Use Case Specifications
### 2.1 Local Profile & Authentication
<details>
<summary><b>UC1: Local Profile Setup & Login</b> (Click to expand)</summary>

* **Actors & Goal:** Student (Leo) / Local Hive Engine; Authenticate locally offline.
* **Traces To:** BR-01, FR-01–FR-03, NFR-01
* **Pre/Postconditions:** App installed on Login Screen / Authenticated to Main Navigation Screen.
* **Basic Flow:** Open app -> Enter credentials -> Tap Login -> Validate via Hive -> Navigate to Main Screen.
* **Exception Flows:** 
  * *2a. Clear Form:* Tap Clear to reset fields.
  * *4a. Invalid Credentials:* Block navigation and show transient error message.
</details>

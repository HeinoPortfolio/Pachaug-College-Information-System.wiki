<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

# Software Requirements Specification (SRS): Pachaug College Information System (PaCIS)

**Document ID:** PACIS-SRS-001  
**Version:** 1.0  
**Effective Date:** November 28, 2026  
**Status:** Phase 05 – Completed & Baselined
**Author / Systems Engineer:** Matthew Heino  
**Upstream Inputs:** [Operational Scenario (`PACIS-OPS-001`)](Operational-Scenario) | [Business Requirements Document (`PACIS-BRD-001`)](Business-Requirements) | [Project Charter (`PACIS-CHARTER-001`)](Project-Charter)  | [Statement of Work (`PACIS-SOW-001`)](Statement-of-Work) <br>
**Downstream Documents:** [System Architecture & Data Design (`PACIS-SDD-001`)](System-Architecture-and-Data-Design) | [Test Plan & Traceability Matrix (`PACIS-QA-001`)](Test-Plan-and-Traceability-Matrix)  

> **Document Purpose:** This Software Requirements Specification defines the complete functional (`FR`) and non-functional (`NFR`) requirements for PaCIS v1.0, establishing functional parity with the legacy baseline while enforcing dual-engine local persistence (SQLite + Hive) and 100% offline execution.

---

## 1. System Overview & Operating Environment

### 1.1 Product Perspective
PaCIS v1.0 is a standalone, single-user mobile application built with Flutter and Dart. It replaces legacy Android Java scheduling workflows with a modern, decoupled architecture backed by two local persistence engines: **SQLite** (relational academic records and local profile preferences) and **Hive** (unstructured study notes).

### 1.2 User Characteristics
* **Primary Actor (Student):** Undergraduate or graduate student managing personal terms, courses, assessments, and study notes on a single mobile device without institutional network dependencies.

---

## 2. Functional Requirements (FR)

### 2.1 Local Profile & Authentication (`BR-01`)

| Req ID | Requirement Name | Specification | Maps To |
| :--- | :--- | :--- | :--- |
| **FR-01** | Local Profile Setup & Login | The system shall authenticate the user locally against credentials stored in SQLite without network calls. | `BR-01`, `UC1` |
| **FR-02** | Input Validation & Error Feedback | If the username or password is blank or invalid, the system shall prevent navigation and display a transient error notification. | `BR-01`, `UC1` |
| **FR-03** | Form Reset | The login interface shall allow the user to clear entered credentials with a single action. | `BR-01`, `UC1` |

### 2.2 Academic Term Management (`BR-02`, `BR-03`)

| Req ID | Requirement Name | Specification | Maps To |
| :--- | :--- | :--- | :--- |
| **FR-04** | Create Term | The system shall allow the user to create an Academic Term with a required title, start date, and end date stored in SQLite. | `BR-02`, `UC2` |
| **FR-05** | Term Date Chronology Rule | The system shall reject Term creation or updates if the end date precedes the start date. | `BR-03`, `UC2`, `UC3` |
| **FR-06** | View & Update Term | The system shall display all saved Terms and allow editing of Term title, start date, and end date. | `BR-02`, `UC3` |
| **FR-07** | Restricted Term Deletion | The system shall prevent deleting a Term if one or more Courses are currently assigned to it, displaying an explanatory message. | `BR-02` , `UC4` |


### 2.3 Course Management (`BR-02`, `BR-03`)

| Req ID | Requirement Name | Specification | Maps To |
| :--- | :--- | :--- | :--- |
| **FR-08** | Create Course Within Term | The system shall allow adding Courses exclusively under a parent Term, requiring course title, start date, end date, status, and instructor details. | `BR-02`, `UC5` |
| **FR-09** | Course-to-Term Date Boundary | The system shall validate that Course start and end dates fall inclusively within the parent Term's start and end dates. | `BR-03`, `UC5`, `UC6` |
| **FR-10** | View & Update Course | The system shall display Course details (including associated Assessments and Notes) and allow modifying Course attributes. | `BR-02`, `UC6` |
| **FR-11** | Cascading Course Deletion | Deleting a Course shall delete all child Assessments in SQLite and trigger coordinated cleanup of all associated Study Notes in Hive. | `BR-02`, `UC7` |

### 2.4 Assessment Management (`BR-02`, `BR-03`)

| Req ID | Requirement Name | Specification | Maps To |
| :--- | :--- | :--- | :--- |
| **FR-12** | Create & Update Assessment | The system shall allow adding and editing Assessments under a parent Course with required title, start date, end date, and assessment type (e.g., Objective, Performance). | `BR-02`, `UC8`, `UC9` |
| **FR-13** | Assessment Date & Boundary Validation | The system shall enforce that an Assessment's start and end dates fall inclusively within its parent Course's start and end dates, and that the end date does not precede the start date. | `BR-03` , `UC8` , `UC9` |
| **FR-14** | Delete Assessment | The system shall allow deleting individual Assessments from a Course with confirmation feedback. | `BR-02`, `UC10` |

### 2.5 Study Notes & Native Sharing (`BR-02`, `BR-05`)

| Req ID | Requirement Name | Specification | Maps To |
| :--- | :--- | :--- | :--- |
| **FR-15** | Create & Edit Study Note | The system shall allow creating and updating Study Notes linked to a Course in Hive, requiring a note title and supporting an optional note body. | `BR-02`, `UC11`, `UC12` |
| **FR-16** | View & Delete Study Note | The system shall provide a read-only Note detail view and allow deleting individual Notes from Hive. | `BR-02`, `UC13` |
| **FR-17** | Native Email Note Sharing | The system shall export a Note's title and body to the device's native email/share intent. | `BR-05`, `UC15` |

### 2.6 Local Notifications, Search & Backup (`BR-04`, `BR-06`, `BR-07`)

| Req ID | Requirement Name | Specification | Maps To |
| :--- | :--- | :--- | :--- |
| **FR-18** | Course & Assessment Alerts | The system shall schedule local OS push notifications for user-selected start dates and/or end dates on Courses and Assessments. | `BR-04`, `UC14` |
| **FR-19** | Assessment Filtering & Search | The system shall allow filtering Assessments by keyword text, parent Course, upcoming 7 days (Weekly), and upcoming 30 days (Monthly). | `BR-06`, `UC16` |
| **FR-20** | Study Note Search | The system shall allow searching and filtering Hive Study Notes by keyword text and parent Course. | `BR-06`, `UC17` |
| **FR-21** | Local Database Backup Export | The system shall allow exporting local SQLite and Hive academic records to a portable local backup file. | `BR-07` , `UC21` |
| **FR-22** | Local Database Backup Restore | The system shall allow importing and restoring local SQLite and Hive academic records from a valid backup archive with confirmation before overwriting existing data. | `BR-07` , `UC20` |


---

## 3. Non-Functional Requirements (NFR)

| Req ID | Category | Specification | Measurable Target |
| :--- | :--- | :--- | :--- |
| **NFR-01** | Offline Autonomy | All CRUD operations, search queries, validations, and notifications shall function without internet access. | 0 network permissions required; 100% pass rate in Airplane Mode. |
| **NFR-02** | Performance | Local database queries and search filters shall execute with minimal latency. | Cold start ≤ 1.5s; search/filter queries ≤ 100ms for 500+ records. |
| **NFR-03** | Data Integrity | Foreign-key constraints in SQLite and cross-store repository cleanup in Hive shall prevent orphaned records. | 0 orphaned Courses, Assessments, or Notes after delete operations. |
| **NFR-04** | Maintainability | UI widgets shall contain zero direct SQLite or Hive calls, communicating strictly through abstract repository interfaces. | 100% repository decoupling verified by static code review. |
| **NFR-05** | Testability | Core repositories, validation rules, and state providers shall be covered by automated tests. | ≥ 80% line coverage via `flutter_test`. |

---

[← Back to Wiki Home](https://github.com/HeinoPortfolio/Pachaug-College-Information-System/wiki) <br>
[← Back to Code Repository](https://github.com/HeinoPortfolio/PaCIS-code)

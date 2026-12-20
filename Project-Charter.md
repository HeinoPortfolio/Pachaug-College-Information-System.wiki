<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

# Project Charter: Vision & Scope
# Pachaug College Information System (PaCIS)

**Project Charter:**  Pachaug College Information System (PaCIS) <br>
**Document ID:** PACIS-CHARTER-001  
**Version:** 1.0 Baseline Approved  
**Effective Date:** November 26, 2026  
**Status:** Phase 02 – Baseline Approved <br>
**Repository:** [Pachaug-College-Information-System](https://github.com/HeinoPortfolio/Pachaug-College-Information-System/wiki) <br>
**Project Sponsor, Architect & Lead Developer:** Matthew Heino  

---

## 1. Executive Summary & Problem Statement

### 1.1 Background & Problem Statement

> College students routinely manage academic schedules, syllabus weightings, assessment deadlines, and lecture notes across fragmented, slow, and connectivity-dependent institutional Learning Management Systems (LMS). When campus Wi-Fi drops, authentication tokens expire, or portals undergo maintenance, students lose immediate access to critical schedule and deadline information.

### 1.2 Project Purpose

> The Pachaug College Information System (PaCIS) addresses this gap by providing a 100% offline-first, self-contained mobile application built with Flutter and Dart. PaCIS enables students to structure academic terms, model course syllabi, track weekly assessment deadlines, receive local OS notifications, and capture/share study notes with zero reliance on external servers, cloud accounts, or network connectivity.

### 1.3 Portfolio & Engineering Rationale

> Although PaCIS is built as a non-commercial portfolio system rather than an institutional deployment, it is governed under full Software Development Life Cycle (SDLC) rigor. Its primary engineering purpose is to demonstrate end-to-end competency across:

🟢 **Business & Requirements Analysis:** Translating operational scenarios into traceable business and software requirements. <br>
🟢 **Hybrid Local Data Engineering:** Designing a dual-engine persistence architecture combining relational modeling (SQLite) with high-speed document/key-value storage (Hive). <br>
🟢 **Cross-Platform Mobile Engineering:** Implementing clean, layered architecture in Flutter/Dart with native OS integrations. <br>
🟢 **Verification & Quality Assurance:** Enforcing requirements traceability and automated unit/widget testing. <br>

---

## 2. Project Objectives & Measurable Success Criteria

<details>

| Objective ID | Category | Objective Statement | Measurable Success Criteria (Definition of Done) |
| :--- | :--- | :--- | :--- |
| **OBJ-01** | Offline Autonomy | Eliminate all runtime dependencies on external APIs, authentication servers, or internet connectivity. | 100% of core user workflows execute with zero errors in Airplane Mode / offline test environments; cold-start load time ≤ 1.5s. |
| **OBJ-02** | Dual-Engine Persistence | Implement clean separation between structured relational academic data and unstructured note data. | Relational schema (`user_profiles`, `academic_terms`, `courses`, `assessments`) implemented in SQLite with foreign-key integrity; study notes persisted in Hive boxes with automated cross-store cleanup. |
| **OBJ-03** | Academic Workflow Utility | Provide actionable deadline visibility, reminders, and peer note sharing. | Weekly deadline filter accurately queries and sorts upcoming assessments; local OS notifications fire on scheduled lead times; native email share intent populates subject and note body cleanly. |
| **OBJ-04** | SDLC Documentation Rigor | Complete and baseline all pre-code engineering artifacts prior to writing application code. | Feasibility Study, Business Case, Project Charter, Statement of Work, Operational Scenario, BRD, SRS, SDD, and Test Plan & Traceability Matrix published in the GitHub Wiki with 100% bidirectional requirement ID traceability.|
| **OBJ-05** | Code Quality & Testability | Enforce modular architecture and automated verification. | Business logic, state management, and repository layers decoupled from UI widgets; ≥ 80% automated unit and widget test coverage via `flutter_test` with zero critical lint warnings. |

</details>

---

## 3. Scope Definition & Boundaries

### 3.1 In-Scope Deliverables (MVP v1.0)

<details>

| Deliverable | Scope Details |
| :--- | :--- |
| **Documentation & Governance Suite (GitHub Wiki)** |Feasibility Study (`PACIS-FEAS-001`), Business Case (`PACIS-BCASE-001`), Project Charter (`PACIS-CHARTER-001`), Statement of Work (`PACIS-SOW-001`),Operational Scenario (`PACIS-OPS-001`), Business Requirements Document (`PACIS-BRD-001`), Software Requirements Specification (`PACIS-SRS-001`), System Architecture & Data Design (`PACIS-SDD-001`), and Test Plan & Requirements Traceability Matrix (`PACIS-QA-001`).|
| **Local Profile & Access Control** | Device-local student profile initialization (username, display name, major/program, active term selection) with offline salted password authentication and zero remote dependencies. |
| **Academic Hierarchy & Syllabus Management (SQLite)** | Full CRUD operations for Terms, Courses (course code, title, instructor, credit hours, meeting days/times, room), and Assessments/Deliverables (exams, quizzes, assignments, projects, due dates, weight percentages, completion status). |
| **Timeline & Weekly Deadline Filtering** | Chronological dashboard filtering upcoming assessments by current week, next 7 days, course, and completion status. |
| **Study Notes & Native Sharing (Hive + OS Intent)** | Fast creation, tagging, editing, and deletion of course-linked lecture notes stored in Hive, with one-tap export to the device's native email client. |
| **Native Platform Integrations** | Local OS push notifications for upcoming assessment deadlines and native calendar date/time pickers. |
| **Automated Verification Suite** | Unit tests for repositories, models, and state logic; widget tests for primary user screens and forms. |

</details>


### 3.2 Out-of-Scope Exclusions (Deferred / Non-Goals)

> To prevent scope creep and preserve the 100% offline-first architectural guarantee, the following items are explicitly excluded from MVP v1.0:

> 🟢 Cloud synchronization, automated cloud backup, or remote database hosting (e.g., Firebase, AWS, REST APIs). <br>
> 🟢 External LMS integrations (Canvas, Blackboard, Moodle) or institutional SIS scraping. <br>
> 🟢 Multi-user role-based access control (faculty, registrar, or administrator portals). <br>
> 🟢 Real-time collaborative note editing or in-app peer messaging. <br>
> 🟢 App Store / Google Play commercial publication and monetization features. <br>

---

## 4. Stakeholder & Role Matrix

> Because PaCIS is an individual engineering project modeled on enterprise governance, functional roles are explicitly defined to separate requirements, architecture, implementation, and quality assurance responsibilities:

<details>

| Role | Assigned To | Key Responsibilities & Authority |
| :--- | :--- | :--- |
| **Project Sponsor** |Matthew Heino | Approves project charter, scope boundaries, milestone baselines, and final v1.0 release sign-off. |
| **Business / Systems Analyst** | Matthew Heino| Authors Operational Scenario and BRD; defines functional workflows and acceptance criteria. |
| **Solutions & Data Architect** | Matthew Heino | Defines Flutter layered architecture, SQLite relational schema (ERD), Hive box structure, and state management patterns in the SDD. |
| **Lead Software Engineer** | Matthew Heino | Implements Dart/Flutter codebase, repository abstractions, native OS plugins, and automated `flutter_test` suites. |
| **Quality Assurance Lead** | Matthew Heino | Maintains the Requirements Traceability Matrix (RTM), executes test cases, and verifies code coverage and defect resolution. |
| **Target End-User Persona** | Undergraduate / Graduate Student | Primary user persona seeking fast, reliable, offline access to syllabi, weekly deadlines, and lecture notes on a mobile device. |

</details>

---

## 5. Technical Architecture & Governance Constraints

### 5.1 Approved Technology Stack
⚪  **Application Framework:** Flutter (latest stable SDK) & Dart (null-safe) <br>
⚪  **Relational Persistence Engine:** SQLite via `sqflite` (normalized tables, indexed foreign keys, parameterized queries) <br>
⚪  **NoSQL / Key-Value Engine:** Hive via `hive` & `hive_flutter` (typed adapters for lecture notes and lightweight app settings) <br>
⚪  **State Management:** Layered reactive state management decoupled from data access layers <br>
⚪  **Native Device Services:** Local notifications plugin (`flutter_local_notifications`), native date/time pickers, and native email/share launcher (`url_launcher` / `share_plus`)<br>
⚪  **Version Control & CI:** Git & GitHub (`main` branch protected by clean commit history and automated test verification) <br>

### 5.2 Architectural & Design Constraints
⚪  **Zero Network Calls:** The application manifest/permissions shall require no internet permission for core functionality. <br>
⚪  **Referential Integrity Across Dual Engines:** Because SQLite enforces relational foreign keys while Hive operates as an independent key-value store, deleting a Course or Term in SQLite must trigger a coordinated cleanup of associated Note entries in Hive through a unified repository/service boundary. <br>
⚪  **Testability Mandate:** No direct `sqflite` or Hive calls are permitted inside UI widget files; all data access must flow through abstract repository interfaces to support mock/in-memory testing. <br>

---

## 6. High-Level Work Breakdown Structure (WBS) & Milestones

<details>

| Phase | WBS Code | Key Deliverables | Exit Criteria |
| :--- | :--- | :--- | :--- |
| **Phase 1: Initiation & Business Analysis** | 1.0 | GitHub Repo Skeleton, README, Business Case (`PACIS-BCASE-001`), Project Charter (`PACIS-CHARTER-001`), Operational Scenario (`PACIS-OPS-001`), BRD (`PACIS-BRD-001`)| Charter and scope baselined; operational workflows and business requirements (BR-01–BR-07) approved prior to system specification.
| **Phase 2: System & Data Specification** | 2.0 | Software Requirements Specification (`PACIS-SRS-001`), System Architecture & Data Design (`PACIS-SDD-001` with ERD, Hive schema, and component diagrams) | Every BRD requirement mapped to numbered SRS functional/non-functional IDs; schemas finalized. |
| **Phase 3: Verification Planning** | 3.0 | Test Plan & Requirements Traceability Matrix (`PACIS-QA-001`) | 100% of SRS IDs mapped to concrete test cases prior to feature coding. |
| **Phase 4: Core Implementation** | 4.0 | Flutter/Dart mobile app, dual SQLite + Hive data layer, repository abstractions, weekly timeline filter, local OS alerts, and native email sharing | All core workflows run 100% offline with clean repository boundaries and zero critical lint warnings. |
| **Phase 5: Verification & Release** | 5.0 | Automated unit and widget test suites (`flutter_test`), offline/Airplane Mode test verification, and v1.0 release tag | ≥ 80% automated test coverage achieved, 100% of traceability checks verified, and v1.0 release signed off. |


</details>


---

[← Back to Wiki Home](https://github.com/HeinoPortfolio/Pachaug-College-Information-System/wiki) <br>
[← Back to Code Repository](https://github.com/HeinoPortfolio/PaCIS-code)


<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

# Stakeholder Register: Pachaug College Information System (PaCIS)

**Document ID:** PACIS-STK-001  
**Version:** 1.0  
**Effective Date:** December 19, 2026  
**Status:** Phase 03 – Project Definition & Planning  
**Author / Project Manager:** Matthew Heino  
**Upstream Inputs:** [Project Charter (`PACIS-CHARTER-001`)](Project-Charter) | [Statement of Work (`PACIS-SOW-001`)](Statement-of-Work) | [User Persona: Leo](Leo-Persona)  
**Downstream Documents:** [Business Requirements Document (`PACIS-BRD-001`)](Business-Requirements) | [System Architecture & Data Design (`PACIS-SDD-001`)](System-Architecture-and-Data-Design)  

> **Document Purpose:** This Stakeholder Register identifies and analyzes all internal project owners, primary end users, and institutional touchpoints (including Campus IT Security, the Office of the Registrar, Academic Advisors, and Study Peers), defining their interests, influence levels, communication needs, and architectural boundaries across **PaCIS v1.0** and future roadmap phases.

------

## 1. Stakeholder Identification & Engagement Matrix

<details>

| ID | Stakeholder / Group | Role & Category | Primary Interest & Concerns | Influence | Engagement & Architectural Boundary (v1.0) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **STK-01** | **Matthew Heino** | Project Owner, Architect & QA Lead *(Internal)* | Delivery of a zero-cost (`$0.00`), 100% offline-first Flutter portfolio system with complete SDLC traceability. | **High** | Full lifecycle governance, architecture, implementation, and verification (`WBS 1.0`–`5.0`). |
| **STK-02** | **Leo Vance (Student)** | Primary End User *(Direct Actor)* | Instant offline access to terms, courses, deadlines (`≤ 100ms`), and study notes in campus dead zones (`BR-01`–`BR-07`). | **High** | Direct user of all 21 use cases (`UC1`–`UC21`) inside the local device sandbox (`Leo-Persona`). |
| **STK-03** | **Campus IT Security** | Institutional Security & Privacy *(External Touchpoint)* | Zero institutional network exposure, no unauthorized SSO/API scraping, FERPA/student privacy, and local salted password hashing (`NFR-01`). | **Medium** | Satisfied by strict sandbox isolation (`getApplicationDocumentsDirectory()`) and zero network permissions. |
| **STK-04** | **Office of the Registrar** | Academic Calendar & Policy *(Indirect Touchpoint)* | Alignment with official term start/end boundaries, course enrollment states, and transcript-grade boundaries (`BR-03`). | **Low** | Student manually enters official term/course dates (`UC2`, `UC5`); direct SIS integration deferred post-v1.0. |
| **STK-05** | **Academic Advisors & Faculty** | Course Instruction & Advising *(Indirect Touchpoint)* | Accurate syllabus milestones, instructor contact lookup (`UC5`), and future read-only advising visibility. | **Low** | Stored as read-only contact metadata on `Course` records in v1.0; RBAC advisor seam prepared (`PACIS-SDD-001` §6.1). |
| **STK-06** | **Classmates & Study Peers** | External Collaboration Recipients *(External Touchpoint)* | Receiving clean, legible lecture notes and study checklists without creating shared cloud accounts (`BR-05`). | **Low** | Receives plain-text exports via the device's native email client (`UC15`). |

</details>


-----


## 2. Detailed Stakeholder Profiles & Institutional Touchpoints

### 2.1 Primary End User: Leo Vance (`STK-02`)
* **Persona Baseline:** Full-time CS & IS Junior managing 15–16 credits alongside a campus IT helpdesk shift ([User Persona: Leo](Leo-Persona)).
* **Operational Pain Points:** University LMS timeouts in basement labs/transit dead zones, scattered syllabus deadlines, and slow multi-step portal logins ([Operational Scenario (`PACIS-OPS-001`)](Operational-Scenario)).
* **System Alignment:** Delivers sub-5-second weekly/monthly deadline snapshots (`UC16`), offline CRUD (`UC2`–`UC13`), local alerts (`UC14`), and one-tap email note sharing (`UC15`).

### 2.2 Campus IT Security & Information Assurance (`STK-03`)
* **Institutional Mandate:** Protects campus network infrastructure, single sign-on (SSO) identity providers, and student academic records under FERPA privacy principles.
* **Key Risks Mitigated:** Eliminates credential harvesting, unauthorized LMS API scraping, and third-party cloud data leaks (`NFR-01`).
* **Architectural Controls:** Enforces zero `INTERNET` permissions, OS-isolated sandbox storage (`getApplicationDocumentsDirectory()`), salted cryptographic password hashing (`FR-01`), parameterized SQLite queries, and SHA-256 backup verification ([Relational Schema & Security (`PACIS-DB-001`)](Relational-Schema)).


### 2.3 Office of the Registrar (`STK-04`)
* **Institutional Mandate:** Governs official semester start/end calendars, add/drop deadlines, enrollment statuses, and authoritative academic transcripts.
* **System Alignment (v1.0):** PaCIS mirrors institutional term boundaries (`AcademicTerm`) and course states (`inProgress`, `completed`, `dropped`, `planToTake`) via local chronology enforcement (`BR-03`), while keeping official grading and SIS feeds out of v1.0 scope ([Project Charter (`PACIS-CHARTER-001`)](Project-Charter)).

### 2.4 Academic Advisors & Course Faculty (`STK-05`)
* **Institutional Mandate:** Guide student degree progression, syllabus pacing, and course milestone completion.
* **System Alignment (v1.0 & Roadmap Seam):** Faculty names, phone numbers, and email addresses are stored directly on `Course` records (`UC5`) for instant offline office-hours lookup. Multi-role read-only advisor access (`faculty` / `admin` roles) is prepared via the `AuthorizedAcademicRepository` RBAC seam ([System Architecture & Data Design (`PACIS-SDD-001`)](System-Architecture-and-Data-Design)).

### 2.5 Classmates & Study Peers (`STK-06`)
* **Collaboration Need:** Frictionless exchange of lecture notes and exam review checklists without onboarding onto proprietary note-sharing platforms.
* **System Alignment (v1.0):** Supported via `ShareService` (`UC15`), exporting `StudyNote` titles and bodies directly into the student's native device email client (`BR-05`).

-----

## 3. Power/Interest Classification & Communication Plan

### 3.1 Power / Interest Engagement Strategy

| Quadrant | Stakeholders | Engagement Strategy |
| :--- | :--- | :--- |
| **Manage Closely (High Power, High Interest)** | **Matthew Heino (`STK-01`)**, **Leo Vance (`STK-02`)** | Continuous alignment across all 17 SDLC artifacts, usability validation against daily student workflows (`PACIS-OPS-001`), and automated QA sign-off (`PACIS-QA-001`). |
| **Keep Satisfied (High/Med Power, Low Direct Usage)** | **Campus IT Security (`STK-03`)** | Maintain strict offline-first sandbox isolation (`NFR-01`), zero network permissions, and salted local password hashing (`PACIS-DB-001` §6). |
| **Monitor & Prepare Seams (Low Power, Indirect Interest)** | **Office of the Registrar (`STK-04`)**, **Academic Advisors (`STK-05`)**, **Study Peers (`STK-06`)** | Preserve official calendar/status conventions (`BR-03`), native email export compatibility (`UC15`), and clean RBAC extension interfaces (`PACIS-SDD-001` §6.1). |

### 3.2 Communication & Governance Cadence

| Stakeholder | Artifact / Channel | Frequency / Trigger | Purpose |
| :--- | :--- | :--- | :--- |
| **Project Owner (`STK-01`)** | GitHub Repository & Wiki Pipeline | Per WBS Phase (`1.0`–`5.0`) | Baseline specifications, architecture decisions, and automated test results. |
| **Primary Student Actor (`STK-02`)** | In-App Contextual Help (`?`), Validation Banners & Local Alerts | Real-Time (Offline On-Device) | Guide data entry, enforce date boundaries, and trigger deadline reminders (`UC14`, `UC19`). |
| **Campus IT Security (`STK-03`)** | [Relational Schema & Security (`PACIS-DB-001`)](Relational-Schema) | Phase Gate Review | Audit offline sandbox boundaries, cryptographic hashing, and zero-network posture. |
| **Advisors & Study Peers (`STK-05`, `STK-06`)** | Native Device Email Share (`UC15`) | On-Demand by Student | Transmit exported study notes and checklists externally via native mail clients. |

---

[← Back to Statement of Work](Statement-of-Work)  
[← Back to User Persona: Leo](Leo-Persona)  
[← Back to Wiki Home](Home)  
[← Back to Code Repository](https://github.com/HeinoPortfolio/PaCIS-code)


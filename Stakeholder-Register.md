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








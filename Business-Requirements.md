<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

# Business Requirements Document (BRD): Pachaug College Information System (PaCIS)

**Document ID:** PACIS-BRD-001  
**Version:** 1.0 (Baselined)  
**Effective Date:** November 26, 2026  
**Status:** Phase 04 – Completed & Baselined <br>
**Author / Business Analyst:** Matthew Heino  <br>
**Upstream Input:** [Operational Scenario (`PACIS-OPS-001`)](Operational-Scenario) | [Project Charter (`PACIS-CHARTER-001`)](Project-Charter) | [Statement of Work (`PACIS-SOW-001`)](Statement-of-Work) <br>
**Downstream Documents:**  [Software Requirements Specification (`PACIS-SRS-001`)](Software-Requirements-Specification)  

> **Document Purpose:** This Business Requirements Document translates the workflows and pain points identified in the Operational Scenario (`PACIS-OPS-001`) into formal, testable business objectives and high-level functional capabilities that govern the Project Charter (`PACIS-CHARTER-001`) and downstream Software Requirements Specification (`PACIS-SRS-001`).

---

## 1. Executive Summary & Core Requirement
Develop a self-contained academic scheduling application (**PCS-1.0 – Pachaug College Information System**) that optimizes student organization by structuring terms, courses, assessments, and notes into a strict local hierarchy, operating entirely offline to ensure instant access and zero ongoing operational costs.

## 2. Business Objectives
🟣 **Eliminate Portal Dependency:** Provide students with instant, reliable access to their semester schedule, course details, and exam types in areas with poor or no cellular reception (e.g., campus basements). <br>
🟣 **Reduce Academic Stress & Missed Deadlines:** Replace scattered sticky notes and clunky general-purpose calendars with a clean, chronological timeline and date-based reminders. <br>
🟣 **Zero Ongoing Operational Cost:** Operate 100% locally on the user's device without cloud servers, external APIs, or subscription fees. <br>
🟣 **Ensure Data Privacy & Integrity:** Protect student data behind a local encrypted profile while enforcing strict parent-child data relationships (Terms → Courses → Assessments/Notes) and providing local backup exports. <br>

## 3. High-Level Business Capabilities

| ID | Business Rule | Description | Related Use Cases |
| :--- | :--- | :--- | :--- |
| **BR-01** | Local Profile Security | Authenticate users offline via a locally stored password profile. | UC1 |
| **BR-02** | Hierarchical Academic Organization | Manage a structured hierarchy of Academic Terms, Courses, Assessments, and Study Notes. | UC2–UC4, UC5–UC7, UC8–UC10, UC11–UC13 |
| **BR-03** | Automated Date & Chronology Validation | Enforce logical date boundaries so courses stay within term dates and end dates never precede start dates. | UC2, UC3, UC5, UC6, UC8, UC9 |
| **BR-04** | Proactive Deadline Alerts | Trigger local device notifications for upcoming course start/end dates and assessment deadlines. | UC14 |
| **BR-05** | Peer Collaboration via Native Sharing | Allow students to share study notes externally using the device's native email client. | UC15 |
| **BR-06** | Snapshot Filtering & Search | Enable single-tap chronological report filtering and local text search across stored records. | UC16–UC17 |
| **BR-07** | Data Portability & Backup | Support exporting and restoring the local database/backup archive so students can recover academic records when switching devices. | UC20–UC21


## 4. Business Constraints & Assumptions

| Constraint / Scope | Description |
| :--- | :--- |
| **Offline-First Constraint** | All CRUD operations, search queries, and validation checks must run inside the local device sandbox without network connectivity. |
| **Single-Actor Scope** | The system is designed exclusively for a single primary actor (**Student**) managing personal academic records. |
| **Platform Native Integration** | Relies on native OS capabilities for calendar date pickers, local push notifications, and email sharing rather than third-party paid services. |

---

[← Back to Wiki Home](https://github.com/HeinoPortfolio/Pachaug-College-Information-System/wiki) <br>
[← Back to Code Repository](https://github.com/HeinoPortfolio/PaCIS-code)


<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

# Statement of Work (SOW): Pachaug College Information System (PaCIS)

**Document ID:** PACIS-SOW-001  
**Version:** 1.0  
**Effective Date:** December 19, 2026  
**Status:** Phase 03 – Project Definition & Planning  
**Author / Project Manager:** Matthew Heino  
**Upstream Inputs:** [Feasibility Study (`PACIS-FEAS-001`)](Feasibility-Study) | [Business Case (`PACIS-BCASE-001`)](Business-Case%3A-Pachaug-College-Information-System) | [Project Charter (`PACIS-CHARTER-001`)](Project-Charter)  
**Downstream Documents:** [Business Requirements Document (`PACIS-BRD-001`)](Business-Requirements) | [Software Requirements Specification (`PACIS-SRS-001`)](Software-Requirements-Specification) | [Test Plan & Traceability Matrix (`PACIS-QA-001`)](Test-Plan-and-Traceability-Matrix)  

> **Document Purpose:** This Statement of Work defines the binding project scope, Work Breakdown Structure (WBS) deliverables, milestone exit criteria, technical standards, and governance boundaries governing the end-to-end delivery of the **Pachaug College Information System (PaCIS v1.0)**, aligned directly with the Project Charter (`PACIS-CHARTER-001`).

----

## 1. Project Overview & Objectives

### 1.1 Background & System Vision
The **Pachaug College Information System (PaCIS v1.0)** is a self-contained, 100% offline-first mobile application built with **Flutter** and **Dart** (as established in the [Business Case (`PACIS-BCASE-001`)](Business-Case%3A-Pachaug-College-Information-System) and [Project Charter (`PACIS-CHARTER-001`)](Project-Charter)). It modernizes legacy Android Java academic scheduling workflows into a decoupled, polyglot local persistence architecture (**SQLite** + **Hive**) that operates entirely within the mobile device sandbox with zero cloud servers, external APIs, or ongoing operational costs.

### 1.2 Core SOW Objectives
* 🟣 **Offline Autonomy (`NFR-01`):** Deliver full CRUD, deadline filtering, local notifications, and native sharing with zero network permissions and a 100% pass rate in Airplane Mode.
* 🟣 **Polyglot Data Integrity (`NFR-03`):** Enforce relational foreign-key constraints in SQLite (`PRAGMA foreign_keys = ON`) alongside coordinated cross-store cleanup and atomic backup/restore in Hive.
* 🟣 **Sub-100ms Query Performance (`NFR-02`):** Achieve cold application startup in $\le 1.5\text{s}$ and indexed 7-day/30-day deadline or keyword searches in $\le 100\text{ms}$ across 500+ records.
* 🟣 **Zero-Cost Delivery Baseline:** Execute end-to-end engineering, testing, and documentation on a **$0.00** software and infrastructure budget.


### 1.3 Target Audience & Operational Context
* **Primary Actor:** Single autonomous **Student** user (modeled by [User Persona: Leo](Leo-Persona)) managing personal academic terms, courses, assessments, and lecture notes on a single Android or iOS device.
* **Operating Environment:** Local mobile application sandbox (`getApplicationDocumentsDirectory()`) engineered for reliable execution in campus connectivity dead zones (e.g., basement labs, brick lecture halls, and transit commutes) as detailed in the [Operational Scenario (`PACIS-OPS-001`)](Operational-Scenario).


----

## 2. Scope of Work

### 2.1 In-Scope Deliverables (v1.0 MVP)
* **Local Profile & Offline Auth (`UC1`):** Salted SHA-256/PBKDF2 credential setup and offline login in SQLite (`FR-01`–`FR-03`).
* **Academic Hierarchy CRUD (`UC2`–`UC13`, `UC18`):** Full management of Academic Terms, Courses, and Assessments in SQLite plus Study Notes in Hive, enforcing strict parent-child date boundaries (`BR-03`) and cascading cross-store deletion (`FR-11`).
* **Native OS Integrations (`UC14`, `UC15`, `UC19`):** Local deadline notifications (`flutter_local_notifications`), native date pickers (`showDatePicker`), one-tap native email note sharing (`url_launcher` / `share_plus`), and offline contextual screen help (`?`).
* **Sub-100ms Search & Snapshot Filters (`UC16`, `UC17`):** Indexed 7-day (Weekly) and 30-day (Monthly) assessment deadline filters plus keyword/course search across SQLite and Hive (`NFR-02`).
* **Atomic Local Backup & Restore (`UC20`, `UC21`):** SHA-256 checksummed JSON archive export and rollback-safe restoration across both storage engines (`BR-07`).
* **SDLC Documentation & Verification Suite:** Complete 16-artifact GitHub Wiki documentation pipeline and automated `flutter_test` / `integration_test` suite achieving $\ge 80\%$ line coverage (`NFR-05`).


### 2.2 Out-of-Scope Exclusions (Excluded from v1.0)
* **Cloud Sync & Remote Backends:** No cloud servers, external databases, or multi-device real-time synchronization (`NFR-01`).
* **Institutional LMS & SSO Integrations:** No university portal API scraping, LMS gradebook syncing, or campus single sign-on (SSO) providers.
* **Multi-User & Role-Based Access Control (RBAC):** Multi-role permissions (`student`, `faculty`, `admin`) are deferred to future roadmap phases via the extensibility seams defined in [System Architecture & Data Design (`PACIS-SDD-001`)](System-Architecture-and-Data-Design).
* **On-Device Generative AI (GenAI) Assistants:** Automated flashcard or note summarization hooks (`IStudyAssistantService`) are excluded from v1.0 implementation.


-------



## 3. Work Breakdown Structure (WBS) & Deliverable Milestones

All project deliverables and phase gates map directly to the Work Breakdown Structure (WBS) established in Section 6 of the [Project Charter (`PACIS-CHARTER-001`)](Project-Charter).

<details>


| WBS ID | Phase / Work Package | Key Deliverables & Artifacts | Exit / Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **1.0** | **Project Initiation & Governance** | • [Feasibility Study (`PACIS-FEAS-001`)](Feasibility-Study)<br>• [Business Case (`PACIS-BCASE-001`)](Business-Case%3A-Pachaug-College-Information-System)<br>• [Project Charter (`PACIS-CHARTER-001`)](Project-Charter)<br>• Statement of Work (`PACIS-SOW-001`) | Formal GO verdict, `$0.00` cost baseline, MVP scope boundaries, and WBS milestones baselined. |
| **2.0** | **Requirements Engineering & Analysis** | • [User Persona: Leo](Leo-Persona)<br>• [Operational Scenario (`PACIS-OPS-001`)](Operational-Scenario)<br>• [Business Requirements (`PACIS-BRD-001`)](Business-Requirements)<br>• [Use Case Catalog (`PACIS-UC-001`)](Use-Case-Catalog)<br>• [Software Requirements (`PACIS-SRS-001`)](Software-Requirements-Specification) | All 7 business rules (`BR-01`–`BR-07`), 21 use cases (`UC1`–`UC21`), 22 functional requirements (`FR-01`–`FR-22`), and 5 non-functional requirements (`NFR-01`–`NFR-05`) baselined. |
| **3.0** | **System Architecture & Data Design** | • [Domain Model (`PACIS-DOM-001`)](Domain-Model)<br>• [Relational Schema & Security (`PACIS-DB-001`)](Relational-Schema)<br>• [Architecture Diagram (`PACIS-ARCH-001`)](Architecture-Diagram)<br>• [System Architecture & Data Design (`PACIS-SDD-001`)](System-Architecture-and-Data-Design)<br>• [UI Wireframes & Prototypes (`PACIS-UI-001`)](UI-Wireframes) | 4-tier Flutter architecture, SQLite DDL (`PRAGMA foreign_keys = ON`), Hive `study_notes` box schema, `CrossStoreCoordinator` contracts, and 12 wireframe screens (`UI-01`–`UI-12d`) baselined. |
| **4.0** | **Core Implementation & Native OS Integration** | • Flutter/Dart client (`lib/presentation/`, `lib/application/`, `lib/domain/`, `lib/data/`)<br>• `SqliteAuthRepository`, `SqliteAcademicRepository`, `HiveNoteRepository`, `CrossStoreCoordinator`<br>• Native OS bridges (notifications, date pickers, email share, local JSON backup/restore) | Clean build with zero `flutter analyze` errors; zero direct database imports in `lib/presentation/` (`NFR-04`); 100% offline execution (`NFR-01`). |
| **5.0** | **Quality Assurance, Verification & Release** | • [Test Plan & Traceability Matrix (`PACIS-QA-001`)](Test-Plan-and-Traceability-Matrix)<br>• Automated `flutter_test` & `integration_test` suite (`TC-01`–`TC-27`)<br>• Release v1.0 packaging & GitHub repository baseline | 100% pass rate on `TC-01`–`TC-27` in Airplane Mode; $\ge 80\%$ line coverage (`NFR-05`); cold start $\le 1.5\text{s}$ & queries $\le 100\text{ms}$ (`NFR-02`); 0 open Critical/High defects. |

</details>



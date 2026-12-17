<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

# Pachaug College Information System (PaCIS)

# Feasibility Study: Pachaug College Information System (PaCIS)

**Document ID:** PACIS-FEAS-001

**Version:** 1.0 (Baselined)

**Effective Date:** November 22, 2026

**Status:** Phase 01 – Completed & Baselined

**Author / Systems Analyst:** Matthew Heino

**Upstream Inputs:** Legacy Baseline Evaluation | Student Operational Pain Points

**Downstream Documents:** [Business Case(`PACIS-BCASE-001`)](Business-Case%3A-Pachaug-College-Information-System) | [Project Charter (`PACIS-CHARTER-001`)](Project-Charter) | [Operational Scenario(`PACIS-OPS-001`)](Operational-Scenario) | [Business Requirements Document (`PACIS-BRD-001`)](Business-Requirements)

**Document Purpose:** This Feasibility Study evaluates the technical, operational, economic, schedule, and legal/privacy viability of building the Pachaug College Information System (**PaCIS v1.0**) as a 100% offline-first Flutter/Dart mobile application backed by dual-engine local persistence (**SQLite + Hive**) with zero ongoing operational costs.


-----

## 1. Executive Summary & Feasibility Verdict

### 1.1 Problem Statement & Initiative Context

College students—represented by the primary student persona ([Leo](Leo-Persona))—rely on institutional Learning Management Systems (LMS) and cloud-hosted planners that stall or time out in campus dead zones such as basement labs, older brick lecture halls, and commuter transit. Scattered PDF syllabi, disconnected note apps, and login friction increase cognitive load and lead to missed assignment deadlines.

The **Pachaug College Information System (PaCIS v1.0)** addresses these gaps by modernizing a legacy native Android Java academic scheduler into a cross-platform, self-contained **Flutter/Dart** mobile application. The proposed system manages a strict four-tier academic hierarchy (**Terms → Courses → Assessments & Study Notes**) inside the device's private OS sandbox with **zero network dependencies** (`NFR-01`) and **zero recurring operational costs**.

### 1.2 Overall Feasibility Verdict: **GO (Highly Feasible)**

Across all five evaluation dimensions—**Technical**, **Operational**, **Economic**, **Schedule**, and **Legal/Privacy**—the proposed **PaCIS v1.0** architecture is rated **Highly Feasible** and is recommended to proceed directly into formal project initiation ([Business Case](Business-Case%3A-Pachaug-College-Information-System) and [Project Charter](Project-Charter)).

<details>

| Feasibility Dimension | Rating | Core Justification & Architectural Alignment |
| :--- | :--- | :--- |
| **Technical Feasibility** | **High** | Flutter/Dart paired with `sqflite` (relational hierarchy) and `hive_flutter` (fast key-value notes) natively supports 100% offline execution (`NFR-01`), sub-100ms indexed queries (`NFR-02`), and clean repository decoupling (`NFR-04`). |
| **Operational Feasibility** | **High** | Single-actor workflow ([Leo](Leo-Persona)) eliminates multi-user onboarding complexity, leverages familiar native OS controls (date pickers, local notifications, email share sheets), and provides offline contextual help (`UC19`). |
| **Economic Feasibility** | **High** | Built exclusively with open-source frameworks and local device storage—requiring **$0.00 in cloud infrastructure, backend hosting, third-party APIs, or subscription licensing**. |
| **Schedule Feasibility** | **High** | Well-defined MVP scope (`UC1–UC21`, `FR-01–FR-22`) derived from a known legacy baseline enables predictable, phased delivery through requirements, architecture, implementation, and automated QA (`PACIS-QA-001`). |
| **Legal & Privacy Feasibility** | **High** | 100% local sandbox persistence (`getApplicationDocumentsDirectory()`) with salted password hashing (`FR-01`) and zero external data transmission eliminates FERPA third-party processor risks and cloud compliance overhead. |

</details>

-------


## 2. Technical Feasibility (Offline-First & Polyglot Storage)

### 2.1 Dual-Engine Persistence Viability (SQLite + Hive)

Rather than forcing both structured schedules and free-form lecture notes into a single database paradigm, PaCIS uses a **polyglot local persistence strategy** inside the private mobile OS sandbox (`getApplicationDocumentsDirectory()`):

<details>

| Storage Engine | Package / Driver | Target Data Entities | Technical Justification |
| :--- | :--- | :--- | :--- |
| **SQLite** | `sqflite` | `user_profiles`, `academic_terms`, `courses`, `assessments` | Enforces native referential integrity (`PRAGMA foreign_keys = ON`, `ON DELETE RESTRICT`, `ON DELETE CASCADE`), `CHECK` constraints, and B-tree indexes (`idx_assessments_end_date`) for sub-100ms range queries (`NFR-02`). |
| **Hive** | `hive_flutter` | `study_notes` (typed via `StudyNoteAdapter`) | Provides O(1) key-value lookup by UUID and low-overhead binary serialization for variable-length lecture notes (`UC11–UC13`, `UC17`). |

</details>

**Cross-Store Synchronization Feasibility:** Because SQLite and Hive operate as separate local engines, cross-store consistency is achievable without distributed transaction overhead by routing multi-store writes through a single `CrossStoreCoordinator` (`PACIS-SDD-001 §5`). Deleting a course (`UC7`, `FR-11`) cascades through SQLite first, cancels pending OS alerts, and batch-deletes matching `courseId` keys in Hive—backed by startup orphan reconciliation in `main.dart` (`RSK-01`, `TC-26`).

### 2.2 Offline-First Execution & Native OS Bridges

Every functional capability (`UC1–UC21`) executes locally inside the device sandbox with **zero network permissions** (`NFR-01`), relying on mature, offline-capable Flutter plugins:

<details>

* **Local Authentication (`FR-01–FR-03`, `UC1`):** Salted cryptographic hashing (PBKDF2 / SHA-256) validates credentials against `user_profiles` in SQLite without OAuth servers or internet handshakes.
* **Proactive Deadline Alerts (`FR-18`, `UC14`):** `flutter_local_notifications` registers exact timezone alarms directly with the Android/iOS OS scheduler, firing reliably in Airplane Mode.
* **Native Calendar & Sharing (`UC2–UC9`, `UC15`):** Material `showDatePicker()` enforces valid date selection locally, while `url_launcher` (`mailto:`) / `share_plus` hands off study note titles and bodies to the device's native email client with graceful missing-client fallback (`RSK-05`).
* **Local Backup & Restore (`FR-21–FR-22`, `UC20–UC21`):** `file_picker` and `path_provider` export and restore human-readable JSON snapshots (`pacis_backup_YYYYMMDD_HHMMSS.json`) protected by `schemaVersion` validation and SHA-256 checksum verification inside an atomic SQLite transaction (`RSK-02`).

</details>

### 2.3 Performance & Maintainability Feasibility

* **Latency Targets (`NFR-02`):** Local SQLite and Hive files avoid network round-trips entirely, making cold starts $\le 1.5\text{s}$ and 7-day/30-day deadline queries $\le 100\text{ms}$ across 500+ records easily attainable on mid-range smartphones.
* **Testability & Decoupling (`NFR-04`, `NFR-05`):** Placing persistence behind abstract interfaces (`IAuthRepository`, `IAcademicRepository`, `INoteRepository`) enables fast in-memory testing via `sqflite_common_ffi` and temporary Hive directories to exceed the $\ge 80\%$ line coverage gate (`PACIS-QA-001`).


-------

## 3. Economic Feasibility (Zero-Cost Architecture & TCO Analysis)

### 3.1 Zero-Cost Operating Model

A core requirement of PaCIS v1.0 is achieving **zero ongoing operational costs** (`PACIS-BRD-001 §2`). By keeping all persistence, authentication, search indexing, and reminder scheduling local to the student's existing mobile device, PaCIS eliminates every recurring infrastructure and licensing expense typically associated with student planner apps.

<details>

| Cost Category | Proposed PaCIS v1.0 Architecture | Traditional Cloud-Backed Alternative | Economic Impact |
| :--- | :--- | :--- | :--- |
| **Cloud Compute & Hosting** | **$0.00 / mo** (100% on-device execution) | $25–$100+ / mo (API servers, containers) | **100% Savings** |
| **Managed Database Storage** | **$0.00 / mo** (local SQLite + Hive files) | $15–$50+ / mo (cloud SQL/NoSQL instances) | **100% Savings** |
| **Push Notification Gateways** | **$0.00 / mo** (`flutter_local_notifications`) | Pay-per-message / third-party push relay | **100% Savings** |
| **Authentication & Identity** | **$0.00 / mo** (local salted SQLite profile) | Per-MAU SaaS identity provider fees | **100% Savings** |
| **SDKs, Tooling & Libraries** | **$0.00** (open-source Flutter, Dart, `sqflite`, `hive`) | Commercial licenses or proprietary SDKs | **Zero Licensing Cost** |
| **End-User Subscription Fee** | **$0.00** (free, self-contained student tool) | $4.99–$9.99 / mo student subscription | **Zero Student Cost** |

</details>

### 3.2 Total Cost of Ownership (TCO) & Return on Investment (ROI)

* **Capital Expenditure (CapEx):** **$0.00** in hardware or software procurement. Development, static analysis (`dart analyze`), and automated testing (`flutter_test`) run entirely on existing developer workstations and open-source emulators/simulators. *(Optional app store developer registration fees apply only if distributed outside direct APK/IPA portfolio builds.)*
* **Operational Expenditure (OpEx):** **$0.00 / year** across Years 1–5. Because PaCIS makes zero external API calls (`NFR-01`), there are no bandwidth overages, server maintenance windows, or third-party API deprecations to fund.
* **Tangible & Intangible ROI:** Students eliminate subscription costs while gaining instant access to schedules in connectivity dead zones, avoiding late-assignment grade penalties, and retaining full ownership of portable JSON backups (`UC20–UC21`).


-----

## 4. Operational & User Feasibility (Single-Actor Workflow & UX)

### 4.1 Persona Fit & Real-World Usability

PaCIS is tailored specifically to the daily academic workflow of a full-time undergraduate student ([Leo](Leo-Persona)), who manages 5 courses (15–16 credits) alongside a part-time campus IT job and frequently studies in connectivity dead zones such as basement labs, brick lecture halls, and commuter transit.

* **Sub-5-Second Deadline Visibility:** Via the global Navigation Drawer (`UI-03`) and **Search Assessments (`UI-12a`)**, students isolate **Weekly (next 7 days)** or **Monthly (next 30 days)** coursework in two taps (`UC16`, `FR-19`), eliminating slow institutional SSO logins between classes.
* **Intuitive Academic Hierarchy:** Screen flows (`UI-04` → `UI-06` → `UI-09`) mirror the mental model students already use—organizing semesters (**Terms**) into classes (**Courses**), graded deliverables (**Assessments**), and lecture takeaways (**Study Notes**).
* **Zero Learning Curve via Native OS Patterns:** Rather than inventing custom widgets, PaCIS relies on native Material 3 components, OS calendar modals (`showDatePicker()`), standard overflow menus (`⋮`), and the device's built-in email client for sharing notes with study partners (`UC15`).

### 4.2 Single-Actor Scope & Supportability

* **Elimination of Multi-User Administrative Overhead:** Scoping v1.0 strictly to a single primary actor (**Student**, `PACIS-BRD-001 §4`) removes the need for institutional IT administrators, role provisioning, helpdesk ticket queues, or server uptime monitoring.
* **Built-In Self-Service Guidance (`UC19`):** Every screen includes a contextual help icon (`?`) in the top AppBar (`UI-02–UI-12d`) that opens an offline bottom sheet explaining screen rules and date constraints without clearing unsaved form inputs, paired with a quick-start card on the Main Dashboard (`UI-02`).
* **Proactive Error Prevention & Data Recovery:** Automated chronology and boundary validation (`BR-03`) prevents accidental scheduling mistakes before persistence, while one-tap local JSON backup and restore (`UC20–UC21`, `UI-12c`) empowers students to safeguard or migrate their records across devices independently.

---------

## 5. Schedule & Legal/Privacy Feasibility

### 5.1 Schedule Feasibility & Phased Delivery Roadmap

Schedule risk is low because **PaCIS v1.0** modernizes a well-understood legacy Android Java baseline (`PACIS-UC-001`) with strictly bounded MVP features (`BR-01–BR-07`, `FR-01–FR-22`) and explicit exclusions for cloud sync, LMS scraping, RBAC, and on-device GenAI (`PACIS-SDD-001 §6`).

<details>

| Phase | Deliverable / Milestone | Target Window | Key Exit Artifact |
| :--- | :--- | :--- | :--- |
| **Phase 01–03** | Feasibility, Business Case, Charter & Operational Scenario | Nov 22 – Nov 25, 2026 | `PACIS-FEAS-001`, `PACIS-BCASE-001`, `PACIS-CHARTER-001`, `PACIS-OPS-001` |
| **Phase 04–05** | Business & Software Requirements + Use Case Catalog | Nov 26 – Nov 28, 2026 | `PACIS-BRD-001`, `PACIS-SRS-001`, `PACIS-UC-001` (`UC1–UC21`) |
| **Phase 06** | Domain Model, Relational Schema, Architecture & Wireframes | Dec 09 – Dec 12, 2026 | `PACIS-DOM-001`, `PACIS-DB-001`, `PACIS-SDD-001`, `PACIS-ARCH-001`, `PACIS-UI-001` |
| **Phase 07** | QA Test Plan & Bidirectional Traceability Matrix | Dec 13 – Dec 17, 2026 | `PACIS-QA-001` (`TC-01–TC-27`, $\ge 80\%$ coverage gate) |
| **Phase 08** | Flutter Implementation, Integration & Release Sign-Off | Post-Baseline Build | Verified APK/IPA build passing 100% Airplane Mode suite (`NFR-01–NFR-05`) |

</details>

------

## 6. Architectural Alternatives & Risk Mitigation Summary

### 6.1 Evaluated Implementation Options

Before selecting the final architecture, three implementation approaches were weighed against offline autonomy, zero cost, and long-term maintainability:

* **Option A — Flutter + Dual Local Storage (SQLite + Hive) [Selected]:** Delivers cross-platform mobile support from one codebase with zero hosting costs, strong relational integrity for academic schedules, and fast key-value storage for lecture notes.
* **Option B — Cloud-Backed SaaS Web/Mobile App:** Supports automatic multi-device sync, but fails in campus dead zones and introduces recurring server, database, and push-gateway costs.
* **Option C — Pure SQLite or Single-File Storage Only:** Keeps storage in one engine, but sacrifices O(1) note lookup speed and clean separation between structured schedules and free-form study notes.

### 6.2 Key Feasibility Risks & Mitigations

* **Orphaned Notes Across Storage Engines (`RSK-01`):** Deleting a class in SQLite could leave dangling notes in Hive if interrupted. *Mitigation:* Route deletes through `CrossStoreCoordinator` (`UC7`) and run startup reconciliation on launch (`TC-26`).
* **Corrupted or Incompatible Backup Restores (`RSK-02`):** Importing a damaged archive could overwrite valid local records. *Mitigation:* Verify `schemaVersion` and SHA-256 checksums before writing, and wrap restores in an atomic rollback transaction (`UC20`, `TC-23`).
* **Disabled SQLite Foreign Keys (`RSK-03`):** SQLite leaves foreign-key enforcement off by default. *Mitigation:* Enable foreign keys during database configuration (`onConfigure`) and verify `RESTRICT` and `CASCADE` rules in automated tests (`TC-07`, `TC-11`).
* **Date Boundary Drift (`RSK-04`):** Classes or deliverables could be saved outside parent term windows. *Mitigation:* Enforce inclusive date checks in the domain validation layer before database writes (`BR-03`, `TC-09`, `TC-13`).
* **Missing OS Permissions or Mail Apps (`RSK-05`):** Denied alert permissions or missing email clients could disrupt reminders or note sharing. *Mitigation:* Catch platform exceptions cleanly and display user guidance banners without crashing (`TC-17`, `TC-19`).

### 6.3 Final Sign-Off Recommendation

Based on technical readiness, zero recurring costs, strong fit with student workflows, and clear risk controls, **PaCIS v1.0** is approved to proceed into full requirements definition and design.

---

[← Back to Wiki Home](Home)

[← Back to Code Repository](https://github.com)





### 5.2 Legal, Regulatory & Data Privacy Feasibility

Operating as a 100% offline, user-owned local vault eliminates the primary legal and compliance barriers faced by institutional education software:

* **Zero Institutional FERPA / Third-Party Processor Exposure:** Because PaCIS never connects to university servers, scrapes institutional LMS APIs, or transmits student records to external cloud databases (`NFR-01`), the student remains the sole custodian of their personal academic data on their own device.
* **Defense-in-Depth Local Security (`PACIS-DB-001 §6`):**
  * **Credential Protection (`FR-01`):** Local passwords are salted and hashed (PBKDF2 / SHA-256) prior to SQLite storage—never saved in plaintext.
  * **OS Sandbox & SQL Injection Prevention:** Both `pacis_academic.db` and `study_notes.hive` reside inside the OS-protected private application directory (`getApplicationDocumentsDirectory()`), and all SQLite queries use bound parameter placeholders (`whereArgs`).
  * **Tamper-Evident Backups (`UC20–UC21`):** Exported JSON archives include a `schemaVersion` header and SHA-256 checksum to prevent corrupted or altered files from overwriting live records (`RSK-02`).
* **Permissive Open-Source Licensing:** Flutter, Dart, `sqflite`, `hive_flutter`, `flutter_local_notifications`, and supporting plugins are distributed under permissive BSD/MIT/Apache-2.0 licenses, allowing unrestricted portfolio and personal distribution with zero royalty obligations.


-------

[← Back to Wiki Home](https://github.com/HeinoPortfolio/Pachaug-College-Information-System/wiki) <br>
[← Back to Code Repository](https://github.com/HeinoPortfolio/PaCIS-code)


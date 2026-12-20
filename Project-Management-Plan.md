<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

# Project Management Plan (PMP): Pachaug College Information System (PaCIS)

**Document ID:** PACIS-PMP-001  
**Version:** 1.0  
**Effective Date:** December 20, 2026  
**Status:** Phase 03 – Project Definition & Planning  
**Author / Project Manager:** Matthew Heino  
**Upstream Inputs:** [Project Charter (`PACIS-CHARTER-001`)](Project-Charter) | [Statement of Work (`PACIS-SOW-001`)](Statement-of-Work) | [Stakeholder Register (`PACIS-STK-001`)](Stakeholder-Register)  
**Downstream Documents:** [System Architecture & Data Design (`PACIS-SDD-001`)](System-Architecture-and-Data-Design) | [Test Plan & Traceability Matrix (`PACIS-QA-001`)](Test-Plan-and-Traceability-Matrix)  

**Document Purpose:** This Project Management Plan establishes the execution governance, resource allocation, risk-mitigation cadence, and detailed **two-week build and testing schedule (WBS `4.0`–`5.0`)** governing the implementation, verification, and release of **PaCIS v1.0** on a **$0.00** budget baseline.


------

## 1. Execution Governance & Delivery Methodology

### 1.1 Hybrid Iterative SDLC Approach
PaCIS v1.0 follows a **two-stage hybrid delivery model**:
* **Upfront Architecture & Documentation Baseline (WBS `1.0`–`3.0` — Completed):** Front-loaded requirements (`BR-01`–`BR-07`, `FR-01`–`FR-22`, `NFR-01`–`NFR-05`), polyglot schemas (`SQLite` + `Hive`), and wireframes (`UI-01`–`UI-12d`) to eliminate scope drift before writing application code.
* **Two-Week Time-Boxed Implementation & QA Sprint (WBS `4.0`–`5.0` — Scheduled):** Executes vertical feature slices across four architectural tiers (`data/` → `domain/` → `application/` → `presentation/`) paired with continuous `flutter_test` verification.

### 1.2 Solo Ownership & Role Matrix ($0.00 Baseline)

<details>


| Hat / Responsibility | Owner | Primary Governance Focus |
| :--- | :--- | :--- |
| **Project Manager** | Matthew Heino | Two-week sprint tracking, WBS `4.0`–`5.0` milestone gates, and scope/change control (`PACIS-SOW-001` §2.3). |
| **Lead Flutter Engineer** | Matthew Heino | Four-tier decoupled implementation, SQLite/Hive repositories, `CrossStoreCoordinator`, and OS bridges (`PACIS-SDD-001`). |
| **QA & Release Lead** | Matthew Heino | Automated unit/widget/integration suite (`TC-01`–`TC-27`), Airplane Mode audit (`NFR-01`), and `≥ 80%` coverage gate (`NFR-05`). |

</details>

--------

## 2. Two-Week Build & Testing Schedule (WBS `4.0`–`5.0`)

The **14-day build and verification sprint** translates the baselined design artifacts into a production-ready **PaCIS v1.0** release while running automated unit, widget, and integration tests alongside every feature slice.

### 2.1 Week 1: Core Foundation, Dual-Engine Persistence & Academic Hierarchy (Days 1–7)

<details>


| Day | WBS Ref | Engineering & Testing Deliverables | Target Specs & Tests |
| :--- | :--- | :--- | :--- |
| **Day 1** | `4.1` | Scaffold 4-tier Flutter directory structure (`core/`, `domain/`, `application/`, `data/`, `presentation/`), Material 3 theme, domain entities (`UserProfile`, `AcademicTerm`, `Course`, `Assessment`, `StudyNote`), and `ValidationService`. | `PACIS-DOM-001`, `PACIS-SDD-001` §2 |
| **Day 2** | `4.2` | Implement `SqliteDatabaseHelper` (`PRAGMA foreign_keys = ON`, DDL tables & B-tree indexes), `HiveBoxManager` (`StudyNoteAdapter`), and salted SHA-256/PBKDF2 password hashing utilities. | `PACIS-DB-001`, `FR-01` |
| **Day 3** | `4.2` / `5.1` | Build `SqliteAuthRepository`, `SqliteAcademicRepository`, `HiveNoteRepository`, and `CrossStoreCoordinator` (cascading course delete & startup orphan reconciliation); run `sqflite_common_ffi` unit tests. | `FR-01`–`FR-16`, `RSK-01`, `RSK-03`, `TC-05`, `TC-07`, `TC-11`, `TC-26` |
| **Day 4** | `4.3` | Build reactive state providers and UI screens for **Local Login (`UI-01`)**, **Main Dashboard (`UI-02`)**, **Navigation Drawer (`UI-03`)**, and **Contextual Help Modal (`UI-19`)**. | `UC1`, `UC18`, `UC19`, `TC-01`–`TC-03`, `TC-18` |
| **Day 5** | `4.3` | Implement **Terms List (`UI-04`)**, **Add/Edit Term (`UI-05`)**, and **Term Details (`UI-06`)** with native `showDatePicker()`, chronology validation (`BR-03`), and `ON DELETE RESTRICT` error handling. | `UC2`–`UC4`, `FR-04`–`FR-07`, `TC-04`–`TC-07` |
| **Day 6** | `4.3` | Implement **All Courses (`UI-07`)**, **Add/Edit Course (`UI-08`)**, and **Course Details Hub (`UI-09`)** uniting SQLite syllabus/assessments with Hive study notes and cascading course delete. | `UC5`–`UC7`, `UC18`, `FR-08`–`FR-11`, `TC-08`–`TC-11` |
| **Day 7** | `4.3` / `5.1` | Implement **Assessments List (`UI-10a`)**, **Add/Edit Assessment (`UI-10b`)**, and **Study Note Views (`UI-11a`, `UI-11b`)**; execute Week 1 widget & repository unit test gate. | `UC8`–`UC13`, `FR-12`–`FR-16`, `TC-12`–`TC-16` |


</details>

### 2.2 Week 2: Native OS Integrations, Search, Backup & Full QA Sign-Off (Days 8–14)

<details>


| Day | WBS Ref | Engineering & Testing Deliverables | Target Specs & Tests |
| :--- | :--- | :--- | :--- |
| **Day 8** | `4.4` | Implement `NotificationService` (`flutter_local_notifications`) and **Schedule Alerts (`UI-12d`)** for course/assessment start and end dates, including permission-denied and past-date guardrails. | `UC14`, `FR-18`, `RSK-05`, `TC-19` |
| **Day 9** | `4.4` | Implement `ShareService` (`url_launcher` / `share_plus`) for one-tap native email note export from **Read-Only Note View (`UI-11b`)** with missing-client fallback handling. | `UC15`, `FR-17`, `RSK-05`, `TC-17` |
| **Day 10** | `4.4` | Build **Search Assessments (`UI-12a`)** (Weekly 7-day / Monthly 30-day snapshots, keyword `LIKE`, parent course filter) and **Search Notes (`UI-12b`)** with indexed sub-100ms query execution. | `UC16`, `UC17`, `FR-19`, `FR-20`, `NFR-02`, `TC-20`, `TC-21` |
| **Day 11** | `4.4` | Implement **Backup & Data Management (`UI-12c`)** with SHA-256 checksummed JSON export (`pacis_backup_*.json`) and atomic rollback-safe restore across SQLite and Hive. | `UC20`, `UC21`, `FR-21`, `FR-22`, `RSK-02`, `TC-22`, `TC-23` |
| **Day 12** | `5.1` | Run static architecture analysis (`dart analyze --fatal-infos`, zero DB imports in `lib/presentation/`) and expand `flutter_test` unit/widget coverage across edge cases (`≥ 80%` line coverage). | `NFR-04`, `NFR-05`, `TC-27` |
| **Day 13** | `5.2` | Execute full `integration_test` suite (`TC-01`–`TC-27`) on Android Emulator & iOS Simulator in **Airplane Mode**, plus `TD-PERF-500` cold-start (`≤ 1.5s`) and query (`≤ 100ms`) latency benchmarks. | `NFR-01`–`NFR-03`, `TC-24`–`TC-26` |
| **Day 14** | `5.3` | Resolve any remaining defects (0 Critical/High gate), finalize traceability sign-off in `PACIS-QA-001`, tag **PaCIS v1.0** release baseline, and close project documentation. | `PACIS-SOW-001` §7, `PACIS-QA-001` §3.2 |

</details>

-------------




## 3. Quality Control, Risk Monitoring & Closure Gates

### 3.1 Sprint Checkpoints & Risk Triggers
* **Daily Build Gate:** Every daily commit must pass `dart analyze --fatal-infos` and existing `flutter_test` suites before advancing to the next WBS task (`NFR-04`).
* **Mid-Sprint Checkpoint (Day 7):** Confirms complete SQLite/Hive CRUD, parent-child date boundaries (`BR-03`), and cascading course cleanup (`RSK-01`, `TC-01`–`TC-16`) prior to building OS bridges.
* **Pre-Release Freeze (Day 13):** Locks feature code and runs end-to-end Airplane Mode verification (`NFR-01`), SHA-256 backup rollback tests (`RSK-02`), and 500+ record query benchmarks (`NFR-02`, `TC-25`).

### 3.2 Release Closure Criteria (`v1.0`)
* **100% Test Case Pass Rate:** All 27 test cases (`TC-01`–`TC-27`) pass with **zero open Critical or High defects** ([Test Plan & Traceability Matrix (`PACIS-QA-001`)](Test-Plan-and-Traceability-Matrix)).
* **Coverage & Performance Compliance:** Automated line coverage reaches `≥ 80%` (`NFR-05`), cold start executes in `≤ 1.5s`, and deadline/keyword searches complete in `≤ 100ms` (`NFR-02`).
* **Budget & Scope Integrity:** Delivery adheres strictly to the **$0.00** operational cost baseline and offline-first sandbox boundaries ([Statement of Work (`PACIS-SOW-001`)](Statement-of-Work)).

---

[← Back to Stakeholder Register](Stakeholder-Register)  
[← Back to Statement of Work](Statement-of-Work)  
[← Back to Wiki Home](Home)  
[← Back to Code Repository](https://github.com/HeinoPortfolio/PaCIS-code)











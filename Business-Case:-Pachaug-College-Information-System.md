<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

# Business Case: Pachaug College Information System (PaCIS)

**Document ID:** PACIS-BCASE-001  
**Version:** 1.0 (Baseline)  
**Effective Date:** November 26, 2026  
**Status:** Phase 01 –  Baselined Approved  
**Author / Business Analyst:** Matthew Heino  
**Upstream Input:**  [Feasibility Study (`PACIS-FEAS-001`)](Feasibility-Study)  
**Downstream Documents:** [Project Charter (`PACIS-CHARTER-001`)](Project-Charter)| [Statement of Work (`PACIS-SOW-001`)](Statement-of-Work) | [Operational Scenario (`PACIS-OPS-001`)](Operational-Scenario) | [Business Requirements Document (`PACIS-BRD-001`)](Business-Requirements) 

---


> **Document Purpose:** This Business Case establishes the strategic justification, problem analysis, cost-benefit evaluation, and scope boundaries for the Pachaug College Information System (`PCS-1.0` / `PaCIS`), authorizing the transition into formal operational analysis and charter definition.

---

## 1. Executive Summary
College students routinely rely on slow, connectivity-dependent Learning Management Systems (LMS) and fragmented personal tools to track course schedules, assessment weights, and lecture notes. **Pachaug College Information System (PaCIS)** addresses these workflow bottlenecks by delivering a self-contained, 100% offline-first Flutter application backed by dual-engine local persistence (**SQLite** + **Hive**).

As a non-commercial portfolio initiative, PaCIS is justified not by direct financial revenue, but by its high return on engineering rigor—demonstrating full-lifecycle SDLC governance, relational-to-NoSQL data integrity, and native platform integration at **$0.00 ongoing operational cost**.

---

## 2. Problem Statement & Opportunity Analysis
Based on everyday academic workflows (detailed in `PACIS-OPS-001`), students face four recurring operational pain points:
* **Connectivity & Portal Bottlenecks:** Institutional portals buffer or fail in campus dead zones (e.g., basement classrooms and lecture halls) and require repeated authentication timeouts just to check basic syllabus details or exam formats.
* **Fragmented Academic Tracking:** Terms, courses, assessments, and study notes are scattered across PDF syllabi, generic calendars, and loose files, increasing cognitive load and the risk of missed deadlines.
* **Lack of Hierarchy & Date Guardrails:** General-purpose calendar apps do not enforce academic hierarchy (Terms → Courses → Assessments), allowing users to accidentally schedule coursework outside valid term boundaries.
* **Cloud Dependency & Subscription Overhead:** Existing student planners increasingly require cloud accounts, data telemetry, or recurring subscription fees for core organizational utilities.

---

## 3. Evaluation of Alternatives

| Option | Description | Pros | Cons / Decision |
| :--- | :--- | :--- | :--- |
| **Option 1: Status Quo** | Rely on institutional LMS portals + generic phone/desktop calendars + loose notes. | Zero development effort. | Fails offline; no academic hierarchy; high friction during daily schedule lookups (**Rejected**). |
| **Option 2: Cloud-Backed App** | Build a Flutter app synced to a remote backend (e.g., Firebase or REST API). | Multi-device sync out of the box. | Introduces hosting costs, network latency, authentication complexity, and offline sync conflicts (**Rejected**). |
| **Option 3: Offline-First Dual-Engine App (Recommended)** | Build a 100% local Flutter application pairing **SQLite** (relational hierarchy) with **Hive** (fast key-value notes). | Zero operational cost; instant cold start (`≤ 1.5s`); works in Airplane Mode; showcases polyglot persistence (**Recommended**). | Requires manual local backup export (`BR-07` / `FR-21`) and coordinated cross-store deletion (`FR-11`). |

---

## 4. Strategic & Portfolio Justification
Because PaCIS is built as a dedicated software engineering showcase rather than a commercial product, project value is measured across four core competencies:

* **End-to-End SDLC Governance:** Enforcing strict pre-code traceability from Business Case (`PACIS-BCASE-001`) through Operational Scenario, BRD, Project Charter, SRS, SDD, and Test Plan (`PACIS-QA-001`).
* **Hybrid Local Persistence Architecture:** Demonstrating deliberate architectural separation between normalized relational entities (`Terms`, `Courses`, `Assessments` in SQLite) and unstructured document storage (`StudyNotes`).
* **Legacy Modernization:** Modernizing an earlier native Android Java implementation of an academic scheduling workflow into a clean, repository-decoupled, testable Flutter/Dart codebase.
* **Native Platform Fluency:** Integrating OS-level notifications, native date/time pickers, and native email sharing without third-party paid APIs.

---

## 5. High-Level Scope & Financial Assessment

### 5.1 Scope Summary (MVP v1.0)
* **Included:** Local profile authentication (`BR-01`), strict Term/Course/Assessment hierarchy with chronology validation (`BR-02`, `BR-03`), Hive study notes with native email sharing (`BR-05`), local deadline notifications (`BR-04`), chronological snapshot filtering (`BR-06`), and local backup export (`BR-07`).
* **Excluded:** Cloud servers, remote authentication, external LMS scraping/APIs, multi-user institutional portals, and commercial store monetization.

### 5.2 Cost & Resource Baseline

| Category | Estimated Cost / Allocation | Notes |
| :--- | :--- | :--- |
| **Infrastructure & Hosting** | **$0.00** | 100% local device execution; zero cloud servers or third-party API fees. |
| **Tooling & Licensing** | **$0.00** | Open-source stack (Flutter, Dart, `sqflite`, `hive`, GitHub Wiki). |
| **Human Resources** | **1 Solo Developer** | Matthew Heino fulfilling Sponsor, Analyst, Architect, Engineer, and QA roles. |

---

## 6. Key Project Risks & Mitigations

| Risk ID | Risk Description | Likelihood | Impact | Mitigation Strategy |
| :--- | :--- | :--- | :--- | :--- |
| **RSK-01** | **Cross-Store Orphaned Data:** Deleting a Course in SQLite leaves orphaned Study Notes in Hive. | Medium | High | Enforce coordinated deletion inside an abstract repository/service boundary (`FR-11`, `NFR-03`). |
| **RSK-02** | **Local Device Data Loss:** Zero cloud sync means device failure or app uninstall erases records. | Medium | High | Implement portable local database/backup export functionality (`BR-07`, `FR-21`, `UC21`). |
| **RSK-03** | **Scope Creep During Coding:** Adding unscheduled features delays v1.0 completion. | Low | Medium | Freeze v1.0 scope via `PACIS-CHARTER-001` and enforce 100% bidirectional traceability in `PACIS-QA-001`. |

---

## 7. Recommendation & Authorization
Proceed with **Option 3 (Offline-First Dual-Engine Flutter Application)** under full SDLC documentation governance. Upon baseline approval of this Business Case, all downstream requirements and architectural specifications (`PACIS-OPS-001`, `PACIS-BRD-001`, `PACIS-CHARTER-001`, `PACIS-SRS-001`, `PACIS-SDD-001`, and `PACIS-QA-001`) are authorized for completion prior to application coding.

---

[← Back to Wiki Home](https://github.com/HeinoPortfolio/Pachaug-College-Information-System/wiki) <br>
[← Back to Code Repository](https://github.com/HeinoPortfolio/PaCIS-code)


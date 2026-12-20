<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

# Pachaug College Information System (PaCIS)

Welcome to the official project documentation for **PaCIS**—a self-contained, 100% offline-first Flutter mobile application designed to help college students organize academic terms, courses, assessments, and study notes without relying on slow portals or constant internet access. 

ℹ️ **About This Project:** PaCIS is a personal portfolio showcase engineered to demonstrate full-lifecycle software development, system architecture, and UX planning. While built as a demonstration project rather than a live production service, all features and documentation reflect production-level design standards.

---

## Documentation Roadmap & Index

> This repository follows a structured, sequential documentation pipeline before writing application code. Track the progress and explore each phase below:


### 1. Initiation & Governance

<details>

|# | Document | Primary Focus | Status |
| :--- | :--- | :--- | :--- |
| **01** | **[Feasibility Study](https://github.com/HeinoPortfolio/Pachaug-College-Information-System/wiki/Feasibility-Study)** | Technical, operational, economic (`$0.00`), schedule, and privacy viability | 🟢 Complete |
| **02** | **[Business Case](Business-Case%3A-Pachaug-College-Information-System)** | Problem statement, strategic justification, feasibility, and value proposition | 🟢 Complete  |
| **03** | **[Project Charter](Project-Charter)** | Vision, target users, constraints, and V1 scope boundaries | 🟢 Complete  |
| **04** | **[Statement of Work (SOW)](https://github.com/HeinoPortfolio/Pachaug-College-Information-System/wiki/Statement-of-Work)** | Binding scope, WBS `1.0`–`5.0` deliverables, quality gates, and `$0.00` cost baseline | 🟢 Complete |
| **05** | **[Stakeholder Register](Stakeholder-Register)** | Primary student actor (`Leo`), institutional touchpoints (`IT Security`, `Registrar`, `Advisors`), and engagement plan | 🟢 Complete |
| **06** | **[Project Management Plan](Project-Management-Plan)** | Hybrid SDLC governance, solo ownership roles (`$0.00` baseline), and 14-day build & QA sprint schedule | 🟢 Complete |

</details>


### 2. Discovery, Requirements & UX

<details>

| #| Document | Primary Focus | Status |
| :--- | :--- | :--- | :--- |
| **07** | **[User Persona (Leo)](Leo-Persona)** |  Target undergraduate student profile, offline goals, device constraints, and campus pain points. Real-world user narrative (*Leo's day-to-day workflow*) | 🟢 Complete |
| **08** | **[Operational Scenario](Operational-Scenario)** | Real-world user narrative (*Leo's day-to-day workflow*) | 🟢 Complete |
| **09** | **[Business Requirements Document (BRD)](Business-Requirements)** | Business objectives, capabilities (`BR-01`–`BR-07`), and ROI | 🟢 Complete |
| **10** | **[Software Requirements Specification (SRS)](Software-Requirements-Specification)** | Technical functional (`FR`) and non-functional (`NFR`) specs | 🟢 Complete|
| **11** | **[Use Case Catalog (UC1–UC21)](Use-Case-Catalog)** | End-to-end user workflows (`UC1`–`UC21`), preconditions, exception flows, and validation rules (`PACIS-UC-001`) | 🟢 Complete |<br>
| **12** | **[UI Wireframes & Prototypes](UI-Wireframes)** | Low- and high-fidelity screen layouts (`UI-01`–`UI-12d`) and user navigation flows (`PACIS-UI-001`). |🟢 Complete |


</details>

-----


### 3. Architecture & Code Docs

<details>

|# | Document | Primary Focus | Status |
| :--- | :--- | :--- | :--- |
| **13** | **[Domain Model](Domain-Model)** | Core domain entities, business invariants, and conceptual class diagram. |🟢 Complete |
| **14** | **[Relational Schema & Security](Relational-Schema)** | Normalized SQLite DDL, Hive persistence boundary, and local security controls.| 🟢 Complete |
| **15** | **[System Architecture & Data Design (SDD)](System-Architecture-and-Data-Design)** | Layered Flutter architecture, SQLite ERD, and Hive schemas | 🟢 Complete |
|**16**| **[Architecture Diagram](Architecture-Diagram)** | Six-layer Flutter system diagram and cross-store sequence flows (`PACIS-ARCH-001`)  | 🟢 Complete |

</details>

----

### 4. QA, Release & Closure

<details>

| # | Document | Primary Focus | Status |
| :--- | :--- | :--- | :--- |
| **17** | **[Test Plan & Traceability Matrix](Test-Plan-and-Traceability-Matrix)** | Verifying that PaCIS v1.0 meets all functional, architectural, and offline-first requirements across both SQLite and Hive storage layer |  🟢 Complete |
| **18** | **[Test Playbooks & End-User Manual](Test-Playbooks-and-End-User-Manual)** | Step-by-step manual QA playbooks (`PB-01`–`PB-08`) and offline student guide translated from `UC1`–`UC21` and `UI-01`–`UI-12d` (`PACIS-PLAY-001` / `PACIS-MAN-001`) |  🟢 Complete |

</details>


----


## Core Architectural Pillars

| Pillar | Architecture & Tech Stack | Engineering Impact |
| :--- | :--- | :--- |
| 🟢 **100% Offline-First** | Local query execution, validation rules, and background reminders. | **Zero latency** and **$0 ongoing cloud/API costs** with full functionality anywhere. |
| 🟢 **Dual-Engine Storage** | **SQLite** for relational hierarchies (`Terms → Courses → Assessments`) + **Hive** for key-value study notes. | Pairs strict relational integrity with **sub-millisecond read/write speeds** for unstructured data. |
| 🟢 **Modular Extensibility** | Decoupled **Repository Pattern** with abstract data interfaces. | Plug-and-play readiness for **Role-Based Access Control (RBAC)** and **on-device GenAI** without core rewrites. |


---

## Quick Links
> **[Main Code Repository](https://github.com/HeinoPortfolio/PaCIS-code)** – View source code and diagrams (not available yet—will be published once coding begins). <br>
> **[README.md](https://github.com/HeinoPortfolio/Pachaug-College-Information-System)** – High-level project summary and documentation. 



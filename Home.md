<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">




Welcome to the Pachaug-College-Information-System wiki!

# Pachaug College Information System (PaCIS)

Welcome to the official project documentation for **PaCIS**—a self-contained, 100% offline-first Flutter mobile application designed to help college students organize academic terms, courses, assessments, and study notes without relying on slow portals or constant internet access. 

ℹ️ **About This Project:** PaCIS is a personal portfolio showcase engineered to demonstrate full-lifecycle software development, system architecture, and UX planning. While built as a demonstration project rather than a live production service, all features and documentation reflect production-level design standards.

---

## Pre-Code Documentation Pipeline

This repository follows a structured, sequential documentation pipeline before writing application code. Track the progress and explore each phase below:

| Phase | Document | Primary Focus | Status |
| :--- | :--- | :--- | :--- |
| **01** | **[Business Case](Business-Case%3A-Pachaug-College-Information-System)** | Problem statement, strategic justification, feasibility, and value proposition | 🟢 Complete  |
| **02** | **[Project Charter](Project-Charter)** | Vision, target users, constraints, and V1 scope boundaries | 🟢 Complete  |
| **03** | **[Operational Scenario](Operational-Scenario)** | Real-world user narrative (*Leo's day-to-day workflow*) | 🟢 Complete |
| **04** | **[Business Requirements Document (BRD)](Business-Requirements)** | Business objectives, capabilities (`BR-01`–`BR-07`), and ROI | 🟢 Complete |
| **05** | **[Software Requirements Specification (SRS)](Software-Requirements-Specification)** | Technical functional (`FR`) and non-functional (`NFR`) specs | 🟢 Complete|
| **06** | **[System Architecture & Data Design (SDD)](System-Architecture-and-Data-Design)** | Layered Flutter architecture, SQLite ERD, and Hive schemas | 🟢 Complete |
| **07** | **[Test Plan & Traceability Matrix](Test-Plan-and-Traceability-Matrix)** | Unit/widget/integration strategy mapped to requirements | 🟢 Complete |

----

### Supporting Reference Artifacts

> **[User Persona (Leo)](Leo-Persona)** – Detailed profile of Leo Vance, the primary student actor. <br>
> **[Use Case Catalog (UC1–UC21)](Use-Case-Catalog)** – Detailed actor-system interactions supporting the SRS. <br>
> **[Domain Model](Domain-Model)** – Core domain entities, business invariants, and conceptual class diagram. <br>
> **[Relational Schema & Security](Relational-Schema)** – Normalized SQLite DDL, Hive persistence boundary, and local security controls. <br>
> **[Architecture Diagram](Architecture-Diagram)** – Visual overview of the layered Flutter and dual-engine architecture. <br>
> **[UI Wireframes & Prototypes](UI-Wireframes)** – Low- and high-fidelity screen layouts and user navigation flows.


---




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



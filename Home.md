Welcome to the Pachaug-College-Information-System wiki!

# Pachaug College School Info Application (PCS-1.0)

Welcome to the official project documentation for **PCS-1.0**—a self-contained, 100% offline-first Flutter mobile application designed to help college students organize academic terms, courses, assessments, and study notes without relying on slow portals or constant internet access.

---

## Pre-Code Documentation Pipeline

This repository follows a structured, sequential documentation pipeline before writing application code. Track our progress and explore each phase below:

| Phase | Document | Primary Focus | Status |
| :--- | :--- | :--- | :--- |
| **01** | **[Project Charter](Project-Charter)** | Vision, target users, constraints, and V1 scope boundaries | 🟡 Skeleton Ready |
| **02** | **[Operational Scenario](Operational-Scenario)** | Real-world user narrative (*Leo's day-to-day workflow*) | 🟢 Complete |
| **03** | **[Business Requirements (BRD)](Business-Requirements)** | Business objectives, capabilities (`BR-01`–`BR-07`), and ROI | 🟢 Complete |
| **04** | **[Software Requirements (SRS)](Software-Requirements-Specification)** | Technical functional (`FR`) and non-functional (`NFR`) specs | ⚪ Planned |
| **05** | **[System Architecture & Design (SDD)](System-Architecture-and-Data-Design)** | Layered Flutter architecture, SQLite ERD, and Hive schemas | ⚪ Planned |
| **06** | **[Test Plan & Traceability Matrix](Test-Plan-and-Traceability-Matrix)** | Unit/widget/integration strategy mapped to requirements | ⚪ Planned |

### Supporting Reference Artifacts
* **[Use Case Catalog (UC1–UC21)](Use-Case-Catalog)** – Detailed actor-system interactions supporting the SRS.

---

## Core Architectural Pillars

* **100% Offline-First:** Every query, validation rule, and reminder runs locally on the device with zero external APIs or ongoing operational costs.
* **Dual-Engine Local Storage:** Structured academic hierarchies (**Terms → Courses → Assessments**) live in **SQLite**, while fast, unstructured study notes live in **Hive**.
* **Future-Ready Extensibility:** Designed with clean repository interfaces to support future Role-Based Access Control (Admin views) and on-device Generative AI hooks.

---

## Quick Links
* **[Main Code Repository](../../tree/main)** – View source code, tests, and diagrams (`docs/diagrams/`).
* **[README.md](../../blob/main/README.md)** – Setup instructions and high-level project summary.



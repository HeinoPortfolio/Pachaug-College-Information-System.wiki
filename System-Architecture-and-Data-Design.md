<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

![Pachaug College Information System Banner](https://github.com)

# System Architecture & Data Design Document (SDD): PaCIS

**Document ID:** PACIS-SDD-001  
**Version:** 1.0  
**Effective Date:** December 12, 2026  
**Status:** Phase 06 – Architecture & Design  
**Author / Solutions Architect:** Matthew Heino  
**Upstream Inputs:** Business Requirements (`PACIS-BRD-001`) | Software Requirements (`PACIS-SRS-001`) | Domain Model (`PACIS-DOM-001`) | Relational Schema (`PACIS-DB-001`)  
**Downstream Documents:** Test Plan & Traceability Matrix (`PACIS-QA-001`)  

---

## 1. System Overview & Architectural Goals

The **Pachaug College Information System (PaCIS v1.0)** is a self-contained, 100% offline-first mobile application built with **Flutter** and **Dart**. It provides students with zero-latency access to academic terms, courses, assessments, and study notes inside an isolated mobile device sandbox without network permissions, cloud servers, or external authentication providers (`NFR-01`).

### Key Architectural Drivers
* **Strict Layer Decoupling (`NFR-04`):** Presentation widgets never interact directly with `sqflite` or `hive`; all persistence flows through abstract repository interfaces to enable mock/in-memory testing (`NFR-05`).
* **Polyglot Local Persistence (`OBJ-02`):** Combines relational integrity in **SQLite** (`user_profiles`, `academic_terms`, `courses`, `assessments`) with high-speed key-value storage in **Hive** (`study_notes`).
* **Sub-100ms Query Performance (`NFR-02`):** Uses B-tree indexes on foreign keys and ISO-8601 date columns to achieve cold starts under 1.5s and deadline filters under 100ms.
* **Plug-and-Play Extensibility:** Defines clean service and repository seams to support future Role-Based Access Control (RBAC) and on-device Generative AI (GenAI) study assistants without rewriting core data layers.


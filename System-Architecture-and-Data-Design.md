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

---

## 2. Layered Flutter Architecture & Directory Structure

PaCIS enforces a clean, four-tier layered architecture inside the Flutter client so UI widgets remain purely declarative while business rules and database operations stay isolated and unit-testable (`NFR-04`, `NFR-05`).

### 2.1 Architectural Tiers
* **Presentation Layer (`lib/presentation/`):** Stateful/stateless Flutter screens, reusable cards, navigation drawer (`≡`), and offline contextual help dialogs (`?`). Communicates exclusively with State Providers.
* **Reactive State Management Layer (`lib/application/`):** State controllers/providers that hold active UI state, dispatch domain validation checks, and invoke native OS platform services (notifications, email share, file pickers).
* **Domain & Validation Layer (`lib/domain/`):** Pure Dart entity models (`UserProfile`, `AcademicTerm`, `Course`, `Assessment`, `StudyNote`), enumerations (`CourseStatus`, `AssessmentType`), date-boundary validators, and salted password verification logic.
* **Data Access & Persistence Layer (`lib/data/`):** Abstract repository contracts (`IAuthRepository`, `IAcademicRepository`, `INoteRepository`), concrete `sqflite` and `hive` implementations, and the `CrossStoreCoordinator`.

### 2.2 Standardized Project Directory Layout

<details>

```text
lib/
├── main.dart                          # App entry point, DI wiring & startup orphan reconciliation
├── core/
│   ├── constants/                     # App strings, static contextual help copy (UC19), DB constants
│   ├── errors/                        # Typed domain & storage exceptions (ChronologyException, StorageException)
│   └── security/                      # PBKDF2 / SHA-256 salted password hashing & checksum utilities
├── domain/
│   ├── entities/                      # UserProfile, AcademicTerm, Course, Assessment, StudyNote
│   ├── enums/                         # CourseStatus, AssessmentType
│   ├── repositories/                  # Abstract interfaces: IAuthRepository, IAcademicRepository, INoteRepository
│   └── validators/                    # Term/Course/Assessment date boundary & input validation rules
├── application/
│   ├── providers/                     # Reactive state providers (Auth, Terms, Courses, Assessments, Notes, Search)
│   └── services/                      # OS service wrappers: NotificationService, ShareService, BackupService
├── data/
│   ├── local/
│   │   ├── sqlite_database_helper.dart  # sqflite initialization, PRAGMA foreign_keys = ON, DDL migrations
│   │   └── hive_box_manager.dart        # Hive initialization, TypeAdapter registration, study_notes box
│   ├── repositories/                  # Concrete SQLite & Hive repository implementations
│   └── coordinators/
│       └── cross_store_coordinator.dart # Cascading course delete (UC7), startup purge, atomic backup/restore
└── presentation/
    ├── screens/                       # Login, Dashboard, Terms, Courses, Assessments, Notes, Search, Backup
    ├── widgets/                       # Entity cards, filter bars, empty-state views, contextual help sheet
    └── theme/                         # Material 3 typography, color scheme, accessible form styling
```

</details>








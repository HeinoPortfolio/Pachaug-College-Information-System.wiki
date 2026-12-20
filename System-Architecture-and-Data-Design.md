<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

# System Architecture & Data Design Document (SDD): PaCIS

**Document ID:** PACIS-SDD-001  
**Version:** 1.0  
**Effective Date:** December 12, 2026  
**Status:** Phase 06 – Architecture & Design  
**Author / Solutions Architect:** Matthew Heino  
**Upstream Inputs:** [Business Requirements (`PACIS-BRD-001`)](Business-Requirements) | [Software Requirements (`PACIS-SRS-001`)](Software-Requirements-Specification) | [Domain Model (`PACIS-DOM-001`)](Domain-Model) | [Relational Schema (`PACIS-DB-001`)](Relational-Schema)  
**Downstream Documents:** [Test Plan & Traceability Matrix (`PACIS-QA-001`)](Test-Plan-and-Traceability-Matrix)  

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

---

## 3. Component & Interface Specifications

All persistence and native OS interactions sit behind abstract Dart interfaces so unit and widget tests (`flutter_test`) can inject in-memory fakes or mocks with zero device dependencies (`NFR-04`, `NFR-05`).

### 3.1 Repository Contracts (`lib/domain/repositories/`)

<details>

| Interface | Implementation | Core Methods | Traces To |
| :--- | :--- | :--- | :--- |
| **`IAuthRepository`** | `SqliteAuthRepository` | `createProfile()`, `getProfileByUsername()`, `verifyCredentials()` | `FR-01`–`FR-03`, `UC1` |
| **`IAcademicRepository`** | `SqliteAcademicRepository` | `getTerms()`, `saveTerm()`, `deleteTerm()`, `getCoursesByTerm()`, `saveCourse()`, `getAssessmentsByCourse()`, `getAssessmentsDueBetween(start, end)` | `FR-04`–`FR-14`, `FR-19`, `UC2`–`UC10`, `UC16`, `UC18` |
| **`INoteRepository`** | `HiveNoteRepository` | `getNotesByCourse()`, `searchNotes(query, courseId)`, `saveNote()`, `deleteNote()`, `deleteNotesByCourseId()` | `FR-15`–`FR-16`, `FR-20`, `UC11`–`UC13`, `UC17` |

</details>

### 3.2 Application & Platform Services (`lib/application/services/`)

<details>

| Service Component | Underlying Plugin / API | Core Responsibility | Traces To |
| :--- | :--- | :--- | :--- |
| **`ValidationService`** | Pure Dart Domain Rules | Enforces `endDate >= startDate` across all entities and inclusive `Course` containment within parent `AcademicTerm` dates. | `BR-03`, `FR-05`, `FR-09`, `FR-13` |
| **`NotificationService`** | `flutter_local_notifications` | Schedules local OS push alerts for course/assessment start and end dates; cancels pending alerts upon record deletion. | `BR-04`, `FR-18`, `UC10`, `UC14` |
| **`ShareService`** | `url_launcher` / `share_plus` | Formats a `StudyNote` title as email subject and body as message text, invoking the native OS share/email sheet. | `BR-05`, `FR-17`, `UC15` |
| **`CrossStoreCoordinator`** | `sqflite` + `hive_flutter` + `crypto` | Executes cascading course deletions (`UC7`), startup orphan note purges, and SHA-256 checksummed backup/restore archives (`UC20`–`UC21`). | `BR-07`, `FR-11`, `FR-22`, `NFR-03` |

</details>

---

## 4. Local Data Storage Schemas

PaCIS splits local storage between **SQLite** (for normalized relational hierarchies and indexed range queries) and **Hive** (for rapid unstructured key-value notes) inside the OS-protected application documents directory (`getApplicationDocumentsDirectory()`). Full DDL definitions and security pragmas are maintained in [Relational Schema & Security (`PACIS-DB-001`)](https://github.com).

### 4.1 SQLite Relational Tables (`pacis_academic.db`)

SQLite connections execute `PRAGMA foreign_keys = ON;` during `onConfigure` to enforce parent-child referential integrity at the storage engine level.

<details>

| Table Name | Primary Key | Foreign Keys & Referential Actions | Key Indexes & Constraints |
| :--- | :--- | :--- | :--- |
| **`user_profiles`** | `id` (`INTEGER`) | None (Single-actor device profile) | `UNIQUE` index on `username`; `CHECK(length(trim(...)) > 0)`; salted `password_hash`. |
| **`academic_terms`** | `id` (`INTEGER`) | None (Root academic container) | `idx_academic_terms_start_date`; `CHECK(date(end_date) >= date(start_date))`. |
| **`courses`** | `id` (`INTEGER`) | `term_id` → `academic_terms(id)` **`ON DELETE RESTRICT`** | `idx_courses_term_id`, `idx_courses_start_date`; `CHECK` on `CourseStatus` enum. |
| **`assessments`** | `id` (`INTEGER`) | `course_id` → `courses(id)` **`ON DELETE CASCADE`** | `idx_assessments_course_id`, `idx_assessments_end_date` (sub-100ms 7d/30d filters); `CHECK` on `AssessmentType`. |

</details>

### 4.2 Hive NoSQL Box Schema (`study_notes.hive`)

Unstructured lecture notes are stored in a typed Hive box using a custom `TypeAdapter` (`StudyNoteAdapter`) to guarantee zero-latency reads and writes (`NFR-02`).

<details>

| Field / Key | Dart / Hive Type | Index / Constraint | Description |
| :--- | :--- | :--- | :--- |
| **Box Key (`id`)** | `String` (UUID v4) | Primary Box Key | Unique identifier used for O(1) lookup, update, and deletion (`UC11`–`UC13`). |
| **`courseId`** | `int` (`@HiveField(1)`) | Logical Foreign Key | Links the note to `courses.id` in SQLite; purged by `CrossStoreCoordinator` on course delete (`UC7`). |
| **`title`** | `String` (`@HiveField(2)`) | Required, non-empty | Note headline used in keyword search (`UC17`) and email export subject (`UC15`). |
| **`body`** | `String?` (`@HiveField(3)`) | Optional / Nullable | Free-form lecture text or study checklist exported as email body (`UC15`). |
| **`updatedAt`** | `DateTime` (`@HiveField(4)`) | ISO-8601 UTC | Tracks creation or last modification timestamp for chronological display. |


</details>

---

## 5. Cross-Store Transactions, Backup Format & Native OS Bridges

Because SQLite and Hive operate as independent local storage engines, `CrossStoreCoordinator` governs all multi-store operations to enforce zero-orphan integrity (`NFR-03`) and atomic data portability (`BR-07`, `FR-21 - FR-22`).

### 5.1 Multi-Store Synchronization & Recovery Protocols

* **Cascading Course Deletion (`UC7` / `FR-11`):**
  1. Executes `DELETE FROM courses WHERE id = ?` in SQLite, automatically cascading to child `assessments` via `ON DELETE CASCADE`.
  2. Cancels pending local OS notifications associated with the deleted course and its assessments.
  3. Queries the Hive `study_notes` box for all keys where `courseId == deletedId` and deletes them in a batch (`deleteAll`).
* **Startup Orphan Reconciliation (`RSK-01`):**
  * During `main.dart` initialization, the coordinator loads the active set of `courses.id` values from SQLite and removes any dangling Hive `StudyNote` records whose `courseId` no longer exists (guarding against mid-delete app termination).

### 5.2 Portable Backup Archive Specification (`UC20`–`UC21`)

Exported backup files (`pacis_backup_YYYYMMDD_HHMMSS.json`) serialize both storage engines into a self-contained, human-readable JSON envelope protected by an integrity digest:

<details>

```json
{
  "metadata": {
    "app": "PaCIS",
    "schemaVersion": 1,
    "exportedAt": "2026-12-12T20:30:00Z",
    "sha256Checksum": "<hex-digest-of-payload-object>"
  },
  "payload": {
    "sqlite": {
      "user_profiles": [],
      "academic_terms": [],
      "courses": [],
      "assessments": []
    },
    "hive": {
      "study_notes": []
    }
  }
}
```

</details>

* **Restore Validation & Rollback (`UC20`):** Before modifying local storage, `CrossStoreCoordinator` verifies `schemaVersion` compatibility and recomputes the SHA-256 digest of `payload`. If valid, SQLite tables are replaced inside an atomic `db.transaction(...)` block before clearing and repopulating the Hive `study_notes` box.

### 5.3 Native OS Platform Integration Contracts

<details>

| OS Capability | Flutter Package / Mechanism | Offline Behavior & Fallback Handling |
| :--- | :--- | :--- |
| **Deadline Reminders (`UC14`)** | `flutter_local_notifications` | Schedules exact local timezone alarms on device OS; prompts user with deep-link to system settings if notification permissions are denied. |
| **Date Selection (`UC2`–`UC9`)** | Material `showDatePicker()` | Uses native Android/iOS calendar modals constrained to valid parent term date bounds where applicable. |
| **Peer Note Sharing (`UC15`)** | `url_launcher` (`mailto:`) / `share_plus` | Pre-populates subject (`note.title`) and body (`note.body`) in the native email client; catches missing-client exceptions gracefully. |
| **Backup File I/O (`UC20`–`UC21`)** | `file_picker` / `path_provider` | Reads and writes backup archives directly to local device storage (`Downloads` / app documents) with zero network access. |

</details>

---

## 6. Extensibility & Future Interfaces

Although MVP v1.0 operates strictly as a single-user offline application (`PACIS-CHARTER-001` §3.2), the layered repository and service abstractions establish clean extension seams for future roadmap phases without requiring changes to core SQLite or Hive schemas.

### 6.1 Role-Based Access Control (RBAC) Seam
* **Current State (v1.0):** Single local `UserProfile` row (`id = 1`) representing the Student actor.
* **Extension Seam:** Introducing a `role` column (`student`, `faculty`, `admin`) on `user_profiles` and wrapping `IAcademicRepository` in a policy decorator (`AuthorizedAcademicRepository`) allows multi-role permissions (e.g., read-only advisor views or administrative term locks) without modifying UI widgets or database drivers.

### 6.2 On-Device Generative AI (GenAI) Assistant Hooks
* **Current State (v1.0):** Manual note entry (`UC11`–`UC12`) and keyword search (`UC17`).
* **Extension Seam:** Because `INoteRepository` and `IAcademicRepository` expose clean, typed domain entities (`StudyNote`, `Course`, `Assessment`), an offline small language model (SLM) service (`IStudyAssistantService`) can be injected into the Application layer to generate flashcards, summarize lecture notes, or suggest study schedules 100% locally on-device—preserving the zero-network privacy guarantee (`NFR-01`).

---

[← Back to Architecture Diagram](Architecture-Diagram) <br> 
[← Back to Wiki Home](https://github.com/HeinoPortfolio/Pachaug-College-Information-System/wiki) <br>
[← Back to Code Repository](https://github.com/HeinoPortfolio/PaCIS-code)



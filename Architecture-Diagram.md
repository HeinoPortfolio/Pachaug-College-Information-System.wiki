<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

# System Architecture Diagram: PaCIS

**Document ID:** PACIS-ARCH-001  
**Version:** 1.0  
**Effective Date:** December 12, 2026  
**Status:** Phase 06 – Architecture & Design  
**Author:** Matthew Heino  
**Upstream Inputs:** [Project Charter(`PACIS-CHARTER-001`)](Project-Charter) | [Software Requirements Specification (SRS) (`PACIS-SRS-001`)](Software-Requirements-Specification) | [Domain Model(`PACIS-DOM-001`)](Domain-Model) | [Relational Schema (`PACIS-DB-001`)](Relational-Schema)  
**Downstream Documents:** [System Architecture & Data Design(`PACIS-SDD-001`)](System-Architecture-and-Data-Design) | [Test Plan and Traceability Matrix ('PACIS-QA-001`)](Test-Plan-and-Traceability-Matrix)  

---

## 1. Architectural Overview

PaCIS runs as an offline-first mobile app inside a private device sandbox with zero network permissions. It separates presentation, state, domain rules, and data access to guarantee cold starts under 1.5 seconds and automated testability.

### Core Architectural Principles
* **Unidirectional Layer Isolation:** UI screens talk only to state controllers and never call local databases directly.
* **Polyglot Local Storage:** Structured academic hierarchies live in SQLite, while free-form notes reside in a Hive key-value box.
* **Cross-Store Integrity:** A repository coordinator syncs deletes and backups across both storage engines to eliminate orphaned records.
* **Native OS Bridges:** Alerts, date pickers, email sharing, and file exports run through local device APIs without cloud backends.


---

## 2. Layered System Diagram

<details>

```mermaid
flowchart TB
    Student(["Student Actor<br/>Offline Mobile User"])

    subgraph Sandbox ["Device OS Sandbox (100% Offline • Zero Network)"]
        direction TB

        subgraph Presentation ["1. Presentation Layer (Flutter Widgets)"]
            direction LR
            UI_Auth["Local Login"]
            UI_Dash["Dashboard & Drawer"]
            UI_Academics["Terms, Courses & Assessments"]
            UI_Notes["Notes & Search"]
            UI_Backup["Backup & Restore"]
        end

        subgraph StateMgmt ["2. Reactive State Layer"]
            State_Providers["State Providers & Controllers"]
        end

        subgraph DomainLayer ["3. Domain & Validation Layer"]
            direction LR
            Dom_Models["Entities & Enums<br/>Profile • Term • Course • Assessment • Note"]
            Dom_Rules["Invariants & Validators<br/>Date Bounds • Salted Hash • Filters"]
        end

        subgraph DataAccess ["4. Repository & Coordination Layer"]
            direction LR
            Repo_Auth["Auth Repository"]
            Repo_Academic["Academic Repository"]
            Repo_Notes["Note Repository"]
            Repo_Coord["Cross-Store Coordinator<br/>Cascade Purge • Startup Sync • Checksum"]
        end

        subgraph Persistence ["5. Dual-Engine Local Storage"]
            direction LR
            SQLite[("SQLite Engine<br/>Foreign Keys ON<br/>Profiles • Terms • Courses • Assessments")]
            Hive[("Hive Key-Value Box<br/>Typed Adapters<br/>Course-Linked Study Notes")]
        end

        subgraph NativeOS ["6. Native OS Integrations"]
            direction LR
            OS_Notif["Local Notifications"]
            OS_Picker["Native Date Pickers"]
            OS_Share["Native Email Share"]
            OS_Files["Local File Picker & FS"]
        end
    end

    Student <--> Presentation
    Presentation <--> StateMgmt
    StateMgmt <--> DomainLayer
    DomainLayer <--> DataAccess

    Repo_Auth --> SQLite
    Repo_Academic --> SQLite
    Repo_Notes --> Hive
    Repo_Coord <--> SQLite
    Repo_Coord <--> Hive

    Presentation --> OS_Picker
    StateMgmt --> OS_Notif
    StateMgmt --> OS_Share
    Repo_Coord <--> OS_Files
```

</details>

---

## 3. Layer Responsibilities

<details>

| Layer | Core Responsibility | Architectural Rules & Constraints |
| :--- | :--- | :--- |
| **1. Presentation Layer** | Renders Flutter UI screens, navigation drawer (`≡`), and contextual help dialogs (`?`). | Contains zero direct `sqflite` or `hive` calls (`NFR-04`); delegates all actions to state providers. |
| **2. Reactive State Layer** | Manages screen state, triggers OS notifications/email intents, and handles async updates. | Decoupled from persistence details so UI updates reactively without blocking the main thread. |
| **3. Domain & Validation Layer** | Defines core models (`UserProfile`, `AcademicTerm`, `Course`, `Assessment`, `StudyNote`) and enforces invariants. | Validates date boundaries (`Term` → `Course` → `Assessment`), salted password hashes, and snapshot filters. |
| **4. Repository & Coordination Layer** | Abstracts storage behind interfaces (`IAuthRepository`, `IAcademicRepository`, `INoteRepository`) and coordinates cross-store operations. | Enables mock/in-memory unit testing (`NFR-05`), cascading course purges (`UC7`), startup reconciliation, and SHA-256 checksums. |
| **5. Dual-Engine Local Storage** | Persists structured relational tables in SQLite (`PRAGMA foreign_keys = ON`) and unstructured notes in a Hive box. | Resides strictly inside `getApplicationDocumentsDirectory()` within the private OS app sandbox. |
| **6. Native OS Integrations** | Bridges local device capabilities (`flutter_local_notifications`, native date pickers, `url_launcher`/`share_plus`, file picker). | Operates 100% offline with zero network permissions (`NFR-01`) or external cloud dependencies. |

</details>

---

## 4. Cross-Store Cascading Course Deletion (`UC7` / `FR-11`)

Deleting a course triggers relational cascading deletes in SQLite while coordinating a matching purge of study notes in Hive so zero orphaned records remain (`NFR-03`).

<details>

```mermaid
sequenceDiagram
    autonumber
    actor Student as Student (Leo)
    participant UI as Course Screen (UI)
    participant State as State Provider
    participant Coord as Cross-Store Coordinator
    participant SQLite as SQLite Engine
    participant Hive as Hive Box (study_notes)
    participant OS as Native OS Notifications

    Student->>UI: Tap Options (⋮) → Delete Course
    UI->>State: deleteCourse(courseId)
    State->>Coord: executeCascadingDelete(courseId)

    activate Coord
    Coord->>SQLite: DELETE FROM courses WHERE id = ?
    activate SQLite
    Note over SQLite: PRAGMA foreign_keys = ON<br/>Cascades DELETE to child assessments
    SQLite-->>Coord: Course & Assessments deleted
    deactivate SQLite

    Coord->>OS: cancelNotificationsForCourse(courseId)
    OS-->>Coord: Pending alerts cleared

    Coord->>Hive: queryKeysWhere(note.courseId == courseId)
    activate Hive
    Hive-->>Coord: matchingNoteKeys[]
    
    alt Hive Purge Succeeds
        Coord->>Hive: deleteAll(matchingNoteKeys)
        Hive-->>Coord: Notes purged (0 orphans)
    else Hive Write Interrupted (RSK-01)
        Coord->>Coord: Log pending purge ID for startup reconciliation
    end
    deactivate Hive

    Coord-->>State: DeleteResult.success
    deactivate Coord

    State-->>UI: Refresh course list & show confirmation
    UI-->>Student: Display updated screen
```

</details>


---

## 5. Atomic Backup Export & Restore (`UC20`–`UC21` / `BR-07`)

Because PaCIS stores data across two local engines with zero cloud sync, the Cross-Store Coordinator packages SQLite tables and Hive notes into a single SHA-256 checksummed archive and restores them inside a rollback-safe transaction.

<details>

```mermaid
sequenceDiagram
    autonumber
    actor Student as Student (Leo)
    participant UI as Backup & Data Screen
    participant State as State Provider
    participant Coord as Cross-Store Coordinator
    participant SQLite as SQLite Engine
    participant Hive as Hive Box (study_notes)
    participant FileSys as Native OS File Picker / FS

    rect rgb(30, 41, 59)
        Note over Student,FileSys: Flow A: Export Local Backup (UC21)
        Student->>UI: Tap "Export Local Backup"
        UI->>State: exportBackup()
        State->>Coord: createBackupSnapshot()
        activate Coord
        Coord->>SQLite: Read user_profiles, terms, courses, assessments
        SQLite-->>Coord: Relational payload
        Coord->>Hive: Read all study_notes entries
        Hive-->>Coord: NoSQL payload
        Coord->>Coord: Bundle JSON + schemaVersion + SHA-256 checksum
        Coord->>FileSys: Save timestamped .json backup (pacis_backup_*.json)
        FileSys-->>Coord: File saved path
        Coord-->>State: ExportSuccess(filePath)
        deactivate Coord
        State-->>UI: Show export confirmation & path
    end

    rect rgb(23, 37, 84)
        Note over Student,FileSys: Flow B: Restore from Backup (UC20)
        Student->>UI: Tap "Restore from Backup"
        UI->>FileSys: Open Native File Picker
        FileSys-->>UI: Selected backup file
        UI->>State: restoreBackup(file)
        State->>Coord: validateAndRestore(file)
        activate Coord
        Coord->>Coord: Verify schemaVersion & SHA-256 checksum

        alt Checksum Invalid or Corrupted
            Coord-->>State: RestoreError("Corrupted archive")
            State-->>UI: Abort & show error (existing data untouched)
        else Checksum Valid
            Coord->>SQLite: BEGIN TRANSACTION → Replace tables → COMMIT
            SQLite-->>Coord: Relational state restored
            Coord->>Hive: Clear box & write restored study_notes
            Hive-->>Coord: Notes restored
            Coord-->>State: RestoreSuccess
            State-->>UI: Refresh app state & confirm restore
        end
        deactivate Coord
    end
```

</details>

---

## 6. Local Authentication & Sub-100ms Deadline Filtering (`UC1` & `UC16`)

Both offline profile authentication and indexed weekly/monthly deadline snapshots execute entirely inside the local device sandbox with zero network handshakes (`NFR-01`, `NFR-02`).

<details>

```mermaid
sequenceDiagram
    autonumber
    actor Student as Student (Leo)
    participant UI as App UI (Login / Search)
    participant State as State Provider
    participant Domain as Domain & Crypto Rules
    participant Repo as Auth / Academic Repo
    participant SQLite as SQLite Engine

    rect rgb(30, 41, 59)
        Note over Student,SQLite: Flow A: Offline Salted-Hash Login (UC1 / FR-01)
        Student->>UI: Enter username & password → Tap Login
        UI->>State: authenticate(username, password)
        State->>Repo: getUserByUsername(username)
        Repo->>SQLite: SELECT * FROM user_profiles WHERE username = ?
        SQLite-->>Repo: UserProfile record (salt + password_hash)
        Repo-->>State: UserProfile
        State->>Domain: verifyPassword(inputPassword, storedHash)
        
        alt Hash Matches
            Domain-->>State: Valid (true)
            State-->>UI: Navigate to Main Dashboard
        else Blank or Invalid Credentials (FR-02)
            Domain-->>State: Invalid (false)
            State-->>UI: Block navigation & show transient error
        end
    end

    rect rgb(23, 37, 84)
        Note over Student,SQLite: Flow B: Weekly / Monthly Deadline Snapshot (UC16 / FR-19)
        Student->>UI: Select "Weekly (7d)" or "Monthly (30d)" Filter
        UI->>State: filterAssessments(windowDays)
        State->>Domain: computeDateWindow(now, windowDays)
        Domain-->>State: [startDate, endDate] (ISO-8601)
        State->>Repo: getAssessmentsDueBetween(startDate, endDate)
        Repo->>SQLite: SELECT * FROM assessments<br/>WHERE end_date BETWEEN ? AND ?<br/>ORDER BY end_date ASC
        Note over SQLite: Uses idx_assessments_end_date<br/>Executes in ≤ 100ms (NFR-02)
        SQLite-->>Repo: Sorted Assessment list
        Repo-->>State: List<Assessment>
        State-->>UI: Render chronological deadline cards
    end
```

</details>

---

[← Back to Wiki Home](https://github.com/HeinoPortfolio/Pachaug-College-Information-System/wiki) <br>
[← Back to Code Repository](https://github.com/HeinoPortfolio/PaCIS-code)





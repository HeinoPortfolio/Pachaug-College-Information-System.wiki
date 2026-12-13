<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

# System Architecture Diagram: PaCIS

**Document ID:** PACIS-ARCH-001  
**Version:** 1.0  
**Effective Date:** December 12, 2026  
**Status:** Phase 06 – Architecture & Design  
**Author:** Matthew Heino  
**Upstream Inputs:** Project Charter | SRS | Domain Model | Relational Schema  
**Downstream Documents:** System Architecture & Data Design | Test Plan  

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

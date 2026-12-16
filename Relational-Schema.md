<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">


# Relational Schema & Security: Pachaug College Information System (PaCIS)

**Document ID:** PACIS-DB-001  
**Version:** 1.0  
**Effective Date:** December 9, 2026  
**Status:** Phase 06 – Architecture & Design  
**Author / Data Architect:** Matthew Heino  
**Upstream Inputs:** [Domain Model (`PACIS-DOM-001`)](Domain-Model) | [Software Requirements Specification (`PACIS-SRS-001`)](Software-Requirements-Specification) | [Use Case Catalog (`PACIS-UC-001`)](Use-Case-Catalog)  
**Downstream Documents:** [System Architecture & Data Design (`PACIS-SDD-001`)](System-Architecture-and-Data-Design) |[Test Plan & Traceability Matrix (`PACIS-QA-001`)](Test-Plan-and-Traceability-Matrix)

---

## 1. Purpose & Persistence Architecture Overview

This document defines the normalized **SQLite** relational database schema, integrity constraints, indexing strategy, and local security controls for **PaCIS v1.0**.

In accordance with the dual-engine persistence boundary established in `PACIS-CHARTER-001` and `PACIS-DOM-001`: <br>
🔵 **SQLite (`sqflite`):** Stores structured, hierarchical academic records (`user_profiles`, `academic_terms`, `courses`, and `assessments`) requiring strict relational foreign keys and indexed date/keyword queries. <br>
🔵 **Hive (`hive_flutter`):** Stores unstructured `StudyNote` objects separately as key-value entries logically linked via `courseId` (detailed in Section 5).

---

## 2. Database Configuration & Engine Conventions

### 2.1 SQLite Connection & Pragmas
Because SQLite disables foreign-key enforcement by default on new connections, the `onConfigure` callback in `sqflite` **must** execute the following pragma prior to running queries or migrations:

```sql
PRAGMA foreign_keys = ON;
```

### 2.2 Schema Naming & Data Type Conventions
🔵  **Table & Column Naming:** `snake_case` plural table names (`user_profiles`, `academic_terms`, `courses`, `assessments`) and `snake_case` column names. <br>
🔵  **Primary Keys:** `INTEGER PRIMARY KEY AUTOINCREMENT` for guaranteed unique surrogate IDs. <br>
🔵  **Timestamps & Dates:** Stored as **ISO-8601 UTC strings** (`TEXT`, e.g., `YYYY-MM-DD` for academic dates and `YYYY-MM-DDTHH:MM:SSZ` for audit timestamps) to support deterministic lexicographical sorting and native SQLite `date()` comparisons. <br>
🔵  **Enumerations:** Stored as constrained `TEXT` values validated via `CHECK` constraints to preserve human readability during backup exports (`UC21`). <br>


-------

## 3. Relational Table Specifications

### 3.1 `user_profiles` (Local Student Identity)
Stores the device owner's local authentication credentials and profile initialization metadata (`BR-01`, `FR-01`–`FR-03`, `UC1`). Because PaCIS operates as a single-actor, offline-first system, this table enforces non-empty username and salted password hash constraints with zero network dependency.

#### Column & Constraint Matrix

<details>

| Column Name | SQLite Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` | Unique surrogate identifier for the local student profile. |
| `username` | `TEXT` | `NOT NULL UNIQUE CHECK(length(trim(username)) > 0)` | Required, non-empty local login username. |
| `password_hash` | `TEXT` | `NOT NULL CHECK(length(trim(password_hash)) > 0)` | Salted cryptographic hash of the student's password (never stored in plaintext). |
| `created_at` | `TEXT` | `NOT NULL` | ISO-8601 UTC timestamp recording when the local profile was created. |

</details>

#### DDL Statement

<details>

```sql
CREATE TABLE user_profiles (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT NOT NULL UNIQUE CHECK(length(trim(username)) > 0),
    password_hash TEXT NOT NULL CHECK(length(trim(password_hash)) > 0),
    created_at TEXT NOT NULL
);
```

</details>

#### Design & Integrity Notes
🔵  **Whitespace Guardrail (`FR-02`):** The `CHECK(length(trim(...)) > 0)` constraint reinforces UI/repository validation at the database level so blank or whitespace-only usernames and hashes cannot be persisted. <br>
🔵  **Implicit Unique Index:** SQLite automatically generates a unique B-tree index on `username` via the `UNIQUE` constraint, ensuring sub-millisecond credential lookups during `UC1`.

------

### 3.2 `academic_terms` (Top-Level Academic Timeframes)
Represents bounded academic terms (e.g., *Fall 2026*, *Spring 2027*) that serve as the root organizational container for courses (`BR-02`, `BR-03`, `FR-04`–`FR-07`, `UC2`–`UC4`).

#### Column & Constraint Matrix

<details>

| Column Name | SQLite Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` | Unique surrogate identifier for the academic term. |
| `title` | `TEXT` | `NOT NULL CHECK(length(trim(title)) > 0)` | Required, non-empty term display title (e.g., `Fall 2026`). |
| `start_date` | `TEXT` | `NOT NULL` | Inclusive term start date stored as ISO-8601 date string (`YYYY-MM-DD`). |
| `end_date` | `TEXT` | `NOT NULL` | Inclusive term end date stored as ISO-8601 date string (`YYYY-MM-DD`). |

</details>

#### Table-Level Constraints & Indexes
🔵  **Chronology Guardrail (`FR-05` / `BR-03`):** `CHECK(date(end_date) >= date(start_date))` enforces at the storage layer that a term's end date can never precede its start date. <br>
🔵  **Chronological Query Index:** `idx_academic_terms_start_date` optimizes sorting terms chronologically on the Terms Screen (`UC2`, `UC3`).

#### DDL Statement

<details>

```sql
CREATE TABLE academic_terms (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL CHECK(length(trim(title)) > 0),
    start_date TEXT NOT NULL,
    end_date TEXT NOT NULL,
    CHECK (date(end_date) >= date(start_date))
);

CREATE INDEX idx_academic_terms_start_date ON academic_terms (start_date);
```

</details>

#### Design & Integrity Notes
🔵  **Protected Deletion (`FR-07` / `UC4`):** Deletion protection when child courses exist is enforced via `ON DELETE RESTRICT` on the `courses.term_id` foreign key (defined in Section 3.3), preventing accidental deletion of an entire semester's coursework. <br>
🔵  **Single-User Simplicity:** Per your `Domain Model` (`PACIS-DOM-001`) and `BRD` (`Section 4`), PaCIS is a single-actor device workspace, so `academic_terms` does not require a `user_id` foreign key. <br>



### 3.3 `courses` (Enrolled Instructional Units)
Represents individual courses assigned to a parent `academic_terms` record (`BR-02`, `BR-03`, `FR-08`–`FR-11`, `UC5`–`UC7`, `UC18`). Acts as the relational hub connecting parent terms to child `assessments` in SQLite and `StudyNote` records in Hive.

#### Column & Constraint Matrix

<details> 

| Column Name | SQLite Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` | Unique surrogate identifier for the course. |
| `term_id` | `INTEGER` | `NOT NULL`, `FOREIGN KEY` → `academic_terms(id) ON DELETE RESTRICT` | Required parent academic term identifier; blocks deleting a term that still contains courses (`FR-07`). |
| `title` | `TEXT` | `NOT NULL CHECK(length(trim(title)) > 0)` | Required, non-empty course title. |
| `start_date` | `TEXT` | `NOT NULL` | Inclusive course start date (`YYYY-MM-DD`). |
| `end_date` | `TEXT` | `NOT NULL` | Inclusive course end date (`YYYY-MM-DD`). |
| `status` | `TEXT` | `NOT NULL CHECK(status IN ('inProgress', 'completed', 'dropped', 'planToTake'))` | Enrollment state matching the `CourseStatus` enum in `PACIS-DOM-001`. |
| `instructor_name` | `TEXT` | `NOT NULL CHECK(length(trim(instructor_name)) > 0)` | Required instructor full name (`FR-08`, `UC5`). |
| `instructor_phone` | `TEXT` | `NOT NULL CHECK(length(trim(instructor_phone)) > 0)` | Required instructor contact phone number (`UC5`). |
| `instructor_email` | `TEXT` | `NOT NULL CHECK(length(trim(instructor_email)) > 0)` | Required instructor contact email address (`UC5`). |

</details>

#### Table-Level Constraints & Indexes

🔵  **Intra-Row Chronology Guardrail (`FR-09` / `BR-03`):** `CHECK(date(end_date) >= date(start_date))` ensures a course's end date never precedes its start date. <br>
🔵  **Cross-Table Date Boundary Enforcement (`FR-09`):** Because standard SQLite `CHECK` constraints cannot reference columns in another table (`academic_terms.start_date` / `end_date`), inclusive containment within the parent term's dates (`course.start_date >= term.start_date` and `course.end_date <= term.end_date`) is enforced in the **Repository / Domain validation layer** prior to `INSERT` or `UPDATE` (with optional `BEFORE INSERT` / `BEFORE UPDATE` SQLite triggers if desired). <br>
🔵 **Foreign-Key Index (`idx_courses_term_id`):** SQLite does not automatically index foreign-key columns. Indexing `term_id` prevents full table scans when loading courses for a term (`UC3`, `UC5`) or checking `ON DELETE RESTRICT` during term deletion (`UC4`). <br>

#### DDL Statement

<details>

```sql
CREATE TABLE courses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    term_id INTEGER NOT NULL,
    title TEXT NOT NULL CHECK(length(trim(title)) > 0),
    start_date TEXT NOT NULL,
    end_date TEXT NOT NULL,
    status TEXT NOT NULL CHECK(status IN ('inProgress', 'completed', 'dropped', 'planToTake')),
    instructor_name TEXT NOT NULL CHECK(length(trim(instructor_name)) > 0),
    instructor_phone TEXT NOT NULL CHECK(length(trim(instructor_phone)) > 0),
    instructor_email TEXT NOT NULL CHECK(length(trim(instructor_email)) > 0),
    FOREIGN KEY (term_id) REFERENCES academic_terms(id) ON DELETE RESTRICT,
    CHECK(date(end_date) >= date(start_date))
);

CREATE INDEX idx_courses_term_id ON courses (term_id);
CREATE INDEX idx_courses_start_date ON courses (start_date);
```

</details>


#### Design & Integrity Notes
🔵  **Enum Alignment:** The `status` `CHECK` values (`inProgress`, `completed`, `dropped`, `planToTake`) match the exact Dart `CourseStatus` enumeration defined in `PACIS-DOM-001` and `UC5`. <br>
🔵  **Cross-Store Deletion Hook (`FR-11` / `UC7`):** Deleting a row from `courses` automatically cascades to child `assessments` in SQLite (Section 3.4) and triggers a coordinated repository cleanup of matching `courseId` entries in Hive (Section 5).

### 3.4 `assessments` (Graded Course Deliverables)
Represents graded academic milestones—such as objective exams, quizzes, or performance-based projects—assigned to a parent `courses` record (`BR-02`, `BR-03`, `FR-12`–`FR-14`, `FR-19`, `UC8`–`UC10`, `UC16`, `UC18`).

#### Column & Constraint Matrix

<details> 

| Column Name | SQLite Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` | Unique surrogate identifier for the assessment. |
| `course_id` | `INTEGER` | `NOT NULL`, `FOREIGN KEY` → `courses(id) ON DELETE CASCADE` | Required parent course identifier; automatically cascades deletion when the parent course is deleted (`FR-11`, `NFR-03`). |
| `title` | `TEXT` | `NOT NULL CHECK(length(trim(title)) > 0)` | Required, non-empty assessment title (e.g., *Midterm Exam*). |
| `start_date` | `TEXT` | `NOT NULL` | Assessment start or release date (`YYYY-MM-DD`). |
| `end_date` | `TEXT` | `NOT NULL` | Assessment due or exam date (`YYYY-MM-DD`). |
| `type` | `TEXT` | `NOT NULL CHECK(type IN ('objective', 'performance'))` | Evaluation category matching the `AssessmentType` enum in `PACIS-DOM-001`. |

</details>

#### Table-Level Constraints & Indexes
🔵  **Chronology Guardrail (`FR-13` / `BR-03`):** `CHECK(date(end_date) >= date(start_date))` enforces at the database layer that an assessment's due/end date never precedes its start date. <br>
🔵 **Cross-Table Date Boundary Enforcement (`FR-13`):** Because standard SQLite `CHECK` constraints cannot reference columns in another table, inclusive containment within the parent course's dates (`assessment.start_date >= course.start_date` and `assessment.end_date <= course.end_date`) is enforced in the **Repository / Domain validation layer** prior to `INSERT` or `UPDATE`.
🔵  **Foreign-Key Index (`idx_assessments_course_id`):** Accelerates loading all assessments for a specific course (`UC6`, `UC16` course filter) and speeds up `ON DELETE CASCADE` lookups when a course is removed (`UC7`). <br>
🔵  **Deadline Snapshot Index (`idx_assessments_end_date`):** Optimizes chronological range queries for the **Weekly (7-day)** and **Monthly (30-day)** deadline filters (`FR-19`, `UC16`), ensuring query execution remains well below the `≤ 100ms` latency requirement (`NFR-02`).

#### DDL Statement

<details>

```sql
CREATE TABLE assessments (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    course_id INTEGER NOT NULL,
    title TEXT NOT NULL CHECK(length(trim(title)) > 0),
    start_date TEXT NOT NULL,
    end_date TEXT NOT NULL,
    type TEXT NOT NULL CHECK(type IN ('objective', 'performance')),
    FOREIGN KEY (course_id) REFERENCES courses(id) ON DELETE CASCADE,
    CHECK(date(end_date) >= date(start_date))
);

CREATE INDEX idx_assessments_course_id ON assessments (course_id);
CREATE INDEX idx_assessments_end_date ON assessments (end_date);
```

</details>

#### Design & Integrity Notes
🔵  **Cascading Referential Integrity (`FR-11` / `NFR-03`):** Setting `ON DELETE CASCADE` on `course_id` ensures that deleting a course in `UC7` atomically removes all child assessments in SQLite without leaving orphaned rows. <br>
🔵  **Enum Alignment:** The `type` `CHECK` values (`objective`, `performance`) match the exact Dart `AssessmentType` enumeration defined in `PACIS-DOM-001` and `UC8`.


---

## 4. Relational Entity-Relationship Diagram (ERD)

The Mermaid ERD below illustrates the physical SQLite schema alongside its logical bridge to the Hive `study_notes` box:

<details> 

```mermaid
erDiagram
    user_profiles {
        INTEGER id PK
        TEXT username UK "NOT NULL"
        TEXT password_hash "NOT NULL"
        TEXT created_at "NOT NULL (ISO-8601)"
    }

    academic_terms {
        INTEGER id PK
        TEXT title "NOT NULL"
        TEXT start_date "NOT NULL (YYYY-MM-DD)"
        TEXT end_date "NOT NULL (YYYY-MM-DD)"
    }

    courses {
        INTEGER id PK
        INTEGER term_id FK "ON DELETE RESTRICT"
        TEXT title "NOT NULL"
        TEXT start_date "NOT NULL (YYYY-MM-DD)"
        TEXT end_date "NOT NULL (YYYY-MM-DD)"
        TEXT status "CHECK enum"
        TEXT instructor_name "NOT NULL"
        TEXT instructor_phone "NOT NULL"
        TEXT instructor_email "NOT NULL"
    }

    assessments {
        INTEGER id PK
        INTEGER course_id FK "ON DELETE CASCADE"
        TEXT title "NOT NULL"
        TEXT start_date "NOT NULL (YYYY-MM-DD)"
        TEXT end_date "NOT NULL (YYYY-MM-DD)"
        TEXT type "CHECK enum"
    }

    study_notes_hive["study_notes (Hive Box)"] {
        TEXT id PK "UUID / Hive Key"
        INTEGER courseId FK "Logical FK -> courses.id"
        TEXT title "NOT NULL"
        TEXT body "Nullable"
        TEXT updatedAt "ISO-8601"
    }

    academic_terms ||--o{ courses : "contains (RESTRICT)"
    courses ||--o{ assessments : "evaluates (CASCADE)"
    courses ||..o{ study_notes_hive : "links logically (Repository Purge)"
```

</details>

---

## 5. Persistence Boundary (SQLite ↔ Hive)

Because Hive is an independent NoSQL key-value engine (`PACIS-CHARTER-001` §5.2), SQLite cannot enforce native foreign keys on `StudyNote` records. Referential integrity across both engines is guaranteed at the **Repository Boundary**:

<details>

| Operation | SQLite Action | Coordinated Hive Action | Requirement / Risk Trace |
| :--- | :--- | :--- | :--- |
| **Create Note (`UC11`)** | Verify `courses.id` exists prior to write. | Insert `StudyNote` with matching integer `courseId`. | `FR-15`, `NFR-03` |
| **Delete Course (`UC7`)** | `DELETE FROM courses WHERE id = ?` (cascades to `assessments`). | Query `study_notes` box where `courseId == deletedId` and delete all matching keys. | `FR-11`, `NFR-03`, `RSK-01` |
| **Startup Reconciliation** | Load active `courses.id` set. | Purge any dangling notes whose `courseId` is absent from SQLite (guards against mid-delete crashes). | `NFR-03`, `UC7` (5a) |
| **Backup & Restore (`UC20 – UC21`)** | Export/import tables inside a single SQLite transaction. | Serialize/restore `study_notes` box alongside SQLite payload with schema version & SHA-256 checksum validation. | `BR-07`, `FR-21`, `FR-22`, `RSK-02` |


</details>

---

## 6. Local Security & Data Protection Controls

In accordance with `BR-01`, `FR-01`–`FR-03`, and `NFR-01`, PaCIS enforces defense-in-depth security within the local mobile application sandbox:

1. **Cryptographic Password Hashing (`FR-01`):** Passwords entered during local profile setup (`UC1`) are never stored in plaintext. The authentication repository applies a salted cryptographic hash (e.g., PBKDF2 / SHA-256 with per-user random salt) before writing `password_hash` to `user_profiles`.
2. **Parameterized Queries Only:** All SQLite reads, inserts, updates, and keyword searches (`UC16`) use bound parameter placeholders (`whereArgs: [...]`) in `sqflite`, eliminating SQL injection risks from user-entered titles or search strings.
3. **OS Sandbox Isolation:** Both the SQLite `.db` file and Hive `.hive` box files reside inside the OS-protected application private documents directory (`getApplicationDocumentsDirectory()`), preventing unauthorized access by other apps on non-rooted/non-jailbroken devices.
4. **Zero Network Exposure (`NFR-01`):** The application requires zero network permissions for core database operations, eliminating remote attack surfaces, MITM interception, and external telemetry leaks.
5. **Backup Integrity Verification (`UC20`–`UC21`):** Exported backup archives embed a `schemaVersion` header and cryptographic checksum so corrupted or tampered files are rejected prior to overwriting local storage.

---



[← Back to Wiki Home](https://github.com/HeinoPortfolio/Pachaug-College-Information-System/wiki) <br>
[← Back to Code Repository](https://github.com/HeinoPortfolio/PaCIS-code)



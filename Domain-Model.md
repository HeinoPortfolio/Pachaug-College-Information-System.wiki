<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">


# Domain Model: Pachaug College Information System (PaCIS)

**Document ID:** PACIS-DOM-001  
**Version:** 1.0  
**Status:** Phase 06 – Architecture & Design  
**Author / Solutions Architect:** Matthew Heino  
**Upstream Inputs:** [Business Requirements Document (PACIS-BRD-001)](Business-Requirements) | [Software Requirements Specification (PACIS-SRS-001)](Software-Requirements-Specification) | [Use Case Catalog (PACIS-UC-001)](Use-Case-Catalog)  
**Downstream Documents:** [System Architecture & Data Design (PACIS-SDD-001)](System-Architecture-and-Data-Design) | [Relational Schema & Security (PACIS-DB-001)](Relational-Schema)  

---

## 1. Purpose & Conceptual Overview

The PaCIS Domain Model establishes a shared, technology-agnostic understanding of the academic scheduling domain. Rather than exposing underlying storage mechanics, it defines the core business concepts, hierarchical ownership rules, and temporal invariants that govern how a student organizes their academic workload entirely offline.

At its core, the domain centers on a single autonomous actor—the **Student**—who structures their academic life through a strict top-down document hierarchy. Every piece of academic information exists within a clear parent-child lifecycle, ensuring that schedules, deliverables, and study materials remain organized and traceable throughout an academic term.

---

## 2. Core Domain Concepts & Ownership Hierarchy

The academic domain is governed by four primary structural tiers and two cross-cutting operational concepts:

* **Local Student Identity:** Represents the single device owner. Access to the academic workspace is gated locally on the device without external identity providers, ensuring full privacy and offline autonomy.
* **Academic Timeframes (Terms):** Serves as the top-level temporal container for academic planning. An academic timeframe defines a bounded start and end window into which coursework is organized.
* **Instructional Units (Courses):** Represents individual classes enrolled within a specific academic timeframe. A course cannot exist independently; it is strictly owned by a single parent timeframe and acts as the central hub connecting scheduled deliverables and personal study materials.
* **Evaluative Assessments:** Represents graded milestones—such as objective exams or performance-based projects—assigned to a specific course. Deliverables inherit their academic context from their parent course and drive deadline tracking.
* **Unstructured Knowledge Artifacts (Study Notes):** Represents free-form lecture notes, study checklists, and review summaries authored by the student. Like deliverables, study notes are strictly scoped to a parent course and can be exported externally via native device sharing.
* **Proactive Reminders & Portability Snapshots:** Represents time-triggered local alerts attached to course or deliverable milestones, alongside self-contained archive snapshots used to safeguard or migrate the student's entire academic workspace across devices.

---

## 3. Domain Invariants & Lifecycle Rules

To preserve academic schedule integrity and prevent orphaned or contradictory records across the domain, the following business invariants are enforced at the domain boundary:

* **Strict Chronological Containment:** An academic timeframe's end date must never precede its start date. Furthermore, any course assigned to a timeframe must fall inclusively within that parent timeframe's start and end boundaries, and any deliverable must fall inclusively within its parent course's start and end boundaries with an end date on or after its start date.
* **Protected Parent Deletion:** An academic timeframe cannot be removed while active courses are still assigned to it, preventing accidental loss of an entire term's coursework.
* **Cascading Course Cleanup:** Removing a course automatically invalidates and purges all downstream deliverables and study notes associated with that course so zero orphaned artifacts remain in the workspace.
* **Atomic Workspace Portability:** Exporting or restoring a backup snapshot treats the student's profile, timeframes, courses, deliverables, and study notes as a single cohesive unit, ensuring cross-referenced records remain intact after restoration.

------

## 4. Domain Entities

### 1. `UserProfile`
Represents the authenticated device owner who manages the local academic workspace (`BR-01`, `FR-01`–`FR-03`, `UC1`).

<details> 

| Attribute | Type | Constraints / Business Rules |
| :--- | :--- | :--- |
| `id` | `int` | Primary identifier (`PK`) |
| `username` | `String` | Required, non-empty unique local login name |
| `passwordHash` | `String` | Required, locally hashed password credential |
| `createdAt` | `DateTime` | Timestamp of local profile initialization |

</details>

---

### 2. `AcademicTerm`
Represents a bounded academic timeframe (e.g., Fall 2026) that acts as the top-level container for courses (`BR-02`, `BR-03`, `FR-04`–`FR-07`, `UC2`–`UC4`).

<details> 

| Attribute | Type | Constraints / Business Rules |
| :--- | :--- | :--- |
| `id` | `int` | Primary identifier (`PK`) |
| `title` | `String` | Required, non-empty term name |
| `startDate` | `DateTime` | Required; must be `<= endDate` |
| `endDate` | `DateTime` | Required; must be `>= startDate` |

</details>

---

### 3. `Course`
Represents an enrolled class owned by a single `AcademicTerm` and serving as the parent hub for assessments and study notes (`BR-02`, `BR-03`, `FR-08`–`FR-11`, `UC5`–`UC7`). 

<details> 

| Attribute | Type | Constraints / Business Rules |
| :--- | :--- | :--- |
| `id` | `int` | Primary identifier (`PK`) |
| `termId` | `int` | Foreign key (`FK`) referencing `AcademicTerm.id` (deletion restricted if courses exist) |
| `title` | `String` | Required, non-empty course name |
| `startDate` | `DateTime` | Required; must be `>= parentTerm.startDate` and `<= endDate` |
| `endDate` | `DateTime` | Required; must be `<= parentTerm.endDate` and `>= startDate` |
| `status` | `CourseStatus` | Enum (`inProgress`, `completed`, `dropped`, `planToTake`) |
| `instructorName` | `String` | Required instructor full name |
| `instructorPhone` | `String` | Required instructor contact phone |
| `instructorEmail` | `String` | Required instructor contact email |

</details>

---

### 4. `Assessment`
Represents a graded milestone (exam, quiz, or project) belonging to a parent `Course` (`BR-02`, `BR-03`, `FR-12`–`FR-14`, `UC8`–`UC10`).
<details> 

| Attribute | Type | Constraints / Business Rules |
| :--- | :--- | :--- |
| `id` | `int` | Primary identifier (`PK`) |
| `courseId` | `int` | Foreign key (`FK`) referencing `Course.id` (cascades on course delete) |
| `title` | `String` | Required, non-empty assessment title |
| `startDate` | `DateTime` | Required; must be `>= parentCourse.startDate` and `<= endDate` |
| `endDate` | `DateTime` | Required; must be `<= parentCourse.endDate` and `>= startDate` |
| `type` | `AssessmentType` | Enum (`objective`, `performance`) |

</details>

---

### 5. `StudyNote`
Represents an unstructured lecture note or study checklist linked to a parent `Course` (`BR-02`, `BR-05`, `FR-15`–`FR-17`, `UC11`–`UC13`, `UC15`).

<details> 

| Attribute | Type | Constraints / Business Rules |
| :--- | :--- | :--- |
| `id` | `String` | Unique Hive object key (`PK`) |
| `courseId` | `int` | Logical foreign key referencing `Course.id` (purged via cross-store cleanup on course delete) |
| `title` | `String` | Required, non-empty note title |
| `body` | `String?` | Optional free-form note content |
| `updatedAt` | `DateTime` | Timestamp of creation or last edit |

</details>

--------

## 5. Domain Class Diagram

<details>

```mermaid
classDiagram
    direction TB

    class UserProfile {
        +int id
        +String username
        +String passwordHash
        +DateTime createdAt
        +verifyPassword(String input) bool
    }

    class AcademicTerm {
        +int id
        +String title
        +DateTime startDate
        +DateTime endDate
        +isValidDateRange() bool
        +containsDateRange(DateTime start, DateTime end) bool
    }

    class Course {
        +int id
        +int termId
        +String title
        +DateTime startDate
        +DateTime endDate
        +CourseStatus status
        +String instructorName
        +String instructorPhone
        +String instructorEmail
        +isValidDateRange() bool
    }

    class Assessment {
        +int id
        +int courseId
        +String title
        +DateTime startDate
        +DateTime endDate
        +AssessmentType type
        +isValidDateRange() bool
        +isDueWithinDays(int days) bool
    }

    class StudyNote {
        +String id
        +int courseId
        +String title
        +String? body
        +DateTime updatedAt
        +hasTextBody() bool
    }

    class CourseStatus {
        <<enumeration>>
        inProgress
        completed
        dropped
        planToTake
    }

    class AssessmentType {
        <<enumeration>>
        objective
        performance
    }

    UserProfile "1" -- "0..*" AcademicTerm : manages
    AcademicTerm "1" *-- "0..*" Course : contains (ON DELETE RESTRICT)
    Course "1" *-- "0..*" Assessment : evaluates (ON DELETE CASCADE)
    Course "1" *-- "0..*" StudyNote : links (Cross-Store Purge)
    Course --> CourseStatus : status
    Assessment --> AssessmentType : type
```

</details>

---

[← Back to Wiki Home](https://github.com/HeinoPortfolio/Pachaug-College-Information-System/wiki) <br>
[← Back to Code Repository](https://github.com/HeinoPortfolio/PaCIS-code)




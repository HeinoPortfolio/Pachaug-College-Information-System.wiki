<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

![PaCIS Banner](https://github.com)

# UI Wireframes & Prototypes: PaCIS

**Document ID:** PACIS-UI-001

**Version:** 1.0

**Effective Date:** December 12, 2026

**Status:** Phase 06 – Architecture & Design

**Author / UX & Systems Designer:** Matthew Heino

**Upstream Inputs:** [Persona]() | [Requirements]() | [Use Cases]() | [System Design]()

**Downstream Documents:** [Test Plan]()

**Document Purpose:** This artifact translates user workflows, functional specifications, and storage constraints into concrete mobile layouts, navigation hierarchies, and interactive screen blueprints for the Flutter client.

---

## 1. UX Design Principles & Master Screen Inventory

### 1.1 Core Design Principles

🟣 **Zero-Latency Offline Feedback:** Every screen renders instant local responses, explicit validation messages, and clear empty-state guidance without spinners or network timeouts.

🟣 **Five-Second Deadline Clarity:** Navigation drawers, quick-filter chips, and chronological cards surface weekly and monthly coursework within two taps for busy students between lectures.

🟣 **Hierarchy-First Layout:** Visual containment mirrors the relational academic structure (`Terms → Courses → Assessments & Study Notes`), keeping parent context visible while editing child records.

🟣 **Native OS Familiarity:** Date pickers, local reminder scheduling, email sharing, and backup file pickers invoke standard Material 3 and native mobile dialogs.

🟣 **Built-In Contextual Guidance:** Every primary workspace includes a top-bar help trigger (`?`) that opens offline screen instructions without clearing unsaved form inputs.

### 1.2 Master Screen Inventory

| Screen ID | Screen Name | Purpose & Key UI Controls | Traces To |
| :--- | :--- | :--- | :--- |
| **UI-01** | **Login Screen** | Offline local authentication (`Username`, `Password`, `Login`, `Clear`) with transient error alerts. | `UC1`, `FR-01`–`FR-03` |
| **UI-02** | **Main Dashboard** | Landing overview with quick-start orientation card and shortcut buttons to Terms and 7-day deadlines. | `UC18`, `UC19` |
| **UI-03** | **Navigation Drawer** | Slide-out global menu routing to Terms, Courses, Assessments, Search views, Backup, and Log Out. | `UC2`, `UC16`–`UC18`, `UC20` |
| **UI-04** | **Terms List** | Chronological academic term cards with overflow menus (`⋮`) and top-bar add trigger (`+`). | `UC2`–`UC4`, `FR-04`–`FR-07` |
| **UI-05** | **Add / Edit Term** | Form with `Title`, native OS date pickers (`Start Date`, `End Date`), and chronology validation. | `UC2`, `UC3`, `FR-04`–`FR-06` |
| **UI-06** | **Term Details** | Read-only term summary header paired with assigned child course cards and `+` add course trigger. | `UC3`, `UC5`, `FR-06`, `FR-08` |
| **UI-07** | **Courses List** | Cross-term catalog of all enrolled classes with `CourseStatus` badges and overflow menus (`⋮`). | `UC6`, `UC7`, `UC18`, `FR-10`–`FR-11` |
| **UI-08** | **Add / Edit Course** | Form capturing `Title`, `Status` dropdown, instructor contact fields, and term-bounded dates. | `UC5`, `UC6`, `FR-08`–`FR-10` |
| **UI-09** | **Course Details** | Central course hub displaying instructor info, child assessments (SQLite), and linked study notes (Hive). | `UC6`, `UC8`, `UC11`, `FR-10` |
| **UI-10** | **Assessments List & Forms** | Global assessment list (`UI-10a`) and add/edit form (`UI-10b`) with `AssessmentType` selector. | `UC8`–`UC10`, `UC18`, `FR-12`–`FR-14` |
| **UI-11** | **Study Note Views** | Add/edit note editor (`UI-11a`), read-only detail view (`UI-11b`), and native OS email share trigger. | `UC11`–`UC13`, `UC15`, `FR-15`–`FR-17` |
| **UI-12** | **Alerts, Search & Backup** | Local notification scheduler (`UI-12d`), 7d/30d assessment search (`UI-12a`), note search (`UI-12b`), and JSON backup/restore (`UI-12c`). | `UC14`, `UC16`–`UC17`, `UC20`–`UC21`, `FR-18`–`FR-21` |

---

## 2. Navigation Architecture & Screen Flow

PaCIS uses a **hub-and-spoke navigation drawer (`≡`)** paired with **hierarchical drill-down views** (`Terms → Term Details → Course Details → Assessments & Notes`). Every authenticated screen keeps a uniform top `AppBar` with a navigation trigger (`≡` or `←`) and an offline contextual help trigger (`?`).

### 2.1 End-to-End Application Navigation Diagram

```mermaid
flowchart TD
    UI01["UI-01: Login Screen (UC1)"] -->|Valid Credentials| UI02["UI-02: Main Dashboard"]
    UI02 <-->|Hamburger Menu| UI03["UI-03: Navigation Drawer"]

    UI03 -->|Terms| UI04["UI-04: Terms List (UC2-UC4)"]
    UI03 -->|Courses| UI07["UI-07: Courses List (UC6-UC7, UC18)"]
    UI03 -->|Assessments| UI10A["UI-10a: Assessments List (UC9-UC10, UC18)"]
    UI03 -->|Search Assessments| UI12A["UI-12a: Search Assessments (UC16)"]
    UI03 -->|Search Notes| UI12B["UI-12b: Search Notes (UC17)"]
    UI03 -->|Backup and Data| UI12C["UI-12c: Backup and Restore (UC20-UC21)"]

    UI04 -->|Add or Edit| UI05["UI-05: Add or Edit Term (UC2-UC3)"]
    UI04 -->|View Details| UI06["UI-06: Term Details (UC3, UC5)"]

    UI06 -->|Add Course| UI08["UI-08: Add or Edit Course (UC5-UC6)"]
    UI06 -->|Select Course| UI09["UI-09: Course Details (UC6, UC8, UC11)"]
    UI07 -->|Select Course| UI09
    UI07 -->|Edit Option| UI08

    UI09 -->|Add or Edit Assessment| UI10B["UI-10b: Add or Edit Assessment (UC8-UC9)"]
    UI10A -->|Edit Option| UI10B
    UI09 -->|Add or Edit Note| UI11A["UI-11a: Add or Edit Note (UC11-UC12)"]
    UI09 -->|View Note| UI11B["UI-11b: Read-Only Note View (UC13, UC15)"]
    UI12B -->|View or Edit Note| UI11B

    UI08 -.->|Notification Icon| UI12D["UI-12d: Schedule Alerts (UC14)"]
    UI10B -.->|Notification Icon| UI12D
    UI11B -.->|Share Option| OSMail(["Native OS Email Client (UC15)"])
```

### 2.2 Global AppBar & Interaction Patterns

| UI Element | Placement | Behavior & Traceability |
| :--- | :--- | :--- |
| **Navigation Trigger (`≡` / `←`)** | Top-left of `AppBar` | Opens **UI-03 (Navigation Drawer)** on top-level screens or pops the navigation stack (`←`) on child forms and detail screens without saving uncommitted changes. |
| **Contextual Help Icon (`?`)** | Top-right of `AppBar` | Opens an offline modal bottom sheet explaining screen rules, required fields, and date constraints while preserving active form state (`UC19`). |
| **Primary Action Icon (`+` / `✓`)** | Top-right `AppBar` or FAB | Triggers record creation (`+`) on list/detail screens (`UC2`, `UC5`, `UC8`, `UC11`) or commits validated form inputs (`Save`) on editor screens. |
| **Card Overflow Menu (`⋮`)** | Trailing edge of entity cards | Exposes contextual actions (**View Details**, **Update**, **Delete**, **Add Notification**, **Share Note**) without cluttering card layouts. |
| **Validation & Status Feedback** | Bottom `SnackBar` / inline text | Displays transient local error messages (e.g., invalid date bounds, restricted term deletion) or confirmation banners within 100ms (`FR-02`, `FR-07`, `NFR-02`). |









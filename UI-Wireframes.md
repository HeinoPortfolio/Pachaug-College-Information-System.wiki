<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

# UI Wireframes & Prototypes: PaCIS

**Document ID:** PACIS-UI-001 <br>
**Version:** 1.0 <br>
**Effective Date:** December 12, 2026 <br>
**Status:** Phase 06 – Architecture & Design <br>
**Author / UX & Systems Designer:** Matthew Heino <br>
**Upstream Inputs:** [User Persona](Leo-Persona) | [Business Requirements Document(`PACIS-BRD-001`)](Business-Requirements) | [Use Case Catalog (`PACIS-UC-001`)](Use-Case-Catalog) | [System Architecture & Data Design Document(`PACIS-SDD-001`)](System-Architecture-and-Data-Design) <br>
**Downstream Documents:** [Test Plan and Traceability Matrix (`PACIS-QA-001 `)](Test-Plan-and-Traceability-Matrix) <br>
**Document Purpose:** This artifact translates user workflows, functional specifications, and storage constraints into concrete mobile layouts, navigation hierarchies, and interactive screen blueprints for the Flutter client.

---

## 1. UX Design Principles & Master Screen Inventory

### 1.1 Core Design Principles

🟣 **Zero-Latency Offline Feedback:** Every screen renders instant local responses, explicit validation messages, and clear empty-state guidance without spinners or network timeouts. <br>
🟣 **Five-Second Deadline Clarity:** Navigation drawers, quick-filter chips, and chronological cards surface weekly and monthly coursework within two taps for busy students between lectures.  <br>
🟣 **Hierarchy-First Layout:** Visual containment mirrors the relational academic structure (`Terms → Courses → Assessments & Study Notes`), keeping parent context visible while editing child records. <br>
🟣 **Native OS Familiarity:** Date pickers, local reminder scheduling, email sharing, and backup file pickers invoke standard Material 3 and native mobile dialogs. <br>
🟣 **Built-In Contextual Guidance:** Every primary workspace includes a top-bar help trigger (`?`) that opens offline screen instructions without clearing unsaved form inputs.

### 1.2 Master Screen Inventory

<details>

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
| **UI-12** | **Alerts, Search & Backup** | Local notification scheduler (`UI-12d`), 7d/30d assessment search (`UI-12a`), note search (`UI-12b`), and JSON backup/restore (`UI-12c`). | `UC14`, `UC16`–`UC17`, `UC20`–`UC21`, `FR-18`–`FR-22` |


</details>

---

## 2. Navigation Architecture & Screen Flow

PaCIS uses a **hub-and-spoke navigation drawer (`≡`)** paired with **hierarchical drill-down views** (`Terms → Term Details → Course Details → Assessments & Notes`). Every authenticated screen keeps a uniform top `AppBar` with a navigation trigger (`≡` or `←`) and an offline contextual help trigger (`?`).

### 2.1 End-to-End Application Navigation Diagram

<details>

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

</details>

### 2.2 Global AppBar & Interaction Patterns

<details>

| UI Element | Placement | Behavior & Traceability |
| :--- | :--- | :--- |
| **Navigation Trigger (`≡` / `←`)** | Top-left of `AppBar` | Opens **UI-03 (Navigation Drawer)** on top-level screens or pops the navigation stack (`←`) on child forms and detail screens without saving uncommitted changes. |
| **Contextual Help Icon (`?`)** | Top-right of `AppBar` | Opens an offline modal bottom sheet explaining screen rules, required fields, and date constraints while preserving active form state (`UC19`). |
| **Primary Action Icon (`+` / `✓`)** | Top-right `AppBar` or FAB | Triggers record creation (`+`) on list/detail screens (`UC2`, `UC5`, `UC8`, `UC11`) or commits validated form inputs (`Save`) on editor screens. |
| **Card Overflow Menu (`⋮`)** | Trailing edge of entity cards | Exposes contextual actions (**View Details**, **Update**, **Delete**, **Add Notification**, **Share Note**) without cluttering card layouts. |
| **Validation & Status Feedback** | Bottom `SnackBar` / inline text | Displays transient local error messages (e.g., invalid date bounds, restricted term deletion) or confirmation banners within 100ms (`FR-02`, `FR-07`, `NFR-02`). |

</details>

---

## 3. Authentication, Dashboard & Global Navigation Wireframes

### 3.1 UI-01: Local Login Screen (`UC1` | `FR-01`–`FR-03`)

Provides offline authentication against the local `user_profiles` SQLite table with zero network dependency (`NFR-01`).

<details>

```mermaid
flowchart TB
    subgraph Screen_UI01 ["UI-01: PaCIS Login Screen (Offline Vault)"]
        direction TB
        Header["AppBar: PaCIS Login"]
        Branding["Pachaug College Crest<br/>100% Offline • Local SQLite Vault"]
        InputUser["TextFormField: Username * (Auto-focused)"]
        InputPass["TextFormField: Password * (Obscured)"]
        subgraph Actions ["Form Action Row"]
            direction LR
            BtnLogin["FilledButton: Login"]
            BtnClear["OutlinedButton: Clear (FR-03)"]
        end
        ErrorBanner["Transient SnackBar: Invalid or Blank Credentials (FR-02)"]

        Header --- Branding --- InputUser --- InputPass --- Actions
        Actions -.->|Validation Fails| ErrorBanner
    end

    BtnLogin -->|Valid Salted Hash| NextScreen(["Navigate to UI-02: Main Dashboard"])
```

</details>

#### Component & Interaction Specifications

| Element | Widget Type | Behavior & Validation Rules |
| :--- | :--- | :--- |
| **Username Field** | `TextFormField` | Required non-empty input (`FR-02`); auto-focused on screen load and after form reset. |
| **Password Field** | `TextFormField` (`obscureText`) | Required non-empty input (`FR-02`); verified against salted `password_hash` in SQLite (`FR-01`). |
| **Login Button** | `FilledButton` | Queries `IAuthRepository.verifyCredentials()`; navigates to **UI-02** on match or triggers transient error `SnackBar` on blank/invalid input. |
| **Clear Button** | `OutlinedButton` | Clears both text controllers immediately and returns focus to **Username** (`FR-03`, `UC1` Flow 2a). |


---

### 3.2 UI-02: Main Dashboard (`UC18`, `UC19`)

Acts as the authenticated landing screen, presenting Leo with a zero-clutter quick-start orientation card and immediate access to the navigation drawer (`≡`) or deadline filters.

<details>

```mermaid
flowchart TB
    subgraph Screen_UI02 ["UI-02: Main Dashboard"]
        direction TB
        subgraph AppBar_02 ["Top AppBar"]
            direction LR
            BtnDrawer["IconButton: Hamburger Menu ≡"]
            Title02["Title: PaCIS Dashboard"]
            BtnHelp["IconButton: Help ?"]
        end

        Welcome["Header: Welcome back, Leo<br/>Offline Academic Workspace"]

        subgraph GuideCard ["Quick-Start Guide Card (UC19 Flow 1a)"]
            direction TB
            Step1["1. Tap ≡ to manage Terms, Courses & Assessments"]
            Step2["2. Filter upcoming 7-day or 30-day deadlines offline"]
            Step3["3. Tap ? on any screen for instant local help"]
            Step1 --- Step2 --- Step3
        end

        subgraph QuickActions ["Primary Shortcut Buttons"]
            direction TB
            BtnTerms["FilledTonalButton: View Academic Terms →"]
            BtnDeadlines["FilledTonalButton: Upcoming 7-Day Deadlines →"]
            BtnTerms --- BtnDeadlines
        end

        AppBar_02 --- Welcome --- GuideCard --- QuickActions
    end

    BtnDrawer -->|Opens| NavDrawer(["UI-03: Navigation Drawer"])
    BtnHelp -->|Opens| HelpSheet(["UI-03b: Contextual Help Modal"])
    BtnTerms -->|Routes to| TermsList(["UI-04: Terms List"])
    BtnDeadlines -->|Routes to| SearchAssess(["UI-12a: Search Assessments"])
```

</details>

#### Component & Interaction Specifications

| Element | Widget Type | Behavior & Validation Rules |
| :--- | :--- | :--- |
| **Hamburger Icon (`≡`)** | `IconButton` | Opens **UI-03 (Navigation Drawer)** (`UC18`). |
| **Help Icon (`?`)** | `IconButton` | Opens **UI-03b (Contextual Help Modal)** with Dashboard instructions (`UC19`). |
| **Quick-Start Card** | `Card` (Material 3) | Displays built-in onboarding guidance without requiring network calls (`UC19` Flow 1a). |
| **Shortcut Actions** | `FilledTonalButton` | Direct shortcuts to **UI-04 (Terms List)** and **UI-12a (Search Assessments)** for sub-5-second deadline checks. |

---

### 3.3 UI-03: Global Navigation Drawer & Contextual Help Modal (`UC18`, `UC19`)

<details>

```mermaid
flowchart LR
    AppBar["Top AppBar (Any Screen)"] -->|Tap Hamburger ≡| Drawer["UI-03: Navigation Drawer<br/>Pachaug College • Offline Vault"]
    AppBar -->|Tap Help ?| HelpModal["UI-03b: Contextual Help Modal (UC19)<br/>• Screen purpose & instructions<br/>• Required fields & date rules<br/>• Preserves active form state"]

    subgraph DrawerMenu ["UI-03 Drawer Destinations"]
        direction TB
        D1["Terms → UI-04 (UC2–UC4)"]
        D2["Courses → UI-07 (UC6–UC7, UC18)"]
        D3["Assessments → UI-10a (UC9–UC10, UC18)"]
        D4["Search Assessments → UI-12a (UC16)"]
        D5["Search Notes → UI-12b (UC17)"]
        D6["Backup & Data → UI-12c (UC20–UC21)"]
        D7["Log Out → UI-01 (UC1)"]
        D1 --- D2 --- D3 --- D4 --- D5 --- D6 --- D7
    end

    Drawer --> DrawerMenu
    HelpModal -->|Tap Close| AppBar
```
</details>


#### Component & Interaction Specifications

| Element | Widget Type | Behavior & Validation Rules |
| :--- | :--- | :--- |
| **Primary Destinations** | `NavigationDrawerDestination` | Routes directly to **Terms (`UI-04`)**, **Courses (`UI-07`)**, and **Assessments (`UI-10a`)** (`UC2`, `UC18`). |
| **Search & Snapshot Links** | `NavigationDrawerDestination` | Routes to **Search Assessments (`UI-12a`)** and **Search Notes (`UI-12b`)** (`UC16`, `UC17`). |
| **Data & Session Controls** | `NavigationDrawerDestination` | Routes to **Backup & Data (`UI-12c`)** (`UC20`, `UC21`) or terminates the local session back to **Login (`UI-01`)**. |
| **Contextual Help Sheet** | `showModalBottomSheet` | Loads static offline help text mapped to the active route without resetting form controllers (`UC19`). |


---

## 4. Academic Hierarchy Wireframes – Terms & Courses

### 4.1 UI-04: Terms List (`UC2`–`UC4` | `FR-04`–`FR-07`)

Displays all top-level `AcademicTerm` records from SQLite sorted chronologically by `start_date`, with an overflow menu (`⋮`) per card and a protected-deletion guardrail (`ON DELETE RESTRICT`).

<details>

```mermaid
flowchart TB
    subgraph Screen_UI04 ["UI-04: Terms List Screen"]
        direction TB
        subgraph AppBar_04 ["Top AppBar"]
            direction LR
            BtnDrawer04["IconButton: Menu ≡"]
            Title04["Title: Academic Terms"]
            BtnAdd04["IconButton: Add Term +"]
            BtnHelp04["IconButton: Help ?"]
        end

        subgraph TermCard1 ["Term Card 1 (Fall 2026)"]
            direction LR
            Info1["Fall 2026<br/>2026-08-24 to 2026-12-18"]
            Menu1["Overflow Menu ⋮<br/>• View Term Details<br/>• Update Term<br/>• Delete Term"]
        end

        subgraph TermCard2 ["Term Card 2 (Spring 2027)"]
            direction LR
            Info2["Spring 2027<br/>2027-01-19 to 2027-05-14"]
            Menu2["Overflow Menu ⋮"]
        end

        Empty04["Empty State View: No terms saved. Tap + to create a term."]
        RestrictAlert["SnackBar Error (FR-07): Cannot delete term with assigned courses"]

        AppBar_04 --- TermCard1 --- TermCard2
        TermCard2 -.->|If 0 Rows| Empty04
        Menu1 -.->|Delete with Courses| RestrictAlert
    end

    BtnAdd04 -->|Creates Term| AddTerm(["UI-05: Add / Edit Term (UC2)"])
    Menu1 -->|View Details| TermDetails(["UI-06: Term Details (UC3)"])
    Menu1 -->|Update Term| AddTerm
```

</details>

#### Component & Interaction Specifications

| Element | Widget Type | Behavior & Validation Rules |
| :--- | :--- | :--- |
| **Add Term Icon (`+`)** | `IconButton` / `FloatingActionButton` | Navigates to **UI-05 (Add / Edit Term)** in create mode (`UC2`). |
| **Term Summary Card** | `Card` + `ListTile` | Displays `title`, `start_date`, and `end_date` formatted from `academic_terms` (`idx_academic_terms_start_date`). |
| **Overflow Menu (`⋮`)** | `PopupMenuButton` | Exposes **View Term Details** (`UI-06`), **Update Term** (`UI-05`), and **Delete Term** (`UC4`). |
| **Restricted Delete Guardrail** | `SnackBar` (`FR-07`) | Blocks deletion if `courses.term_id` has child rows (`ON DELETE RESTRICT`) and displays an explanatory error message (`UC4` Flow 3a). |


---

### 4.2 UI-05: Add / Edit Term (`UC2`, `UC3` | `FR-04`–`FR-06`)

Provides a unified create/edit form for `AcademicTerm` records, integrating the native OS date picker (`showDatePicker()`) and enforcing chronology validation (`end_date >= start_date`).

<details>

```mermaid
flowchart TB
    subgraph Screen_UI05 ["UI-05: Add / Edit Term Screen"]
        direction TB
        subgraph AppBar_05 ["Top AppBar"]
            direction LR
            BtnBack05["IconButton: Back ← (Discard)"]
            Title05["Title: Add / Edit Term"]
            BtnSave05["IconButton: Save ✓"]
            BtnHelp05["IconButton: Help ?"]
        end

        InputTitle["TextFormField: Term Title * (e.g., Fall 2026)"]
        InputStart["Read-Only Date Field: Start Date * (YYYY-MM-DD)"]
        InputEnd["Read-Only Date Field: End Date * (YYYY-MM-DD)"]

        subgraph ValidationRules ["Validation Guardrails (FR-04, FR-05, BR-03)"]
            direction TB
            ErrBlank["Error 1: All fields required (FR-04)"]
            ErrChron["Error 2: End Date cannot precede Start Date (FR-05)"]
            ErrChild["Error 3: Updated dates must enclose existing Courses (UC3 5c)"]
            ErrBlank --- ErrChron --- ErrChild
        end

        AppBar_05 --- InputTitle --- InputStart --- InputEnd
        BtnSave05 -.->|Validation Fails| ValidationRules
    end

    InputStart & InputEnd -->|Tap Field| OSDatePicker(["Native OS Date Picker: showDatePicker()"])
    BtnSave05 -->|Valid Record| ReturnTerms(["Persist in SQLite & Return to UI-04"])
```

</details>

#### Component & Interaction Specifications

| Element | Widget Type | Behavior & Validation Rules |
| :--- | :--- | :--- |
| **Back Arrow (`←`)** | `IconButton` | Pops the route immediately and discards unsaved edits (`UC2` Flow 2a, `UC3` Flow 3a). |
| **Term Title Field** | `TextFormField` | Required non-empty string (`CHECK(length(trim(title)) > 0)` in `academic_terms`). |
| **Start & End Date Fields** | `TextFormField` (`readOnly: true`) | Tapping opens native Material `showDatePicker()`, storing ISO-8601 `YYYY-MM-DD` dates. |
| **Save Icon (`✓`)** | `IconButton` | Runs `ValidationService` (`endDate >= startDate` and existing child course containment), writes to SQLite, and returns to **UI-04**. |

---

### 4.3 UI-06: Term Details (`UC3`, `UC5` | `FR-06`, `FR-08`)

Displays a read-only summary header for the selected `AcademicTerm` alongside a filtered list of all assigned child `Course` cards (`courses.term_id = term.id`), providing the primary entry point (`+`) to add new courses within that term's date boundaries.

<details>

```mermaid
flowchart TB
    subgraph Screen_UI06 ["UI-06: Term Details Screen"]
        direction TB
        subgraph AppBar_06 ["Top AppBar"]
            direction LR
            BtnBack06["IconButton: Back ←"]
            Title06["Title: Term Details"]
            BtnAddCourse["IconButton: Add Course + (UC5)"]
            BtnHelp06["IconButton: Help ?"]
        end

        TermHeader["Read-Only Term Header Card<br/>Fall 2026 • 2026-08-24 to 2026-12-18"]

        subgraph AssignedCourses ["Assigned Courses List (courses.term_id)"]
            direction TB
            CourseCard1["Course Card: Systems Architecture<br/>In Progress • 2026-08-25 to 2026-12-15 | Menu ⋮"]
            CourseCard2["Course Card: Database Systems<br/>In Progress • 2026-08-25 to 2026-12-15 | Menu ⋮"]
            EmptyCourses["Empty State: No courses in this term. Tap + to add one."]
            CourseCard1 --- CourseCard2
            CourseCard2 -.->|If 0 Courses| EmptyCourses
        end

        AppBar_06 --- TermHeader --- AssignedCourses
    end

    BtnAddCourse -->|Passes Parent Term Bounds| AddCourse(["UI-08: Add / Edit Course (UC5)"])
    CourseCard1 -->|Tap Card or View Details| CourseDetails(["UI-09: Course Details (UC6)"])
```

</details>

#### Component & Interaction Specifications

| Element | Widget Type | Behavior & Validation Rules |
| :--- | :--- | :--- |
| **Read-Only Term Header** | `Card` (Material 3) | Displays parent term `title`, `start_date`, and `end_date` so the user sees valid date boundaries at a glance (`FR-06`, `FR-09`). |
| **Add Course Icon (`+`)** | `IconButton` / FAB | Opens **UI-08 (Add / Edit Course)** pre-linked to `term.id` so courses cannot exist without a parent term (`FR-08`, `UC5`). |
| **Assigned Course Cards** | `Card` + `ListTile` | Lists child `courses` queried via `idx_courses_term_id` with status chip, date range, and overflow menu (`⋮`). |
| **Card Overflow Menu (`⋮`)** | `PopupMenuButton` | Exposes **View Course Details** (`UI-09`), **Update Course** (`UI-08`), **Delete** (`UC7`), and **Add Notification** (`UI-12d`). |

---

### 4.4 UI-07: Courses List (`UC6`, `UC7`, `UC18` | `FR-10`, `FR-11`)

Provides a consolidated, cross-term catalog of all `Course` records stored in SQLite (accessed via the global Navigation Drawer `≡`), allowing students to inspect, edit, schedule reminders for, or execute cascading cross-store deletions (`UC7`) on any class without drilling down through individual terms.

<details>

```mermaid
flowchart TB
    subgraph Screen_UI07 ["UI-07: Global Courses List Screen"]
        direction TB
        subgraph AppBar_07 ["Top AppBar"]
            direction LR
            BtnDrawer07["IconButton: Menu ≡"]
            Title07["Title: All Courses"]
            BtnHelp07["IconButton: Help ?"]
        end

        subgraph CourseList ["Cross-Term Course Cards (idx_courses_start_date)"]
            direction TB
            CCard1["Course Card: Systems Architecture<br/>Status: In Progress • 2026-08-25 to 2026-12-15<br/>Instructor: Dr. Elena Vance"]
            CMenu1["Overflow Menu ⋮<br/>• View Course Details<br/>• Update Course<br/>• Delete Course (Cascading)<br/>• Add Course Notification"]
            CCard2["Course Card: Discrete Mathematics<br/>Status: Completed • 2026-01-20 to 2026-05-10"]
            Empty07["Empty State: No courses found. Add a course from Term Details."]

            CCard1 --- CMenu1
            CMenu1 --- CCard2
            CCard2 -.->|If 0 Courses| Empty07
        end

        AppBar_07 --- CourseList
    end

    CCard1 -->|Tap Card or View Details| UI09(["UI-09: Course Details (UC6)"])
    CMenu1 -->|Update Course| UI08(["UI-08: Add / Edit Course (UC6)"])
    CMenu1 -->|Delete Course| Cascade["CrossStoreCoordinator: Purge SQLite Assessments + Hive Notes (UC7)"]
    CMenu1 -->|Add Notification| UI12D(["UI-12d: Schedule Alerts (UC14)"])
```

</details>

#### Component & Interaction Specifications

| Element | Widget Type | Behavior & Validation Rules |
| :--- | :--- | :--- |
| **Course Summary Card** | `Card` + `ListTile` | Displays `title`, `CourseStatus` badge (`inProgress`, `completed`, `dropped`, `planToTake`), date range, and `instructor_name` (`UC18`). |
| **Card Overflow Menu (`⋮`)** | `PopupMenuButton` | Exposes **View Course Details** (`UI-09`), **Update Course** (`UI-08`), **Delete** (`UC7`), and **Add Notification** (`UI-12d`). |
| **Cascading Delete Action** | `CrossStoreCoordinator` | Deletes the `courses` row in SQLite (`ON DELETE CASCADE` to `assessments`), cancels pending OS alerts, and purges matching `courseId` entries from Hive (`FR-11`, `NFR-03`). |
| **Empty-State Prompt** | Centered `Column` | Guides users to open **Terms (`UI-04`)** → **Term Details (`UI-06`)** to create a course under a valid parent term (`UC18` Flow 2a). |


---

### 4.5 UI-08: Add / Edit Course (`UC5`, `UC6` | `FR-08`–`FR-10`)

Provides a unified create/edit form for `Course` records assigned to a parent `AcademicTerm`, capturing required syllabus and instructor contact fields while enforcing inclusive parent-term date containment (`term.start_date <= course.start_date <= course.end_date <= term.end_date`).

<details>

```mermaid
flowchart TB
    subgraph Screen_UI08 ["UI-08: Add / Edit Course Screen"]
        direction TB
        subgraph AppBar_08 ["Top AppBar"]
            direction LR
            BtnBack08["IconButton: Back ← (Discard)"]
            Title08["Title: Add / Edit Course"]
            BtnNotif08["IconButton: Alerts 🔔 (UC14)"]
            BtnSave08["IconButton: Save ✓"]
            BtnHelp08["IconButton: Help ?"]
        end

        TermBanner["Parent Term Context Banner: Fall 2026 (2026-08-24 to 2026-12-18)"]
        InputCourseTitle["TextFormField: Course Title *"]
        InputCourseStart["Read-Only Date Field: Start Date * (YYYY-MM-DD)"]
        InputCourseEnd["Read-Only Date Field: End Date * (YYYY-MM-DD)"]
        DropdownStatus["DropdownButtonFormField: Status *<br/>(inProgress | completed | dropped | planToTake)"]
        InputInstName["TextFormField: Instructor Name *"]
        InputInstPhone["TextFormField: Instructor Phone *"]
        InputInstEmail["TextFormField: Instructor Email *"]

        subgraph CourseValidation ["Validation Guardrails (FR-08, FR-09)"]
            direction TB
            CErr1["Error 1: All required fields must be non-empty (FR-08)"]
            CErr2["Error 2: Dates must fall within parent Term bounds & end >= start (FR-09)"]
            CErr1 --- CErr2
        end

        AppBar_08 --- TermBanner --- InputCourseTitle --- InputCourseStart --- InputCourseEnd --- DropdownStatus --- InputInstName --- InputInstPhone --- InputInstEmail
        BtnSave08 -.->|Validation Fails| CourseValidation
    end

    InputCourseStart & InputCourseEnd -->|Tap Field| OSPicker08(["Native OS Date Picker: showDatePicker()"])
    BtnNotif08 -->|Schedules Alerts| UI12D(["UI-12d: Schedule Alerts (UC14)"])
    BtnSave08 -->|Valid Record| ReturnPrev08(["Persist in SQLite & Return to Previous Screen"])
```

</details>

#### Component & Interaction Specifications

| Element | Widget Type | Behavior & Validation Rules |
| :--- | :--- | :--- |
| **Parent Term Context Banner** | `Container` / Chip | Displays the owning `AcademicTerm` title and date window so the student knows the valid start/end bounds (`FR-09`). |
| **Course Title & Instructor Fields** | `TextFormField` (x4) | Requires non-empty `title`, `instructor_name`, `instructor_phone`, and `instructor_email` matching SQLite `CHECK(length(trim(...)) > 0)` (`FR-08`). |
| **Start & End Date Fields** | `TextFormField` (`readOnly: true`) | Invokes Material `showDatePicker()` bounded to parent term dates (`FR-09`, `UC5`). |
| **Course Status Selector** | `DropdownButtonFormField` | Maps directly to the `CourseStatus` enum (`inProgress`, `completed`, `dropped`, `planToTake`). |
| **Notification Icon (`🔔`)** | `IconButton` | Opens **UI-12d (Schedule Alerts)** to configure local OS push notifications for course start/end dates (`UC14`). |

---

### 4.6 UI-09: Course Details (`UC6`, `UC8`, `UC11` | `FR-10`)

Serves as the central academic workspace for an individual `Course`, uniting relational syllabus details and child `Assessment` cards from **SQLite** with unstructured `StudyNote` cards from **Hive** on a single scrollable screen.

<details> 

```mermaid
flowchart TB
    subgraph Screen_UI09 ["UI-09: Course Details Hub"]
        direction TB
        subgraph AppBar_09 ["Top AppBar"]
            direction LR
            BtnBack09["IconButton: Back ←"]
            Title09["Title: Course Details"]
            MenuCourse09["Options Menu ⋮<br/>• Add an Assessment (UC8)<br/>• Add a Note (UC11)<br/>• Update Course (UC6)<br/>• Add Notification (UC14)"]
            BtnHelp09["IconButton: Help ?"]
        end

        subgraph SyllabusCard ["Course Syllabus Summary Card (SQLite)"]
            direction TB
            SInfo["Systems Architecture • In Progress<br/>Dates: 2026-08-25 to 2026-12-15<br/>Instructor: Dr. Elena Vance • 555-0199 • evance@pachaug.edu"]
        end

        subgraph AssessSection ["Child Assessments List (SQLite • course_id)"]
            direction TB
            ACard1["Assessment Card: Midterm Exam<br/>Type: Objective • Due: 2026-10-15 | Menu ⋮"]
            ACard2["Assessment Card: Architecture Project<br/>Type: Performance • Due: 2026-12-10 | Menu ⋮"]
            ACard1 --- ACard2
        end

        subgraph NotesSection ["Linked Study Notes List (Hive • courseId)"]
            direction TB
            NCard1["Note Card: Lecture 04 Layered Architecture<br/>Updated: 2026-09-12 | Menu ⋮"]
            NCard2["Note Card: Midterm Review Checklist<br/>Updated: 2026-10-10 | Menu ⋮"]
            NCard1 --- NCard2
        end

        AppBar_09 --- SyllabusCard --- AssessSection --- NotesSection
    end

    MenuCourse09 -->|Add Assessment| UI10B(["UI-10b: Add / Edit Assessment (UC8)"])
    MenuCourse09 -->|Add Note| UI11A(["UI-11a: Add / Edit Note (UC11)"])
    ACard1 -->|Overflow Menu ⋮| UI10B
    NCard1 -->|Overflow Menu ⋮| UI11B(["UI-11b: Read-Only Note View / Share (UC13, UC15)"])
```

</details>

#### Component & Interaction Specifications

| Element | Widget Type | Behavior & Validation Rules |
| :--- | :--- | :--- |
| **Course Options Menu (`⋮`)** | `PopupMenuButton` | Primary hub trigger to **Add an Assessment (`UI-10b`)**, **Add a Note (`UI-11a`)**, **Update Course (`UI-08`)**, or **Add Notification (`UI-12d`)** (`UC6`, `UC8`, `UC11`, `UC14`). |
| **Syllabus Summary Card** | `Card` (Material 3) | Displays read-only `title`, `status` chip, `start_date`–`end_date`, and instructor contact metadata (`instructor_name`, `instructor_phone`, `instructor_email`) (`FR-10`). |
| **Child Assessments Section** | `ListView` (SQLite) | Queries `assessments` by `course_id` (`idx_assessments_course_id`); each card's `⋮` menu supports **Update (`UC9`)**, **Delete (`UC10`)**, and **Add Notification (`UC14`)**. |
| **Linked Study Notes Section** | `ListView` (Hive) | Queries `study_notes` box by `courseId`; each card's `⋮` menu supports **View Note Details (`UC13`)**, **Update Note (`UC12`)**, **Share Note (`UC15`)**, and **Delete Note (`UC13`)**. |


---

## 5. Assessments, Study Notes & Native OS Integrations

### 5.1 UI-10a: Global Assessments List (`UC9`, `UC10`, `UC18` | `FR-12`, `FR-14`)

Displays a cross-course list of all graded `Assessment` records stored in SQLite (accessed via the global Navigation Drawer `≡`), allowing students to inspect, edit, schedule reminders for, or delete individual assessments without drilling into specific courses (`UC18` Flow 1a).

<details>

```mermaid
flowchart TB
    subgraph Screen_UI10A ["UI-10a: Global Assessments List Screen"]
        direction TB
        subgraph AppBar_10A ["Top AppBar"]
            direction LR
            BtnDrawer10A["IconButton: Menu ≡"]
            Title10A["Title: All Assessments"]
            BtnHelp10A["IconButton: Help ?"]
        end

        subgraph AssessList ["Cross-Course Assessment Cards (SQLite)"]
            direction TB
            ACard1["Assessment Card: Midterm Exam<br/>Type: Objective • Window: 2026-10-15 to 2026-10-15<br/>Parent Course: Systems Architecture"]
            AMenu1["Overflow Menu ⋮<br/>• Update Assessment (UC9)<br/>• Delete Assessment (UC10)<br/>• Add Assessment Notification (UC14)"]
            ACard2["Assessment Card: Final Capstone Project<br/>Type: Performance • Window: 2026-11-01 to 2026-12-10"]
            Empty10A["Empty State: No assessments saved. Add one from Course Details."]

            ACard1 --- AMenu1
            AMenu1 --- ACard2
            ACard2 -.->|If 0 Assessments| Empty10A
        end

        AppBar_10A --- AssessList
    end

    ACard1 & AMenu1 -->|Update| UI10B(["UI-10b: Add / Edit Assessment (UC9)"])
    AMenu1 -->|Delete| DelAssess["SQLite Delete + Cancel Pending OS Alerts (UC10)"]
    AMenu1 -->|Add Notification| UI12D(["UI-12d: Schedule Alerts (UC14)"])
```

</details>

#### Component & Interaction Specifications

| Element | Widget Type | Behavior & Validation Rules |
| :--- | :--- | :--- |
| **Assessment Summary Card** | `Card` + `ListTile` | Displays `title`, `AssessmentType` badge (`objective` or `performance`), `start_date`–`end_date`, and parent course context (`UC18`). |
| **Card Overflow Menu (`⋮`)** | `PopupMenuButton` | Exposes **Update (`UI-10b`)**, **Delete (`UC10`)**, and **Add Notification (`UI-12d`)**. |
| **Delete Assessment Action** | `IAcademicRepository` + `NotificationService` | Removes the `assessments` row from SQLite, cancels any pending local OS alerts linked to `assessment.id`, and shows confirmation feedback (`FR-14`, `UC10`). |
| **Empty-State Prompt** | Centered `Column` | Instructs the user to open **Courses (`UI-07`)** → **Course Details (`UI-09`)** to add an assessment under a parent course (`UC18` Flow 2a). |

---

### 5.2 UI-10b: Add / Edit Assessment Form (`UC8`, `UC9`, `UC14` | `FR-12`, `FR-13`, `FR-18`)

Offers a single form for adding or editing graded items under a parent class, collecting the title, start/end dates via native OS pickers, and category (`objective` or `performance`) while ensuring dates fall inside the parent class window and the end date is not before the start date (`FR-13`).

<details>

```mermaid
flowchart TB
    subgraph Screen_UI10B ["UI-10b: Add / Edit Assessment Screen"]
        direction TB
        subgraph AppBar_10B ["Top AppBar"]
            direction LR
            BtnBack10B["IconButton: Back ← (Discard)"]
            Title10B["Title: Add / Edit Assessment"]
            BtnNotif10B["IconButton: Alerts 🔔 (UC14)"]
            BtnSave10B["IconButton: Save ✓"]
            BtnHelp10B["IconButton: Help ?"]
        end

        CourseBanner["Parent Course Context Banner: Systems Architecture"]
        InputAssessTitle["TextFormField: Assessment Title * (e.g., Midterm Exam)"]
        InputAssessStart["Read-Only Date Field: Start Date * (YYYY-MM-DD)"]
        InputAssessEnd["Read-Only Date Field: End Date * (YYYY-MM-DD)"]
        DropdownType["DropdownButtonFormField: Assessment Type *<br/>(objective | performance)"]

        subgraph AssessValidation ["Validation Guardrails (FR-12, FR-13)"]
            direction TB
            AErr1["Error 1: Title, Start Date, End Date & Type required (FR-12)"]
            AErr2["Error 2: Dates must fall within parent Course bounds & end >= start (FR-13)"]
            AErr1 --- AErr2
        end

        AppBar_10B --- CourseBanner --- InputAssessTitle --- InputAssessStart --- InputAssessEnd --- DropdownType
        BtnSave10B -.->|Validation Fails| AssessValidation
    end

    InputAssessStart & InputAssessEnd -->|Tap Field| OSPicker10B(["Native OS Date Picker: showDatePicker()"])
    BtnNotif10B -->|Schedules Alerts| UI12D(["UI-12d: Schedule Alerts (UC14)"])
    BtnSave10B -->|Valid Record| ReturnCourse09(["Persist in SQLite & Return to Previous Screen"])
```

</details>

#### Component & Interaction Specifications

| Element | Widget Type | Behavior & Validation Rules |
| :--- | :--- | :--- |
| **Parent Course Context Banner** | `Container` / Chip | Displays the owning `Course` title (`course_id` foreign key) so the user confirms which class the deliverable belongs to (`UC8`). |
| **Assessment Title Field** | `TextFormField` | Required non-empty string matching SQLite `CHECK(length(trim(title)) > 0)` (`FR-12`). |
| **Start & End Date Fields** | `TextFormField` (`readOnly: true`) | Tapping opens Material `showDatePicker()`, storing ISO-8601 `YYYY-MM-DD` strings (`UC8`, `UC9`). |
| **Assessment Type Selector** | `DropdownButtonFormField` | Maps directly to the `AssessmentType` enum (`objective`, `performance`) enforced by SQLite `CHECK` constraint (`FR-12`). |
| **Notification Icon (`🔔`)** | `IconButton` | Launches **UI-12d (Schedule Alerts)** to queue local OS push notifications for assessment start/end dates (`FR-18`, `UC14`). |

---

### 5.3 UI-11: Study Note Editor, Read-Only View & Native Email Share (`UC11`–`UC13`, `UC15` | `FR-15`–`FR-17`)

Manages unstructured lecture notes and study checklists persisted in the local **Hive** key-value box (`study_notes.hive`), separating active text editing (**UI-11a**) from safe read-only review and one-tap native email sharing (**UI-11b**).

<details>

```mermaid
flowchart LR
    subgraph UI11A ["UI-11a: Add / Edit Study Note (UC11, UC12)"]
        direction TB
        subgraph AppBar_11A ["Top AppBar"]
            direction LR
            Back11A["Back ← (Discard)"]
            Title11A["Add / Edit Note"]
            Save11A["Save ✓"]
            Help11A["Help ?"]
        end
        CourseTagA["Course Tag: Systems Architecture (courseId)"]
        NoteTitleInput["TextFormField: Note Title * (Required)"]
        NoteBodyInput["TextFormField (Multiline): Note Body (Optional)"]
        NoteErr["SnackBar Error (FR-15): Note Title cannot be blank"]

        AppBar_11A --- CourseTagA --- NoteTitleInput --- NoteBodyInput
        Save11A -.->|Blank Title| NoteErr
    end

    subgraph UI11B ["UI-11b: Read-Only Note Details & Share (UC13, UC15)"]
        direction TB
        subgraph AppBar_11B ["Top AppBar"]
            direction LR
            Back11B["Back ←"]
            Title11B["Note Details"]
            ShareBtn["Share Icon ✉️ (UC15)"]
            DelBtn["Delete Icon 🗑️ (UC13)"]
            Help11B["Help ?"]
        end
        MetaBanner["Course: Systems Architecture • Updated: 2026-10-10"]
        ReadOnlyTitle["Locked Text: Note Title (Read-Only)"]
        ReadOnlyBody["Locked Scrollable Text: Note Body (Read-Only)"]
        ShareErr["SnackBar Fallback (UC15 4a): No email client configured"]

        AppBar_11B --- MetaBanner --- ReadOnlyTitle --- ReadOnlyBody
        ShareBtn -.->|No Mail App| ShareErr
    end

    Save11A -->|Writes to Hive Box| UI11B
    ShareBtn -->|url_launcher / share_plus| NativeMail(["Native OS Email Client<br/>Subject: Note Title • Body: Note Body"])
```

</details>

#### Component & Interaction Specifications

| Element | Widget Type | Behavior & Validation Rules |
| :--- | :--- | :--- |
| **Note Title Input (`UI-11a`)** | `TextFormField` | Required non-empty headline (`FR-15`); used as the email subject line during native sharing (`UC15`). |
| **Note Body Input (`UI-11a`)** | `TextFormField` (`maxLines: null`) | Optional multi-line text field (`FR-15`); empty bodies are permitted (`UC11` Flow 3a, `UC12` Flow 3a). |
| **Read-Only Display (`UI-11b`)** | `SelectableText` / Locked Fields | Renders `title`, `body`, and `updatedAt` from `study_notes.hive` without risk of accidental edits (`FR-16`, `UC13`). |
| **Native Share Trigger (`✉️`)** | `IconButton` + `ShareService` | Invokes `url_launcher` (`mailto:`) / `share_plus` offline with `note.title` and `note.body`, catching missing-client exceptions cleanly (`FR-17`, `UC15`). |
| **Delete Note Action (`🗑️`)** | `IconButton` + `INoteRepository` | Removes the entry by UUID key from `study_notes.hive` while leaving the parent SQLite `Course` untouched (`FR-16`, `UC13` Flow 2a). |


---

## 6. Search, Notifications & Local Backup Wireframes

### 6.1 UI-12a: Search & Filter Assessments (`UC16` | `FR-19`, `NFR-02`)

Delivers sub-100ms offline filtering (`NFR-02`) over SQLite `assessments` using `idx_assessments_end_date` and `idx_assessments_course_id`, allowing Leo to isolate upcoming **Weekly (7-day)** or **Monthly (30-day)** deadlines, search by keyword, or filter by parent course within seconds.

<details>

```mermaid
flowchart TB
    subgraph Screen_UI12A ["UI-12a: Search & Filter Assessments Screen"]
        direction TB
        subgraph AppBar_12A ["Top AppBar"]
            direction LR
            BtnDrawer12A["IconButton: Menu ≡"]
            Title12A["Title: Search Assessments"]
            BtnSearch12A["IconButton: Keyword Search 🔍"]
            BtnHelp12A["IconButton: Help ?"]
        end

        KeywordBar["Collapsible SearchBar: Enter assessment title keyword..."]

        subgraph SnapshotCard ["Chronological Snapshot Filter (FR-19)"]
            direction TB
            RadioRow["Radio Group: (•) Weekly (Next 7 Days)  |  ( ) Monthly (Next 30 Days)"]
            BtnRunReport["FilledButton: Select Weekly or Monthly Report"]
            RadioRow --- BtnRunReport
        end

        subgraph CourseFilterRow ["Parent Course Filter (FR-19)"]
            direction LR
            CourseDrop12A["DropdownButton: Select Parent Course"]
            BtnFilterCourse["FilledTonalButton: Select Course"]
        end

        BtnReset12A["OutlinedButton: Reset Search (Clear All Filters)"]

        subgraph FilteredAssessList ["Filtered Assessment Results (<= 100ms)"]
            direction TB
            ResCard1["Assessment Card: Midterm Exam • Due: 2026-10-15 | Menu ⋮"]
            Empty12A["Empty State: No assessments match current filter criteria"]
            ResCard1 -.->|0 Matches| Empty12A
        end

        AppBar_12A --- KeywordBar --- SnapshotCard --- CourseFilterRow --- BtnReset12A --- FilteredAssessList
    end

    ResCard1 -->|Update / Delete| EditAssess12A(["UI-10b: Update Assessment (UC9 / UC10)"])
```

</details>

#### Component & Interaction Specifications

| Element | Widget Type | Behavior & Validation Rules |
| :--- | :--- | :--- |
| **Keyword Search Bar (`🔍`)** | `SearchBar` / `TextField` | Executes parameterized `LIKE` queries against `assessments.title` in SQLite (`FR-19`, `UC16` Flow 2a). |
| **Weekly / Monthly Snapshot** | `RadioListTile` + `FilledButton` | Queries `getAssessmentsDueBetween(now, now + 7d/30d)` using `idx_assessments_end_date` under 100ms (`NFR-02`, `UC16`). |
| **Parent Course Dropdown** | `DropdownButtonFormField` | Filters `assessments` by `course_id` (`idx_assessments_course_id`) (`UC16` Flow 2b). |
| **Reset Search Button** | `OutlinedButton` | Clears active keyword, date-window, and course filters and restores the full chronological assessment list (`UC16` Flow 2c). |

---

### 6.2 UI-12b: Search & Filter Study Notes (UC17 | FR-20, NFR-02)

This screen lets the student filter local Hive study entries in under 100ms by typing text or choosing a linked SQLite class.

<details>

```mermaid
flowchart TB
    subgraph Screen_Notes ["Notes Search View"]
        direction TB
        TopBar["Top Bar: Menu | Notes Search | Search Icon | Help"]
        QueryInput["Text Input: Filter by headline or text"]
        ClassPicker["Class Selector & Apply Button"]
        ClearBtn["Clear Filters Button"]
        ResultArea["Matching Note Cards or Empty Prompt"]
        TopBar --- QueryInput --- ClassPicker --- ClearBtn --- ResultArea
    end

    ResultArea -->|Inspect or Share| DetailScreen(["Read-Only Note Screen"])
```

</details>

- **Search Bar:** Reveals a text input that matches keywords against local note headlines and bodies offline.
- **Class Filter:** Populates a dropdown from SQLite classes so the student can narrow notes to one subject.
- **Clear Filters:** Resets active text and class selections to restore the full note list.
- **Card Menu:** Opens read-only viewing, editing, native email sharing, or local deletion for each result.


---

### 6.3 UI-12d: Local Notification Scheduler (UC14 | FR-18)

This screen allows the student to queue offline device reminders for a class or graded deliverable's start and due dates without cloud push servers.

<details>

```mermaid
flowchart TB
    subgraph Screen_Alerts ["Notification Scheduler View"]
        direction TB
        TopBar["Top Bar: Back | Schedule Alerts | Help"]
        RecordBanner["Target Item: Course or Assessment Title"]
        StartRow["Start Alert Date Field & Set Start Button"]
        EndRow["End Alert Date Field & Set End Button"]
        ValidationBox["Alerts: Past Date Warning or OS Permission Prompt"]
        TopBar --- RecordBanner --- StartRow --- EndRow
        StartRow & EndRow -.->|Invalid Date or Permission Denied| ValidationBox
    end

    StartRow & EndRow -->|Pick Date| DateModal(["Native OS Date Picker"])
    StartRow & EndRow -->|Valid Future Date| LocalAlarm(["Device Notification Queue"])
```

</details>

- **Target Item Banner:** Displays the linked class or deliverable title so the student confirms what the reminder covers.
- **Independent Start & End Controls:** Lets the student schedule a start alert, a due alert, or both using native OS date pickers.
- **Past Date Guardrail:** Blocks dates that have already passed and prompts the student to select a future reminder date.
- **OS Permission Fallback:** Detects disabled notification permissions and offers a direct prompt to enable alerts in device settings.

---

### 6.4 UI-12c: Backup & Data Management (UC20, UC21 | FR-21, FR-22)

This screen lets the student export all local SQLite records and Hive study entries into a single portable archive or restore an existing backup offline.

<details>

```mermaid
flowchart TB
    subgraph Screen_Backup ["Backup & Data View"]
        direction TB
        TopBar["Top Bar: Menu | Backup & Data | Help"]
        StatusCard["Local Vault Summary: SQLite + Hive Ready"]
        ExportBtn["Export Local Backup Button"]
        RestoreBtn["Restore from Backup Button"]
        StatusBanner["Feedback: Export Path or Checksum Validation Alert"]
        TopBar --- StatusCard --- ExportBtn --- RestoreBtn
        ExportBtn & RestoreBtn -.->|Success or Error| StatusBanner
    end

    ExportBtn -->|Saves JSON Archive| FileSave(["Native OS Save / Share Dialog"])
    RestoreBtn -->|Selects Archive| FilePick(["Native OS File Picker"])
    FilePick -->|Validates Checksum| ConfirmModal(["Overwrite Confirmation Dialog"])
```

</details>

- **Vault Summary Card:** Displays local persistence status across SQLite and Hive with zero cloud dependencies.
- **Export Local Backup:** Packages all profile, term, class, deliverable, and note records into a timestamped archive with a SHA-256 checksum and opens the native save dialog.
- **Restore from Backup:** Opens the native file picker, verifies schema compatibility and archive integrity, and prompts for confirmation before replacing local data inside a rollback-safe transaction.
- **Error Guardrails:** Aborts corrupted files or insufficient-storage writes cleanly while leaving live local records untouched.

---

[← Back to Wiki Home](https://github.com/HeinoPortfolio/Pachaug-College-Information-System/wiki)

[← Back to Code Repository](https://github.com/HeinoPortfolio/PaCIS-code)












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


---

## 3. Authentication, Dashboard & Global Navigation Wireframes

### 3.1 UI-01: Local Login Screen (`UC1` | `FR-01`–`FR-03`)

Provides offline authentication against the local `user_profiles` SQLite table with zero network dependency (`NFR-01`).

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

#### Component & Interaction Specifications

| Element | Widget Type | Behavior & Validation Rules |
| :--- | :--- | :--- |
| **Hamburger Icon (`≡`)** | `IconButton` | Opens **UI-03 (Navigation Drawer)** (`UC18`). |
| **Help Icon (`?`)** | `IconButton` | Opens **UI-03b (Contextual Help Modal)** with Dashboard instructions (`UC19`). |
| **Quick-Start Card** | `Card` (Material 3) | Displays built-in onboarding guidance without requiring network calls (`UC19` Flow 1a). |
| **Shortcut Actions** | `FilledTonalButton` | Direct shortcuts to **UI-04 (Terms List)** and **UI-12a (Search Assessments)** for sub-5-second deadline checks. |


---

### 3.3 UI-03: Global Navigation Drawer & Contextual Help Modal (`UC18`, `UC19`)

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

#### Component & Interaction Specifications

| Element | Widget Type | Behavior & Validation Rules |
| :--- | :--- | :--- |
| **Add Term Icon (`+`)** | `IconButton` / `FloatingActionButton` | Navigates to **UI-05 (Add / Edit Term)** in create mode (`UC2`). |
| **Term Summary Card** | `Card` + `ListTile` | Displays `title`, `start_date`, and `end_date` formatted from `academic_terms` (`idx_academic_terms_start_date`). |
| **Overflow Menu (`⋮`)** | `PopupMenuButton` | Exposes **View Term Details** (`UI-06`), **Update Term** (`UI-05`), and **Delete Term** (`UC4`). |
| **Restricted Delete Guardrail** | `SnackBar` (`FR-07`) | Blocks deletion if `courses.term_id` has child rows (`ON DELETE RESTRICT`) and displays an explanatory error message (`UC4` Flow 3a). |








<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

# Test Plan & Traceability Matrix: PaCIS

**Document ID:** PACIS-QA-001 <br>
**Version:** 1.0 <br>
**Effective Date:** December 13, 2026 <br>
**Status:** Phase 07 – Quality Assurance & Verification <br>
**Author / QA Lead:** Matthew Heino 

**Upstream Inputs:** [Statement of Work (`PACIS-SOW-001`)](Statement-of-Work) [Business Requirements (`PACIS-BRD-001`)](Business-Requirements) | [Software Requirements (`PACIS-SRS-001`)](Software-Requirements-Specification) | [Use Case Catalog (`PACIS-UC-001`)](Use-Case-Catalog) | [System Architecture & Data Design (`PACIS-SDD-001`)](System-Architecture-and-Data-Design) | [Relational Schema (`PACIS-DB-001`)](Relational-Schema) | [UI Wireframes (`PACIS-UI-001`)](UI-Wireframes)

**Downstream Documents:** [Test Playbooks & End-User Manual(`PACIS-PLAY-001` & `PACIS-MAN-001` )](Test-Playbooks)


> **Document Purpose:** This document defines the verification approach, testing scope, entry/exit criteria, and bidirectional traceability matrix validating that PaCIS v1.0 fulfills all functional, architectural, and offline-first requirements across SQLite and Hive persistence layers.

## 1. Testing Scope & Objectives

### 1.1 Testing Scope

#### In-Scope (v1.0 MVP)
* **Local Profile & Authentication (`BR-01`, `FR-01`–`FR-03`, `UC1`):** Offline credential verification against salted SHA-256/PBKDF2 hashes in SQLite, blank/invalid input blocking, and single-action form clearing.
* **Hierarchical Academic CRUD & Referential Integrity (`BR-02`, `FR-04`–`FR-16`, `UC2`–`UC13`, `UC18`):** Full create, read, update, and delete workflows across `AcademicTerm` → `Course` → `Assessment` (SQLite) and `StudyNote` (Hive), including `ON DELETE RESTRICT` on populated terms and cascading cross-store cleanup (`RSK-01`) on course deletion.
* **Date & Chronology Validation (`BR-03`, `FR-05`, `FR-09`, `FR-13`):** Enforcement of `endDate >= startDate` across all dated entities and inclusive `Course` containment within parent `AcademicTerm` boundaries.
* **Local Notifications & Native OS Integrations (`BR-04`, `BR-05`, `FR-17`, `FR-18`, `UC14`, `UC15`):** Offline OS push notification scheduling/cancellation (`flutter_local_notifications`), native calendar date pickers (`showDatePicker`), and native email/share sheet export (`url_launcher` / `share_plus`).
* **Offline Search & Snapshot Filtering (`BR-06`, `FR-19`, `FR-20`, `UC16`, `UC17`):** Sub-100ms keyword filtering, parent-course filtering, and 7-day (Weekly) / 30-day (Monthly) chronological deadline queries.
* **Atomic Local Backup & Restore (`BR-07`, `FR-21`, `FR-22`, `UC20`, `UC21`):** SHA-256 checksummed JSON snapshot export (`pacis_backup_YYYYMMDD_HHMMSS.json`) and rollback-safe restoration across SQLite and Hive (`RSK-02`).
* **Contextual In-App Help & Architecture Guardrails (`UC19`, `NFR-01`–`NFR-05`):** Offline screen help dialogs, zero network permissions, cold start $\le 1.5\text{s}$, strict repository decoupling, and $\ge 80\%$ automated test line coverage.

#### Out-of-Scope (Excluded from v1.0)
* Cloud synchronization, remote backend servers, or multi-device real-time sync.
* External university LMS integrations, API scraping, or institutional SSO authentication.
* Multi-user institutional portals, role-based access control (`RBAC`), and on-device GenAI study assistants (deferred to post-v1.0 roadmap per `PACIS-SDD-001` §6).


### 1.2 Quality & Verification Objectives

<details>

| Objective ID | Verification Goal | Measurable Acceptance Target | Traces To |
| :--- | :--- | :--- | :--- |
| **QA-OBJ-01** | **100% Offline Autonomy** | Verify that all authentication, CRUD, search, alert, and backup workflows execute with zero network permissions and a 100% pass rate in Airplane Mode. | `NFR-01`, `BR-01`–`BR-07` |
| **QA-OBJ-02** | **Sub-100ms Query & Cold-Start Latency** | Confirm cold application startup completes in $\le 1.5\text{s}$ and indexed deadline/search queries execute in $\le 100\text{ms}$ across 500+ seeded records. | `NFR-02`, `UC16`, `UC17` |
| **QA-OBJ-03** | **Zero-Orphan Cross-Store Integrity** | Validate that SQLite foreign-key constraints (`RESTRICT` / `CASCADE`) and `CrossStoreCoordinator` Hive purges leave 0 orphaned records after deletions or mid-write interruptions. | `NFR-03`, `FR-07`, `FR-11`, `RSK-01` |
| **QA-OBJ-04** | **Strict Layer Decoupling** | Confirm via static analysis and code review that `lib/presentation/` contains zero direct imports or calls to `sqflite` or `hive`. | `NFR-04` |
| **QA-OBJ-05** | **Automated Test Coverage & Traceability** | Achieve $\ge 80\%$ automated line coverage across repositories, domain validators, and state providers via `flutter_test`, with 100% bidirectional traceability across `FR-01`–`FR-22`, `NFR-01`–`NFR-05`, and `UC1`–`UC21`. | `NFR-05`, `PACIS-BCASE-001` |

</details>

## 2. Testing Strategy & Environments

### 2.1 Test Pyramid & Automation Strategy

PaCIS employs a three-tier automated testing pyramid executed via `flutter_test` and `integration_test`, supplemented by static code analysis and device-level offline verification:

<details>

| Test Tier | Target Layer (`lib/`) | Tooling & Mocks | Verification Focus | Target Coverage / Role |
| :--- | :--- | :--- | :--- | :--- |
| **1. Unit Tests** | `domain/` & `data/` (`ValidationService`, entities, `SqliteAuthRepository`, `SqliteAcademicRepository`, `HiveNoteRepository`, `CrossStoreCoordinator`) | `flutter_test`, `sqflite_common_ffi` (in-memory SQLite with `PRAGMA foreign_keys = ON`), temporary directory Hive boxes | Salted password hashing, chronology & term-boundary validation (`BR-03`), SQLite `RESTRICT`/`CASCADE` constraints, Hive cross-store purges (`UC7`), startup orphan reconciliation, and SHA-256 backup serialization/rollback (`UC20`–`UC21`). | **Primary Foundation** ($\ge 80\%$ line coverage per `NFR-05`) |
| **2. Widget Tests** | `presentation/` & `application/` (`UI-01` through `UI-12d`, reactive state providers) | `flutter_test` (`WidgetTester`) with injected mock/in-memory repositories (`IAuthRepository`, `IAcademicRepository`, `INoteRepository`) | Form validation error `SnackBar`s, button states (`Login`, `Clear`, `Save`, `Reset Search`), navigation drawer routing (`UI-03`), empty-state prompts, read-only note locking (`UI-11b`), and contextual help sheets (`UC19`) preserving unsaved form inputs. | **UI & State Verification** (All 12 wireframe screens) |
| **3. Integration & System Tests** | Full application stack (`main.dart` + real local SQLite/Hive + OS platform bridges) | `integration_test` on Android Emulator / iOS Simulator in **Airplane Mode** | End-to-end user journeys (`UC1`–`UC21`), native `showDatePicker()` flows, `flutter_local_notifications` scheduling/cancellation (`UC14`), `url_launcher`/`share_plus` intent invocation (`UC15`), cold-start timing ($\le 1.5\text{s}$), and 500+ record query benchmarks ($\le 100\text{ms}$). | **End-to-End & NFR Sign-Off** (`NFR-01`–`NFR-03`) |

</details>

#### Static Architecture Verification (`NFR-04`)
* Automated `dart analyze` and import-boundary checks verify that no file under `lib/presentation/` imports `package:sqflite` or `package:hive`, enforcing strict repository decoupling.


### 2.2 Test Environments, Data Seeding & Platform Matrix

#### Target Execution Environments

<details>

| Environment | Platform / Runtime | Persistence & OS Configuration | Primary Purpose |
| :--- | :--- | :--- | :--- |
| **CI / Host Runner** | Dart SDK & Flutter Test Runner (Linux/macOS/Windows) | `sqflite_common_ffi` in-memory SQLite (`PRAGMA foreign_keys = ON`) + isolated temp-dir Hive boxes | Rapid unit and widget test execution, code coverage (`lcov`), and `dart analyze` checks. |
| **Android Device / Emulator** | Android 13+ (API 33+, mid-range hardware profile) | Local app sandbox (`pacis_academic.db` + `study_notes.hive`), **Airplane Mode ON**, system notification permissions toggled (Granted/Denied), native mail client installed/uninstalled | Integration workflows (`UC1`–`UC21`), OS notifications, file picker backup/restore, and cold-start latency benchmarks (`NFR-02`). |
| **iOS Simulator / Device** | iOS 16+ | Local app sandbox (`getApplicationDocumentsDirectory()`), **Airplane Mode ON**, Apple Mail / share sheet configured | Cross-platform UI parity (`UI-01`–`UI-12d`), native `showDatePicker()`, and share sheet behavior (`UC15`). |

</details>

#### Standardized Test Data Fixtures
* **Baseline Student Profile (`TD-AUTH-01`):** Seeded `user_profiles` record (`username: "leo.vance"`, salted SHA-256/PBKDF2 `password_hash`) representing the primary student persona.
* **Canonical Semester Dataset (`TD-ACAD-01`):**
  * **Term 1 (`Fall 2026`):** `2026-08-24` to `2026-12-18` containing 2 active Courses (`Systems Architecture`, `Database Systems`), 4 Assessments (`Objective` & `Performance`, including items due within 7 days and 30 days of test execution), and 3 linked Hive `StudyNote` records.
  * **Term 2 (`Spring 2027`):** `2027-01-19` to `2027-05-14` with 0 assigned Courses (used to verify unrestricted deletion in `UC4`).
* **High-Volume Performance Dataset (`TD-PERF-500`):** Programmatic seed script generating 10 Terms, 50 Courses, 500+ Assessments, and 500+ Hive Study Notes to validate sub-100ms query execution (`NFR-02`).
* **Backup Archive Fixtures (`TD-BAK-01`–`03`):**
  1. Valid checksummed `.json` backup archive (`schemaVersion: 1`).
  2. Tampered JSON payload with mismatched `sha256Checksum` (`UC20` Flow 4a).
  3. Incompatible `schemaVersion: 99` or malformed JSON file (`RSK-02`).


## 3. Risk-Based Priorities & Quality Gates

### 3.1 Risk-Based Test Priorities

<details>

| Risk / Focus ID | Risk / Defect Area | Severity | Mitigation & Verification Strategy | Related Tests |
| :--- | :--- | :--- | :--- | :--- |
| **RSK-01** | **Cross-Store Orphaned Study Notes** (SQLite Course deleted while Hive notes remain) | **Critical** | Verify `CrossStoreCoordinator` batch-deletes matching Hive keys during `UC7`, and test simulated mid-delete crash recovery via startup orphan reconciliation in `main.dart`. | `TC-11`, `TC-26` |
| **RSK-02** | **Local Backup Corruption or Data Loss** (Invalid restore overwrites live SQLite/Hive stores) | **Critical** | Validate SHA-256 checksum & `schemaVersion` verification prior to write, and confirm atomic SQLite transaction rollback leaves live records untouched on failure (`UC20`–`UC21`). | `TC-22`, `TC-23` |
| **RSK-03** | **Foreign-Key Enforcement Disabled** (`PRAGMA foreign_keys` defaults to `OFF` in SQLite) | **High** | Explicitly assert `PRAGMA foreign_keys = ON` on connection open (`PACIS-DB-001` §2.1) and verify `ON DELETE RESTRICT` on `academic_terms` and `ON DELETE CASCADE` on `assessments`. | `TC-06`, `TC-11` |
| **RSK-04** | **Date Boundary & Chronology Drift** (Courses outside Term window or `endDate < startDate`) | **High** | Test boundary dates (`startDate == endDate`, `course.start == term.start`, `course.end == term.end`) plus off-by-one invalid dates across create and edit flows (`BR-03`). | `TC-04`, `TC-05`, `TC-08`, `TC-13` |
| **RSK-05** | **OS Permission / Missing Client Exceptions** (Notifications denied or no email app configured) | **Medium** | Verify graceful fallback banners and zero unhandled crashes when OS notification permission is denied (`UC14` 4a) or no email client exists (`UC15` 4a). | `TC-17`, `TC-19` |

</details>

### 3.2 Entry, Suspension & Exit Criteria

#### Entry Criteria (Prerequisites to Begin Execution)
* Upstream specifications (`PACIS-BRD-001`, `PACIS-SRS-001`, `PACIS-UC-001`, `PACIS-DB-001`, `PACIS-SDD-001`, and `PACIS-UI-001`) are baselined.
* Target build compiles cleanly with zero static analysis errors (`flutter analyze --fatal-infos`).
* SQLite (`pacis_academic.db`) and Hive (`study_notes.hive`) initialization helpers and test seed fixtures (`TD-AUTH-01`, `TD-ACAD-01`, `TD-PERF-500`) are operational.

#### Suspension & Resumption Criteria
* **Suspension:** Testing is halted if a **Critical/Blocker** defect prevents application launch, disables SQLite foreign-key enforcement (`PRAGMA foreign_keys = ON`), corrupts local storage during backup/restore (`RSK-02`), or fails `flutter_test` harness initialization.
* **Resumption:** Testing resumes once a patched build passes static analysis and smoke tests for the blocked module.

#### Exit Criteria (Release Sign-Off Gates)
* **100% Execution & Pass Rate:** All critical and high-priority test cases (`TC-01`–`TC-27`) execute with **0 open Critical or High defects**.
* **Offline Autonomy Verified:** 100% pass rate on all end-to-end workflows (`UC1`–`UC21`) executed in Airplane Mode with zero network permissions declared (`NFR-01`).
* **Performance Benchmarks Met:** Cold start measured at $\le 1.5\text{s}$ and 7-day/30-day/keyword search queries execute in $\le 100\text{ms}$ on the 500+ record dataset (`NFR-02`).
* **Code Coverage & Traceability:** Automated test suite achieves $\ge 80\%$ line coverage across repositories, validators, and state providers (`NFR-05`), with 100% bidirectional traceability across `BR-01`–`BR-07`, `FR-01`–`FR-22`, `NFR-01`–`NFR-05`, and `UC1`–`UC21`.


---


## 4. Detailed Test Cases & Requirements Traceability Matrix

### 4.1 Local Profile & Authentication (`BR-01`, `FR-01`–`FR-03`, `UC1`)

<details>

| Test Case ID | Test Type | Test Scenario & Verification Steps | Maps to FR/NFR | Traces To (BR / UC / UI) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | Unit / Integration | **Valid Offline Salted-Hash Login:** Seed `TD-AUTH-01` (`leo.vance`) in SQLite `user_profiles` with salted SHA-256/PBKDF2 hash. With Airplane Mode ON, enter valid username and password on `UI-01` and tap **Login**. Verify `IAuthRepository.verifyCredentials()` authenticates offline and navigates to `UI-02` (Main Dashboard). | `FR-01`, `NFR-01` | `BR-01`, `UC1`, `UI-01`, `UI-02` | Pending |
| **TC-02** | Widget / Unit | **Blank, Whitespace & Invalid Credential Blocking:** Attempt login on `UI-01` with (a) empty username, (b) empty password, (c) whitespace-only input, and (d) wrong password. Verify navigation to `UI-02` is blocked, a transient error `SnackBar` displays, and DB `CHECK(length(trim(...)) > 0)` rejects whitespace persistence. | `FR-02` | `BR-01`, `UC1` (Flow 4a), `UI-01` | Pending |
| **TC-03** | Widget | **Single-Action Login Form Reset:** Enter non-empty text into both `Username` and `Password` fields on `UI-01` and tap **Clear**. Verify both text controllers wipe immediately and focus returns to the `Username` input field. | `FR-03` | `BR-01`, `UC1` (Flow 2a), `UI-01` | Pending |

</details>

### 4.2 Academic Term Management (`BR-02`, `BR-03`, `FR-04`–`FR-07`, `UC2`–`UC4`)

<details>

| Test Case ID | Test Type | Test Scenario & Verification Steps | Maps to FR/NFR | Traces To (BR / UC / UI) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-04** | Unit / Widget | **Create Valid Academic Term & Required Field Guardrails:** On `UI-05`, enter `Fall 2026`, pick `Start Date` (`2026-08-24`) and `End Date` (`2026-12-18`) via `showDatePicker()`, and tap **Save**. Verify row persistence in SQLite `academic_terms` and chronological card rendering on `UI-04`. Also verify saving with blank title or missing dates is blocked with an error banner. | `FR-04`, `NFR-01` | `BR-02`, `UC2` (Flow 7a), `UI-04`, `UI-05` | Pending |
| **TC-05** | Unit / Widget | **Term Date Chronology Enforcement:** Attempt to create (`UC2`) or update (`UC3`) an `AcademicTerm` where `endDate < startDate` (e.g., `2026-08-23` < `2026-08-24`). Verify `ValidationService` and SQLite `CHECK(date(end_date) >= date(start_date))` reject the write and display a validation error. Verify boundary equality (`endDate == startDate`) succeeds. | `FR-05` | `BR-03`, `UC2` (Flow 7b), `UC3` (Flow 5b), `UI-05` | Pending |
| **TC-06** | Widget / Integration | **View & Update Term with Existing Child Course Containment:** Open `UI-06` (Term Details) to verify read-only summary and assigned courses. Then open `UI-05` in edit mode (`UC3`) and attempt to shrink `Term` dates so an assigned `Course` falls outside the new range. Verify update is blocked (`UC3` Flow 5c), while a valid expansion/title update persists cleanly. | `FR-06`, `FR-05` | `BR-02`, `BR-03`, `UC3` (Flows 2a, 5c), `UI-05`, `UI-06` | Pending |
| **TC-07** | Unit / Integration | **Restricted Term Deletion (`ON DELETE RESTRICT`):** Attempt to delete `Term 1 (Fall 2026)` containing assigned courses (`TD-ACAD-01`) via `UI-04` menu. Verify SQLite `ON DELETE RESTRICT` blocks deletion and displays an explanatory `SnackBar`. Next, delete empty `Term 2 (Spring 2027)` and confirm permanent removal from SQLite and `UI-04`. | `FR-07`, `NFR-03` | `BR-02`, `UC4` (Flow 3a), `UI-04` | Pending |

</details>

### 4.3 Course Management & Cascading Cleanup (`BR-02`, `BR-03`, `FR-08`–`FR-11`, `UC5`–`UC7`, `UC18`)

<details>

| Test Case ID | Test Type | Test Scenario & Verification Steps | Maps to FR/NFR | Traces To (BR / UC / UI) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-08** | Unit / Widget | **Create Course Under Parent Term & Required Fields:** From `UI-06` (Term Details), tap **+** to open `UI-08`. Enter valid `Course Title`, `Start Date`, `End Date`, `CourseStatus` (`inProgress`), `Instructor Name`, `Phone`, and `Email`, then tap **Save**. Verify foreign-key linkage (`term_id`) in SQLite `courses` and verify blank required fields or invalid `CourseStatus` values are rejected. | `FR-08`, `NFR-01` | `BR-02`, `UC5` (Flow 8a), `UI-06`, `UI-08` | Pending |
| **TC-09** | Unit / Widget | **Course-to-Term Inclusive Date Boundary Validation:** Attempt to create (`UC5`) or update (`UC6`) a `Course` under `Fall 2026` (`2026-08-24` to `2026-12-18`) with (a) `course.startDate` = `2026-08-23` (1 day early), (b) `course.endDate` = `2026-12-19` (1 day late), and (c) `course.endDate < course.startDate`. Verify `ValidationService` rejects all three, while exact boundary dates (`2026-08-24` to `2026-12-18`) succeed. | `FR-09` | `BR-03`, `UC5` (Flow 8b), `UC6` (Flow 5b), `UI-08` | Pending |
| **TC-10** | Widget / Integration | **View & Update Course & Global Courses List:** Open `UI-07` (All Courses via Drawer `UI-03`) to verify cross-term listing (`UC18`), then open `UI-09` (Course Details) to verify combined display of SQLite syllabus/assessments and Hive study notes. Modify instructor details and status via `UI-08` (`UC6`) and confirm updated persistence. | `FR-10` | `BR-02`, `UC6`, `UC18`, `UI-03`, `UI-07`, `UI-08`, `UI-09` | Pending |
| **TC-11** | Unit / Integration | **Cascading Cross-Store Course Deletion (`RSK-01`):** Delete `Systems Architecture` (containing 2 SQLite `Assessments`, 2 Hive `StudyNotes`, and scheduled OS notifications) via `UI-07` or `UI-06`. Verify SQLite cascades deletion to child `assessments`, `NotificationService` cancels pending alerts, and `CrossStoreCoordinator` purges all matching `courseId` keys from Hive `study_notes` leaving 0 orphans. | `FR-11`, `NFR-03` | `BR-02`, `UC7`, `RSK-01`, `UI-06`, `UI-07` | Pending |

</etails>

### 4.4 Assessment Management (`BR-02`, `BR-03`, `FR-12`–`FR-14`, `UC8`–`UC10`, `UC18`)

<details>

| Test Case ID | Test Type | Test Scenario & Verification Steps | Maps to FR/NFR | Traces To (BR / UC / UI) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-12** | Unit / Widget | **Create & Update Assessment & Global Assessments List:** From `UI-09` (Course Details), open `UI-10b` and create an `Assessment` (`Midterm Exam`, `objective`, valid start/end dates). Confirm persistence in SQLite `assessments` (`course_id` FK), visibility in `UI-09` and `UI-10a` (Global Assessments via Drawer `UC18`), and successful updates via `UC9`. Also verify blank required fields are blocked. | `FR-12`, `NFR-01` | `BR-02`, `UC8` (Flow 7a), `UC9`, `UC18`, `UI-09`, `UI-10a`, `UI-10b` | Pending |
| **TC-13** | Unit / Widget | **Assessment Date & Course Boundary Enforcement:** Attempt to create (`UC8`) or update (`UC9`) an Assessment under a parent Course (`2026-08-24` to `2026-12-18`) where (a) `endDate < startDate`, (b) `assessment.startDate` precedes `course.startDate` (`2026-08-23`), or (c) `assessment.endDate` exceeds `course.endDate` (`2026-12-19`). Verify `ValidationService` rejects all three and displays an error message, while single-day exams (`startDate == endDate`) within Course bounds succeed. | `FR-13` | `BR-03`, `UC8` (Flow 7b), `UC9` (Flow 5b), `UI-10b` | Pending |
| **TC-14** | Unit / Integration | **Delete Individual Assessment & Cancel Alerts:** Delete an individual `Assessment` from `UI-09` or `UI-10a` (`UC10`). Verify the row is deleted from SQLite `assessments`, pending local OS notifications for that `assessment.id` are cancelled, confirmation feedback appears, and the parent `Course` and sibling assessments remain intact. | `FR-14`, `NFR-03` | `BR-02`, `UC10`, `UI-09`, `UI-10a` | Pending |

</details>


### 4.5 Study Notes, Native Sharing & Contextual Help (`BR-02`, `BR-05`, `FR-15`–`FR-17`, `UC11`–`UC13`, `UC15`, `UC19`)

<details>

| Test Case ID | Test Type | Test Scenario & Verification Steps | Maps to FR/NFR | Traces To (BR / UC / UI) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-15** | Unit / Widget | **Create & Update Study Note in Hive (Required Title, Optional Body):** On `UI-11a`, create a `StudyNote` linked to `courseId` with (a) non-empty title + non-empty body and (b) non-empty title + blank body (`UC11` Flow 3a). Verify both persist in Hive `study_notes` with updated `updatedAt` timestamps and edit properly (`UC12`). Verify blank/whitespace `Note Title` is rejected with a validation `SnackBar`. | `FR-15`, `NFR-01` | `BR-02`, `UC11` (Flows 3a, 5a), `UC12`, `UI-09`, `UI-11a` | Pending |
| **TC-16** | Widget / Integration | **Read-Only Study Note View & Individual Note Deletion:** Open a saved note in `UI-11b` (`UC13`). Verify title and body fields are locked against accidental modification. Next, trigger **Delete Note** from `UI-11b` or `UI-09` menu and confirm the UUID entry is purged from Hive while the parent SQLite `Course` remains intact. | `FR-16` | `BR-02`, `UC13` (Flow 2a), `UI-09`, `UI-11b` | Pending |
| **TC-17** | Integration / Widget | **Native OS Email Note Sharing & Missing Client Fallback:** Tap **Share (✉)** on `UI-11b` (`UC15`) in Airplane Mode. Verify `ShareService` invokes `url_launcher` (`mailto:`) / `share_plus` passing `note.title` as subject and `note.body` as body while leaving the Hive record unchanged. On a device/mock with no email client configured (`UC15` Flow 4a), verify a graceful fallback message is shown without crashing. | `FR-17`, `NFR-01` | `BR-05`, `UC15` (Flow 4a), `RSK-05`, `UI-11b` | Pending |
| **TC-18** | Widget | **Offline In-App Contextual Screen Help (`?`):** Enter partial unsaved text into a form (`UI-05`, `UI-08`, or `UI-11a`), then tap the top-bar **Help (`?`)** icon (`UC19`). Verify the offline modal bottom sheet renders screen-specific guidance with zero network calls and closing it preserves all active form inputs. | `NFR-01` | `BR-02`, `UC19`, `UI-02`–`UI-12` | Pending |

</details>

### 4.6 Notifications, Search Snapshots & Backup/Restore (BR-04, BR-06, BR-07, FR-18 – FR-22, UC14, UC16, UC17, UC20, UC21)


<details>

| Test Case ID | Test Type | Test Scenario & Verification Steps | Maps to FR/NFR | Traces To (BR / UC / UI) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-19** | Integration / Widget | **Local Course & Assessment Notification Scheduling & Guardrails:** Open `UI-12d` (`UC14`) in Airplane Mode and schedule (a) start-only, (b) end-only, and (c) both start and end alerts via `flutter_local_notifications`. Verify OS alarms are queued. Also verify past dates are blocked (`UC14` Flow 4b) and disabled OS notification permissions trigger a settings redirect prompt (`UC14` Flow 4a). | `FR-18`, `NFR-01` | `BR-04`, `UC14` (Flows 2a, 4a, 4b), `RSK-05`, `UI-12d` | Pending |
| **TC-20** | Unit / Widget | **Offline Assessment Search & 7-Day / 30-Day Snapshots:** On `UI-12a` (`UC16`), filter seeded assessments by (a) **Weekly (Next 7 Days)** radio option, (b) **Monthly (Next 30 Days)** radio option, (c) parameterized keyword text (`LIKE`), and (d) parent `Course` dropdown. Verify exact boundary inclusion (day 0 and day 7/30), chronological ordering, empty-state display on 0 matches, and full list restoration on **Reset Search**. | `FR-19`, `NFR-01`, `NFR-02` | `BR-06`, `UC16` (Flows 2a–2c, 4a), `UI-12a` | Pending |
| **TC-21** | Unit / Widget | **Offline Study Note Keyword & Course Search:** On `UI-12b` (`UC17`), search Hive `study_notes` by (a) keyword matching `title` or `body` and (b) parent `Course` dropdown populated from SQLite. Verify accurate filtering, empty-state messaging on 0 matches, and full list restoration upon resetting filters. | `FR-20`, `NFR-01`, `NFR-02` | `BR-06`, `UC17` (Flows 2a–2b, 3a), `UI-12b` | Pending |
| **TC-22** | Unit / Integration | **Export Local SHA-256 Backup Archive:** On `UI-12c` (`UC21`), trigger **Export Local Backup** in Airplane Mode for both populated (`TD-ACAD-01`) and empty databases (`UC21` Flow 2a). Verify `CrossStoreCoordinator` generates `pacis_backup_YYYYMMDD_HHMMSS.json` containing `schemaVersion: 1`, valid `sha256Checksum`, SQLite tables, and Hive notes, and handles storage/permission errors cleanly (`UC21` Flow 3a). | `FR-21`, `NFR-01`, `NFR-03` | `BR-07`, `UC21` (Flows 2a, 3a), `RSK-02`, `UI-12c` | Pending |
| **TC-23** | Unit / Integration | **Atomic Backup Restore, Checksum Rejection & Rollback (`RSK-02`):** On `UI-12c` (`UC20`), import valid archive `TD-BAK-01`, confirm overwrite prompt, and verify SQLite and Hive restore atomically with referential integrity intact. Next, attempt to restore tampered archive `TD-BAK-02` (bad SHA-256), incompatible `TD-BAK-03` (`schemaVersion: 99`), and a simulated mid-write failure (`UC20` Flow 6a); confirm restore aborts and live data remains untouched. | `FR-22`, `NFR-01`, `NFR-03` | `BR-07`, `UC20` (Flows 4a, 5a, 6a), `RSK-02`, `UI-12c` | Pending |

</details>

### 4.7 Non-Functional & Architectural Verification (`NFR-01`–`NFR-05`)

<details>

| Test Case ID | Test Type | Test Scenario & Verification Steps | Maps to FR/NFR | Traces To (BR / UC / UI) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-24** | Integration | **100% Offline Autonomy & Zero Network Permissions:** Inspect `AndroidManifest.xml` and iOS `Info.plist` to confirm zero `INTERNET` permissions are declared for core workflows. Execute the full end-to-end smoke suite (`UC1`–`UC21`) on a physical/emulated device in **Airplane Mode** with Wi-Fi and cellular disabled; confirm a 100% pass rate with zero socket exceptions. | `NFR-01` | `BR-01`–`BR-07`, `UC1`–`UC21` | Pending |
| **TC-25** | Integration / Benchmark | **Cold-Start Latency & Sub-100ms Query Benchmark:** Measure cold application launch time from process start to `UI-01` interactive frame across 5 runs (target: $\le 1.5\text{s}$). Seed `TD-PERF-500` (500+ Assessments & 500+ Notes) and measure execution latency for 7-day/30-day deadline snapshots (`UC16`) and keyword note searches (`UC17`); confirm all queries complete in $\le 100\text{ms}$. | `NFR-02` | `BR-06`, `UC16`, `UC17` | Pending |
| **TC-26** | Unit / Integration | **Startup Orphan Reconciliation & Cross-Store Integrity (`RSK-01`):** Seed dangling `StudyNote` records in Hive referencing a non-existent `courseId` (simulating an interrupted course delete in `UC7` Flow 5a). Run application initialization (`main.dart`) and verify `CrossStoreCoordinator` purges all dangling Hive notes, leaving 0 orphaned records across SQLite and Hive. | `NFR-03`, `FR-11` | `BR-02`, `UC7` (Flow 5a), `RSK-01` | Pending |
| **TC-27** | Static Analysis / Unit | **Repository Decoupling & Automated Line Coverage Gate:** Run static import inspection across `lib/presentation/` to verify zero direct imports of `sqflite` or `hive` (`NFR-04`). Execute `flutter test --coverage` and inspect `lcov.info` to verify $\ge 80\%$ line coverage across `lib/data/`, `lib/domain/`, and `lib/application/` (`NFR-05`). | `NFR-04`, `NFR-05` | `PACIS-SDD-001` §2–3 | Pending |

</details>

## 5. Bidirectional Traceability Summary

<details>

| Business Rule (`PACIS-BRD-001`) | Software Requirements (`PACIS-SRS-001`) | Use Cases (`PACIS-UC-001`) | UI Screens (`PACIS-UI-001`) | Test Cases (`PACIS-QA-001`) |
| :--- | :--- | :--- | :--- | :--- |
| **BR-01:** Local Profile Security | `FR-01`, `FR-02`, `FR-03`, `NFR-01` | `UC1` | `UI-01`, `UI-02` | `TC-01`, `TC-02`, `TC-03`, `TC-24` |
| **BR-02:** Hierarchical Academic Organization | `FR-04`, `FR-06`, `FR-07`, `FR-08`, `FR-10`, `FR-11`, `FR-12`, `FR-14`, `FR-15`, `FR-16`, `NFR-03` | `UC2`–`UC13`, `UC18`, `UC19` | `UI-02`–`UI-11b` | `TC-04`, `TC-06`, `TC-07`, `TC-08`, `TC-10`, `TC-11`, `TC-12`, `TC-14`, `TC-15`, `TC-16`, `TC-18`, `TC-26` |
| **BR-03:** Automated Date & Chronology Validation | `FR-05`, `FR-09`, `FR-13` | `UC2`, `UC3`, `UC5`, `UC6`, `UC8`, `UC9` | `UI-05`, `UI-08`, `UI-10b` | `TC-05`, `TC-06`, `TC-09`, `TC-13` |
| **BR-04:** Proactive Deadline Alerts | `FR-18`, `NFR-01` | `UC14` | `UI-08`, `UI-10b`, `UI-12d` | `TC-19`, `TC-24` |
| **BR-05:** Peer Collaboration via Native Sharing | `FR-17`, `NFR-01` | `UC15` | `UI-11b` | `TC-17`, `TC-24` |
| **BR-06:** Snapshot Filtering & Search | `FR-19`, `FR-20`, `NFR-02` | `UC16`, `UC17` | `UI-12a`, `UI-12b` | `TC-20`, `TC-21`, `TC-25` |
| **BR-07:** Data Portability & Backup | FR-21, **FR-22**, NFR-01, NFR-03 | UC20, UC21 | UI-12c | TC-22, TC-23, TC-24 |
| **Cross-Cutting Architecture & Quality** | `NFR-01`, `NFR-02`, `NFR-03`, `NFR-04`, `NFR-05` | `UC1`–`UC21` | `UI-01`–`UI-12d` | `TC-24`, `TC-25`, `TC-26`, `TC-27` |

</details>

---

[← Back to UI Wireframes](UI-Wireframes) <br>
[← Back to Wiki Home](https://github.com/HeinoPortfolio/Pachaug-College-Information-System/wiki) <br>
[← Back to Code Repository](https://github.com/HeinoPortfolio/PaCIS-code)

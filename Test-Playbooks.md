<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

# Test Playbooks & End-User Manual: PaCIS

**Document IDs:** PACIS-PLAY-001 & PACIS-MAN-001  
**Version:** 1.0  
**Effective Date:** December 20, 2026  
**Status:** Phase 08 – User Documentation & QA Execution  
**Author:** Matthew Heino  
**Upstream Inputs:** [Use Case Catalog (`PACIS-UC-001`) ](Use-Case-Catalog)  | [UI Wireframes (`PACIS-UI-001`)](UI-Wireframes) | [Test Plan & Traceability Matrix (`PACIS-QA-001`) ](Test-Plan-and-Traceability-Matrix) 

---

## 1. Purpose & Navigation Guide

> This document pairs the **End-User Manual Draft (`PACIS-MAN-001`)** with step-by-step **Manual QA Test Playbooks (`PACIS-PLAY-001`)**. Every workflow maps directly from the 21 use cases (`UC1`–`UC21`) and 17 interface views (`UI-01`–`UI-12d`) so both students and QA reviewers can execute tasks offline without ambiguity.

### Screen-to-Use-Case Quick Map (`UI-01`–`UI-12d`)

* **Access & Navigation (`UI-01`–`UI-03`):** `UI-01` handles local login (`UC1`), `UI-02` displays the home overview (`UC19`), and `UI-03` opens the slide-out menu (`UC18`).
* **Academic Terms (`UI-04`–`UI-06`):** `UI-04` lists saved semesters (`UC2`–`UC4`), `UI-05` adds or edits term dates (`UC2`–`UC3`), and `UI-06` shows term summaries and assigned classes (`UC3`, `UC5`).
* **Courses (`UI-07`–`UI-09`):** `UI-07` shows all classes across semesters (`UC6`–`UC7`, `UC18`), `UI-08` edits class details and instructor contacts (`UC5`–`UC6`), and `UI-09` combines syllabus info, exams, and notes (`UC6`, `UC8`–`UC13`).
* **Assessments & Notes (`UI-10a`–`UI-11b`):** `UI-10a` and `UI-10b` manage exams and projects (`UC8`–`UC10`, `UC18`), while `UI-11a` and `UI-11b` handle note editing, read-only viewing, and email export (`UC11`–`UC13`, `UC15`).
* **Search, Alerts & Backups (`UI-12a`–`UI-12d`):** `UI-12a` and `UI-12b` filter deadlines and notes (`UC16`–`UC17`), `UI-12c` exports or restores local backups (`UC20`–`UC21`), and `UI-12d` schedules device reminders (`UC14`).


---

## 2. End-User Manual Draft (`PACIS-MAN-001`)

### 2.1 Signing In & Navigating Offline (`UC1`, `UC18`, `UC19`)

PaCIS runs completely offline on your phone or tablet—no campus Wi-Fi, cellular signal, or university portal login is needed.

#### Signing In (`UI-01` | `UC1`)
1. Open the PaCIS app to view the **Login Screen (`UI-01`)**.
2. Type your local **Username** and **Password**.
3. Tap **Login** to open your **Main Dashboard (`UI-02`)**.
   * *Tip:* Tap **Clear** at any time to wipe both fields and start over.
   * *Troubleshooting:* If either field is blank or does not match your saved local profile, an error banner appears at the bottom of the screen and you remain on `UI-01`.

#### Using the Menu & Screen Help (`UI-02`, `UI-03` | `UC18`, `UC19`)
1. Read the quick-start card on the **Main Dashboard (`UI-02`)** for an overview of your workspace.
2. Tap the **Menu (`≡`)** icon in the top-left corner to open the **Navigation Drawer (`UI-03`)** and jump directly to **Terms**, **Courses**, **Assessments**, **Search Assessments**, **Search Notes**, or **Backup & Data Management**.
3. Tap the **Help (`?`)** icon in the top-right bar on any screen (`UI-02`–`UI-12d`) to view offline instructions for that specific screen without losing any unsaved text you have typed.

---

### 2.2 Managing Academic Terms (`UC2`–`UC4`)

Academic Terms act as top-level folders (such as *Fall 2026* or *Spring 2027*) that hold your enrolled classes.

#### Creating a New Term (`UI-04`, `UI-05` | `UC2`)
1. Open the **Navigation Drawer (`UI-03`)** and select **Terms** to open the **Terms List (`UI-04`)**.
2. Tap the **Add (`+`)** icon to open **Add/Edit Term (`UI-05`)**.
3. Enter a **Term Title** (for example, `Fall 2026`).
4. Tap **Start Date**, choose the first day of the semester on the calendar picker, and confirm.
5. Tap **End Date**, choose the last day of the semester, and confirm.
6. Tap **Save** to add the term card to `UI-04`.
   * *Validation Rule:* Every field is required, and the **End Date** must be on or after the **Start Date**. Tap the **Back** arrow before saving if you want to cancel without saving.

#### Viewing or Editing a Term (`UI-05`, `UI-06` | `UC3`)
1. On the **Terms List (`UI-04`)**, tap the **Options (`⋮`)** icon on a term card.
2. Choose **View Term Details** to open **Term Details (`UI-06`)** and see the term's dates along with its assigned courses.
3. Choose **Update Term** to open **Add/Edit Term (`UI-05`)**, adjust the title or dates, and tap **Save**.
   * *Validation Rule:* If courses are already inside the term, you cannot shrink the term's start or end dates to cut off an existing course.

#### Deleting an Empty Term (`UI-04` | `UC4`)
1. On the **Terms List (`UI-04`)**, tap **Options (`⋮`)** on the term you want to remove and select **Delete Term**.
2. If no courses are assigned to that term, PaCIS removes it permanently and displays a confirmation message.
   * *Protection Rule:* If one or more courses are still assigned to the term, PaCIS blocks deletion and reminds you to remove or reassign those courses first.

---

### 2.3 Managing Courses (`UC5`–`UC7`, `UC18`)

Every course belongs to a parent Academic Term and serves as the main hub for that class's assessments and study notes.

#### Adding a Course to a Term (`UI-06`, `UI-08` | `UC5`)
1. Open **Term Details (`UI-06`)** for the target semester and tap the **Add (`+`)** icon to open **Add/Edit Course (`UI-08`)**.
2. Enter the **Course Title**.
3. Tap **Start Date** and **End Date** to select the class dates from the calendar picker.
4. Choose a **Course Status** (*In Progress*, *Completed*, *Dropped*, or *Plan to Take*).
5. Enter your **Instructor Name**, **Phone Number**, and **Email Address**.
6. Tap **Save** to attach the course to the term.
   * *Validation Rule:* All fields are required, the course **End Date** must be on or after its **Start Date**, and both dates must fall inside the parent term's start and end dates.

#### Viewing or Updating a Course (`UI-07`, `UI-08`, `UI-09` | `UC6`, `UC18`)
1. Open **All Courses (`UI-07`)** from the **Navigation Drawer (`UI-03`)**—or view the course list inside **Term Details (`UI-06`)**—and tap **Options (`⋮`)** on a course card.
2. Select **View Course Details** to open **Course Details (`UI-09`)**, where you can inspect the instructor info, scheduled assessments, and linked study notes on one screen.
3. Select **Update Course** to open **Add/Edit Course (`UI-08`)**, change any field, and tap **Save**.

#### Deleting a Course (`UI-06`, `UI-07` | `UC7`)
1. Tap **Options (`⋮`)** on a course card in `UI-06` or `UI-07` and select **Delete**.
2. Confirm if prompted. PaCIS permanently deletes the course, removes all of its child assessments, deletes all linked study notes, and cancels any pending alerts for that class.

---

### 2.4 Managing Assessments (`UC8`–`UC10`, `UC18`)

Track exams, quizzes, and projects under each course so upcoming deadlines appear automatically in your schedule.

#### Adding an Assessment (`UI-09`, `UI-10b` | `UC8`)
1. Open **Course Details (`UI-09`)**, tap **Options (`⋮`)**, and select **Add an Assessment** to open **Add/Edit Assessment (`UI-10b`)**.
2. Enter the **Assessment Title** (for example, `Midterm Exam`).
3. Pick the **Start Date** and **End Date** (or pick the same date for a single-day exam).
4. Select the **Assessment Type** (*Objective* or *Performance*).
5. Tap **Save**, then tap **Back** if needed to view the assessment listed on `UI-09`.
   * *Validation Rule:* All fields are required, the **End Date** must be on or after the **Start Date**, and both dates must sit inside the parent course's start and end dates.

#### Viewing, Editing, or Deleting an Assessment (`UI-09`, `UI-10a`, `UI-10b` | `UC9`, `UC10`, `UC18`)
1. Locate the assessment card inside **Course Details (`UI-09`)** or open **All Assessments (`UI-10a`)** via the **Navigation Drawer (`UI-03`)**.
2. Tap **Options (`⋮`)** on the assessment card and choose **Update** to edit fields on **Add/Edit Assessment (`UI-10b`)**, then tap **Save**.
3. Choose **Delete** from the card's **Options (`⋮`)** menu to remove that single assessment and cancel its pending reminders without affecting the parent course.

---

### 2.5 Managing Study Notes (`UC11`–`UC13`)

Capture lecture notes and checklists under any course for instant offline review between classes.

#### Adding or Editing a Study Note (`UI-09`, `UI-11a` | `UC11`, `UC12`)
1. On **Course Details (`UI-09`)**, tap **Options (`⋮`)** and select **Add a Note** to open **Add/Edit Note (`UI-11a`)**.
2. Enter a required **Note Title** and type optional lecture notes into the **Note Body** field.
3. Tap **Save** to store the note under that course.
4. To edit later, tap **Options (`⋮`)** on any note card, choose **Update Note**, modify the title or body on `UI-11a`, and tap **Save**.
   * *Validation Rule:* **Note Title** cannot be blank, though **Note Body** may be left empty.

#### Reading or Deleting a Study Note (`UI-09`, `UI-11b` | `UC13`)
1. Tap **Options (`⋮`)** on a note card and select **View Note Details** to open **Read-Only Note Details (`UI-11b`)**, where text is locked so you cannot accidentally alter your notes while studying.
2. Tap **Back** when finished, or select **Delete Note** from the note card's **Options (`⋮`)** menu to permanently remove the note while keeping its parent course intact.


---

### 2.6 Reminders, Email Sharing, Search & Backups (`UC14`–`UC17`, `UC20`–`UC21`)

#### Scheduling Local Reminders (`UI-12d` | `UC14`)
1. Tap the **Notification** icon while adding/editing a course (`UI-08`) or assessment (`UI-10b`), or choose **Add Course/Assessment Notification** from a card's **Options (`⋮`)** menu to open **Schedule Notifications (`UI-12d`)**.
2. To schedule a start reminder, tap **Start Date**, choose a future date on the calendar picker, and tap **Set Start Date**.
3. To schedule a due/end reminder, tap **End Date**, choose a future date on the calendar picker, and tap **Set End Date**.
4. Tap **Back** once your confirmation banner appears.
   * *Note:* You can set just one alert or both alerts. Alerts fire offline via your device's local notification system—if device notifications are disabled, PaCIS prompts you to enable them in system settings.

#### Sharing a Study Note via Email (`UI-11b` | `UC15`)
1. Open a note's **Options (`⋮`)** menu (or view it on **Read-Only Note Details (`UI-11b`)**) and select **Share the Note** (or tap the **Share (`✉`)** icon).
2. PaCIS opens your device's native email or share sheet with the **Note Title** filled in as the subject line and the **Note Body** filled in as the message text.
3. Choose your email app, enter a classmate's email address, and send (or queue offline in your outbox).
   * *Note:* If no email app is configured on your device, PaCIS displays a helpful alert instead of crashing.

#### Searching & Filtering Assessments (`UI-12a` | `UC16`)
1. Open the **Navigation Drawer (`UI-03`)** and select **Search Assessments** to open **Search & Filter Assessments (`UI-12a`)**.
2. Filter upcoming deadlines in three ways:
   * **Weekly or Monthly Snapshot:** Choose the **Weekly** (next 7 days) or **Monthly** (next 30 days) radio button and tap **Select Weekly or Monthly Report**.
   * **Keyword Search:** Tap the **Search (`🔍`)** icon and enter words from an assessment title.
   * **Course Filter:** Pick a class from the course dropdown and tap **Select Course**.
3. Tap **Reset Search** at any time to clear active filters and view your full assessment list again.

#### Searching & Filtering Study Notes (`UI-12b` | `UC17`)
1. Open the **Navigation Drawer (`UI-03`)** and select **Search Notes** to open **Search & Filter Study Notes (`UI-12b`)**.
2. Tap the **Search (`🔍`)** icon and type a keyword to match against note titles and bodies, or choose a class from the course dropdown and tap **Select Course**.
3. Tap **Reset Search** to clear your filters and return to all saved notes.

#### Exporting & Restoring Local Backups (`UI-12c` | `UC20`, `UC21`)
1. Open the **Navigation Drawer (`UI-03`)** and select **Backup & Data Management** to open **Backup & Data Management (`UI-12c`)**.
2. **To Export (`UC21`):** Tap **Export Local Backup**, choose a local folder (such as *Downloads*) in your device's file dialog, and save the timestamped `.json` archive (`pacis_backup_YYYYMMDD_HHMMSS.json`).
3. **To Restore (`UC20`):** Tap **Restore from Backup**, select a valid `.json` backup archive in the file picker, review the overwrite warning, and confirm.
   * *Safety Check:* PaCIS verifies the archive's schema version and SHA-256 checksum before changing any records—corrupted or tampered files are automatically rejected so your existing schedule stays safe.


---

## 3. Manual QA Test Playbooks (`PACIS-PLAY-001`)

**Execution Rule:** Run every playbook below on a mobile device or simulator with **Airplane Mode enabled** (Wi-Fi and cellular turned off) to verify zero network dependency (`NFR-01`).

### Playbook 1 (`PB-01`): Local Login & Form Guardrails
* **Scope:** `UC1` | Screens: `UI-01`, `UI-02` | Tests: `TC-01`–`TC-03`
* **Setup:** Pre-load a local student account (`leo.vance`) into the device database (`TD-AUTH-01`).
* **Execution Steps:**
  1. Launch the app and type text into both inputs on `UI-01`, then press **Clear**.
     * **Pass Criteria:** Both fields empty immediately and cursor focus jumps back to the username box (`TC-03`).
  2. Leave one or both fields empty—or enter spaces only—and press **Login**.
     * **Pass Criteria:** Screen stays on `UI-01` and a brief error banner appears (`TC-02`).
  3. Enter an incorrect password and press **Login**.
     * **Pass Criteria:** Access is blocked and an error banner displays without crashing (`TC-02`).
  4. Enter the valid username and password and press **Login**.
     * **Pass Criteria:** App authenticates offline and opens `UI-02` (`TC-01`).

---

### Playbook 2 (`PB-02`): Term Creation, Date Bounds & Protected Deletion
* **Scope:** `UC2`–`UC4` | Screens: `UI-04`, `UI-05`, `UI-06` | Tests: `TC-04`–`TC-07`
* **Setup:** Signed in on `UI-02` with `TD-ACAD-01` seeded (one populated semester and one empty semester).
* **Execution Steps:**
  1. Open `UI-04` via the side menu, tap **+**, and try saving on `UI-05` with blank fields or an end date earlier than the start date.
     * **Pass Criteria:** Save is blocked and a validation message appears (`TC-04`, `TC-05`).
  2. Enter a valid term title and date range (including same-day start/end boundary) and tap **Save**.
     * **Pass Criteria:** New term card renders in chronological order on `UI-04` (`TC-04`, `TC-05`).
  3. Open `UI-05` in edit mode for a populated term and try shrinking its dates so an assigned class falls outside the window.
     * **Pass Criteria:** Update is rejected with a date-conflict prompt (`TC-06`).
  4. From `UI-04`, tap **⋮** → **Delete Term** on the populated term, then repeat on the empty term.
     * **Pass Criteria:** Populated term deletion is blocked with an explanatory alert; empty term deletes cleanly (`TC-07`).

---

### Playbook 3 (`PB-03`): Course Lifecycle & Cross-Store Cascading Purge
* **Scope:** `UC5`–`UC7`, `UC18` | Screens: `UI-06`–`UI-09` | Tests: `TC-08`–`TC-11`
* **Setup:** Active parent semester open on `UI-06` containing at least one class with linked exams, notes, and scheduled alerts.
* **Execution Steps:**
  1. Tap **+** on `UI-06` to open `UI-08` and try saving a class with blank instructor details or dates outside the parent semester window.
     * **Pass Criteria:** Save fails and displays a boundary or required-field alert (`TC-08`, `TC-09`).
  2. Enter valid class details using exact parent semester start/end boundary dates and tap **Save**.
     * **Pass Criteria:** Class appears on `UI-06` and in the global list on `UI-07` (`TC-08`, `TC-10`).
  3. Open `UI-09` for that class, verify combined syllabus, exam, and note sections, then edit instructor details via `UI-08`.
     * **Pass Criteria:** Updated details persist across `UI-07` and `UI-09` (`TC-10`).
  4. Trigger **⋮** → **Delete** on a class that owns exams, study notes, and pending alerts.
     * **Pass Criteria:** Class and child exams are removed, pending alerts cancel, and zero orphaned notes remain in local storage (`TC-11`).

---

### Playbook 4 (`PB-04`): Assessment CRUD & Course Date Containment
* **Scope:** `UC8`–`UC10`, `UC18` | Screens: `UI-09`, `UI-10a`, `UI-10b` | Tests: `TC-12`–`TC-14`
* **Setup:** Existing parent class open on `UI-09`.
* **Execution Steps:**
  1. Tap **⋮** → **Add an Assessment** to open `UI-10b` and try saving with missing fields, `endDate < startDate`, or dates outside the parent class range.
     * **Pass Criteria:** Validation blocks the write and keeps the form open (`TC-12`, `TC-13`).
  2. Save a valid single-day exam (`startDate == endDate`) inside the parent class window.
     * **Pass Criteria:** Assessment card appears on both `UI-09` and the global `UI-10a` list (`TC-12`, `TC-13`).
  3. Open `UI-10b` via **⋮** → **Update** to modify the assessment type, save, and then delete the single assessment via **⋮** → **Delete**.
     * **Pass Criteria:** Edits persist properly; deletion removes only that assessment and its alerts while leaving the parent class intact (`TC-12`, `TC-14`).


---

### Playbook 5 (`PB-05`): Study Notes, Read-Only Lock & Contextual Help
* **Scope:** `UC11`–`UC13`, `UC19` | Screens: `UI-09`, `UI-11a`, `UI-11b`, `UI-02`–`UI-12d` | Tests: `TC-15`, `TC-16`, `TC-18`
* **Setup:** Existing parent class open on `UI-09`.
* **Execution Steps:**
  1. Tap **⋮** → **Add a Note** to open `UI-11a` and attempt saving with a blank title.
     * **Pass Criteria:** Save is blocked and a title-required alert displays (`TC-15`).
  2. Type partial text into `UI-11a`, tap the top-bar **Help (`?`)** icon, read the offline help sheet, and tap **Close**.
     * **Pass Criteria:** Screen-specific help loads offline and all unsaved form text remains intact (`TC-18`).
  3. Save one note with a title plus body, and a second note with a title and blank body (`UC11` Flow `3a`).
     * **Pass Criteria:** Both notes persist under the class on `UI-09` (`TC-15`).
  4. Open a saved note on `UI-11b` via **⋮** → **View Note Details**, attempt tapping inside the text fields, then return and delete the note via **⋮** → **Delete Note**.
     * **Pass Criteria:** `UI-11b` blocks inline edits; deletion removes the note while keeping the parent class intact (`TC-16`).

---

### Playbook 6 (`PB-06`): Native OS Alerts & Email Share Bridges
* **Scope:** `UC14`, `UC15` | Screens: `UI-11b`, `UI-12d` | Tests: `TC-17`, `TC-19`
* **Setup:** Test in **Airplane Mode** across two states: (a) OS notifications enabled + email app configured, and (b) OS notifications disabled + no email client installed.
* **Execution Steps:**
  1. Open `UI-12d` from a course or assessment and try scheduling an alert for a date in the past.
     * **Pass Criteria:** App blocks the past date and prompts for a future date (`TC-19`).
  2. Schedule a start-only alert, an end-only alert, and a dual start/end alert for future dates with permissions enabled, then repeat with OS notification permissions turned off.
     * **Pass Criteria:** Valid future alerts queue offline; denied permissions show a settings prompt without crashing (`TC-19`).
  3. On `UI-11b` (or a note card's **⋮** menu), tap **Share (`✉`)** / **Share the Note** first with an email app installed and second with no email client configured.
     * **Pass Criteria:** Email composer pre-fills note title as subject and note body as text; missing email app shows a graceful fallback message (`TC-17`).

---

### Playbook 7 (`PB-07`): Offline Search & Deadline Snapshots
* **Scope:** `UC16`, `UC17` | Screens: `UI-12a`, `UI-12b` | Tests: `TC-20`, `TC-21`, `TC-25`
* **Setup:** Seed `TD-ACAD-01` (items due within 7 days, within 30 days, and beyond 30 days) or `TD-PERF-500` (500+ records).
* **Execution Steps:**
  1. Open `UI-12a` (**Search Assessments**) and test **Weekly (Next 7 Days)**, **Monthly (Next 30 Days)**, keyword text (`🔍`), and parent course dropdown filters.
     * **Pass Criteria:** Results match exact boundary dates in chronological order under 100ms (`TC-20`, `TC-25`).
  2. Enter a non-matching keyword on `UI-12a`, then tap **Reset Search**.
     * **Pass Criteria:** Empty-state message displays on zero hits; **Reset Search** restores the full assessment list (`TC-20`).
  3. Open `UI-12b` (**Search Notes**) and test keyword search across note titles/bodies, parent course dropdown filtering, zero-match empty state, and **Reset Search**.
     * **Pass Criteria:** Matching notes filter accurately under 100ms and reset cleanly (`TC-21`, `TC-25`).

---

### Playbook 8 (`PB-08`): Local Backup Export, Checksum Validation & Rollback
* **Scope:** `UC20`, `UC21` | Screens: `UI-12c` | Tests: `TC-22`, `TC-23`
* **Setup:** Open `UI-12c` (**Backup & Data Management**) with live records present plus test archive fixtures `TD-BAK-01` (valid), `TD-BAK-02` (tampered checksum), and `TD-BAK-03` (incompatible schema).
* **Execution Steps:**
  1. Tap **Export Local Backup** on `UI-12c` (test both with populated records and on a fresh empty database) and save via the native file dialog.
     * **Pass Criteria:** Timestamped `pacis_backup_YYYYMMDD_HHMMSS.json` saves locally with valid metadata and checksum (`TC-22`).
  2. Tap **Restore from Backup** and select tampered archive `TD-BAK-02` or incompatible archive `TD-BAK-03`.
     * **Pass Criteria:** Import aborts with a descriptive error and leaves all live records untouched (`TC-23`).
  3. Tap **Restore from Backup**, select valid archive `TD-BAK-01`, first tap **Cancel** at the overwrite prompt, then repeat and tap **Confirm**.
     * **Pass Criteria:** Canceling leaves data unchanged; confirming restores terms, courses, assessments, and notes atomically with intact links (`TC-23`).

---

[← Back to Wiki Home](https://github.com/HeinoPortfolio/Pachaug-College-Information-System/wiki)  
[← Back to Code Repository](https://github.com/HeinoPortfolio/PaCIS-code)





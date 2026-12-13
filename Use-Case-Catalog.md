<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">


# Use Case Catalog (UC1–UC21): Pachaug College Information System (PaCIS)

**Document ID:** PACIS-UC-001 <br>
**Version:** 1.0  <br>
**Author:** Matthew Heino  <br>
**Upstream Inputs:** [Business Requirements Document (`PACIS-BRD-001`)](Business-Requirements) | [Operational Scenario (`PACIS-OPS-00100`)](Operational-Scenario) <br>
**Downstream Documents:** [Software Requirements Specification (`PACIS-SRS-001`)](Software-Requirements-Specification) | [Test Plan & Traceability Matrix (`PACIS-QA-001`)](Test-Plan-and-Traceability-Matrix) <br> 

## 1. Document Purpose & Reviewer Guide

> This Use Case Catalog serves as the behavioral bridge between high-level business rules (**PACIS-BRD-001**) and technical software specifications (**PACIS-SRS-001**), defining all 21 end-to-end user workflows (**UC1–UC21**) for the **Pachaug College Information System (PaCIS v1.0)**.

### For Recruiters & Engineering Reviewers
* **Legacy-to-Modern Migration:** Demonstrates how an earlier native Android Java academic scheduler was systematically reverse-engineered and modernized into a clean, offline-first **Flutter/Dart** architecture.
* **Polyglot Persistence Rigor:** Illustrates coordinated state management across two distinct local storage engines—**SQLite** for relational academic hierarchies (Terms, Courses, Assessments) and **Hive** for fast key-value Study Notes—including complex cross-store operations like cascading deletions (**UC7**) and atomic backup/restore (**UC20–UC21**).
* **Defensive Edge-Case Design:** Every use case explicitly documents preconditions, happy paths, exception flows, and postconditions, establishing a direct 1-to-1 baseline for automated unit and widget testing in **PACIS-QA-001**.

> **How to Navigate This Page:** Use the **Master Index Table** below for a 10-second overview of system scope and requirement traceability, or expand any individual use case accordion to inspect step-by-step interactions and validation rules.




## 1. Use Case Summary

| UC ID | Use Case Name | Primary Actor | Storage Engine | Traces To |
| :---: | :--- | :--- | :---: | :--- |
| **UC1** | Local Profile Setup & Login | Student (Leo) | SQLite | BR-01, FR-01, FR-02, FR-03 |
| **UC2** | Create Academic Term | Student (Leo) | SQLite | BR-02, BR-03, FR-04, FR-05 |
| **UC3** | View & Update Academic Term | Student (Leo) | SQLite | BR-02, BR-03, FR-05, FR-06 |
| **UC4** | Delete Academic Term | Student (Leo) | SQLite | BR-02, FR-07 |
| **UC5** | Add Course to Term | Student (Leo) | SQLite | BR-02, BR-03, FR-08, FR-09 |
| **UC6** | View & Update Course | Student (Leo) | SQLite & Hive | BR-02, BR-03, FR-09, FR-10 |
| **UC7** | Delete Course (Cascading Cleanup) | Student (Leo) | SQLite & Hive | BR-02, FR-11, NFR-03 |
| **UC8** | Add Assessment to Course | Student (Leo) | SQLite | BR-02, BR-03, FR-12, FR-13 |
| **UC9** | View & Update Assessment | Student (Leo) | SQLite | BR-02, BR-03, FR-12, FR-13 |
| **UC10** | Delete Assessment | Student (Leo) | SQLite | BR-02, FR-14 |
| **UC11** | Add Study Note to Course | Student (Leo) | Hive | BR-02, FR-15 |
| **UC12** | Update Study Note | Student (Leo) | Hive | BR-02, FR-15 |
| **UC13** | View & Delete Study Note | Student (Leo) | Hive | BR-02, FR-16 |
| **UC14** | Schedule Course or Assessment Notification | Student (Leo) | SQLite & Native OS | BR-04, FR-18 |
| **UC15** | Share Study Note via Native Email | Student (Leo) | Hive & Native OS | BR-05, FR-17 |
| **UC16** | Search & Filter Assessments | Student (Leo) | SQLite | BR-06, FR-19, NFR-02 |
| **UC17** | Search & Filter Study Notes | Student (Leo) | Hive & SQLite | BR-06, FR-20, NFR-02 |
| **UC18** | View Global Courses & Assessments Lists | Student (Leo) | SQLite | BR-02, FR-10, FR-12 |
| **UC19** | Access In-App Contextual Screen Help | Student (Leo) | Local UI / Static Assets | BR-02, NFR-01 |
| **UC20** | Restore Local Database from Backup | Student (Leo) | SQLite & Hive | BR-07, FR-21, NFR-01, NFR-03 |
| **UC21** | Export Local Database Backup | Student (Leo) | SQLite & Hive | BR-07, FR-21, NFR-01, NFR-03 |


## 2. Detailed Use Case Specifications
### 2.1 Local Profile & Authentication

<details>
<summary><b>UC1: Local Profile Setup & Login</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local SQLite Persistence Engine |
| **Traces To** | `BR-01`, `FR-01`, `FR-02`, `FR-03`, `NFR-01` |
| **UI Wireframe** | *TBD (Legacy Reference: Figure 1 – Login Screen)* |

**Goal:** Authenticate locally against a stored SQLite user profile without network connectivity to access personal academic records.

#### Preconditions
1. The PaCIS application is installed on the user's mobile device.
2. A local user profile record exists in the SQLite database.
3. The application is currently displaying the Login Screen.

#### Basic Flow
1. The Student enters their username into the **Username** field.
2. The Student enters their password into the **Password** field.
3. The Student taps the **Login** button.
4. The system queries the local SQLite database offline to validate the credentials against the stored user profile.
5. The system confirms the credentials match and navigates the Student to the Main Navigation Screen.

#### Alternative & Exception Flows
**2a. Clear Form (`FR-03`):** At any point before logging in, the Student taps **Clear**. The system wipes both input fields and resets focus to the Username field. <br>
**4a. Blank or Invalid Credentials (`FR-02`):** One or both fields are empty, or no matching record is found in SQLite. The system blocks navigation, displays a transient error message for a few seconds, and returns to Step 1.

#### Postconditions
🟢 **Success:** The Student is authenticated locally and positioned on the Main Navigation Screen. <br>
🔴 **Failure:** No session is started, and the Student remains on the Login Screen.

</details>

### 2.2 Academic Term Management

<details>
<summary><b>UC2: Create Academic Term</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local SQLite Persistence Engine, Native OS Date Picker |
| **Traces To** | `BR-02`, `BR-03`, `FR-04`, `FR-05`, `NFR-01` |
| **UI Wireframe** | *TBD (Legacy Reference: Figures 4–6 – Terms & Add a New Term)* |

**Goal:** Create and save a new academic term with valid start and end dates in SQLite to establish the top-level container for courses.

#### Preconditions
1. The Student is authenticated and on the Main Navigation Screen.
2. The SQLite database is initialized and accessible locally.

#### Basic Flow
1. The Student opens the navigation menu and selects **Terms** to view the Terms Screen.
2. The Student taps the **Add (+)** icon to open the Add a New Term Screen.
3. The Student enters a name into the **Term Title** field (e.g., *Fall 2026*).
4. The Student taps the **Start Date** field, selects a date from the native OS date picker, and confirms.
5. The Student taps the **End Date** field, selects a date from the native OS date picker, and confirms.
6. The Student taps the **Save** icon.
7. The system validates that all fields are populated and that the End Date does not precede the Start Date.
8. The system inserts the new Term record into SQLite and returns the Student to the Terms Screen, displaying the new Term card.

#### Alternative & Exception Flows
* **7a. Missing Required Fields (`FR-04`):** The Term Title, Start Date, or End Date is left blank. The system blocks saving, displays an error message prompting the Student to complete all fields, and stays on the Add a New Term Screen.
* **7b. Invalid Date Chronology (`FR-05`):** The selected End Date is earlier than the Start Date. The system rejects the entry, displays a validation error message, and stays on the Add a New Term Screen so the Student can correct the dates.
* **2a. Cancel Creation:** The Student taps the **Back** arrow before saving. The system discards any unsaved inputs and returns to the Terms Screen.

#### Postconditions
🟢 **Success:** A new Academic Term record is persisted in SQLite and appears in the Terms list. <br>
🔴 **Failure:** No record is written to SQLite, and the database remains unchanged.

</details>
<details>
<summary><b>UC3: View & Update Academic Term</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local SQLite Persistence Engine, Native OS Date Picker |
| **Traces To** | `BR-02`, `BR-03`, `FR-05`, `FR-06`, `NFR-01` |
| **UI Wireframe** | *TBD (Legacy Reference: Figures 6–8 – Term Card, Edit Term & Term Details)* |

**Goal:** View the details of an existing academic term or modify its title, start date, or end date in SQLite while preserving chronological validity.

#### Preconditions
1. The Student is authenticated and on the Terms Screen.
2. At least one Academic Term record exists in the SQLite database.

#### Basic Flow (Happy Path)
1. The Student locates the target Term card on the Terms Screen and taps its **Options (⋮)** icon.
2. The Student selects **Update Term** from the menu to open the Edit Term Information Screen, pre-populated with the Term's current title and dates.
3. The Student modifies the **Term Title**, **Start Date**, or **End Date** as needed using the text input or native OS date picker.
4. The Student taps the **Save** icon.
5. The system validates that all fields are populated and that the updated End Date does not precede the Start Date.
6. The system updates the Term record in SQLite and returns the Student to the Terms Screen, displaying the updated Term card.

#### Alternative & Exception Flows
* **2a. View Term Details Only (`FR-06`):** Instead of Update Term, the Student selects **View Term Details** from the options menu. The system navigates to the Term Details Screen displaying the Term's title, start/end dates, and any assigned Courses.
* **5a. Missing Required Fields (`FR-06`):** The Student clears the Term Title or a date field before saving. The system blocks the update, displays an error message, and stays on the Edit Term Information Screen.
* **5b. Invalid Date Chronology (`FR-05`):** The updated End Date is earlier than the Start Date. The system rejects the update, displays a validation error message, and stays on the Edit Term Information Screen.
* **5c. Existing Course Date Conflict (`BR-03`):** If the Term already contains Courses and the updated Term dates no longer encompass a child Course's start or end date, the system blocks the update and prompts the Student to adjust the dates.
* **3a. Cancel Edit:** The Student taps the **Back** arrow before saving. The system discards unsaved changes and returns to the Terms Screen.

#### Postconditions
🟢 **Success:** The Academic Term record in SQLite reflects the updated values, and all child Course date boundaries remain valid. <br>
🔴 **Failure:** The existing Term record in SQLite remains unchanged.

</details>

<details>
<summary><b>UC4: Delete Academic Term</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local SQLite Persistence Engine |
| **Traces To** | `BR-02`, `FR-07`, `NFR-01`, `NFR-03` |
| **UI Wireframe** | *TBD (Legacy Reference: Figure 6 – Term Card Options Menu)* |

**Goal:** Remove an unused academic term from SQLite while preventing deletion if courses are still assigned to it.

#### Preconditions
1. The Student is authenticated and on the Terms Screen.
2. At least one Academic Term record exists in the SQLite database.

#### Basic Flow
1. The Student locates the target Term card on the Terms Screen and taps its **Options (⋮)** icon.
2. The Student selects **Delete Term** from the options menu.
3. The system queries SQLite to verify that zero Courses are currently associated with the selected Term.
4. Confirming no child Courses exist, the system deletes the Term record from SQLite.
5. The system displays a confirmation message and refreshes the Terms Screen without the deleted Term card.

#### Alternative & Exception Flows
* **3a. Term Has Assigned Courses (`FR-07`):** The SQLite check finds one or more Courses linked to the Term. The system blocks the deletion, displays an explanatory error message stating that courses must be removed first, and keeps the Term intact on the Terms Screen.

#### Postconditions
🟢 **Success:** The empty Academic Term record is permanently removed from SQLite. <br>
🔴 **Failure:** The Academic Term record and all linked Courses remain intact in SQLite.

</details>

### 2.3 Course Management

<details>
<summary><b>UC5: Add Course to Term</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local SQLite Persistence Engine, Native OS Date Picker |
| **Traces To** | `BR-02`, `BR-03`, `FR-08`, `FR-09`, `NFR-01` |
| **UI Wireframe** | *TBD (Legacy Reference: Figures 8–10 – Term Details & Add a Course)* |

**Goal:** Create and assign a new course under a parent academic term in SQLite while enforcing term date boundaries.

#### Preconditions
1. The Student is authenticated and viewing the **Term Details Screen** for an existing Academic Term.
2. At least one parent Academic Term exists in SQLite (courses cannot be created without a parent term).

#### Basic Flow
1. On the Term Details Screen, the Student taps the **Add (+)** icon to open the Add a Course Screen.
2. The Student enters the **Course Title**.
3. The Student taps **Start Date**, selects a date from the native OS date picker, and confirms.
4. The Student taps **End Date**, selects a date from the native OS date picker, and confirms.
5. The Student selects a **Course Status** (e.g., *In Progress*, *Completed*, *Dropped*, *Plan to Take*).
6. The Student enters or selects the **Instructor** details (name, phone number, email).
7. The Student taps the **Save** icon.
8. The system validates that all required fields are filled, the Course End Date does not precede the Start Date, and both dates fall inclusively within the parent Term's Start and End Dates.
9. The system inserts the Course record into SQLite with a foreign-key link to the parent Term and returns to the Term Details Screen displaying the new Course.

#### Alternative & Exception Flows
* **8a. Missing Required Fields (`FR-08`):** One or more required fields (title, dates, status, or instructor) are blank. The system blocks saving, displays a validation error message, and stays on the Add a Course Screen.
* **8b. Course Dates Outside Term Boundaries (`FR-09`):** The Course Start Date is earlier than the parent Term's Start Date, the Course End Date is later than the parent Term's End Date, or the Course End Date precedes its Start Date. The system rejects the entry, displays a date boundary error message, and stays on the Add a Course Screen.
* **7a. Set Course Notification During Creation (`UC14`):** Before or after saving, the Student taps the **Notification** icon to launch **UC14 (Schedule Course or Assessment Notification)** for the course's start and/or end dates.
* **2a. Cancel Creation:** The Student taps the **Back** arrow before saving. The system discards unsaved inputs and returns to the Term Details Screen.

#### Postconditions
🟢 **Success:** A new Course record is saved in SQLite under the parent Term and is visible on both the Term Details Screen and the All Courses Screen.<br>
🔴 **Failure:** No Course record is written to SQLite.

</details>
<details>
<summary><b>UC6: View & Update Course</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local SQLite Engine, Local Hive Engine, Native OS Date Picker |
| **Traces To** | `BR-02`, `BR-03`, `FR-09`, `FR-10`, `NFR-01` |
| **UI Wireframe** | *TBD (Legacy Reference: Figures 11–12 – Update Course & Course Details)* |

**Goal:** View a course's full syllabus details (including associated assessments and study notes) or update its attributes in SQLite while maintaining parent term date boundaries.

#### Preconditions
1. The Student is authenticated and viewing either the **All Courses Screen** (via the main navigation menu) or the **Term Details Screen**.
2. At least one Course record exists in SQLite.

#### Basic Flow
1. The Student locates the target Course card and taps its **Options (⋮)** icon.
2. The Student selects **Update Course** from the menu to open the Update Course Screen, pre-populated with the Course's current title, dates, status, and instructor details.
3. The Student edits any required fields (title, start/end dates via the native OS date picker, status, or instructor details).
4. The Student taps the **Save** icon.
5. The system validates that no required fields are blank, the Course End Date does not precede its Start Date, and both dates remain inclusively within the parent Term's Start and End Dates.
6. The system updates the Course record in SQLite and returns to the previous screen, displaying the updated Course card.

#### Alternative & Exception Flows
* **2a. View Course Details Only (`FR-10`):** Instead of Update Course, the Student selects **View Course Details** from the options menu. The system retrieves the Course record and its child Assessments from SQLite, fetches associated Study Notes from Hive, and displays them together on the Course Details Screen.
* **5a. Missing Required Fields (`FR-10`):** One or more required fields are cleared before saving. The system blocks the update, displays a validation error message, and stays on the Update Course Screen.
* **5b. Course Dates Outside Term Boundaries (`FR-09`):** The updated Course dates fall outside the parent Term's Start/End Dates or the End Date precedes the Start Date. The system rejects the update, displays a boundary error message, and stays on the Update Course Screen.
* **4a. Set Course Notification (`UC14`):** From the Update Course Screen or Course card menu, the Student taps the **Notification** icon to launch **UC14 (Schedule Course or Assessment Notification)**.
* **3a. Cancel Edit:** The Student taps the **Back** arrow before saving. The system discards unsaved edits and returns to the previous screen.

#### Postconditions
🟢 **Success:** The Course record in SQLite reflects the updated information, and all associated Assessments and Study Notes remain linked. <br>
🔴 **Failure:** The existing Course record in SQLite remains unchanged.

</details>

<details>
<summary><b>UC7: Delete Course (Cascading Cross-Store Cleanup)</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local SQLite Engine, Local Hive Engine |
| **Traces To** | `BR-02`, `FR-11`, `NFR-01`, `NFR-03` |
| **UI Wireframe** | *TBD (Legacy Reference: Page 12 – Course Card Options Menu)* |

**Goal:** Remove a course from the schedule while automatically deleting its child assessments in SQLite and cleaning up all associated study notes in Hive to prevent orphaned records.

#### Preconditions
1. The Student is authenticated and viewing either the **All Courses Screen** or the **Term Details Screen**.
2. At least one Course record exists in SQLite.

#### Basic Flow
1. The Student locates the target Course card and taps its **Options (⋮)** icon.
2. The Student selects **Delete** from the options menu.
3. The system initiates a coordinated delete operation through the abstract repository layer.
4. The system deletes the Course record and all cascading child Assessment records from SQLite via foreign-key constraints.
5. The system queries the Hive study notes box for all notes linked to the deleted Course ID and removes them.
6. The system displays a confirmation message and refreshes the screen without the deleted Course card.

#### Alternative & Exception Flows
* **3a. Cancel Deletion (Optional Confirmation):** If a confirmation prompt is displayed before deletion, the Student taps **Cancel**. The system aborts the operation and leaves the Course, Assessments, and Study Notes intact.
* **5a. Hive Cleanup Interruption (`RSK-01` / `NFR-03`):** If an unexpected local write error occurs during Hive cleanup, the repository logs the failure and retries the purge on next initialization so zero orphaned notes remain accessible.

#### Postconditions
🟢 **Success:** The Course and its child Assessments are permanently removed from SQLite, and zero orphaned Study Notes remain in Hive. <br>
🔴 **Failure:** The Course, Assessments, and Study Notes remain intact across both local storage engines.

</details>

### 2.4 Assessment Management

<details>
<summary><b>UC8: Add Assessment to Course</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local SQLite Persistence Engine, Native OS Date Picker |
| **Traces To** | `BR-02`, `BR-03`, `FR-12`, `FR-13`, `NFR-01` |
| **UI Wireframe** | *TBD (Legacy Reference: Figures 12–14 – Course Details & Add an Assessment)* |

**Goal:** Create and assign a new graded assessment (such as an exam, quiz, or project) under a parent course in SQLite while enforcing date validity.

#### Preconditions
1. The Student is authenticated and viewing the **Course Details Screen** for an existing Course.
2. At least one parent Course exists in SQLite.

#### Basic Flow
1. On the Course Details Screen, the Student taps the **Options (⋮)** icon and selects **Add an Assessment** to open the Add an Assessment Screen.
2. The Student enters the **Assessment Title** (e.g., *Midterm Exam*).
3. The Student taps **Start Date**, selects a date from the native OS date picker, and confirms.
4. The Student taps **End Date**, selects a date from the native OS date picker, and confirms.
5. The Student selects the **Assessment Type** (e.g., *Objective* or *Performance*).
6. The Student taps the **Save** icon.
7. The system validates that all required fields are populated and that the Assessment End Date does not precede its Start Date.
8. The system inserts the Assessment record into SQLite linked to the parent Course ID and displays a confirmation message.
9. The Student taps the **Back** arrow (or returns automatically) to view the new Assessment card listed on the Course Details Screen.

#### Alternative & Exception Flows
* **7a. Missing Required Fields (`FR-12`):** The Assessment Title, Start Date, End Date, or Assessment Type is left blank. The system blocks saving, displays an error message prompting completion of all fields, and stays on the Add an Assessment Screen.
* **7b. Invalid Date Chronology (`FR-13`):** The selected End Date is earlier than the Start Date. The system rejects the entry, displays a validation error message, and stays on the Add an Assessment Screen.
* **6a. Set Assessment Notification (`UC14`):** Before or after saving, the Student taps the **Notification** icon to launch **UC14 (Schedule Course or Assessment Notification)** for the assessment's start and/or end dates.
* **2a. Cancel Creation:** The Student taps the **Back** arrow before saving. The system discards unsaved inputs and returns to the Course Details Screen.

#### Postconditions
🟢 **Success:** A new Assessment record is saved in SQLite under the parent Course and appears in both Course Details and Assessment Search views. <br>
🔴 **Failure:** No Assessment record is written to SQLite.

</details>

<details>
<summary><b>UC9: View & Update Assessment</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local SQLite Persistence Engine, Native OS Date Picker |
| **Traces To** | `BR-02`, `BR-03`, `FR-12`, `FR-13`, `NFR-01` |
| **UI Wireframe** | *TBD (Legacy Reference: Figures 16–17 – Assessment Card & Update Assessment)* |

**Goal:** View an existing assessment's details or modify its title, dates, or assessment type in SQLite while maintaining valid date chronology.

#### Preconditions
1. The Student is authenticated and viewing either the **Course Details Screen** or the global **All Assessments Screen** (via the main navigation menu).
2. At least one Assessment record exists in SQLite.

#### Basic Flow 
1. The Student locates the target Assessment card and taps its **Options (⋮)** icon (or selects the card from the All Assessments Screen).
2. The Student selects **Update** to open the Update Assessment Screen, pre-populated with the Assessment's current title, start date, end date, and type.
3. The Student modifies the **Assessment Title**, **Start Date**, **End Date**, or **Assessment Type** as needed.
4. The Student taps the **Save** icon.
5. The system validates that all required fields are populated and that the updated End Date does not precede the Start Date.
6. The system updates the Assessment record in SQLite and returns to the previous screen, displaying the updated Assessment card.

#### Alternative & Exception Flows
* **5a. Missing Required Fields (`FR-12`):** The Student clears a required field before saving. The system blocks the update, displays a validation error message, and stays on the Update Assessment Screen.
* **5b. Invalid Date Chronology (`FR-13`):** The updated End Date is earlier than the Start Date. The system rejects the update, displays a validation error message, and stays on the Update Assessment Screen.
* **4a. Set Assessment Notification (`UC14`):** From the Update Assessment Screen or Assessment card options menu, the Student taps the **Notification** icon to launch **UC14 (Schedule Course or Assessment Notification)**.
* **3a. Cancel Edit:** The Student taps the **Back** arrow before saving. The system discards unsaved changes and returns to the previous screen.

#### Postconditions
🟢 **Success:** The Assessment record in SQLite reflects the updated details across Course Details and Assessment Search views. <br>
🔴 **Failure:** The existing Assessment record in SQLite remains unchanged.

</details>

<details>
<summary><b>UC10: Delete Assessment</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local SQLite Persistence Engine, Native OS Notification Service |
| **Traces To** | `BR-02`, `FR-14`, `NFR-01` |
| **UI Wireframe** | *TBD (Legacy Reference: Figure 16 – Assessment Card Options Menu)* |

**Goal:** Remove an individual assessment from a course in SQLite while keeping the parent course and other assessments intact.

#### Preconditions
1. The Student is authenticated and viewing either the **Course Details Screen** or the **All Assessments Screen**.
2. At least one Assessment record exists in SQLite.

#### Basic Flow 
1. The Student locates the target Assessment card and taps its **Options (⋮)** icon.
2. The Student selects **Delete** from the options menu.
3. The system deletes the Assessment record from SQLite and cancels any pending local OS notifications linked to that Assessment ID.
4. The system displays a confirmation message stating the assessment has been deleted and refreshes the screen without the removed card.

#### Alternative & Exception Flows
* **2a. Cancel Deletion (Optional Confirmation):** If a confirmation prompt is enabled, the Student taps **Cancel**. The system aborts the deletion and keeps the Assessment record intact.

#### Postconditions
🟢 **Success:** The Assessment record is permanently removed from SQLite, and the parent Course remains unchanged. <br>
🔴 **Failure:** The Assessment record remains intact in SQLite.

</details>

### 2.5 Study Notes & Native Sharing

<details>
<summary><b>UC11: Add Study Note to Course</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local Hive Persistence Engine |
| **Traces To** | `BR-02`, `FR-15`, `NFR-01`, `NFR-02` |
| **UI Wireframe** | *TBD (Legacy Reference: Figures 12, 15–16 – Course Details & Add Note Screen)* |

**Goal:** Capture and save a lecture or study note linked to a specific course in Hive, requiring a note title while allowing an optional note body.

#### Preconditions
1. The Student is authenticated and viewing the **Course Details Screen** for an existing Course.
2. Both the SQLite Course record and the local Hive study notes box are initialized.

#### Basic Flow 
1. On the Course Details Screen, the Student taps the **Options (⋮)** icon and selects **Add a Note** to open the Add Note Screen.
2. The Student enters a required title into the **Note Title** field.
3. The Student optionally enters lecture notes or a study checklist into the **Note Body** field.
4. The Student taps the **Save** icon.
5. The system validates that the Note Title is not blank.
6. The system persists the Note object in Hive tagged with the parent Course ID and displays a confirmation message.
7. The Student taps the **Back** arrow (or returns automatically) to view the new Note card listed beneath any assessments on the Course Details Screen.

#### Alternative & Exception Flows
* **5a. Blank Note Title (`FR-15`):** The Student leaves the Note Title field empty before tapping Save. The system blocks saving, displays an error message stating a title is required, and stays on the Add Note Screen.
* **3a. Blank Note Body (`FR-15`):** The Student leaves the Note Body empty and taps Save. The system accepts the entry as valid and saves the note with an empty body for later editing.
* **2a. Cancel Creation:** The Student taps the **Back** arrow before saving. The system discards unsaved inputs and returns to the Course Details Screen.

#### Postconditions
🟢 **Success:** A new Study Note is saved in Hive linked to the parent Course ID and is visible in both Course Details and Note Search views. <br>
🔴 **Failure:** No Study Note is written to Hive.

</details>
<details>
<summary><b>UC12: Update Study Note</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local Hive Persistence Engine |
| **Traces To** | `BR-02`, `FR-15`, `NFR-01`, `NFR-02` |
| **UI Wireframe** | *TBD (Legacy Reference: Figures 16 & 18 – Note Card & Update Note Screen)* |

**Goal:** Edit the title or body text of an existing course-linked study note in Hive while ensuring a valid note title is preserved.

#### Preconditions
1. The Student is authenticated and viewing either the **Course Details Screen** or the **Search Notes Screen**.
2. At least one Study Note exists in the local Hive box.

#### Basic Flow 
1. The Student locates the target Note card and taps its **Options (⋮)** icon.
2. The Student selects **Update Note** from the options menu to open the Update Note Screen, pre-populated with the Note's current title and body.
3. The Student modifies the **Note Title** and/or **Note Body** fields.
4. The Student taps the **Save** icon.
5. The system validates that the Note Title is not blank.
6. The system overwrites the Note record in Hive while preserving its parent Course ID link and displays a confirmation message.
7. The Student taps the **Back** arrow (or returns automatically) to the Course Details Screen, displaying the updated Note card.

#### Alternative & Exception Flows
* **5a. Blank Note Title (`FR-15`):** The Student clears the Note Title field before tapping Save. The system blocks the update, displays a validation error message requiring a title, and stays on the Update Note Screen.
* **3a. Blank Note Body (`FR-15`):** The Student clears the Note Body field and taps Save. The system permits an empty body and saves the updated title in Hive.
* **3b. Cancel Edit:** The Student taps the **Back** arrow before saving. The system discards unsaved changes and returns to the previous screen.

#### Postconditions
🟢 **Success:** The Study Note in Hive reflects the updated title and body text across Course Details and Note Search views. <br>
🔴 **Failure:** The existing Study Note in Hive remains unchanged.

</details>

<details>
<summary><b>UC13: View & Delete Study Note</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local Hive Persistence Engine |
| **Traces To** | `BR-02`, `FR-16`, `NFR-01` |
| **UI Wireframe** | *TBD (Legacy Reference: Page 20 – Note Card Options Menu)* |

**Goal:** Inspect a study note in a read-only detail view without risk of accidental edits, or permanently remove an individual note from Hive.

#### Preconditions
1. The Student is authenticated and viewing either the **Course Details Screen** or the **Search Notes Screen**.
2. At least one Study Note exists in the local Hive box.

#### Basic Flow (View Note Details)
1. The Student locates the target Note card and taps its **Options (⋮)** icon.
2. The Student selects **View Note Details** from the options menu.
3. The system fetches the Note's full title and body text from Hive and opens the Read-Only Note Details Screen with all text fields locked against editing.
4. After reviewing the note, the Student taps the **Back** arrow to return to the previous screen.

#### Alternative & Exception Flows
* **2a. Delete Study Note (`FR-16`):** From the Note card options menu, the Student selects **Delete Note**. The system removes the Note entry from the local Hive box, displays a confirmation message stating the note has been deleted, and refreshes the list without the removed card.
* **2b. Cancel Deletion (Optional Confirmation):** If a confirmation dialog is enabled, the Student taps **Cancel**. The system aborts the deletion and retains the Note in Hive.

#### Postconditions
* **Success (View):** The Note content is displayed cleanly without altering the Hive record.
* **Success (Delete):** The Study Note is permanently removed from Hive while its parent Course remains unaffected.

</details>

### 2.6 Local Notifications, Search & Backup

<details>
<summary><b>UC14: Schedule Course or Assessment Notification</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Native OS Notification Service, Native OS Date Picker, Local SQLite Engine |
| **Traces To** | `BR-04`, `FR-18`, `NFR-01` |
| **UI Wireframe** | *TBD (Legacy Reference: Figure 10 – Add Notifications Screen)* |

**Goal:** Schedule local device push notifications for a course's or assessment's start date and/or end date without requiring internet connectivity.

#### Preconditions
1. The Student is authenticated and either creating/updating a Course (`UC5`/`UC6`), creating/updating an Assessment (`UC8`/`UC9`), or selecting **Add Notification** from a Course or Assessment card options menu.
2. Device notification permissions are granted to the PaCIS application.

#### Basic Flow 
1. The Student taps the **Notification** icon (or selects **Add Course/Assessment Notification** from the card menu) to open the Add Notifications Screen.
2. To schedule a start reminder, the Student taps the **Start Date** field, picks the alert date via the native OS date picker, and taps **Set Start Date**.
3. To schedule an end/due reminder, the Student taps the **End Date** field, picks the alert date via the native OS date picker, and taps **Set End Date**.
4. The system registers the selected local alert(s) with the device's native OS notification scheduler (`flutter_local_notifications`) and displays a confirmation message.
5. The Student taps the **Back** arrow to return to the previous Course or Assessment screen.

#### Alternative & Exception Flows
* **2a. Single Alert Selection (`FR-18`):** The Student sets only a Start Date alert or only an End Date alert rather than both. The system schedules the single requested notification without requiring the second field.
* **4a. OS Notification Permission Denied:** The device's notification permission is disabled. The system displays a prompt informing the Student that local notifications are disabled in device settings and offers a shortcut to enable them.
* **4b. Past Date Selected:** The Student selects an alert date that has already passed. The system displays a warning message prompting the Student to pick a future date.

#### Postconditions
🟢 **Success:** One or two local OS push notifications are queued on the device and will fire on the scheduled date(s) even in Airplane Mode. <br>
🔴 **Failure:** No local notification is scheduled on the device.

</details>

<details>
<summary><b>UC15: Share Study Note via Native Email</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local Hive Persistence Engine, Native OS Email / Share Client |
| **Traces To** | `BR-05`, `FR-17`, `NFR-01` |
| **UI Wireframe** | *TBD (Legacy Reference: Figure 19 – Share a Note Sheet)* |

**Goal:** Export a study note's title and body directly into the device's native email client (or OS share sheet) with a single tap so the student can share lecture notes with classmates.

#### Preconditions
1. The Student is authenticated and viewing either the **Course Details Screen** or the **Search Notes Screen**.
2. At least one Study Note exists in the local Hive box.
3. A native email client or compatible sharing application is installed on the device.

#### Basic Flow 
1. The Student locates the target Note card and taps its **Options (⋮)** icon.
2. The Student selects **Share the Note** from the options menu.
3. The system retrieves the Note's title and body text from Hive.
4. The system invokes the native OS share/email intent (`url_launcher` / `share_plus`), passing the Note Title as the email subject and the Note Body as the message body.
5. The Student selects their email app (e.g., Gmail, Apple Mail) from the native share sheet, enters a classmate's recipient address, and sends (or queues offline) the email.
6. Upon completing or dismissing the native share sheet, the Student returns to the PaCIS screen.

#### Alternative & Exception Flows
* **4a. No Email Client Configured (`FR-17`):** The device has no configured email client or compatible share target. The system catches the unhandled intent exception and displays a message advising the Student to configure an email app in device settings (or copy the note text to the clipboard).
* **5a. Student Cancels Share:** The Student dismisses the native share sheet or cancels the email draft. Control returns cleanly to PaCIS with the Note unchanged in Hive.

#### Postconditions
🟢 **Success:** The Note's title and body are transferred to the native email client ready for delivery, while the original Note remains intact in Hive. <br>
🔴 **Failure:** No external share occurs, and the Note remains unchanged in Hive.

</details>

<details>
<summary><b>UC16: Search & Filter Assessments</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local SQLite Persistence Engine |
| **Traces To** | `BR-06`, `FR-19`, `NFR-01`, `NFR-02` |
| **UI Wireframe** | *TBD (Legacy Reference: Figure 20 – Search Assessments Screen)* |

**Goal:** Filter and search stored assessments offline by keyword text, parent course, or upcoming weekly (7-day) and monthly (30-day) deadline windows so the student can rapidly review upcoming coursework.

#### Preconditions
1. The Student is authenticated and on the Main Navigation Screen.
2. The SQLite database is initialized locally.

#### Basic Flow (Weekly / Monthly Snapshot)
1. The Student opens the navigation menu and selects **Search Assessments** to open the Search Assessments Screen.
2. The Student selects either the **Weekly** (next 7 days) or **Monthly** (next 30 days) report radio option.
3. The Student taps **Select Weekly or Monthly Report**.
4. The system queries SQLite offline for all Assessments whose due/end dates fall within the selected 7-day or 30-day window from the current device date.
5. The system displays the matching Assessment cards sorted chronologically within 100ms (`NFR-02`).

#### Alternative & Exception Flows
* **2a. Filter by Keyword Text (`FR-19`):** The Student taps the **Search (🔍)** icon and enters a keyword string. The system queries SQLite for Assessments matching the keyword in their title and updates the displayed card list.
* **2b. Filter by Parent Course (`FR-19`):** The Student selects a specific Course from the course dropdown menu and taps **Select Course**. The system queries SQLite for all Assessments linked to that Course ID and displays the filtered list.
* **2c. Reset Search Filters:** At any time (or after editing an assessment via its card menu), the Student taps **Reset Search**. The system clears all active keyword, course, and date-range filters and refreshes the full Assessment list.
* **4a. No Matching Assessments Found:** The SQLite query returns zero records for the selected filter. The system displays an empty-state message indicating no assessments match the current filter criteria.

#### Postconditions
🟢 **Success:** Only Assessments matching the Student's selected filter criteria are displayed on screen without modifying underlying SQLite records. <br>
🔴 **Failure:** No records are displayed, and the Student can reset filters or adjust search parameters.

</details>

<details>
<summary><b>UC17: Search & Filter Study Notes</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local Hive Persistence Engine, Local SQLite Persistence Engine |
| **Traces To** | `BR-06`, `FR-20`, `NFR-01`, `NFR-02` |
| **UI Wireframe** | *TBD (Legacy Reference: Page 23 – Search Notes Screen)* |

**Goal:** Quickly locate stored study notes offline by keyword text or parent course so the student can review lecture topics between classes without portal latency.

#### Preconditions
1. The Student is authenticated and on the Main Navigation Screen.
2. Both the local Hive study notes box and SQLite Courses table are initialized.

#### Basic Flow (Happy Path – Search by Keyword Text)
1. The Student opens the navigation menu and selects **Search Notes** to open the Search Notes Screen.
2. The Student taps the **Search (🔍)** icon to reveal the text search bar and enters a keyword or phrase.
3. The system searches the local Hive study notes box offline for notes whose title or body contains the entered keyword.
4. The system displays matching Note cards on screen within 100ms (`NFR-02`).

#### Alternative & Exception Flows
* **2a. Filter by Parent Course (`FR-20`):** Instead of text search, the Student selects a Course from the course dropdown menu (populated from SQLite) and taps **Select Course**. The system filters the Hive notes box by the selected Course ID and displays all notes linked to that course.
* **2b. Reset Search Filters:** At any time (or after updating/deleting a note via its card menu), the Student taps **Reset Search**. The system clears active keyword and course filters and refreshes the complete Study Notes list.
* **3a. No Matching Notes Found:** Zero notes in Hive match the keyword or selected course. The system displays a clear empty-state message indicating no study notes match the search criteria.

#### Postconditions
🟢 **Success:** Matching Study Notes are displayed cleanly on screen without altering Hive records. <br>
🔴 **Failure:** An empty state is displayed, and the Student can reset or adjust search parameters.

</details>

<details>
<summary><b>UC18: View Global Courses & Assessments Lists</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local SQLite Persistence Engine |
| **Traces To** | `BR-02`, `FR-10`, `FR-12`, `NFR-01`, `NFR-02` |
| **UI Wireframe** | *TBD (Legacy Reference: Figures 2–3 & Pages 6, 12, 19 – Main Navigation Drawer)* |

**Goal:** Browse a consolidated, cross-term list of all stored courses or all stored assessments directly from the main navigation menu without drilling down through individual term screens.

#### Preconditions
1. The Student is authenticated and on the Main Navigation Screen.
2. The SQLite database is initialized locally.

#### Basic Flow (View All Courses)
1. The Student opens the main navigation drawer (`≡`) and selects **Courses**.
2. The system queries SQLite offline for all Course records across all saved Terms.
3. The system displays the **All Courses Screen**, rendering each Course as a summary card with an **Options (⋮)** menu (View Course Details, Update Course, Delete, Add Course Notification).
4. The Student taps a Course card or selects **View Course Details** to inspect its syllabus, assessments, and notes (`UC6`).

#### Alternative & Exception Flows
* **1a. View All Assessments (`FR-12`):** From the main navigation drawer, the Student selects **Assessments**. The system queries SQLite for all Assessment records across all courses (unfiltered by course) and displays them as interactive cards on the **All Assessments Screen** (`UC9`, `UC10`).
* **2a. Empty State:** Zero Courses (or zero Assessments) exist in SQLite. The system displays an empty-state prompt instructing the Student to add a Course via **Term Details** (`UC5`) or add an Assessment via **Course Details** (`UC8`).

#### Postconditions
🟢 **Success:** All stored Courses or Assessments are displayed cleanly on screen without modifying SQLite records. <br>
🔴 **Failure:** An empty state is shown, and the Student can navigate back to create records.

</details>

<details>
<summary><b>UC19: Access In-App Contextual Screen Help (?)</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | None (100% Local Offline UI) |
| **Traces To** | `BR-02`, `NFR-01` |
| **UI Wireframe** | *TBD (Legacy Reference: Figures 2, 4–9, 11–13, 15, 17–18, 20 – App Bar Help Icon)* |

**Goal:** View instant, screen-specific usage instructions and workflow rules offline by tapping the contextual help (`?`) icon on any application screen.

#### Preconditions
1. The Student is authenticated and viewing any screen within the PaCIS application (such as Main Dashboard, Terms, Courses, Assessments, Notes, or Search).

#### Basic Flow 
1. While on an active screen, the Student taps the **Help (`?`)** icon in the top application bar.
2. The system loads the locally bundled help content mapped to the active screen without making any network requests.
3. The system displays a modal dialog or bottom sheet explaining the screen's purpose, required fields, and available actions (e.g., date boundary rules or navigation steps).
4. After reviewing the guidance, the Student taps **Close** (or dismisses the dialog) to return directly to their active workflow with all form inputs preserved.

#### Alternative & Exception Flows
* **1a. Main Dashboard Guidance:** On the Main Screen, the Student reads the built-in quick-start card explaining how to open the navigation drawer (`≡`) to access Terms, Courses, Assessments, and Search without tapping the `?` icon.

#### Postconditions
🟢 **Success:** The Student receives clear, offline guidance for the current screen and resumes their task without losing unsaved data. <br>
🔴 **Failure:** Not applicable; help content is bundled locally with the application.

</details>

<details>
<summary><b>UC20: Restore Local Database from Backup</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local SQLite Engine, Local Hive Engine, Native OS File Picker |
| **Traces To** | `BR-07`, `FR-21`, `NFR-01`, `NFR-03` |
| **UI Wireframe** | *TBD (New Flutter Feature – Backup & Data Management Screen)* |

**Goal:** Import a previously exported local PaCIS backup archive to restore academic terms, courses, assessments, and study notes across SQLite and Hive when switching devices or recovering data offline.

#### Preconditions
1. The Student is authenticated and on the Main Navigation Screen (or Settings / Data Management Screen).
2. A valid PaCIS local backup file exists on the device's local storage.

#### Basic Flow (Happy Path)
1. The Student navigates to **Backup & Data Management** and taps **Restore from Backup**.
2. The system opens the native OS file picker so the Student can browse local device storage.
3. The Student selects a valid PaCIS backup file.
4. The system validates the backup file's structure, schema version, and integrity checksum.
5. The system prompts the Student to confirm overwriting existing local data.
6. Upon confirmation, the system restores the relational records (Profile, Terms, Courses, Assessments) into SQLite and the Study Notes into Hive within an atomic repository operation.
7. The system displays a confirmation message indicating the restore succeeded and refreshes the application state.

#### Alternative & Exception Flows
* **4a. Invalid or Corrupted Backup File (`NFR-03`):** The selected file is not a valid PaCIS backup archive or fails schema/integrity checks. The system aborts the import, displays a descriptive error message, and leaves existing SQLite and Hive data untouched.
* **5a. Student Cancels Overwrite:** The Student taps **Cancel** at the overwrite confirmation prompt (or dismisses the file picker at Step 2). The system aborts the operation without modifying local storage.
* **6a. Restore Write Failure:** An unexpected storage error occurs mid-restore. The repository rolls back the transaction so neither SQLite nor Hive is left in a partially overwritten or corrupted state.

#### Postconditions
🟢 **Success:** All academic hierarchy records in SQLite and study notes in Hive are restored from the backup archive with referential integrity intact.<br>
🔴 **Failure:** Existing SQLite and Hive databases remain completely unchanged.

</details>

<details>
<summary><b>UC21: Export Local Database Backup</b></summary>
<br>

| Attribute | Details |
| :--- | :--- |
| **Primary Actor** | Student (Leo) |
| **Secondary Actor** | Local SQLite Engine, Local Hive Engine, Native OS File System / Share Sheet |
| **Traces To** | `BR-07`, `FR-21`, `NFR-01`, `NFR-03` |
| **UI Wireframe** | *TBD (New Flutter Feature – Backup & Data Management Screen)* |

**Goal:** Package and export all local SQLite academic records and Hive study notes into a portable local backup file without internet connectivity so the student can safeguard data or migrate to a new device.

#### Preconditions
1. The Student is authenticated and on the Main Navigation Screen (or Settings / Data Management Screen).
2. Both SQLite and Hive persistence engines are initialized locally.

#### Basic Flow
1. The Student navigates to **Backup & Data Management** and taps **Export Local Backup**.
2. The system queries SQLite for all relational records (User Profile, Terms, Courses, Assessments) and reads all Study Notes from the Hive box.
3. The system serializes the combined snapshot into a timestamped, portable local backup file (including schema version metadata and integrity checksum) inside the device's local export directory.
4. The system presents the native OS file save dialog or share sheet so the Student can save the backup file to local device storage (e.g., Downloads, SD card, or local files).
5. The system displays a confirmation message displaying the exported filename and local path.

#### Alternative & Exception Flows
* **2a. Empty Database Export:** The Student initiates a backup when no Terms, Courses, Assessments, or Notes have been created yet. The system exports a valid baseline backup containing only the local User Profile and schema metadata.
* **3a. Insufficient Device Storage or Write Permission Denied (`RSK-02`):** The local file system lacks sufficient free space or blocks file creation. The system aborts the export, displays a clear storage error message, and leaves existing SQLite and Hive databases unaffected.
* **4a. Student Cancels Save/Share Dialog:** The Student dismisses the native OS file dialog without saving externally. The system cleans up any temporary export buffer and returns cleanly to the Backup & Data Management Screen.

#### Postconditions
🟢 **Success:** A self-contained, portable backup file containing all SQLite and Hive data is saved locally on the device without modifying live application records. <br>
🔴 **Failure:** No external backup file is created, and existing SQLite and Hive records remain intact.

</details>

---

[← Back to Wiki Home](https://github.com/HeinoPortfolio/Pachaug-College-Information-System/wiki) <br>
[← Back to Code Repository](https://github.com/HeinoPortfolio/PaCIS-code)


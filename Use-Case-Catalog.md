<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">


# Use Case Catalog (UC1–UC21): Pachaug College Information System (PaCIS)

**Document ID:** PACIS-UC-001 
**Version:** 1.0 (Draft) <br>
**Author:** Matthew Heino  <br>
**Upstream Inputs:** PACIS-BRD-001, PACIS-OPS-001 <br>
**Downstream Documents:** PACIS-SRS-001, PACIS-QA-001  <br> 

## 1. Use Case Summary Index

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
| *UC2–UC21* | *[Refer to full documentation for remaining use cases]* | *Various* | *SQLite / Hive* | *BR/FR Traceability* |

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
* **2a. Clear Form (`FR-03`):** At any point before logging in, the Student taps **Clear**. The system wipes both input fields and resets focus to the Username field.
* **4a. Blank or Invalid Credentials (`FR-02`):** One or both fields are empty, or no matching record is found in SQLite. The system blocks navigation, displays a transient error message for a few seconds, and returns to Step 1.

#### Postconditions
* **Success:** The Student is authenticated locally and positioned on the Main Navigation Screen.
* **Failure:** No session is started, and the Student remains on the Login Screen.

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
* **Success:** A new Academic Term record is persisted in SQLite and appears in the Terms list.
* **Failure:** No record is written to SQLite, and the database remains unchanged.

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
* **Success:** The Academic Term record in SQLite reflects the updated values, and all child Course date boundaries remain valid.
* **Failure:** The existing Term record in SQLite remains unchanged.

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
* **Success:** The empty Academic Term record is permanently removed from SQLite.
* **Failure:** The Academic Term record and all linked Courses remain intact in SQLite.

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
* **Success:** A new Course record is saved in SQLite under the parent Term and is visible on both the Term Details Screen and the All Courses Screen.
* **Failure:** No Course record is written to SQLite.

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
* **Success:** The Course record in SQLite reflects the updated information, and all associated Assessments and Study Notes remain linked.
* **Failure:** The existing Course record in SQLite remains unchanged.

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
* **Success:** The Course and its child Assessments are permanently removed from SQLite, and zero orphaned Study Notes remain in Hive.
* **Failure:** The Course, Assessments, and Study Notes remain intact across both local storage engines.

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
* **Success:** A new Assessment record is saved in SQLite under the parent Course and appears in both Course Details and Assessment Search views.
* **Failure:** No Assessment record is written to SQLite.

</details>






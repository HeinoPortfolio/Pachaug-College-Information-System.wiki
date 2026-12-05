<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">


# Use Case Catalog (UC1–UC21): Pachaug College Information System (PaCIS)

**Document ID:** PACIS-UC-001 
**Version:** 1.0 (Draft)
**Author:** Matthew Heino  <br>
**Upstream Inputs:** PACIS-BRD-001, PACIS-OPS-001
**Downstream Documents:** PACIS-SRS-001, PACIS-QA-001  

## 1. Use Case Summary Index

| UC ID | Use Case Name | Primary Actor | Storage Engine | Traces To |
| :---: | :--- | :--- | :---: | :--- |
| **UC1** | Local Profile Setup & Login | Student (Leo) | SQLite | BR-01, FR-01, FR-02, FR-03 |
| **UC2** | Create Academic Term | Student (Leo) | SQLite | BR-02, BR-03, FR-04, FR-05 |
| **UC3** | View & Update Academic Term | Student (Leo) | SQLite | BR-02, BR-03, FR-05, FR-06 |
| **UC4** | Delete Academic Term | Student (Leo) | SQLite | BR-02, FR-07 |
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






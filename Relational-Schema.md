<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">


# Relational Schema & Security: Pachaug College Information System (PaCIS)

**Document ID:** PACIS-DB-001  
**Version:** 1.0  
**Effective Date:** December 9, 2026  
**Status:** Phase 06 – Architecture & Design  
**Author / Data Architect:** Matthew Heino  
**Upstream Inputs:** Domain Model (`PACIS-DOM-001`) | Software Requirements Specification (`PACIS-SRS-001`) | Use Case Catalog (`PACIS-UC-001`)  
**Downstream Documents:** System Architecture & Data Design (`PACIS-SDD-001`) | Test Plan & Traceability Matrix (`PACIS-QA-001`)

---

## 1. Purpose & Persistence Architecture Overview

This document defines the normalized **SQLite** relational database schema, integrity constraints, indexing strategy, and local security controls for **PaCIS v1.0**.

In accordance with the dual-engine persistence boundary established in `PACIS-CHARTER-001` and `PACIS-DOM-001`:
* **SQLite (`sqflite`):** Stores structured, hierarchical academic records (`user_profiles`, `academic_terms`, `courses`, and `assessments`) requiring strict relational foreign keys and indexed date/keyword queries.
* **Hive (`hive_flutter`):** Stores unstructured `StudyNote` objects separately as key-value entries logically linked via `courseId` (detailed in Section 6).

---

## 2. Database Configuration & Engine Conventions

### 2.1 SQLite Connection & Pragmas
Because SQLite disables foreign-key enforcement by default on new connections, the `onConfigure` callback in `sqflite` **must** execute the following pragma prior to running queries or migrations:

```sql
PRAGMA foreign_keys = ON;
```

### 2.2 Schema Naming & Data Type Conventions
* **Table & Column Naming:** `snake_case` plural table names (`user_profiles`, `academic_terms`, `courses`, `assessments`) and `snake_case` column names.
* **Primary Keys:** `INTEGER PRIMARY KEY AUTOINCREMENT` for guaranteed unique surrogate IDs.
* **Timestamps & Dates:** Stored as **ISO-8601 UTC strings** (`TEXT`, e.g., `YYYY-MM-DD` for academic dates and `YYYY-MM-DDTHH:MM:SSZ` for audit timestamps) to support deterministic lexicographical sorting and native SQLite `date()` comparisons.
* **Enumerations:** Stored as constrained `TEXT` values validated via `CHECK` constraints to preserve human readability during backup exports (`UC21`).


-------

## 3. Relational Table Specifications

### 3.1 `user_profiles` (Local Student Identity)
Stores the device owner's local authentication credentials and profile initialization metadata (`BR-01`, `FR-01`–`FR-03`, `UC1`). Because PaCIS operates as a single-actor, offline-first system, this table enforces non-empty username and salted password hash constraints with zero network dependency.

#### Column & Constraint Matrix

| Column Name | SQLite Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` | Unique surrogate identifier for the local student profile. |
| `username` | `TEXT` | `NOT NULL UNIQUE CHECK(length(trim(username)) > 0)` | Required, non-empty local login username. |
| `password_hash` | `TEXT` | `NOT NULL CHECK(length(trim(password_hash)) > 0)` | Salted cryptographic hash of the student's password (never stored in plaintext). |
| `created_at` | `TEXT` | `NOT NULL` | ISO-8601 UTC timestamp recording when the local profile was created. |

#### DDL Statement
```sql
CREATE TABLE user_profiles (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT NOT NULL UNIQUE CHECK(length(trim(username)) > 0),
    password_hash TEXT NOT NULL CHECK(length(trim(password_hash)) > 0),
    created_at TEXT NOT NULL
);
```

#### Design & Integrity Notes
* **Whitespace Guardrail (`FR-02`):** The `CHECK(length(trim(...)) > 0)` constraint reinforces UI/repository validation at the database level so blank or whitespace-only usernames and hashes cannot be persisted.
* **Implicit Unique Index:** SQLite automatically generates a unique B-tree index on `username` via the `UNIQUE` constraint, ensuring sub-millisecond credential lookups during `UC1`.

------



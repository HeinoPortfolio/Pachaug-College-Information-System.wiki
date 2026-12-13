<img src="https://github.com/HeinoPortfolio/Pachaug-College-Information-System/blob/main/Resources/Images/Banner.png" alt="Pachaug College Information System Banner" width="100%">

# System Architecture Diagram: PaCIS

**Document ID:** PACIS-ARCH-001  
**Version:** 1.0  
**Effective Date:** December 12, 2026  
**Status:** Phase 06 – Architecture & Design  
**Author:** Matthew Heino  
**Upstream Inputs:** Project Charter | SRS | Domain Model | Relational Schema  
**Downstream Documents:** System Architecture & Data Design | Test Plan  

---

## 1. Architectural Overview

PaCIS runs as an offline-first mobile app inside a private device sandbox with zero network permissions. It separates presentation, state, domain rules, and data access to guarantee cold starts under 1.5 seconds and automated testability.

### Core Architectural Principles
* **Unidirectional Layer Isolation:** UI screens talk only to state controllers and never call local databases directly.
* **Polyglot Local Storage:** Structured academic hierarchies live in SQLite, while free-form notes reside in a Hive key-value box.
* **Cross-Store Integrity:** A repository coordinator syncs deletes and backups across both storage engines to eliminate orphaned records.
* **Native OS Bridges:** Alerts, date pickers, email sharing, and file exports run through local device APIs without cloud backends.

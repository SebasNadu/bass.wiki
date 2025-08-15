# Database &amp; Entity Synchronization Guide  
**Spring Boot (Kotlin) + PostgreSQL + Liquibase**


## 📌 Overview
This document explains how our database schema is managed in relation to our Kotlin entities, and how to **add** or **modify** tables safely using **Liquibase**.

We use:
- **PostgreSQL** as the database
- **Spring Data JPA** for ORM mapping
- **Liquibase** for schema migrations

**Key principle:**  
The database schema is **versioned and controlled via Liquibase changelogs**, not by letting JPA auto-create or modify tables.

---

## 🛠 How to Create or Modify Tables

### 1. **NEVER modify the DB directly**
- All changes must be tracked via Liquibase.
- This ensures every environment (dev, staging, prod) is in sync.

---

### 2. **Steps to Add a New Table**

1. Create/modify the **Kotlin entity** in `/src/main/kotlin/.../entities`

2. Create a new Liquibase changelog file under:
src/main/resources/db/changelog/changes

3. Use a sequential naming convention(number serial):
XXX-description.yaml
example: 003-create-discount-table.sql
- NOTE: It is possible to change it if we want to avoid possible conflict as a team we can use this format (YYYYMMDD-HHMM-description.yaml)

4. Add the new changelog file to db.changelog-master.yaml:
```text
databaseChangeLog:
  - include:
      file: changes/001-initial-schema.sql
      relativeToChangelogFile: true
  - include:
      file: changes/002-add-indexes.sql
      relativeToChangelogFile: true
  - include:
     file: changes/003-create-discount-table.sql
     relativeTohchangelogFile: true

```

### 3. ***Steps to Modify a Table***

- 1. Update the Kotlin entity fields.
- 2. Create a new changelog file for the change (never edit old changelogs).
- 3. Example: adding a column to member:
```text
databaseChangeLog:
  - include:
      file: changes/020-add-birthdate-to-member
      relativeToChangelogFile: true
```

## 🧠 Why This Process Matters
- Version Control: Every DB change is tracked and reproducible.
- Environment Sync: No more “works on my machine” DB mismatches.
- Rollback Safety: Liquibase supports rolling back changes.
- Auditability: We know who changed what and when.
- CI/CD Friendly: Pipelines apply migrations automatically on deploy.

### 📌 Notes for Developers
- Always run the application locally after adding a changelog to confirm mapping works.
- Keep Liquibase src/main/resources/db/changelog/db.changelog-master.yaml organized and chronological.
- Avoid destructive changes without a rollback plan.
- When adding relationships, ensure both entity annotations and Liquibase constraints are correct.
# Design Specification: Database Setup (Step 1)

## 1. Document Metadata
- **Project Name:** Spendly (Expense Tracker)
- **Phase:** Step 1 - Database Layer Implementation
- **Dependencies:** None (Baseline implementation)
- **Target Database:** SQLite3
- **Primary Configuration File:** `database/db.py`
- **Application Entry Point:** `app.py`

---

## 2. Architectural Properties & Constraints

| Property | Value / Standard | Description |
| :--- | :--- | :--- |
| **ORM Prohibition** | `Strictly Standard SQLite3` | No SQLAlchemy or other Object-Relational Mappers. |
| **SQL Formatting** | `Parameterized Queries Only` | Zero string formatting/interpolation (`%s`, f-strings) in queries. |
| **Foreign Keys** | `PRAGMA foreign_keys = ON` | Must be explicitly executed on every new connection. |
| **Row Factory** | `sqlite3.Row` | Configure dictionary-like column access. |
| **Currency Storage** | `REAL (float)` | Store monetary values as standard floats, never integers. |
| **Date Format** | `YYYY-MM-DD` | Strings matching this strict format for all transaction dates. |
| **Password Security** | `generate_password_hash` | Password hashing from `werkzeug.security`. |
| **Idempotency** | `Safe to run repeatedly` | Initializing and seeding must handle pre-existing states gracefully. |

---

## 3. Database Schema Definitions

### A. Table: `users`
- **Description:** Stores registered system users and their login credentials.
- **Columns & Constraints:**
  - `id`: `INTEGER` | `PRIMARY KEY AUTOINCREMENT`
  - `name`: `TEXT` | `NOT NULL`
  - `email`: `TEXT` | `UNIQUE` | `NOT NULL`
  - `password_hash`: `TEXT` | `NOT NULL`
  - `created_at`: `TEXT` | `DEFAULT (datetime('now'))`

### B. Table: `expenses`
- **Description:** Tracks transactions registered under a specific user profile.
- **Columns & Constraints:**
  - `id`: `INTEGER` | `PRIMARY KEY AUTOINCREMENT`
  - `user_id`: `INTEGER` | `FOREIGN KEY -> users.id` | `NOT NULL`
  - `amount`: `REAL` | `NOT NULL`
  - `category`: `TEXT` | `NOT NULL` (Restricted list)
  - `date`: `TEXT` | `NOT NULL` (Format: `YYYY-MM-DD`)
  - `description`: `TEXT` | `NULLABLE`
  - `created_at`: `TEXT` | `DEFAULT (datetime('now'))`

---

## 4. Allowed Expense Categories
All inputs to the `category` column in the `expenses` table must strictly map to one of these values:
1. `Food`
2. `Transport`
3. `Bills`
4. `Health`
5. `Entertainment`
6. `Shopping`
7. `Other`

---

## 5. Interface Specifications (`database/db.py`)

### 1. `get_db()`
- **Objective:** Open and configure a standard database connection.
- **Properties:**
  - Target: `spendly.db` or `expense_tracker.db` in project root.
  - Setup `conn.row_factory = sqlite3.Row`.
  - Execute `PRAGMA foreign_keys = ON`.
- **Returns:** Active, configured sqlite3 database connection.

### 2. `init_db()`
- **Objective:** Create necessary tables and prepare database schema.
- **Behavior:** Executes `CREATE TABLE IF NOT EXISTS` for `users` and `expenses`.
- **Properties:** Must be idempotent; safe to call on pre-existing databases without affecting state.

### 3. `seed_db()`
- **Objective:** Provide mock data for development.
- **Guards:** Checks if `users` table contains records. If records exist, return early to prevent duplicates.
- **Seed Record - User:**
  - Name: `Demo User`
  - Email: `demo@spendly.com`
  - Password: `demo123` (hashed)
- **Seed Record - Expenses:**
  - Inserts 8 sample expenses linked to the Demo User.
  - Must cover all 7 defined categories (at least one transaction per category).
  - Dates must be spread across the current month, following `YYYY-MM-DD`.

---

## 6. Integration Properties (`app.py`)

- **Requirements:**
  1. Import `get_db`, `init_db`, `seed_db` from `database.db`.
  2. Inside `app.app_context()` block at startup:
     - Invoke `init_db()`
     - Invoke `seed_db()`
- **Objective:** Ensure database existence, complete schema, and seed availability on startup prior to serving requests.

---

## 7. Definition of Done (Validation Checklist)
- [ ] Database file is created on app startup.
- [ ] Both tables exist with correct schema and constraints.
- [ ] Demo user exists with hashed password.
- [ ] 8 sample expenses exist across all categories.
- [ ] No duplicate seed data is generated on repeated runs.
- [ ] Application starts without errors.
- [ ] Foreign key enforcement works.
- [ ] All queries use parameterized SQL.

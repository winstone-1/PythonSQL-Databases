# Database Fundamentals

This guide covers the essential theory behind databases, their design, system architecture, and practical setup with SQLite in Python. Perfect for beginners who want a clear mental model before writing code.

---

## 1. What is a Database?

A **database** is an organized collection of structured data, stored electronically. Think of it like a digital filing cabinet: instead of paper folders, we use **tables** with **rows** (records) and **columns** (fields).

**Example:** A customer table with columns `ID`, `Name`, `Email`, and each row representing one customer.

---

## 2. What is a DBMS?

A **Database Management System (DBMS)** is the software that allows you to create, read, update, and delete data in a database. It acts as an intermediary between the user/application and the raw data.

**Popular DBMS examples:**
- **SQLite** (lightweight, file-based)
- **MySQL** / **MariaDB** (web applications)
- **PostgreSQL** (advanced features)
- **MongoDB** (NoSQL document store)

---

## 3. Types of Databases

| Type | Description | Example | Best for |
|------|-------------|---------|----------|
| **Relational (SQL)** | Data organized into tables with predefined schemas and relationships (keys). | PostgreSQL, MySQL, SQLite | Structured data, complex queries, transactions |
| **Flat-file** | Single table, like a CSV or Excel sheet. No relationships. | CSV file, JSON array | Simple lists, configs, small datasets |
| **NoSQL / Non-relational** | Flexible schema; includes document, key-value, column-family, and graph types. | MongoDB (document), Redis (key-value), Neo4j (graph) | Unstructured data, high scale, rapid iteration |

---

## 4. Three Levels of Database Design

Database design is typically broken into three levels, moving from abstract to concrete.

### 4.1 Conceptual Design
- **Question:** *What data do we need?*
- **Output:** Entity-Relationship Diagram (ERD) with boxes (entities) and arrows (relationships).
- **No technical details** — just business concepts.
- **Example:** "A Customer places an Order. An Order contains Products."

### 4.2 Logical Design
- **Question:** *How are the tables structured?*
- **Output:** Tables, columns, primary keys, foreign keys, and normalization.
- **Independent** of any specific database system (works for MySQL, PostgreSQL, SQLite, etc.).
- **Example:** `Customer(customer_id, name, email)` with `customer_id` as primary key.

### 4.3 Physical Design
- **Question:** *How is it actually stored on hardware?*
- **Output:** Data types (`INT`, `VARCHAR(255)`), indexes, partitions, storage paths.
- **Specific to one DBMS.**
- **Example:** `CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(100) NOT NULL); CREATE INDEX idx_name ON customers(name);`

---

## 5. Three-Tier Architecture (Presentation, Application, Data)

This is how modern applications separate responsibilities.

| Tier | Name | Role | Example |
|------|------|------|---------|
| **Top** | Presentation Tier (Client) | User interface — what the user sees and clicks. | Web browser, mobile app, terminal |
| **Middle** | Application Tier (Logic/Business) | The thinking — rules, calculations, validation. | Python code, API, authentication logic |
| **Bottom** | Data Tier (Database) | Stores and retrieves data. | SQLite, PostgreSQL, files |

### How they communicate:
1. User interacts with **Presentation Tier** (clicks a button).
2. Presentation sends a request to the **Application Tier** (e.g., "login with email/password").
3. Application Tier runs business logic, then queries the **Data Tier**.
4. Data Tier returns data → Application processes it → Presentation shows result.


---

## 6. SQLite — The Database for Learning

SQLite is a **lightweight, file-based, serverless** database. It's perfect for learning, prototyping, desktop apps, and mobile development.

### Key Features

| Feature | What it means |
|---------|----------------|
| **File-based** | Entire database is a single `.db` file on your computer. |
| **Serverless** | No separate database server process — your Python app reads/writes the file directly. |
| **Zero configuration** | No setup, no passwords, no users. |
| **SQL compliant** | Uses standard SQL (with minor differences). |
| **Portable** | Copy the `.db` file to another machine and it just works. |

### Common Data Types in SQLite

| Type | Used for |
|------|----------|
| `INTEGER` | Whole numbers (IDs, counts) |
| `TEXT` | Strings (names, emails) |
| `REAL` | Decimal numbers (prices) |
| `BLOB` | Binary data (images, files) |
| `NULL` | Missing/empty value |

### SQLite vs Other DBMS (Quick Comparison)

| Feature | SQLite | PostgreSQL / MySQL |
|---------|--------|---------------------|
| Setup | None (just install Python library) | Install and configure server |
| Multiple concurrent writers | Limited | Yes |
| Network access | No (local file only) | Yes (client-server) |
| Best for | Learning, mobile, desktop, embedded | Production web apps, high concurrency |

---

## 7. Python + SQLite — How It Works

Your Python code acts as the **Application Tier**. It connects directly to the SQLite **Data Tier** (the `.db` file).

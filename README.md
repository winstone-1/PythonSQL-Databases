# SQLite Database with Python

A beginner-friendly guide to using SQLite with Python for database operations. Includes setup, CRUD operations, and best practices.


## 🗄️ Database Schema

### Tables

**customers**
| Column | Type | Constraints |
|--------|------|-------------|
| customer_id | INTEGER | PRIMARY KEY, AUTOINCREMENT |
| first_name | TEXT | NOT NULL |
| last_name | TEXT | NOT NULL |
| email | TEXT | NOT NULL, UNIQUE |
| age | INTEGER | |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

**products**
| Column | Type | Constraints |
|--------|------|-------------|
| product_id | INTEGER | PRIMARY KEY, AUTOINCREMENT |
| product_name | TEXT | NOT NULL |
| price | REAL | NOT NULL |
| stock | INTEGER | DEFAULT 0 |

**orders**
| Column | Type | Constraints |
|--------|------|-------------|
| order_id | INTEGER | PRIMARY KEY, AUTOINCREMENT |
| customer_id | INTEGER | FOREIGN KEY |
| total | REAL | |

## 🚀 Quick Start

### 1. Import SQLite (Built-in, no install needed)

```python
import sqlite3

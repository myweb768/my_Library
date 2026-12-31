# PostgreSQL সম্পূর্ণ গাইড (বাংলায়)

> **Part 1:** Theory (তত্ত্ব) — PostgreSQL কী, কীভাবে কাজ করে
> **Part 2:** Terminal-এ ব্যবহার — `psql` দিয়ে হাতে-কলমে

---

## সূচিপত্র

**Part 1: Theory**
1. [PostgreSQL কী?](#১-postgresql-কী)
2. [Database-এর মৌলিক ধারণা](#২-database-এর-মৌলিক-ধারণা)
3. [PostgreSQL Architecture](#৩-postgresql-architecture)
4. [Data Types](#৪-data-types)
5. [Constraints](#৫-constraints)
6. [Normalization](#৬-normalization)
7. [Relationships ও Joins](#৭-relationships-ও-joins-theory)
8. [Index](#৮-index)
9. [Transaction ও ACID](#৯-transaction-ও-acid)
10. [MVCC ও Isolation Level](#১০-mvcc-ও-isolation-level)
11. [Advanced Features](#১১-advanced-features-theory)
12. [Security ও Roles](#১২-security-ও-roles-theory)

**Part 2: Terminal-এ ব্যবহার**
13. [Install করা](#১৩-install-করা)
14. [psql দিয়ে Connect](#১৪-psql-দিয়ে-connect)
15. [psql Meta-commands](#১৫-psql-meta-commands)
16. [Database ও User ম্যানেজমেন্ট](#১৬-database-ও-user-ম্যানেজমেন্ট)
17. [Table তৈরি ও পরিবর্তন](#১৭-table-তৈরি-ও-পরিবর্তন)
18. [CRUD](#১৮-crud-insert-select-update-delete)
19. [Filtering, Sorting, Aggregation](#১৯-filtering-sorting-aggregation)
20. [Joins (Practical)](#২০-joins-practical)
21. [Subquery, CTE, Window Function](#২১-subquery-cte-window-function)
22. [Index তৈরি ও EXPLAIN](#২২-index-তৈরি-ও-explain)
23. [Transaction (Practical)](#২৩-transaction-practical)
24. [View, Function, Trigger](#২৪-view-function-trigger)
25. [JSON/JSONB](#২৫-jsonjsonb)
26. [Backup ও Restore](#২৬-backup-ও-restore)
27. [Import/Export (CSV)](#২৭-importexport-csv)
28. [Performance ও Maintenance](#২৮-performance-ও-maintenance)
29. [Troubleshooting](#২৯-troubleshooting)
30. [Cheat Sheet](#৩০-cheat-sheet)
31. [Practice Project](#৩১-practice-project)

---

# PART 1: THEORY

## ১. PostgreSQL কী?

**PostgreSQL** (উচ্চারণ: "পোস্টগ্রেস-কিউ-এল") হলো একটি **open-source, object-relational database management system (ORDBMS)**। এটি ১৯৮৬ সালে UC Berkeley-তে শুরু হয়েছিল এবং ৩৫ বছরের বেশি সময় ধরে সক্রিয়ভাবে উন্নত হচ্ছে।

### কেন PostgreSQL?

| বৈশিষ্ট্য | ব্যাখ্যা |
|---|---|
| **Open Source** | সম্পূর্ণ বিনামূল্যে, লাইসেন্স ঝামেলা নেই |
| **ACID Compliant** | ডেটার নিরাপত্তা ও নির্ভরযোগ্যতা নিশ্চিত |
| **Extensible** | নিজের data type, function, operator বানানো যায় |
| **SQL Standard** | SQL স্ট্যান্ডার্ডের বড় অংশ সমর্থন করে |
| **JSON Support** | Relational + NoSQL দুটোর সুবিধা (JSONB) |
| **Advanced Indexing** | B-tree, Hash, GIN, GiST, BRIN ইত্যাদি |
| **Concurrency** | MVCC দিয়ে একসাথে অনেক user-কে সামলায় |
| **Extensions** | PostGIS (map), pg_trgm (search), TimescaleDB ইত্যাদি |

### PostgreSQL বনাম অন্যান্য

| | PostgreSQL | MySQL | SQLite | MongoDB |
|---|---|---|---|---|
| ধরন | Relational | Relational | Relational (embedded) | Document (NoSQL) |
| জটিল query | খুব ভালো | ভালো | সীমিত | আলাদা পদ্ধতি |
| JSON | JSONB (শক্তিশালী) | আছে | সীমিত | Native |
| Server দরকার | হ্যাঁ | হ্যাঁ | না | হ্যাঁ |
| উপযুক্ত | বড়/জটিল অ্যাপ | ওয়েব অ্যাপ | ছোট/মোবাইল অ্যাপ | Flexible schema |

---

## ২. Database-এর মৌলিক ধারণা

### Relational Database

ডেটা **table (relation)** আকারে সাজানো থাকে। প্রতিটি table-এ থাকে **row (record/tuple)** এবং **column (field/attribute)**।

```
Table: students
+----+---------+-----+------------------+
| id | name    | age | email            |
+----+---------+-----+------------------+
| 1  | Rahim   | 20  | rahim@mail.com   |   ← একটি row
| 2  | Karim   | 22  | karim@mail.com   |
+----+---------+-----+------------------+
   ↑ column
```

### মূল পরিভাষা

| শব্দ | অর্থ |
|---|---|
| **Database** | সম্পর্কিত table-এর সংগ্রহ |
| **Schema** | Database-এর ভেতরে table-এর logical গ্রুপ (ফোল্ডারের মতো) |
| **Table** | ডেটা রাখার কাঠামো |
| **Row** | একটি সম্পূর্ণ record |
| **Column** | একটি নির্দিষ্ট ধরনের তথ্য |
| **Primary Key (PK)** | প্রতিটি row-কে unique ভাবে চেনার column |
| **Foreign Key (FK)** | অন্য table-এর PK-কে রেফারেন্স করা column |
| **Query** | ডেটা চাওয়া/পরিবর্তন করার নির্দেশ |

### SQL-এর ৪ ভাগ

| ভাগ | পুরো নাম | কাজ | Command |
|---|---|---|---|
| **DDL** | Data Definition Language | কাঠামো তৈরি | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| **DML** | Data Manipulation Language | ডেটা পরিবর্তন | `INSERT`, `UPDATE`, `DELETE` |
| **DQL** | Data Query Language | ডেটা পড়া | `SELECT` |
| **DCL** | Data Control Language | অনুমতি | `GRANT`, `REVOKE` |
| **TCL** | Transaction Control Language | Transaction | `BEGIN`, `COMMIT`, `ROLLBACK` |

---

## ৩. PostgreSQL Architecture

### Client-Server মডেল

```
┌──────────┐       ┌──────────────────────────────┐
│  Client  │ ───►  │      PostgreSQL Server       │
│ (psql,   │ ◄───  │  ┌────────────────────────┐  │
│  app)    │  TCP  │  │ Postmaster (মূল process)│  │
└──────────┘ :5432 │  └───────────┬────────────┘  │
                   │      ┌───────┴────────┐      │
                   │      ▼                ▼      │
                   │  Backend Process  Backend... │
                   │  (প্রতি connection-এ একটি)   │
                   │                              │
                   │  Shared Memory (shared_buffers)│
                   │  WAL | Background Writer     │
                   │  Autovacuum | Checkpointer   │
                   └──────────────────────────────┘
```

### গুরুত্বপূর্ণ Process

| Process | কাজ |
|---|---|
| **Postmaster** | মূল process; নতুন connection গ্রহণ করে ও backend তৈরি করে |
| **Backend process** | প্রতিটি client connection-এর জন্য আলাদা; query চালায় |
| **WAL Writer** | Write-Ahead Log ডিস্কে লেখে |
| **Checkpointer** | নির্দিষ্ট সময় পর পর ডেটা ডিস্কে স্থায়ীভাবে লেখে |
| **Background Writer** | Dirty page ধীরে ধীরে ডিস্কে লেখে |
| **Autovacuum** | মৃত row পরিষ্কার করে, statistics আপডেট করে |

### WAL (Write-Ahead Logging)

নিয়ম: **ডেটা পরিবর্তনের আগে পরিবর্তনটি log-এ লিখতে হবে।** এতে সার্ভার crash করলেও log থেকে ডেটা পুনরুদ্ধার (recover) করা যায়। Replication ও Point-in-Time Recovery-ও WAL-এর ওপর নির্ভর করে।

### Logical Hierarchy

```
Cluster (একটি PostgreSQL instance)
 └── Database (যেমন: school_db)
      └── Schema (যেমন: public)
           ├── Tables
           ├── Views
           ├── Functions
           ├── Indexes
           └── Sequences
```

> **মনে রাখুন:** Default schema হলো `public`। আলাদা schema দিয়ে একই database-এ ডেটা গোছানো যায়।

---

## ৪. Data Types

### সংখ্যা (Numeric)

| Type | আকার | পরিসর/বর্ণনা |
|---|---|---|
| `SMALLINT` | 2 byte | -32,768 থেকে 32,767 |
| `INTEGER` / `INT` | 4 byte | ≈ ±২১০ কোটি |
| `BIGINT` | 8 byte | খুব বড় সংখ্যা |
| `SERIAL` | 4 byte | Auto-increment integer |
| `BIGSERIAL` | 8 byte | Auto-increment bigint |
| `NUMERIC(p,s)` / `DECIMAL` | পরিবর্তনশীল | নিখুঁত দশমিক (টাকা-পয়সার জন্য সেরা) |
| `REAL` | 4 byte | আনুমানিক দশমিক |
| `DOUBLE PRECISION` | 8 byte | আনুমানিক দশমিক (বেশি নির্ভুল) |

> ⚠️ **টাকা-পয়সার হিসাবে `FLOAT/REAL` ব্যবহার করবেন না।** `NUMERIC(12,2)` ব্যবহার করুন।

### টেক্সট (Character)

| Type | বর্ণনা |
|---|---|
| `CHAR(n)` | নির্দিষ্ট দৈর্ঘ্য (খালি জায়গা space দিয়ে ভরে) |
| `VARCHAR(n)` | সর্বোচ্চ n অক্ষর |
| `TEXT` | যেকোনো দৈর্ঘ্য (PostgreSQL-এ সবচেয়ে প্রচলিত) |

### তারিখ ও সময় (Date/Time)

| Type | উদাহরণ |
|---|---|
| `DATE` | `2026-12-16` |
| `TIME` | `14:30:00` |
| `TIMESTAMP` | `2026-12-16 14:30:00` (timezone ছাড়া) |
| `TIMESTAMPTZ` | timezone সহ (**সুপারিশকৃত**) |
| `INTERVAL` | `'3 days'`, `'2 hours'` |

### অন্যান্য

| Type | বর্ণনা |
|---|---|
| `BOOLEAN` | `true` / `false` / `NULL` |
| `UUID` | ইউনিক আইডি, যেমন `a0eebc99-9c0b-...` |
| `JSON` / `JSONB` | JSON ডেটা (`JSONB` দ্রুত ও index-যোগ্য) |
| `ARRAY` | যেমন `INTEGER[]`, `TEXT[]` |
| `ENUM` | নির্দিষ্ট মানের তালিকা |
| `BYTEA` | বাইনারি ডেটা |
| `INET`, `CIDR` | IP address |

### NULL কী?

`NULL` মানে "মান নেই/অজানা"। এটি `0` বা খালি string নয়।

- `NULL = NULL` → `NULL` (true নয়!)
- তুলনা করতে হলে: `IS NULL`, `IS NOT NULL`
- `NULL + 5` → `NULL`

---

## ৫. Constraints

Constraint হলো ডেটার ওপর নিয়ম, যা ভুল ডেটা ঢোকা আটকায়।

| Constraint | কাজ |
|---|---|
| `PRIMARY KEY` | Unique + NOT NULL; row-এর পরিচয় |
| `FOREIGN KEY` | অন্য table-এর সাথে সম্পর্ক বজায় রাখে |
| `UNIQUE` | মান পুনরাবৃত্তি হতে পারবে না |
| `NOT NULL` | খালি রাখা যাবে না |
| `CHECK` | শর্ত পূরণ করতে হবে (যেমন `age > 0`) |
| `DEFAULT` | মান না দিলে ডিফল্ট মান বসে |
| `EXCLUDE` | Advanced: overlapping এড়ানো |

### Foreign Key-এর Action

parent row মুছলে বা বদলালে child row-এর কী হবে:

| Action | ফলাফল |
|---|---|
| `NO ACTION` / `RESTRICT` | মুছতে দেবে না (ডিফল্ট আচরণ) |
| `CASCADE` | child row-ও মুছে যাবে/আপডেট হবে |
| `SET NULL` | child-এর FK কে `NULL` করবে |
| `SET DEFAULT` | child-এর FK কে ডিফল্ট মান দেবে |

---

## ৬. Normalization

Normalization হলো ডেটার পুনরাবৃত্তি (redundancy) কমিয়ে ডেটাবেস গোছানোর পদ্ধতি।

### খারাপ ডিজাইন (Unnormalized)

| order_id | customer | phone | products |
|---|---|---|---|
| 1 | Rahim | 017xx | Pen, Book |
| 2 | Rahim | 017xx | Bag |

**সমস্যা:** Rahim-এর তথ্য বারবার, `products` এ একাধিক মান।

### 1NF (First Normal Form)
- প্রতিটি cell-এ **একটি মাত্র মান** (atomic)
- কোনো repeating group নেই

### 2NF (Second Normal Form)
- 1NF + **partial dependency নেই** (composite key-এর অংশের ওপর নির্ভরশীল column নেই)

### 3NF (Third Normal Form)
- 2NF + **transitive dependency নেই** (non-key column অন্য non-key column-এর ওপর নির্ভর করবে না)

### ঠিক করা ডিজাইন

```
customers(id, name, phone)
orders(id, customer_id → customers.id, order_date)
products(id, name, price)
order_items(order_id → orders.id, product_id → products.id, quantity)
```

> **নোট:** বাস্তবে performance-এর জন্য কখনো কখনো ইচ্ছাকৃতভাবে **denormalize** করা হয়। তবে শুরুতে 3NF মেনে চলাই ভালো।

---

## ৭. Relationships ও Joins (Theory)

### সম্পর্কের ধরন

| ধরন | উদাহরণ | বাস্তবায়ন |
|---|---|---|
| **One-to-One (1:1)** | User ↔ Profile | FK + `UNIQUE` |
| **One-to-Many (1:N)** | Customer → Orders | Child table-এ FK |
| **Many-to-Many (M:N)** | Students ↔ Courses | মাঝখানে junction table |

### Join-এর ধরন

```
Table A            Table B
┌───┐              ┌───┐
│ 1 │              │ 2 │
│ 2 │              │ 3 │
│ 3 │              │ 4 │
└───┘              └───┘

INNER JOIN       → 2, 3         (দুটোতেই আছে)
LEFT JOIN        → 1, 2, 3      (A-র সব + মিললে B)
RIGHT JOIN       → 2, 3, 4      (B-র সব + মিললে A)
FULL OUTER JOIN  → 1, 2, 3, 4   (সব)
CROSS JOIN       → প্রতিটি A × প্রতিটি B (cartesian product)
```

---

## ৮. Index

Index হলো বইয়ের শেষের "সূচিপত্র"-এর মতো। এটি ছাড়া PostgreSQL পুরো table স্ক্যান (**Sequential Scan**) করে; index থাকলে সরাসরি ডেটা খুঁজে পায় (**Index Scan**)।

### Index-এর প্রকার

| প্রকার | কখন ব্যবহার করবেন |
|---|---|
| **B-tree** (ডিফল্ট) | `=`, `<`, `>`, `BETWEEN`, `ORDER BY`; বেশিরভাগ ক্ষেত্রে |
| **Hash** | শুধু `=` তুলনা |
| **GIN** | JSONB, array, full-text search |
| **GiST** | Geometric/PostGIS, range, full-text |
| **BRIN** | খুব বড় table, ক্রমানুসারে সাজানো ডেটা (যেমন timestamp) |
| **SP-GiST** | Non-balanced structure (যেমন phone tree, IP) |

### Index-এর সুবিধা ও খরচ

| সুবিধা | খরচ |
|---|---|
| `SELECT` দ্রুত হয় | `INSERT/UPDATE/DELETE` ধীর হয় |
| `JOIN`, `ORDER BY` দ্রুত | ডিস্কে বাড়তি জায়গা লাগে |

> **নিয়ম:** যে column প্রায়ই `WHERE`, `JOIN`, `ORDER BY`-তে ব্যবহার হয় সেখানে index দিন। অপ্রয়োজনে সব column-এ দেবেন না।

`PRIMARY KEY` ও `UNIQUE` constraint-এর জন্য PostgreSQL **স্বয়ংক্রিয়ভাবে** index তৈরি করে। তবে **Foreign Key-তে স্বয়ংক্রিয় index হয় না**, নিজে দিতে হয়।

---

## ৯. Transaction ও ACID

**Transaction** হলো একাধিক SQL operation-এর একটি দল যা হয় **পুরোটা সফল হবে, নয়তো পুরোটাই বাতিল**।

### ক্লাসিক উদাহরণ: ব্যাংক ট্রান্সফার

```
১. A-এর account থেকে ১০০০ টাকা কাটো
২. B-এর account-এ ১০০০ টাকা যোগ করো
```
দুটোই হতে হবে। একটি হয়ে আরেকটি ব্যর্থ হলে টাকা হারিয়ে যাবে!

### ACID

| অক্ষর | নাম | অর্থ |
|---|---|---|
| **A** | Atomicity | সব নয়তো কিছুই নয় |
| **C** | Consistency | Transaction-এর পর ডেটা সবসময় বৈধ অবস্থায় থাকবে |
| **I** | Isolation | একসাথে চলা transaction একে অপরকে বিভ্রান্ত করবে না |
| **D** | Durability | Commit হলে ডেটা স্থায়ী, crash হলেও হারাবে না |

---

## ১০. MVCC ও Isolation Level

### MVCC (Multi-Version Concurrency Control)

PostgreSQL ডেটা update করলে পুরনো row মুছে না ফেলে **নতুন একটি version** তৈরি করে। ফলে:
- **Reader কখনো Writer-কে আটকায় না**, Writer-ও Reader-কে আটকায় না
- প্রতিটি transaction নিজের "snapshot" দেখে

পুরনো (dead) version পরে **VACUUM** পরিষ্কার করে।

### Isolation Level

| Level | Dirty Read | Non-repeatable Read | Phantom Read |
|---|---|---|---|
| `READ UNCOMMITTED`* | ❌ নেই | সম্ভব | সম্ভব |
| `READ COMMITTED` (**ডিফল্ট**) | ❌ নেই | সম্ভব | সম্ভব |
| `REPEATABLE READ` | ❌ নেই | ❌ নেই | ❌ নেই (PG-তে) |
| `SERIALIZABLE` | ❌ নেই | ❌ নেই | ❌ নেই |

\* PostgreSQL-এ `READ UNCOMMITTED` আসলে `READ COMMITTED`-এর মতোই আচরণ করে।

### Lock

- **Row-level lock:** `SELECT ... FOR UPDATE`
- **Table-level lock:** `LOCK TABLE`
- **Deadlock:** দুটি transaction একে অপরের lock-এর জন্য অপেক্ষা করলে PostgreSQL একটিকে বাতিল করে দেয়।

---

## ১১. Advanced Features (Theory)

| Feature | সংক্ষেপে |
|---|---|
| **View** | সংরক্ষিত query; virtual table |
| **Materialized View** | Query-র ফলাফল সংরক্ষিত থাকে (refresh করতে হয়) |
| **CTE (`WITH`)** | Query-র ভেতরে নামকরা অস্থায়ী ফলাফল |
| **Window Function** | Row না কমিয়ে গ্রুপ-ভিত্তিক হিসাব (`RANK`, `SUM() OVER`) |
| **Stored Function/Procedure** | Database-এর ভেতরে লজিক (PL/pgSQL) |
| **Trigger** | কোনো event ঘটলে স্বয়ংক্রিয়ভাবে function চলে |
| **Partitioning** | বড় table কে ছোট অংশে ভাগ |
| **Replication** | ডেটা একাধিক server-এ কপি (Streaming/Logical) |
| **Full-Text Search** | `tsvector`, `tsquery` দিয়ে টেক্সট সার্চ |
| **Extensions** | `CREATE EXTENSION` দিয়ে নতুন ক্ষমতা (PostGIS, pg_trgm, uuid-ossp) |
| **Inheritance** | Table অন্য table থেকে column উত্তরাধিকার সূত্রে পায় |

---

## ১২. Security ও Roles (Theory)

### Role

PostgreSQL-এ **user** ও **group** দুটোই `ROLE`। Role-এর অ্যাট্রিবিউট:

| Attribute | অর্থ |
|---|---|
| `LOGIN` | Login করতে পারবে |
| `SUPERUSER` | সব ক্ষমতা (সাবধানে দিন!) |
| `CREATEDB` | নতুন database বানাতে পারবে |
| `CREATEROLE` | নতুন role বানাতে পারবে |

### Privilege

`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `CREATE`, `CONNECT`, `USAGE`, `EXECUTE`

### Authentication — `pg_hba.conf`

এই ফাইলে ঠিক হয় কে, কোথা থেকে, কোন database-এ, কোন পদ্ধতিতে connect করতে পারবে।

```
# TYPE  DATABASE  USER   ADDRESS         METHOD
local   all       all                    peer
host    all       all    127.0.0.1/32    scram-sha-256
host    all       all    ::1/128         scram-sha-256
```

| Method | অর্থ |
|---|---|
| `trust` | পাসওয়ার্ড ছাড়াই (**বিপজ্জনক**) |
| `peer` | OS user = DB user হলে (শুধু local) |
| `scram-sha-256` | আধুনিক নিরাপদ password পদ্ধতি |
| `md5` | পুরনো password পদ্ধতি |

### নিরাপত্তার সেরা অভ্যাস
- শক্তিশালী password ব্যবহার করুন
- অ্যাপের জন্য `SUPERUSER` ব্যবহার করবেন না; ন্যূনতম privilege দিন
- `listen_addresses` ও firewall সীমিত রাখুন
- SQL Injection এড়াতে সবসময় **parameterized query** ব্যবহার করুন
- নিয়মিত backup নিন ও PostgreSQL আপডেট রাখুন

---

# PART 2: TERMINAL-এ ব্যবহার

## ১৩. Install করা

### Ubuntu / Debian

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib -y

# চালু আছে কিনা দেখুন
sudo systemctl status postgresql

# চালু / বন্ধ / রিস্টার্ট
sudo systemctl start postgresql
sudo systemctl stop postgresql
sudo systemctl restart postgresql

# বুটের সময় স্বয়ংক্রিয়ভাবে চালু
sudo systemctl enable postgresql
```

### macOS (Homebrew)

```bash
brew install postgresql@16
brew services start postgresql@16
```

### Windows
[postgresql.org/download/windows](https://www.postgresql.org/download/windows/) থেকে installer নামিয়ে চালান। এতে `psql` ও pgAdmin আসে।

### Docker (সবচেয়ে সহজ ও পরিষ্কার)

```bash
docker run --name my-postgres \
  -e POSTGRES_PASSWORD=mysecretpassword \
  -p 5432:5432 \
  -v pgdata:/var/lib/postgresql/data \
  -d postgres:16

# ভেতরে ঢোকা
docker exec -it my-postgres psql -U postgres
```

### Version দেখা

```bash
psql --version
```

---

## ১৪. psql দিয়ে Connect

`psql` হলো PostgreSQL-এর অফিশিয়াল command-line client।

### Linux-এ প্রথমবার

Install-এর পর `postgres` নামে একটি OS user ও DB superuser তৈরি হয়:

```bash
sudo -u postgres psql
```

প্রম্পট দেখাবে:
```
postgres=#
```
> `#` মানে আপনি superuser। সাধারণ user হলে `=>` দেখাবে।

### Connect করার সাধারণ সিনট্যাক্স

```bash
psql -h <host> -p <port> -U <user> -d <database>
```

| Flag | অর্থ | ডিফল্ট |
|---|---|---|
| `-h` | Host | local socket / localhost |
| `-p` | Port | 5432 |
| `-U` | Username | বর্তমান OS user |
| `-d` | Database | username-এর নামে |
| `-W` | Password জিজ্ঞেস করবে | — |
| `-c` | একটি command চালিয়ে বেরিয়ে আসবে | — |
| `-f` | ফাইল থেকে SQL চালাবে | — |

### উদাহরণ

```bash
# Local database-এ
psql -U postgres -d mydb

# Remote server-এ
psql -h 192.168.1.10 -p 5432 -U myuser -d mydb

# Connection string (URI) দিয়ে
psql "postgresql://myuser:mypass@localhost:5432/mydb"

# একটি command চালিয়ে বেরোনো
psql -U postgres -c "SELECT version();"

# SQL ফাইল চালানো
psql -U postgres -d mydb -f script.sql
```

### Password প্রতিবার না দিতে — `.pgpass`

```bash
# ফাইল: ~/.pgpass
# ফরম্যাট: host:port:database:user:password
echo "localhost:5432:mydb:myuser:mypass" >> ~/.pgpass
chmod 600 ~/.pgpass
```

### Environment Variable

```bash
export PGHOST=localhost
export PGPORT=5432
export PGUSER=myuser
export PGDATABASE=mydb
export PGPASSWORD=mypass     # নিরাপত্তার জন্য .pgpass ভালো
psql    # এখন আর কিছু লিখতে হবে না
```

### psql থেকে বেরোনো

```
\q
```
অথবা `Ctrl + D`।

---

## ১৫. psql Meta-commands

`\` দিয়ে শুরু হওয়া কমান্ডগুলো psql-এর নিজস্ব (SQL নয়)। এগুলোতে শেষে `;` লাগে না।

### সাহায্য

| Command | কাজ |
|---|---|
| `\?` | সব meta-command-এর তালিকা |
| `\h` | SQL command-এর সাহায্য (যেমন `\h CREATE TABLE`) |
| `\q` | বেরোনো |

### দেখা (Inspect)

| Command | কাজ |
|---|---|
| `\l` | সব database-এর তালিকা |
| `\c dbname` | অন্য database-এ যাওয়া |
| `\conninfo` | বর্তমান connection-এর তথ্য |
| `\dt` | বর্তমান schema-র table-এর তালিকা |
| `\dt *.*` | সব schema-র table |
| `\d tablename` | table-এর structure (column, index, constraint) |
| `\d+ tablename` | বিস্তারিত structure |
| `\dn` | Schema-র তালিকা |
| `\di` | Index-এর তালিকা |
| `\dv` | View-এর তালিকা |
| `\ds` | Sequence-এর তালিকা |
| `\df` | Function-এর তালিকা |
| `\du` | Role/user-এর তালিকা |
| `\dx` | Installed extension |
| `\dp tablename` | Privilege দেখা |
| `\x` | Expanded display চালু/বন্ধ (লম্বা row সুন্দরভাবে দেখায়) |

### কাজের সুবিধা

| Command | কাজ |
|---|---|
| `\timing` | প্রতিটি query কত সময় নিল দেখায় |
| `\e` | Editor-এ query লেখা |
| `\i file.sql` | ফাইল থেকে SQL চালানো |
| `\o file.txt` | আউটপুট ফাইলে সেভ করা |
| `\! command` | Shell command চালানো (যেমন `\! ls`) |
| `\g` | আগের query আবার চালানো |
| `\s` | Command history |
| `\set` | Variable সেট করা |
| `\pset pager off` | Pager বন্ধ করা |
| `\password username` | Password পরিবর্তন |

### Prompt বোঝা

```
mydb=#     → সাধারণ অবস্থা (superuser)
mydb=>     → সাধারণ অবস্থা (normal user)
mydb-#     → আগের query অসম্পূর্ণ (শেষে ; দিন)
mydb(#     → খোলা বন্ধনী বন্ধ হয়নি
```

> **টিপ:** `Tab` চাপলে auto-complete হয়, `↑` চাপলে আগের command ফিরে আসে।

---

## ১৬. Database ও User ম্যানেজমেন্ট

### Database

```sql
-- তৈরি
CREATE DATABASE school_db;

-- Owner ও encoding সহ
CREATE DATABASE school_db
    OWNER myuser
    ENCODING 'UTF8'
    TEMPLATE template0;

-- তালিকা দেখা
\l

-- ঢোকা
\c school_db

-- নাম পরিবর্তন
ALTER DATABASE school_db RENAME TO school_new;

-- মোছা (সাবধান! আর ফেরত আসবে না)
DROP DATABASE school_new;
DROP DATABASE IF EXISTS school_new;
```

Terminal থেকে সরাসরি:
```bash
createdb -U postgres school_db
dropdb -U postgres school_db
```

### User/Role

```sql
-- নতুন user (login সহ)
CREATE ROLE myuser WITH LOGIN PASSWORD 'strong_password';

-- অথবা (CREATE USER মানে LOGIN-সহ ROLE)
CREATE USER myuser WITH PASSWORD 'strong_password';

-- বিশেষ ক্ষমতা
CREATE USER admin_user WITH PASSWORD 'pass' CREATEDB CREATEROLE;

-- Attribute পরিবর্তন
ALTER ROLE myuser WITH CREATEDB;
ALTER ROLE myuser WITH PASSWORD 'new_password';

-- মোছা
DROP ROLE myuser;
```

### Privilege দেওয়া ও কেড়ে নেওয়া

```sql
-- Database-এ connect করার অনুমতি
GRANT CONNECT ON DATABASE school_db TO myuser;

-- Schema ব্যবহারের অনুমতি
GRANT USAGE ON SCHEMA public TO myuser;

-- একটি table-এ
GRANT SELECT, INSERT, UPDATE ON students TO myuser;

-- সব table-এ
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO myuser;

-- ভবিষ্যতের table-এর জন্যও
ALTER DEFAULT PRIVILEGES IN SCHEMA public
    GRANT SELECT ON TABLES TO myuser;

-- অনুমতি কেড়ে নেওয়া
REVOKE INSERT ON students FROM myuser;
```

### Schema

```sql
CREATE SCHEMA hr;
CREATE TABLE hr.employees (id SERIAL PRIMARY KEY, name TEXT);
SELECT * FROM hr.employees;

-- search path দেখা/বদলানো
SHOW search_path;
SET search_path TO hr, public;

DROP SCHEMA hr CASCADE;   -- ভেতরের সবসহ মোছে
```

---

## ১৭. Table তৈরি ও পরিবর্তন

### CREATE TABLE

```sql
CREATE TABLE students (
    id          SERIAL PRIMARY KEY,
    name        VARCHAR(100) NOT NULL,
    email       VARCHAR(150) UNIQUE NOT NULL,
    age         INTEGER CHECK (age >= 5 AND age <= 100),
    gpa         NUMERIC(3,2) DEFAULT 0.00,
    is_active   BOOLEAN DEFAULT true,
    created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

### আধুনিক পদ্ধতি: IDENTITY column

`SERIAL` এর চেয়ে SQL-standard `IDENTITY` এখন সুপারিশকৃত:

```sql
CREATE TABLE teachers (
    id    INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name  TEXT NOT NULL
);
```

### Foreign Key সহ (সম্পর্কিত table)

```sql
CREATE TABLE courses (
    id        SERIAL PRIMARY KEY,
    title     TEXT NOT NULL,
    credits   INTEGER DEFAULT 3
);

CREATE TABLE enrollments (
    id          SERIAL PRIMARY KEY,
    student_id  INTEGER NOT NULL REFERENCES students(id) ON DELETE CASCADE,
    course_id   INTEGER NOT NULL REFERENCES courses(id) ON DELETE RESTRICT,
    grade       CHAR(2),
    enrolled_at DATE DEFAULT CURRENT_DATE,
    UNIQUE (student_id, course_id)
);
```

### ENUM

```sql
CREATE TYPE mood AS ENUM ('happy', 'sad', 'neutral');
CREATE TABLE diary (id SERIAL PRIMARY KEY, today_mood mood);
```

### Table দেখা

```sql
\dt                  -- তালিকা
\d students          -- structure
\d+ students         -- বিস্তারিত
```

### ALTER TABLE

```sql
-- নতুন column
ALTER TABLE students ADD COLUMN phone VARCHAR(20);

-- column মোছা
ALTER TABLE students DROP COLUMN phone;

-- নাম পরিবর্তন
ALTER TABLE students RENAME COLUMN name TO full_name;
ALTER TABLE students RENAME TO pupils;

-- Type পরিবর্তন
ALTER TABLE students ALTER COLUMN age TYPE SMALLINT;
ALTER TABLE students ALTER COLUMN gpa TYPE NUMERIC(4,2) USING gpa::NUMERIC(4,2);

-- NOT NULL / DEFAULT
ALTER TABLE students ALTER COLUMN phone SET NOT NULL;
ALTER TABLE students ALTER COLUMN phone DROP NOT NULL;
ALTER TABLE students ALTER COLUMN is_active SET DEFAULT false;

-- Constraint যোগ/বাদ
ALTER TABLE students ADD CONSTRAINT age_check CHECK (age > 0);
ALTER TABLE students DROP CONSTRAINT age_check;
ALTER TABLE enrollments ADD CONSTRAINT fk_student
    FOREIGN KEY (student_id) REFERENCES students(id);
```

### Table মোছা

```sql
DROP TABLE students;
DROP TABLE IF EXISTS students CASCADE;   -- নির্ভরশীল জিনিসসহ

TRUNCATE TABLE students;                  -- সব row মোছে (structure থাকে)
TRUNCATE TABLE students RESTART IDENTITY CASCADE;
```

> **`DELETE` বনাম `TRUNCATE`:** `DELETE` row একটি একটি করে মোছে (ধীর, `WHERE` চলে); `TRUNCATE` পুরো table দ্রুত খালি করে।

---

## ১৮. CRUD (Insert, Select, Update, Delete)

### INSERT

```sql
-- একটি row
INSERT INTO students (name, email, age, gpa)
VALUES ('Rahim Uddin', 'rahim@mail.com', 20, 3.75);

-- একাধিক row
INSERT INTO students (name, email, age, gpa) VALUES
    ('Karim Hasan',  'karim@mail.com',  22, 3.50),
    ('Sumi Akter',   'sumi@mail.com',   21, 3.90),
    ('Nasrin Jahan', 'nasrin@mail.com', 23, 3.20);

-- Insert করে সাথে সাথে ফলাফল ফেরত
INSERT INTO students (name, email, age)
VALUES ('Tanvir', 'tanvir@mail.com', 24)
RETURNING id, name;

-- Conflict হলে কিছু না করা
INSERT INTO students (name, email)
VALUES ('Rahim', 'rahim@mail.com')
ON CONFLICT (email) DO NOTHING;

-- Conflict হলে update করা (UPSERT)
INSERT INTO students (name, email, age)
VALUES ('Rahim Uddin', 'rahim@mail.com', 21)
ON CONFLICT (email)
DO UPDATE SET age = EXCLUDED.age;
```

### SELECT

```sql
SELECT * FROM students;                          -- সব
SELECT name, email FROM students;                -- নির্দিষ্ট column
SELECT name AS "নাম", age AS "বয়স" FROM students;  -- alias
SELECT DISTINCT age FROM students;               -- ইউনিক মান
SELECT * FROM students LIMIT 5;                  -- প্রথম ৫টি
SELECT * FROM students LIMIT 5 OFFSET 10;        -- ১০টি বাদ দিয়ে ৫টি (pagination)
```

### UPDATE

```sql
UPDATE students SET gpa = 3.80 WHERE id = 1;

UPDATE students SET age = age + 1, is_active = true WHERE gpa > 3.5;

UPDATE students SET gpa = 4.00 WHERE id = 3 RETURNING *;
```
> ⚠️ **`WHERE` ভুলে গেলে সব row আপডেট হয়ে যাবে!**

### DELETE

```sql
DELETE FROM students WHERE id = 4;

DELETE FROM students WHERE is_active = false RETURNING *;
```
> ⚠️ **`WHERE` ছাড়া `DELETE` সব row মুছে ফেলবে।** আগে `SELECT` দিয়ে যাচাই করে নিন।

---

## ১৯. Filtering, Sorting, Aggregation

### WHERE ও Operator

```sql
SELECT * FROM students WHERE age = 21;
SELECT * FROM students WHERE age <> 21;            -- বা !=
SELECT * FROM students WHERE age > 20 AND gpa >= 3.5;
SELECT * FROM students WHERE age < 20 OR age > 25;
SELECT * FROM students WHERE NOT is_active;

SELECT * FROM students WHERE age BETWEEN 20 AND 23;
SELECT * FROM students WHERE age IN (20, 22, 24);
SELECT * FROM students WHERE age NOT IN (20, 22);

SELECT * FROM students WHERE phone IS NULL;
SELECT * FROM students WHERE phone IS NOT NULL;
```

### Pattern Matching

```sql
SELECT * FROM students WHERE name LIKE 'R%';        -- R দিয়ে শুরু
SELECT * FROM students WHERE name LIKE '%an';       -- an দিয়ে শেষ
SELECT * FROM students WHERE name LIKE '%im%';      -- মাঝে im আছে
SELECT * FROM students WHERE name LIKE 'K_rim';     -- _ = ঠিক এক অক্ষর
SELECT * FROM students WHERE name ILIKE 'rahim%';   -- case-insensitive
SELECT * FROM students WHERE name ~ '^[A-K]';       -- Regex
```

### ORDER BY

```sql
SELECT * FROM students ORDER BY age;                 -- ছোট থেকে বড়
SELECT * FROM students ORDER BY gpa DESC;            -- বড় থেকে ছোট
SELECT * FROM students ORDER BY age ASC, gpa DESC;   -- একাধিক
SELECT * FROM students ORDER BY gpa DESC NULLS LAST;
```

### Aggregate Function

| Function | কাজ |
|---|---|
| `COUNT(*)` | row সংখ্যা |
| `COUNT(col)` | NULL বাদে সংখ্যা |
| `SUM(col)` | যোগফল |
| `AVG(col)` | গড় |
| `MIN(col)` / `MAX(col)` | ক্ষুদ্রতম / বৃহত্তম |
| `STRING_AGG(col, ', ')` | string জোড়া লাগানো |
| `ARRAY_AGG(col)` | array বানানো |

```sql
SELECT COUNT(*) FROM students;
SELECT AVG(gpa) AS avg_gpa, MAX(gpa), MIN(gpa) FROM students;
SELECT ROUND(AVG(gpa), 2) FROM students;
```

### GROUP BY ও HAVING

```sql
-- বয়স অনুযায়ী ছাত্রসংখ্যা
SELECT age, COUNT(*) AS total
FROM students
GROUP BY age
ORDER BY total DESC;

-- HAVING: গ্রুপের ওপর শর্ত (WHERE দেয় row-এর ওপর)
SELECT age, AVG(gpa) AS avg_gpa
FROM students
GROUP BY age
HAVING AVG(gpa) > 3.4;
```

> **`WHERE` বনাম `HAVING`:** `WHERE` গ্রুপ করার **আগে** row ছাঁকে, `HAVING` গ্রুপ করার **পরে** গ্রুপ ছাঁকে।

### SQL Query-র সঠিক ক্রম

লেখার ক্রম: `SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT`

চলার ক্রম: `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`

### Useful Function

```sql
-- String
SELECT UPPER('hello'), LOWER('HELLO'), LENGTH('hello');
SELECT CONCAT('Md. ', name) FROM students;
SELECT 'Md. ' || name FROM students;
SELECT SUBSTRING('PostgreSQL' FROM 1 FOR 4);   -- Post
SELECT TRIM('  hi  '), REPLACE('abc', 'b', 'X');

-- Date
SELECT NOW(), CURRENT_DATE, CURRENT_TIMESTAMP;
SELECT NOW() + INTERVAL '7 days';
SELECT EXTRACT(YEAR FROM NOW());
SELECT AGE('2000-01-01');
SELECT TO_CHAR(NOW(), 'DD-MM-YYYY HH24:MI');
SELECT DATE_TRUNC('month', NOW());

-- Number
SELECT ROUND(3.14159, 2), CEIL(4.1), FLOOR(4.9), ABS(-5), POWER(2, 10);

-- Conditional
SELECT name,
       CASE
           WHEN gpa >= 3.75 THEN 'A+'
           WHEN gpa >= 3.5  THEN 'A'
           WHEN gpa >= 3.0  THEN 'B'
           ELSE 'C'
       END AS grade
FROM students;

-- NULL সামলানো
SELECT COALESCE(phone, 'N/A') FROM students;   -- NULL হলে বিকল্প
SELECT NULLIF(age, 0) FROM students;            -- সমান হলে NULL
```

---

## ২০. Joins (Practical)

ধরি আমাদের কাছে `students`, `courses`, `enrollments` আছে।

### INNER JOIN — শুধু মিলে যাওয়া row

```sql
SELECT s.name, c.title, e.grade
FROM enrollments e
INNER JOIN students s ON s.id = e.student_id
INNER JOIN courses  c ON c.id = e.course_id;
```

### LEFT JOIN — বাম table-এর সব, ডানের মিললে

```sql
-- যারা কোনো কোর্সে ভর্তি হয়নি তারাও আসবে
SELECT s.name, c.title
FROM students s
LEFT JOIN enrollments e ON e.student_id = s.id
LEFT JOIN courses c     ON c.id = e.course_id;

-- যারা কোনো কোর্সেই নেই শুধু তাদের খুঁজুন
SELECT s.name
FROM students s
LEFT JOIN enrollments e ON e.student_id = s.id
WHERE e.id IS NULL;
```

### RIGHT / FULL / CROSS JOIN

```sql
SELECT * FROM a RIGHT JOIN b ON a.id = b.a_id;
SELECT * FROM a FULL OUTER JOIN b ON a.id = b.a_id;
SELECT * FROM a CROSS JOIN b;
```

### Self Join (নিজের সাথে join)

```sql
-- employees(id, name, manager_id)
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

### Join + Aggregation

```sql
-- প্রতিটি কোর্সে কতজন ছাত্র
SELECT c.title, COUNT(e.student_id) AS total_students
FROM courses c
LEFT JOIN enrollments e ON e.course_id = c.id
GROUP BY c.id, c.title
ORDER BY total_students DESC;
```

### UNION, INTERSECT, EXCEPT

```sql
SELECT name FROM students
UNION           -- দুটো মিলিয়ে, ডুপ্লিকেট বাদ
SELECT name FROM teachers;

SELECT name FROM students
UNION ALL       -- ডুপ্লিকেট সহ
SELECT name FROM teachers;

SELECT email FROM a INTERSECT SELECT email FROM b;   -- দুটোতেই আছে
SELECT email FROM a EXCEPT    SELECT email FROM b;   -- a-তে আছে, b-তে নেই
```

---

## ২১. Subquery, CTE, Window Function

### Subquery

```sql
-- গড়ের চেয়ে বেশি GPA
SELECT name, gpa FROM students
WHERE gpa > (SELECT AVG(gpa) FROM students);

-- IN সহ
SELECT name FROM students
WHERE id IN (SELECT student_id FROM enrollments WHERE course_id = 1);

-- EXISTS (বড় ডেটায় দ্রুত)
SELECT name FROM students s
WHERE EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.id);
```

### CTE (Common Table Expression)

```sql
WITH top_students AS (
    SELECT id, name, gpa FROM students WHERE gpa >= 3.5
),
course_count AS (
    SELECT student_id, COUNT(*) AS n FROM enrollments GROUP BY student_id
)
SELECT t.name, t.gpa, COALESCE(c.n, 0) AS courses
FROM top_students t
LEFT JOIN course_count c ON c.student_id = t.id;
```

### Recursive CTE (hierarchy/tree)

```sql
WITH RECURSIVE org AS (
    SELECT id, name, manager_id, 1 AS level
    FROM employees WHERE manager_id IS NULL
    UNION ALL
    SELECT e.id, e.name, e.manager_id, o.level + 1
    FROM employees e
    JOIN org o ON e.manager_id = o.id
)
SELECT * FROM org ORDER BY level;
```

### Window Function

Group না করেও প্রতিটি row-এর পাশে গ্রুপ-হিসাব দেখায়।

```sql
-- GPA অনুযায়ী ranking
SELECT name, gpa,
       RANK()       OVER (ORDER BY gpa DESC) AS rank,
       DENSE_RANK() OVER (ORDER BY gpa DESC) AS dense_rank,
       ROW_NUMBER() OVER (ORDER BY gpa DESC) AS row_num
FROM students;

-- প্রতিটি বয়স-গ্রুপের ভেতরে ranking
SELECT name, age, gpa,
       RANK() OVER (PARTITION BY age ORDER BY gpa DESC) AS rank_in_age
FROM students;

-- Running total
SELECT order_date, amount,
       SUM(amount) OVER (ORDER BY order_date) AS running_total
FROM orders;

-- আগের/পরের row
SELECT order_date, amount,
       LAG(amount)  OVER (ORDER BY order_date) AS previous,
       LEAD(amount) OVER (ORDER BY order_date) AS next
FROM orders;
```

---

## ২২. Index তৈরি ও EXPLAIN

### Index তৈরি

```sql
-- সাধারণ
CREATE INDEX idx_students_name ON students(name);

-- Unique index
CREATE UNIQUE INDEX idx_students_email ON students(email);

-- একাধিক column (composite)
CREATE INDEX idx_enroll ON enrollments(student_id, course_id);

-- Partial index (শুধু কিছু row-এর জন্য)
CREATE INDEX idx_active ON students(email) WHERE is_active = true;

-- Expression index
CREATE INDEX idx_lower_email ON students(LOWER(email));

-- GIN index (JSONB-র জন্য)
CREATE INDEX idx_data ON products USING GIN (data);

-- Lock না করে তৈরি (production-এ ভালো)
CREATE INDEX CONCURRENTLY idx_x ON students(age);

-- দেখা ও মোছা
\di
\d students
DROP INDEX idx_students_name;
REINDEX INDEX idx_students_name;
```

### EXPLAIN — Query কীভাবে চলছে দেখা

```sql
EXPLAIN SELECT * FROM students WHERE email = 'rahim@mail.com';

-- বাস্তবে চালিয়ে সময়সহ
EXPLAIN ANALYZE SELECT * FROM students WHERE email = 'rahim@mail.com';

-- আরও বিস্তারিত
EXPLAIN (ANALYZE, BUFFERS, VERBOSE) SELECT ...;
```

### আউটপুট পড়ার কৌশল

| শব্দ | অর্থ |
|---|---|
| `Seq Scan` | পুরো table স্ক্যান (বড় table-এ ধীর) |
| `Index Scan` | Index ব্যবহার হয়েছে (ভালো) |
| `Index Only Scan` | Table না ছুঁয়ে শুধু index থেকে (সবচেয়ে ভালো) |
| `Bitmap Heap Scan` | একাধিক match-এর জন্য |
| `Nested Loop` / `Hash Join` / `Merge Join` | Join-এর পদ্ধতি |
| `cost=0.00..8.27` | আনুমানিক খরচ (শুরু..শেষ) |
| `actual time` | বাস্তব সময় (ms) |
| `rows` | কতগুলো row |

> **টিপ:** `EXPLAIN ANALYZE` সত্যিই query চালায়! `UPDATE/DELETE`-এর ক্ষেত্রে `BEGIN; EXPLAIN ANALYZE ...; ROLLBACK;` ব্যবহার করুন।

---

## ২৩. Transaction (Practical)

```sql
BEGIN;                       -- শুরু

UPDATE accounts SET balance = balance - 1000 WHERE id = 1;
UPDATE accounts SET balance = balance + 1000 WHERE id = 2;

COMMIT;                      -- স্থায়ী করা
-- অথবা
ROLLBACK;                    -- সব বাতিল
```

### Savepoint

```sql
BEGIN;
INSERT INTO students (name, email) VALUES ('A', 'a@mail.com');
SAVEPOINT sp1;
INSERT INTO students (name, email) VALUES ('B', 'b@mail.com');
ROLLBACK TO sp1;             -- শুধু B বাতিল, A থাকবে
COMMIT;
```

### Isolation Level সেট করা

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
-- ...
COMMIT;
```

### Row Lock

```sql
BEGIN;
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;   -- row lock
-- অন্য transaction এখন এই row বদলাতে পারবে না
UPDATE accounts SET balance = balance - 500 WHERE id = 1;
COMMIT;
```

### Transaction-এ ভুল হলে

Transaction-এর ভেতরে কোনো error হলে পুরো transaction "aborted" হয়ে যায়। তখন:
```
ERROR: current transaction is aborted, commands ignored until end of transaction block
```
এ ক্ষেত্রে `ROLLBACK;` দিতে হবে।

> **psql-এ ডিফল্ট:** প্রতিটি আলাদা statement নিজে নিজেই auto-commit হয়। `BEGIN` দিলে তবেই transaction শুরু।

---

## ২৪. View, Function, Trigger

### View

```sql
CREATE VIEW active_students AS
SELECT id, name, email FROM students WHERE is_active = true;

SELECT * FROM active_students;

CREATE OR REPLACE VIEW active_students AS ...;
DROP VIEW active_students;
```

### Materialized View

```sql
CREATE MATERIALIZED VIEW course_stats AS
SELECT c.title, COUNT(e.id) AS total
FROM courses c LEFT JOIN enrollments e ON e.course_id = c.id
GROUP BY c.title;

REFRESH MATERIALIZED VIEW course_stats;
REFRESH MATERIALIZED VIEW CONCURRENTLY course_stats;  -- unique index লাগে
```

### Function (PL/pgSQL)

```sql
CREATE OR REPLACE FUNCTION get_student_count()
RETURNS INTEGER AS $$
BEGIN
    RETURN (SELECT COUNT(*) FROM students);
END;
$$ LANGUAGE plpgsql;

SELECT get_student_count();
```

Parameter সহ:

```sql
CREATE OR REPLACE FUNCTION students_above_gpa(min_gpa NUMERIC)
RETURNS TABLE (name VARCHAR, gpa NUMERIC) AS $$
BEGIN
    RETURN QUERY
    SELECT s.name, s.gpa FROM students s WHERE s.gpa >= min_gpa;
END;
$$ LANGUAGE plpgsql;

SELECT * FROM students_above_gpa(3.5);
```

শর্ত ও লুপ:

```sql
CREATE OR REPLACE FUNCTION grade_of(g NUMERIC) RETURNS TEXT AS $$
BEGIN
    IF g >= 3.75 THEN RETURN 'A+';
    ELSIF g >= 3.5 THEN RETURN 'A';
    ELSE RETURN 'B';
    END IF;
END;
$$ LANGUAGE plpgsql;
```

### Stored Procedure (`CALL` দিয়ে চলে)

```sql
CREATE PROCEDURE transfer(from_id INT, to_id INT, amt NUMERIC)
LANGUAGE plpgsql AS $$
BEGIN
    UPDATE accounts SET balance = balance - amt WHERE id = from_id;
    UPDATE accounts SET balance = balance + amt WHERE id = to_id;
    COMMIT;
END;
$$;

CALL transfer(1, 2, 500);
```

### Trigger

উদাহরণ: প্রতি update-এ `updated_at` স্বয়ংক্রিয়ভাবে আপডেট।

```sql
-- ১. Trigger function
CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- ২. Table-এ column
ALTER TABLE students ADD COLUMN updated_at TIMESTAMPTZ DEFAULT NOW();

-- ৩. Trigger
CREATE TRIGGER trg_students_updated
BEFORE UPDATE ON students
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();

-- দেখা ও মোছা
\d students
DROP TRIGGER trg_students_updated ON students;
```

> `NEW` = নতুন row, `OLD` = পুরনো row।

---

## ২৫. JSON/JSONB

`JSONB` বাইনারি ফরম্যাটে রাখে, দ্রুত ও index-যোগ্য। বেশিরভাগ ক্ষেত্রে `JSONB` ব্যবহার করুন।

```sql
CREATE TABLE products (
    id    SERIAL PRIMARY KEY,
    name  TEXT,
    data  JSONB
);

INSERT INTO products (name, data) VALUES
('Phone',  '{"brand": "Samsung", "price": 25000, "tags": ["5G", "android"], "specs": {"ram": 8}}'),
('Laptop', '{"brand": "Dell",    "price": 60000, "tags": ["work"],          "specs": {"ram": 16}}');
```

### Query Operator

| Operator | কাজ | ফলাফল |
|---|---|---|
| `->` | key দিয়ে মান (JSON হিসেবে) | `"Samsung"` |
| `->>` | key দিয়ে মান (text হিসেবে) | `Samsung` |
| `#>` | গভীর path (JSON) | — |
| `#>>` | গভীর path (text) | — |
| `@>` | ডানের JSON বামে আছে কিনা | boolean |
| `?` | key আছে কিনা | boolean |

```sql
SELECT data->>'brand' AS brand FROM products;
SELECT data->'specs'->>'ram' AS ram FROM products;
SELECT data #>> '{specs,ram}' FROM products;

-- Filter
SELECT * FROM products WHERE data->>'brand' = 'Dell';
SELECT * FROM products WHERE (data->>'price')::INT > 30000;
SELECT * FROM products WHERE data @> '{"brand": "Samsung"}';
SELECT * FROM products WHERE data ? 'tags';
SELECT * FROM products WHERE data->'tags' ? '5G';

-- Update
UPDATE products SET data = jsonb_set(data, '{price}', '27000') WHERE id = 1;
UPDATE products SET data = data || '{"stock": 50}' WHERE id = 1;   -- যোগ
UPDATE products SET data = data - 'stock' WHERE id = 1;            -- key বাদ

-- Array প্রসারিত
SELECT name, jsonb_array_elements_text(data->'tags') FROM products;

-- Index
CREATE INDEX idx_products_data ON products USING GIN (data);
```

---

## ২৬. Backup ও Restore

### pg_dump — একটি database-এর backup

```bash
# Plain SQL ফাইল
pg_dump -U postgres -d school_db > school_backup.sql

# Custom format (সংকুচিত, নমনীয় — সুপারিশকৃত)
pg_dump -U postgres -F c -d school_db -f school_backup.dump

# শুধু structure (ডেটা ছাড়া)
pg_dump -U postgres -s -d school_db > schema_only.sql

# শুধু ডেটা
pg_dump -U postgres -a -d school_db > data_only.sql

# নির্দিষ্ট table
pg_dump -U postgres -t students -d school_db > students.sql

# Remote server থেকে
pg_dump -h 192.168.1.10 -U myuser -d school_db -F c -f backup.dump
```

### Restore

```bash
# Plain SQL ফাইল থেকে
psql -U postgres -d school_db -f school_backup.sql

# Custom format থেকে
pg_restore -U postgres -d school_db school_backup.dump

# আগে database বানিয়ে, তারপর restore
createdb -U postgres school_db_new
pg_restore -U postgres -d school_db_new school_backup.dump

# Restore-এর সময় পুরনো object মুছে
pg_restore -U postgres -d school_db --clean --if-exists school_backup.dump

# সমান্তরালে দ্রুত restore
pg_restore -U postgres -d school_db -j 4 school_backup.dump
```

### সব database-এর backup

```bash
pg_dumpall -U postgres > all_databases.sql
```

### স্বয়ংক্রিয় backup (cron)

```bash
crontab -e
# প্রতিদিন রাত ২টায়
0 2 * * * pg_dump -U postgres -F c school_db -f /backups/school_$(date +\%F).dump
```

> **Backup-এর সোনালি নিয়ম:** Backup নেওয়াই যথেষ্ট নয়, **নিয়মিত restore করে পরীক্ষা করুন** যে সেটি কাজ করছে।

### উন্নত: PITR (Point-in-Time Recovery)
WAL archiving ও `pg_basebackup` ব্যবহার করে নির্দিষ্ট সময়ের অবস্থায় ফেরা যায়। বড় production সিস্টেমে এটি দরকার।

---

## ২৭. Import/Export (CSV)

### COPY (Server-side — ফাইল server-এ থাকতে হবে, superuser লাগে)

```sql
-- Export
COPY students TO '/tmp/students.csv' WITH (FORMAT csv, HEADER true);

-- Import
COPY students (name, email, age) FROM '/tmp/students.csv' WITH (FORMAT csv, HEADER true);
```

### `\copy` (Client-side — **সুপারিশকৃত**, নিজের কম্পিউটারের ফাইল)

```sql
\copy students TO 'students.csv' WITH (FORMAT csv, HEADER true)
\copy students (name, email, age) FROM 'students.csv' WITH (FORMAT csv, HEADER true)

-- Query-র ফলাফল export
\copy (SELECT name, gpa FROM students WHERE gpa > 3.5) TO 'top.csv' CSV HEADER
```

### Terminal থেকে সরাসরি

```bash
psql -U postgres -d school_db -c "\copy students TO 'out.csv' CSV HEADER"
```

> **`COPY` বনাম `\copy`:** `COPY` চলে server-এ (permission সমস্যা হয়), `\copy` চলে আপনার মেশিনে। সাধারণত `\copy` সহজ।

---

## ২৮. Performance ও Maintenance

### VACUUM ও ANALYZE

```sql
VACUUM students;              -- মৃত row পরিষ্কার
VACUUM FULL students;         -- পুরোপুরি compact (table lock করে!)
VACUUM (VERBOSE, ANALYZE) students;
ANALYZE students;             -- statistics আপডেট (query planner-এর জন্য)
```

> **Autovacuum** ডিফল্টে চালু থাকে এবং বেশিরভাগ সময় নিজেই কাজ করে। বন্ধ করবেন না।

### Database/Table-এর আকার

```sql
SELECT pg_size_pretty(pg_database_size('school_db'));
SELECT pg_size_pretty(pg_total_relation_size('students'));  -- index সহ
SELECT pg_size_pretty(pg_relation_size('students'));        -- শুধু table

-- সব table-এর আকার
SELECT relname, pg_size_pretty(pg_total_relation_size(relid))
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC;
```

### চলমান query দেখা ও বন্ধ করা

```sql
-- কী কী চলছে
SELECT pid, usename, state, query_start, query
FROM pg_stat_activity
WHERE state <> 'idle';

-- ভদ্রভাবে query বাতিল
SELECT pg_cancel_backend(12345);

-- জোর করে connection বন্ধ
SELECT pg_terminate_backend(12345);
```

### Lock সমস্যা খোঁজা

```sql
SELECT pid, wait_event_type, wait_event, state, query
FROM pg_stat_activity
WHERE wait_event_type = 'Lock';
```

### কম ব্যবহৃত Index খোঁজা

```sql
SELECT relname, indexrelname, idx_scan
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC;
```

### Configuration

```sql
SHOW all;
SHOW shared_buffers;
SHOW max_connections;
SHOW config_file;           -- postgresql.conf কোথায়
SHOW data_directory;
```

গুরুত্বপূর্ণ setting (`postgresql.conf`):

| Setting | কাজ | সাধারণ নির্দেশনা |
|---|---|---|
| `shared_buffers` | Cache-এর মেমোরি | RAM-এর ~25% |
| `work_mem` | Sort/hash-এর মেমোরি (প্রতি অপারেশনে) | 4–64MB |
| `maintenance_work_mem` | VACUUM, index তৈরিতে | 256MB–1GB |
| `effective_cache_size` | Planner-কে OS cache সম্পর্কে ধারণা | RAM-এর ~50–75% |
| `max_connections` | সর্বোচ্চ connection | ডিফল্ট 100 |
| `listen_addresses` | কোন IP-তে শুনবে | `localhost` বা `*` |

Config বদলে reload:
```sql
SELECT pg_reload_conf();
```
```bash
sudo systemctl reload postgresql
```

> **Connection Pooling:** অনেক connection লাগলে **PgBouncer** ব্যবহার করুন।

### Config ফাইলের অবস্থান (Ubuntu)

```
/etc/postgresql/16/main/postgresql.conf
/etc/postgresql/16/main/pg_hba.conf
/var/log/postgresql/
```

---

## ২৯. Troubleshooting

| সমস্যা | সম্ভাব্য কারণ ও সমাধান |
|---|---|
| `psql: command not found` | PostgreSQL install হয়নি বা PATH-এ নেই |
| `could not connect to server` | Server চালু নেই → `sudo systemctl start postgresql` |
| `FATAL: password authentication failed` | ভুল password; `ALTER ROLE ... PASSWORD` দিয়ে রিসেট |
| `FATAL: role "xxx" does not exist` | User তৈরি করুন: `CREATE ROLE` |
| `FATAL: database "xxx" does not exist` | `createdb` দিয়ে বানান, বা সঠিক নাম দিন |
| `Peer authentication failed` | `sudo -u postgres psql` ব্যবহার করুন, বা `-h localhost` দিন |
| `permission denied for table` | `GRANT` দিন |
| `relation "xxx" does not exist` | Table-এর নাম/schema ভুল, বা বড় হাতের অক্ষরের সমস্যা |
| `duplicate key value violates unique constraint` | ডুপ্লিকেট মান; `ON CONFLICT` ব্যবহার করুন |
| `violates foreign key constraint` | Parent row নেই বা child row আছে |
| `column "x" must appear in GROUP BY` | `SELECT`-এর সব non-aggregate column `GROUP BY`-তে দিন |
| `too many connections` | Connection leak, বা PgBouncer/`max_connections` বাড়ান |
| Remote থেকে connect হচ্ছে না | `listen_addresses`, `pg_hba.conf`, firewall (port 5432) দেখুন |

### Password ভুলে গেলে (postgres user)

```bash
sudo -u postgres psql
```
```sql
ALTER USER postgres WITH PASSWORD 'new_strong_password';
```

### Remote Connection চালু করার ধাপ

1. `postgresql.conf`-এ: `listen_addresses = '*'`
2. `pg_hba.conf`-এ যোগ: `host all all 0.0.0.0/0 scram-sha-256` (নির্দিষ্ট IP দেওয়া ভালো)
3. `sudo systemctl restart postgresql`
4. Firewall: `sudo ufw allow 5432/tcp`

### Case Sensitivity সতর্কতা

```sql
CREATE TABLE "Users" (...);     -- Quoted → case-sensitive
SELECT * FROM Users;            -- ❌ ভুল (users খোঁজে)
SELECT * FROM "Users";          -- ✅ ঠিক
```
> **পরামর্শ:** সবসময় ছোট হাতের `snake_case` নাম ব্যবহার করুন (`user_profiles`), double-quote এড়িয়ে চলুন।

---

## ৩০. Cheat Sheet

### Terminal

```bash
sudo -u postgres psql                  # superuser হিসেবে ঢোকা
psql -U user -d db -h host -p 5432     # connect
psql -c "SQL"                          # একটি query
psql -f file.sql                       # ফাইল চালানো
createdb name / dropdb name            # DB তৈরি/মোছা
pg_dump -F c db -f out.dump            # backup
pg_restore -d db out.dump              # restore
```

### psql

```
\l  \c db  \dt  \d table  \dn  \du  \di  \dv  \df
\x  \timing  \e  \i file  \o file  \q  \?  \h
```

### SQL

```sql
-- DDL
CREATE TABLE t (id SERIAL PRIMARY KEY, name TEXT NOT NULL);
ALTER TABLE t ADD COLUMN c INT;
DROP TABLE t;

-- DML
INSERT INTO t (name) VALUES ('x') RETURNING id;
UPDATE t SET name = 'y' WHERE id = 1;
DELETE FROM t WHERE id = 1;

-- DQL
SELECT a, COUNT(*) FROM t WHERE x > 1 GROUP BY a HAVING COUNT(*) > 2 ORDER BY a LIMIT 10;
SELECT * FROM a JOIN b ON a.id = b.a_id;

-- TCL
BEGIN; ... COMMIT;  -- বা ROLLBACK;

-- অন্যান্য
CREATE INDEX idx ON t(col);
EXPLAIN ANALYZE SELECT ...;
VACUUM ANALYZE t;
```

### Data Type দ্রুত নির্বাচন

| প্রয়োজন | ব্যবহার করুন |
|---|---|
| Primary key | `INT GENERATED ALWAYS AS IDENTITY` বা `UUID` |
| নাম, বর্ণনা | `TEXT` |
| টাকা | `NUMERIC(12,2)` |
| সংখ্যা | `INTEGER` / `BIGINT` |
| হ্যাঁ/না | `BOOLEAN` |
| সময় | `TIMESTAMPTZ` |
| নমনীয় ডেটা | `JSONB` |

---

## ৩১. Practice Project

**ছোট লাইব্রেরি ম্যানেজমেন্ট সিস্টেম** বানিয়ে শিখুন। পুরোটা কপি করে `psql`-এ পেস্ট করুন।

### ধাপ ১: Database

```sql
CREATE DATABASE library_db;
\c library_db
```

### ধাপ ২: Table

```sql
CREATE TABLE authors (
    id    INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name  TEXT NOT NULL,
    country TEXT
);

CREATE TABLE books (
    id          INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title       TEXT NOT NULL,
    author_id   INT NOT NULL REFERENCES authors(id),
    price       NUMERIC(8,2) CHECK (price >= 0),
    published   DATE,
    available   BOOLEAN DEFAULT true
);

CREATE TABLE members (
    id        INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name      TEXT NOT NULL,
    email     TEXT UNIQUE NOT NULL,
    joined_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE loans (
    id          INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    book_id     INT NOT NULL REFERENCES books(id),
    member_id   INT NOT NULL REFERENCES members(id),
    loaned_on   DATE DEFAULT CURRENT_DATE,
    returned_on DATE
);

CREATE INDEX idx_books_author ON books(author_id);
CREATE INDEX idx_loans_book   ON loans(book_id);
CREATE INDEX idx_loans_member ON loans(member_id);
```

### ধাপ ৩: ডেটা

```sql
INSERT INTO authors (name, country) VALUES
    ('Humayun Ahmed', 'Bangladesh'),
    ('Rabindranath Tagore', 'India'),
    ('Jibanananda Das', 'Bangladesh');

INSERT INTO books (title, author_id, price, published) VALUES
    ('Himu',          1, 250.00, '1993-01-01'),
    ('Gitanjali',     2, 300.00, '1910-01-01'),
    ('Banalata Sen',  3, 200.00, '1942-01-01'),
    ('Misir Ali',     1, 280.00, '1991-01-01');

INSERT INTO members (name, email) VALUES
    ('Rahim', 'rahim@mail.com'),
    ('Sumi',  'sumi@mail.com');

INSERT INTO loans (book_id, member_id) VALUES (1, 1), (2, 1), (3, 2);
```

### ধাপ ৪: অনুশীলনের প্রশ্ন

```sql
-- ১. সব বই লেখকের নামসহ
SELECT b.title, a.name AS author, b.price
FROM books b JOIN authors a ON a.id = b.author_id;

-- ২. প্রতিটি লেখকের কয়টি বই
SELECT a.name, COUNT(b.id) AS total_books
FROM authors a LEFT JOIN books b ON b.author_id = a.id
GROUP BY a.id, a.name;

-- ৩. কোন সদস্য কোন বই ধার নিয়েছে
SELECT m.name AS member, b.title, l.loaned_on
FROM loans l
JOIN members m ON m.id = l.member_id
JOIN books   b ON b.id = l.book_id;

-- ৪. যারা এখনও বই ফেরত দেয়নি
SELECT m.name, b.title
FROM loans l
JOIN members m ON m.id = l.member_id
JOIN books b   ON b.id = l.book_id
WHERE l.returned_on IS NULL;

-- ৫. সবচেয়ে দামি বই
SELECT title, price FROM books ORDER BY price DESC LIMIT 1;

-- ৬. কোনো বই ধার নেয়নি এমন সদস্য
SELECT m.name FROM members m
LEFT JOIN loans l ON l.member_id = m.id
WHERE l.id IS NULL;

-- ৭. Window function: লেখকভিত্তিক দাম অনুযায়ী ranking
SELECT a.name, b.title, b.price,
       RANK() OVER (PARTITION BY a.id ORDER BY b.price DESC) AS price_rank
FROM books b JOIN authors a ON a.id = b.author_id;
```

### ধাপ ৫: নিজে চেষ্টা করুন (Challenge)

1. একটি বই ফেরত দেওয়ার transaction লিখুন (`returned_on` আপডেট + `available = true`)
2. একটি **view** বানান যা শুধু available বইগুলো দেখায়
3. একটি **trigger** লিখুন যা বই ধার নিলে `available = false` করে দেয়
4. `EXPLAIN ANALYZE` দিয়ে `loans` table-এর query পরীক্ষা করুন
5. `pg_dump` দিয়ে `library_db`-এর backup নিন এবং অন্য নামে restore করুন

---

## শেষ কথা: শেখার পথ

```
১. SQL basics (CRUD, WHERE, ORDER BY)        ← শুরু এখানে
২. Joins ও GROUP BY
৩. Table design ও Normalization
৪. Index ও EXPLAIN
৫. Transaction ও Constraint
৬. CTE, Window Function, JSONB
৭. Function, Trigger, View
৮. Backup, Security, Performance tuning
৯. Replication, Partitioning (advanced)
```

### দরকারী রিসোর্স

- অফিশিয়াল ডকুমেন্টেশন: <https://www.postgresql.org/docs/>
- ইন্টারেক্টিভ প্র্যাকটিস: <https://pgexercises.com/>
- GUI টুল: **pgAdmin**, **DBeaver**, **DataGrip**
- Query বিশ্লেষণ: <https://explain.dalibo.com/>

> **শেখার সবচেয়ে ভালো উপায়:** পড়ার চেয়ে বেশি **নিজে হাতে `psql`-এ লিখুন, ভুল করুন, ঠিক করুন।** 🚀

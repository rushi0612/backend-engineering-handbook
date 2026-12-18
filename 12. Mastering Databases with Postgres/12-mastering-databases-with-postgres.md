# 12. Mastering Databases with Postgres

> **Source video:** [Mastering Databases with Postgres](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=26s)  
> **Topics:** Database fundamentals, PostgreSQL, data types, migrations, relational design, joins, pagination, indexes, triggers, and SQL injection prevention.

## Table of Contents

1. [Databases and Persistence](#1-databases-and-persistence)
2. [Why a DBMS instead of text files?](#2-why-a-dbms-instead-of-text-files)
3. [Relational vs. NoSQL databases](#3-relational-vs-nosql-databases)
4. [Why PostgreSQL?](#4-why-postgresql)
5. [PostgreSQL data types](#5-postgresql-data-types)
6. [Migrations, seeding, and naming](#6-migrations-seeding-and-naming)
7. [Project management database design](#7-project-management-database-design)
8. [Relationships and constraints](#8-relationships-and-constraints)
9. [JOINs](#9-joins)
10. [Pagination](#10-pagination)
11. [Indexing and query performance](#11-indexing-and-query-performance)
12. [Functions and triggers](#12-functions-and-triggers)
13. [Parameterized queries and SQL injection](#13-parameterized-queries-and-sql-injection)
14. [Practical SQL reference](#14-practical-sql-reference)
15. [Technical clarifications](#15-technical-clarifications)
16. [Interview questions](#16-interview-questions)
17. [Quick revision](#17-quick-revision)
18. [Learning checklist](#18-learning-checklist)
19. [References](#19-references)

---

# 1. Databases and Persistence

**Video: 00:00–09:54**

## 1.1 What is persistence?

Persistence means keeping information stored so it remains available after an application closes, a process stops, or a computer restarts.

Example: A user creates a task named `Learn PostgreSQL`. They close the to-do application and open it the next day. If the task is still there, the application has persisted the data.

Without persistence, data stored only in a running program's memory may disappear when the program exits.

## 1.2 What is a database?

A database is an organized system for storing and managing information. Common operations are called CRUD:

| Operation | Meaning | Example |
|---|---|---|
| Create | Add data | Create a user |
| Read | Retrieve data | Get a user's profile |
| Update | Modify data | Change an email |
| Delete | Remove data | Delete a task |

A broad definition can include files and browser storage. Professional backend applications generally use a DBMS to manage data reliably and efficiently.

## 1.3 RAM vs. disk storage

| Feature | RAM (primary memory) | HDD / SSD (secondary storage) |
|---|---|---|
| Speed | Very fast | Generally slower than RAM |
| Cost per GB | More expensive | Generally cheaper |
| Capacity | Usually more limited | Usually much larger |
| Volatility | Volatile; contents are lost when power is off | Non-volatile; data remains stored |
| Common use | Running programs, temporary data, caches | Files and persistent database data |

**Analogy:** RAM is like a desk where current work is easy to access. Disk storage is like a filing cabinet that can hold much more information for long-term use.

Databases may use RAM to cache frequently accessed data while keeping durable data on disk.

---

# 2. Why a DBMS instead of text files?

**Video: 12:32–18:29**

A plain text file can store data, but it becomes difficult to manage as an application grows.

## 2.1 Parsing overhead

Suppose users are stored like this:

```text
1,Rushi,rushi@example.com
2,Amit,amit@example.com
3,Neha,neha@example.com
```

Application code must open the file, read it, split lines and fields, convert values, find records, and handle malformed data. This becomes complicated for large or nested datasets.

## 2.2 Lack of enforced structure

A plain text file does not automatically enforce rules such as:

- An email must be present.
- An age must be an integer.
- A task must reference an existing project.
- A priority must be between 1 and 5.
- Two users must not share the same unique email.

A DBMS can enforce these rules through data types and constraints.

## 2.3 Concurrency conflicts

Imagine two users update the same file at nearly the same time:

1. User A reads the current file.
2. User B reads the same version.
3. User A changes a record and saves.
4. User B changes another record using the older copy and saves.
5. User B's save may overwrite User A's changes.

This is a lost-update style problem. Database systems provide transaction and concurrency-control mechanisms to coordinate simultaneous operations.

## 2.4 What does a DBMS do?

A **Database Management System (DBMS)** is software that manages a database.

Responsibilities include:

- Storing and retrieving data.
- Organizing data structures.
- Processing queries.
- Managing concurrent access.
- Enforcing constraints and data integrity.
- Controlling access and permissions.
- Supporting transactions and recovery.

Examples: PostgreSQL, MySQL, Microsoft SQL Server, and SQLite.

---

# 3. Relational vs. NoSQL databases

| Feature | Relational database (RDBMS) | Non-relational database (NoSQL) |
|---|---|---|
| Data model | Tables, rows, columns | Documents, key-value, graph, wide-column, etc. |
| Relationships | Commonly primary and foreign keys | Depends on the database model |
| Schema | Usually explicitly defined and enforced | Often more flexible, depending on the database |
| Integrity | Database constraints are commonly used | Depends on database features and application design |
| Examples | PostgreSQL, MySQL, SQL Server | MongoDB, DynamoDB |

## 3.1 Relational example

**users**

| id | name | email |
|---:|---|---|
| 1 | Rushi | rushi@example.com |
| 2 | Amit | amit@example.com |

**projects**

| id | name | owner_id |
|---:|---|---:|
| 101 | AgencyFlow | 1 |
| 102 | Portfolio Website | 2 |

`owner_id` refers to a user. This creates a relationship between the tables.

## 3.2 Document example

A document database may store JSON-like records:

```json
{
  "id": "user_101",
  "name": "Rushi",
  "email": "rushi@example.com",
  "preferences": {
    "theme": "dark",
    "notifications": true
  }
}
```

## 3.3 When should you choose each?

Relational databases are a strong choice when data has clear relationships, transactions matter, joins are useful, and database constraints are important.

NoSQL databases can be useful when the data model fits a document, key-value, graph, or wide-column structure, or when particular scaling and access-pattern requirements favour that database.

Do not choose a database only because it is labelled SQL or NoSQL. Consider data shape, query patterns, consistency, operations, and team experience.

---

# 4. Why PostgreSQL?

**Video: 18:29–31:04**

PostgreSQL (Postgres) is an open-source relational database management system.

Reasons highlighted in the video:

1. **Open source:** Can be self-hosted or used through managed cloud services.
2. **SQL support:** Supports standard SQL concepts alongside PostgreSQL-specific features.
3. **Extensibility:** Offers extensions and advanced database capabilities.
4. **JSON/JSONB:** Can store and query semi-structured JSON without requiring a separate document database for every use case.
5. **Reliability:** Provides transactions, constraints, and recovery features used in production systems.

## 4.1 Why JSONB matters

A relational table can keep core fields structured while storing selected flexible attributes in JSONB:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    preferences JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

This is useful when most fields are structured but some attributes are flexible.

---

# 5. PostgreSQL data types

**Video: 33:15–53:23**

Data types define what kind of values a column can store.

## 5.1 Integer types

| Type | Storage | Typical use |
|---|---:|---|
| `smallint` | 2 bytes | Small whole numbers |
| `integer` / `int` | 4 bytes | General whole numbers |
| `bigint` | 8 bytes | Large whole numbers |

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    stock_quantity INTEGER NOT NULL DEFAULT 0
);
```

### `serial` and `bigserial`

- `smallserial`: sequence-backed small integer.
- `serial`: sequence-backed integer.
- `bigserial`: sequence-backed bigint.

Example:

```sql
CREATE TABLE tasks (
    id BIGSERIAL PRIMARY KEY,
    title TEXT NOT NULL
);
```

PostgreSQL also supports standard identity columns:

```sql
CREATE TABLE tasks (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title TEXT NOT NULL
);
```

Choose an integer size based on expected scale. `bigserial` is not automatically required for every table.

## 5.2 Exact numeric vs. floating-point

### `numeric` / `decimal`

Use exact numeric types where decimal precision matters, such as prices:

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    total_amount NUMERIC(10, 2) NOT NULL
);
```

`NUMERIC(10, 2)` allows up to 10 total digits, with 2 after the decimal point.

### `real` and `double precision`

Floating-point types are useful for scientific measurements and calculations where approximate representation is acceptable:

```sql
CREATE TABLE measurements (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    temperature DOUBLE PRECISION NOT NULL
);
```

**Rule:** Avoid floating-point types for financial amounts when exact decimal arithmetic is required.

## 5.3 String types

| Type | Meaning |
|---|---|
| `char(n)` | Fixed-width character type |
| `varchar(n)` | Variable-width string with a maximum length |
| `text` | Variable-width text without a declared length limit |

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    country_code CHAR(2),
    name VARCHAR(100) NOT NULL,
    description TEXT
);
```

In PostgreSQL, `text` and `varchar` have no meaningful general performance difference for ordinary use. Use `varchar(n)` when the maximum length is a meaningful database rule; otherwise `text` is often straightforward.

## 5.4 Boolean

Stores `TRUE`, `FALSE`, or `NULL` if nulls are allowed.

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    is_active BOOLEAN NOT NULL DEFAULT TRUE
);
```

## 5.5 Date and time

| Type | Meaning |
|---|---|
| `date` | Calendar date |
| `time` | Time of day |
| `timestamp` | Date and time without time-zone handling |
| `timestamptz` | Time-zone-aware timestamp semantics |
| `interval` | Duration or span of time |

```sql
CREATE TABLE events (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    event_date DATE NOT NULL,
    starts_at TIMESTAMPTZ NOT NULL,
    duration INTERVAL
);
```

**Important:** `timestamptz` does not preserve the original time-zone name supplied by the client. It stores an instant and displays it according to the session time zone.

## 5.6 UUID

UUID means Universally Unique Identifier. PostgreSQL has a native `uuid` type.

```sql
CREATE TABLE accounts (
    id UUID PRIMARY KEY,
    email TEXT NOT NULL UNIQUE
);
```

UUIDs can be useful when identifiers are generated across systems or should not be simple sequential numbers. A UUID is not an authorization or security control.

## 5.7 JSON vs. JSONB

| Feature | `json` | `jsonb` |
|---|---|---|
| Storage | Stores input JSON text | Stores a decomposed binary representation |
| Input work | Less conversion work | More processing during input |
| Querying | Processes stored JSON representation | Generally efficient for repeated querying |
| Indexing | More limited | Supports useful indexes, including GIN |
| Formatting | Preserves input text details | Does not preserve whitespace, key order, or duplicate keys in the same way |

```sql
CREATE TABLE user_settings (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    settings JSONB NOT NULL DEFAULT '{}'::jsonb
);

INSERT INTO user_settings (settings)
VALUES ('{"theme": "dark", "notifications": true}');

SELECT settings ->> 'theme' AS theme
FROM user_settings;
```

Use JSONB when you need to query and index JSON data frequently. Use JSON when preserving the original JSON text representation matters.

## 5.8 Arrays

PostgreSQL supports arrays of many data types:

```sql
CREATE TABLE articles (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title TEXT NOT NULL,
    tags TEXT[] NOT NULL DEFAULT '{}'
);

INSERT INTO articles (title, tags)
VALUES ('PostgreSQL Basics', ARRAY['database', 'backend', 'sql']);
```

Arrays are useful for some simple multi-value fields. If each item needs independent relationships, constraints, or frequent querying, a separate related table may be better.

---

# 6. Migrations, seeding, and naming

**Video: 54:19–1:18:21**

## 6.1 What is a migration?

A migration is a version-controlled database schema change.

Examples include creating tables, adding columns, changing constraints, and creating indexes.

Example structure:

```text
database/
└── migrations/
    ├── 001_create_users.sql
    ├── 002_create_projects.sql
    └── 003_create_tasks.sql
```

Migration tools record which changes have been applied and execute new migrations in order. Tools mentioned in this topic include `dbmate` and `go-migrate`.

## 6.2 Up and down migrations

- **Up:** Applies a schema change.
- **Down:** Attempts to reverse a previous schema change.

Example up:

```sql
CREATE TABLE projects (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL
);
```

Example down:

```sql
DROP TABLE projects;
```

A down migration that drops a table can destroy data. Test rollbacks and plan production changes carefully.

## 6.3 Data seeding

Seeding inserts initial or sample data, commonly for development and testing.

```sql
INSERT INTO users (name, email)
VALUES
    ('Rushi', 'rushi@example.com'),
    ('Amit', 'amit@example.com');
```

Seeding helps test API endpoints, create demo records, and reproduce application scenarios. Keep test data separate from production data; never put real credentials or secrets in public seed files.

## 6.4 Naming conventions

The video recommends:

- Plural table names: `users`, `projects`, `tasks`.
- Lowercase identifiers.
- `snake_case` columns: `created_at`, `owner_id`.

PostgreSQL folds unquoted identifiers to lowercase. Avoid unnecessary quoted mixed-case names because they must be quoted consistently.

---

# 7. Project management database design

**Video: 1:18:21–1:39:18**

The video uses a project-management application to demonstrate a relational schema:

1. `users`
2. `user_profiles`
3. `projects`
4. `tasks`
5. `project_members`

## 7.1 Users

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Stores core account information.

## 7.2 User profiles

```sql
CREATE TABLE user_profiles (
    user_id BIGINT PRIMARY KEY
        REFERENCES users(id)
        ON DELETE CASCADE,
    bio TEXT,
    avatar_url TEXT
);
```

`user_id` is both the primary key and a foreign key. This creates a one-to-one relationship: a profile belongs to one user.

## 7.3 Projects

```sql
CREATE TABLE projects (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    owner_id BIGINT NOT NULL
        REFERENCES users(id)
        ON DELETE RESTRICT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The `owner_id` foreign key refers to an existing user. `ON DELETE RESTRICT` prevents deleting a referenced user while projects still depend on that user.

## 7.4 Tasks

```sql
CREATE TABLE tasks (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    project_id BIGINT NOT NULL
        REFERENCES projects(id)
        ON DELETE CASCADE,
    title TEXT NOT NULL,
    priority INTEGER NOT NULL DEFAULT 1
        CHECK (priority BETWEEN 1 AND 5),
    is_completed BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

A project can contain many tasks. The `CHECK` constraint restricts priority to 1–5.

## 7.5 Project members

```sql
CREATE TABLE project_members (
    project_id BIGINT NOT NULL
        REFERENCES projects(id)
        ON DELETE CASCADE,
    user_id BIGINT NOT NULL
        REFERENCES users(id)
        ON DELETE CASCADE,
    joined_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (project_id, user_id)
);
```

This table represents many-to-many membership. The composite primary key prevents the same user from being added to the same project more than once.

---

# 8. Relationships and constraints

## 8.1 Primary key

A primary key uniquely identifies each row. It enforces uniqueness and non-nullability.

```sql
id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY
```

## 8.2 Foreign key

A foreign key points to a candidate key—commonly a primary key—in another table.

```sql
owner_id BIGINT REFERENCES users(id)
```

It prevents a row from referring to a parent record that does not exist, subject to the constraint rules.

## 8.3 Common constraints

| Constraint | Purpose | Example |
|---|---|---|
| `NOT NULL` | Requires a value | `name TEXT NOT NULL` |
| `UNIQUE` | Prevents duplicate values | `email TEXT UNIQUE` |
| `CHECK` | Enforces a condition | `CHECK (priority BETWEEN 1 AND 5)` |
| `DEFAULT` | Supplies a default | `created_at DEFAULT NOW()` |
| `PRIMARY KEY` | Uniquely identifies a row | `id PRIMARY KEY` |
| `FOREIGN KEY` | Enforces a reference | `REFERENCES users(id)` |

## 8.4 Custom enum types

PostgreSQL supports enums with a predefined set of allowed values:

```sql
CREATE TYPE project_status AS ENUM (
    'active',
    'completed',
    'archived'
);

CREATE TABLE project_statuses_demo (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    status project_status NOT NULL DEFAULT 'active'
);
```

An enum rejects values outside its allowed set. Enums work well for relatively stable sets of values. If values must be changed frequently or managed dynamically, a lookup table may be more flexible.

## 8.5 Relationship types

### One-to-one (1:1)

Example: one user has one profile.

```text
users  1 -------- 1  user_profiles
```

The profile table uses `user_id` as its primary key and foreign key.

### One-to-many (1:N)

Example: one project has many tasks.

```text
projects  1 -------- many  tasks
```

The foreign key is stored on the many side: `tasks.project_id`.

### Many-to-many (N:M)

Example: many users can join many projects.

```text
users  1 ---- many  project_members  many ---- 1  projects
```

A junction table stores both foreign keys.

## 8.6 ON DELETE actions

| Action | Behaviour | Example |
|---|---|---|
| `RESTRICT` | Prevents deletion while dependent references exist | Do not delete a user who owns projects |
| `CASCADE` | Deletes dependent rows automatically | Delete a project's tasks when the project is deleted |
| `SET NULL` | Sets the child foreign key to NULL | Keep a task but clear its optional assignee |

Example:

```sql
assignee_id BIGINT
    REFERENCES users(id)
    ON DELETE SET NULL
```

`SET NULL` requires the foreign-key column to allow null values. Choose delete behaviour according to business rules. Cascading deletes can remove many dependent records, so use them deliberately.

---

# 9. JOINs

**Video: 1:40:24–1:59:52**

A JOIN combines rows from related tables using a matching condition.

## 9.1 LEFT JOIN

A `LEFT JOIN` returns every row from the left table and matching rows from the right table. When no right-side match exists, right-side columns are `NULL`.

Example: return every user, even if they do not have a profile.

```sql
SELECT
    users.id,
    users.name,
    user_profiles.bio,
    user_profiles.avatar_url
FROM users
LEFT JOIN user_profiles
    ON user_profiles.user_id = users.id;
```

## 9.2 INNER JOIN

An `INNER JOIN` returns only rows with a match on both sides.

```sql
SELECT
    projects.name AS project_name,
    users.name AS owner_name
FROM projects
INNER JOIN users
    ON projects.owner_id = users.id;
```

## 9.3 Other JOIN types

- `LEFT JOIN`: Keep every row from the left side.
- `RIGHT JOIN`: Keep every row from the right side.
- `FULL OUTER JOIN`: Keep rows from both sides, matching where possible.
- `CROSS JOIN`: Produce combinations of rows from both sides.

---

# 10. Pagination

**Video: 2:00:13–2:31:13**

Pagination divides a large result set into smaller pages. Rather than returning thousands of records in one API response, the backend returns a manageable subset.

## 10.1 LIMIT and OFFSET

- `LIMIT`: Maximum number of rows to return.
- `OFFSET`: Number of rows to skip.

First page:

```sql
SELECT id, title
FROM tasks
ORDER BY id
LIMIT 10 OFFSET 0;
```

Second page:

```sql
SELECT id, title
FROM tasks
ORDER BY id
LIMIT 10 OFFSET 10;
```

Third page:

```sql
SELECT id, title
FROM tasks
ORDER BY id
LIMIT 10 OFFSET 20;
```

## 10.2 Pagination formula

For page-based pagination:

\[
\text{OFFSET} = (\text{page} - 1) \times \text{limit}
\]

Example: page 4 with 10 records per page:

\[
(4 - 1) \times 10 = 30
\]

```sql
SELECT *
FROM tasks
ORDER BY created_at DESC, id DESC
LIMIT 10 OFFSET 30;
```

Use a deterministic `ORDER BY`; without ordering, page boundaries are not reliably defined.

## 10.3 API example

Request:

```http
GET /api/tasks?page=2&limit=10
```

Illustrative response:

```json
{
  "data": [
    {
      "id": 11,
      "title": "Review database schema"
    }
  ],
  "pagination": {
    "page": 2,
    "limit": 10
  }
}
```

A real API may also return total count, total pages, or navigation links.

## 10.4 OFFSET limitation and cursor pagination

For very large offsets, the database may need to walk past many rows before returning the requested page. Concurrent inserts and deletes can also shift page contents.

For large datasets or changing feeds, consider keyset/cursor pagination:

```sql
SELECT id, title, created_at
FROM tasks
WHERE (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT 10;
```

The cursor values `$1` and `$2` come from the last row of the previous page. This example assumes descending order and non-null sort values.

---

# 11. Indexing and query performance

**Video: 2:00:13–2:31:13**

## 11.1 What is an index?

An index is an additional data structure that helps PostgreSQL find rows without always scanning every row in a table.

Think of a book index: instead of reading every page to find a topic, you look up the topic in the index and go to the relevant page.

## 11.2 Sequential scan

Without a suitable index, PostgreSQL may perform a sequential scan: it reads table rows and checks whether each row matches the query.

```sql
SELECT *
FROM users
WHERE email = 'rushi@example.com';
```

For a large table, scanning every row may be expensive.

## 11.3 Create an index

```sql
CREATE INDEX idx_users_email
ON users(email);
```

A query filtering by email may be able to use this index.

Another example:

```sql
CREATE INDEX idx_tasks_project_id
ON tasks(project_id);
```

This may help queries that retrieve tasks for a project.

## 11.4 Common index candidates

Consider indexes on columns frequently used in:

1. `WHERE` filters.
2. `JOIN` conditions.
3. `ORDER BY` operations.
4. Some grouping and uniqueness patterns.

## 11.5 Index trade-offs

| Benefits | Costs |
|---|---|
| Can speed up reads | Uses additional storage |
| Can improve filtering and joins | Adds work to inserts |
| Can help sorting | Adds work to updates and deletes |
| Unique indexes enforce uniqueness | Too many indexes can hurt write performance |

Do not create an index on every column automatically. Base indexing decisions on query patterns and measured performance.

## 11.6 Inspect query plans

Use `EXPLAIN` to inspect the planned execution strategy:

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'rushi@example.com';
```

Use `EXPLAIN ANALYZE` to execute the query and include actual runtime information:

```sql
EXPLAIN ANALYZE
SELECT *
FROM users
WHERE email = 'rushi@example.com';
```

`EXPLAIN ANALYZE` actually runs the query. Be careful with statements that modify data.

---

# 12. Functions and triggers

**Video: 2:41:59–2:43:56**

## 12.1 Database function

A function is reusable logic stored in the database. PostgreSQL functions can be written in SQL or supported procedural languages such as PL/pgSQL.

## 12.2 Trigger

A trigger tells the database to execute a function automatically when a configured event occurs.

Common trigger events include `INSERT`, `UPDATE`, and `DELETE`.

## 12.3 Automatically update `updated_at`

First, ensure the table has an `updated_at` column:

```sql
ALTER TABLE tasks
ADD COLUMN updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW();
```

Create the function:

```sql
CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$;
```

Attach the trigger:

```sql
CREATE TRIGGER trg_tasks_updated_at
BEFORE UPDATE ON tasks
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();
```

Before an update is saved, the trigger sets `updated_at` to the current transaction timestamp.

## 12.4 When should triggers be used?

Triggers can help maintain audit timestamps, record selected changes, and enforce database-side behaviour regardless of which application writes the data.

They can also make behaviour less visible to application developers. Document and test them carefully.

---

# 13. Parameterized queries and SQL injection

**Video topic: data retrieval section, 1:40:24–1:59:52**

## 13.1 What is SQL injection?

SQL injection happens when untrusted input is incorporated into SQL in a way that changes the meaning of the query.

Unsafe Node.js example:

```js
const email = req.query.email;

const query = `
  SELECT *
  FROM users
  WHERE email = '${email}'
`;
```

Concatenating user input into SQL can allow supplied input to be interpreted as SQL syntax.

## 13.2 Parameterized query

Parameterized queries keep SQL instructions separate from values.

PostgreSQL placeholders include `$1`, `$2`, and so on:

```js
const result = await pool.query(
  'SELECT * FROM users WHERE email = $1',
  [email]
);
```

Example with two values:

```js
const result = await pool.query(
  'SELECT * FROM tasks WHERE project_id = $1 AND priority = $2',
  [projectId, priority]
);
```

The driver sends the SQL statement and values separately. The supplied values are treated as data, not executable SQL syntax.

**Important:** Parameters are for values. Table names, column names, and sort directions generally cannot be supplied as ordinary value parameters. For dynamic identifiers, validate against a strict allowlist and construct only the approved SQL fragment.

---

# 14. Practical SQL reference

## Create a table

```sql
CREATE TABLE categories (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## Insert

```sql
INSERT INTO categories (name)
VALUES ('Backend Engineering');
```

## Read

```sql
SELECT id, name
FROM categories;
```

## Update

```sql
UPDATE categories
SET name = 'Backend Development'
WHERE id = 1;
```

## Delete

```sql
DELETE FROM categories
WHERE id = 1;
```

Always check the `WHERE` clause before running an `UPDATE` or `DELETE`.

## Filter and sort

```sql
SELECT id, title, priority
FROM tasks
WHERE priority >= 3
ORDER BY priority DESC, id ASC;
```

## Join related tables

```sql
SELECT
    tasks.id,
    tasks.title,
    projects.name AS project_name
FROM tasks
INNER JOIN projects
    ON tasks.project_id = projects.id;
```

## Count rows

```sql
SELECT COUNT(*) AS total_tasks
FROM tasks;
```

## Group rows

```sql
SELECT
    project_id,
    COUNT(*) AS task_count
FROM tasks
GROUP BY project_id;
```

---

# 15. Technical clarifications

These notes preserve the video's learning sequence while making several technical distinctions explicit.

1. **Database vs. DBMS:** A database is the organized data; a DBMS is the software that manages it.
2. **RAM and persistence:** RAM is volatile, but an in-memory database may still support persistence. Redis, for example, offers persistence options.
3. **NoSQL is not always schema-free:** NoSQL databases may support validation, schemas, indexes, and transactions in different forms.
4. **SQL compatibility:** PostgreSQL and other relational databases have dialect and feature differences. Moving between them may require changes.
5. **`bigserial` is not mandatory for every table:** Choose a key type based on expected scale. Identity columns are also available.
6. **`timestamptz` does not retain the original named time zone:** It represents an instant and uses the session time zone for display.
7. **UUIDs are identifiers, not access controls:** Authorization checks are still necessary.
8. **JSONB is not always the right place for relational data:** Frequently queried or independently related fields may belong in normal columns or related tables.
9. **Foreign keys do not automatically create an index on the referencing column in PostgreSQL:** Add an index when query patterns or referential checks justify it.
10. **Indexes do not guarantee faster queries:** PostgreSQL's planner chooses a plan using table size, statistics, selectivity, and cost.
11. **OFFSET pagination can become expensive at high offsets:** Cursor pagination may be more suitable for large or changing datasets.
12. **A function is not a trigger:** The function contains logic; the trigger defines when that logic runs.
13. **Parameterized queries protect values, not arbitrary SQL identifiers:** Dynamic identifiers need allowlisting.
14. **A down migration is not always a safe undo:** Dropping columns or tables can destroy data.

---

# 16. Interview questions

### 1. What is data persistence?
The ability to keep information available after an application or system stops running.

### 2. What is the difference between RAM and disk?
RAM is fast, volatile primary memory. Disk storage is non-volatile and generally offers more capacity at a lower cost per GB.

### 3. What is a DBMS?
Software that stores, organizes, retrieves, protects, and maintains data in a database.

### 4. Why are plain text files not ideal for large multi-user applications?
They require custom parsing, do not automatically enforce data constraints, and make concurrent updates and recovery difficult.

### 5. What is an RDBMS?
A relational database management system stores data in tables and supports relationships, commonly through keys and constraints.

### 6. What is PostgreSQL?
An open-source relational DBMS with SQL support, transactions, constraints, extensibility, and JSON/JSONB capabilities.

### 7. What is the difference between `serial` and `bigserial`?
Both are sequence-backed auto-incrementing types. `serial` uses a 4-byte integer; `bigserial` uses an 8-byte integer.

### 8. Why use NUMERIC instead of FLOAT for money?
NUMERIC supports exact decimal arithmetic; floating-point values can have representation and rounding differences.

### 9. What is the difference between VARCHAR and TEXT in PostgreSQL?
Both store variable-length text. `varchar(n)` enforces a maximum length; `text` has no declared length limit. Their ordinary performance is generally similar.

### 10. What is the difference between timestamp and timestamptz?
`timestamp` stores date and time without time-zone conversion semantics. `timestamptz` represents an instant and converts input/output using time-zone rules.

### 11. What is JSONB?
A decomposed binary JSON storage format designed for efficient querying and indexing.

### 12. What is a database migration?
A version-controlled script or change that updates the database schema over time.

### 13. What are up and down migrations?
An up migration applies a change; a down migration attempts to reverse it.

### 14. What is database seeding?
Inserting initial or sample records, commonly for development and testing.

### 15. What is a primary key?
A column or set of columns that uniquely identifies each row and cannot be null.

### 16. What is a foreign key?
A constraint that requires a value to reference an existing key in another table, subject to the constraint rules.

### 17. Explain 1:1, 1:N, and N:M relationships.
- 1:1: one user has one profile.
- 1:N: one project has many tasks.
- N:M: many users can belong to many projects through a junction table.

### 18. What is a composite primary key?
A primary key made from multiple columns, such as `(project_id, user_id)`.

### 19. What is the difference between CASCADE and RESTRICT?
CASCADE automatically applies deletion to dependent rows. RESTRICT prevents deletion while dependent references exist.

### 20. What is a LEFT JOIN?
It returns all rows from the left table and matching rows from the right table. Missing right-side matches appear as NULL.

### 21. What is pagination?
Returning a large result set in smaller portions so less data is sent and processed at once.

### 22. What do LIMIT and OFFSET do?
LIMIT controls the maximum rows returned; OFFSET skips rows before returning results.

### 23. What is a database index?
An additional data structure that can help the database locate rows more efficiently.

### 24. What is the disadvantage of too many indexes?
They use storage and add work to insert, update, and delete operations.

### 25. What is a sequential scan?
A scan that reads table rows and checks them against query conditions.

### 26. What is EXPLAIN ANALYZE?
It executes a query and reports the actual execution plan and runtime information.

### 27. What is a database trigger?
A mechanism that automatically invokes configured logic when a specified database event occurs.

### 28. What is the difference between a function and a trigger?
A function contains reusable logic. A trigger specifies the event and timing that cause a function to run automatically.

### 29. What is SQL injection?
A vulnerability where untrusted input changes the structure or meaning of a SQL statement.

### 30. How do parameterized queries help prevent SQL injection?
They send values separately from SQL instructions, so supplied values are treated as data rather than executable SQL syntax.

---

# 17. Quick revision

| Concept | Remember |
|---|---|
| Persistence | Data survives application restarts |
| CRUD | Create, Read, Update, Delete |
| DBMS | Software that manages databases |
| RAM | Fast, volatile memory |
| Disk | Persistent secondary storage |
| RDBMS | Tables and relationships |
| NoSQL | Non-relational data models |
| PostgreSQL | Open-source relational DBMS |
| `BIGINT` | 8-byte integer |
| `NUMERIC` | Exact decimal values |
| `TEXT` | Variable-length text |
| `TIMESTAMPTZ` | Time-zone-aware instant |
| `UUID` | 128-bit identifier |
| `JSONB` | Queryable, indexable JSON representation |
| Migration | Version-controlled schema change |
| Seeding | Insert initial/sample data |
| Primary key | Unique row identifier |
| Foreign key | Reference to another table's key |
| `CHECK` | Enforces a condition |
| 1:1 | One record relates to one record |
| 1:N | One parent relates to many children |
| N:M | Many-to-many through a junction table |
| `LEFT JOIN` | Keep all left-side rows |
| `LIMIT` | Maximum rows returned |
| `OFFSET` | Rows skipped |
| Index | Helps locate rows |
| Trigger | Automatically runs logic on an event |
| Parameterized query | Separates SQL code from values |

---

# 18. Learning checklist

- [ ] Explain persistence and CRUD in your own words.
- [ ] Explain RAM vs. disk storage.
- [ ] Explain why a DBMS is preferable to manually managed text files.
- [ ] Compare relational and non-relational databases.
- [ ] Explain why PostgreSQL is useful.
- [ ] Choose suitable integer, numeric, text, date/time, UUID, and JSONB types.
- [ ] Create a table with a primary key and constraints.
- [ ] Explain migrations and seeding.
- [ ] Design users, profiles, projects, tasks, and project-members tables.
- [ ] Explain 1:1, 1:N, and N:M relationships.
- [ ] Use foreign keys and choose suitable `ON DELETE` behaviour.
- [ ] Write an `INNER JOIN` and a `LEFT JOIN`.
- [ ] Write paginated queries with `LIMIT` and `OFFSET`.
- [ ] Explain when cursor pagination may be useful.
- [ ] Create an index and inspect a query plan.
- [ ] Explain the trade-offs of indexes.
- [ ] Create a function and trigger for `updated_at`.
- [ ] Use parameterized queries in backend code.
- [ ] Explain how parameterized queries help prevent SQL injection.

## Suggested hands-on practice

Build a small project-management database in PostgreSQL:

1. Create `users`.
2. Create `user_profiles`.
3. Create `projects`.
4. Create `tasks`.
5. Create `project_members`.
6. Add primary keys, foreign keys, unique constraints, and check constraints.
7. Insert sample records.
8. Query users with profiles using `LEFT JOIN`.
9. Query projects with owners using `INNER JOIN`.
10. Add pagination to the task list.
11. Add indexes based on the queries you wrote.
12. Add an `updated_at` trigger.
13. Test parameterized queries from a Node.js backend.

---

# 19. References

- **Source video:** [Mastering Databases with Postgres](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=26s)
- **PostgreSQL documentation:** https://www.postgresql.org/docs/
- **PostgreSQL data types:** https://www.postgresql.org/docs/current/datatype.html
- **PostgreSQL constraints:** https://www.postgresql.org/docs/current/ddl-constraints.html
- **PostgreSQL indexes:** https://www.postgresql.org/docs/current/indexes.html
- **PostgreSQL triggers:** https://www.postgresql.org/docs/current/triggers.html
- **PostgreSQL JSON types:** https://www.postgresql.org/docs/current/datatype-json.html

---

**End of Video 12 Notes**

# SQL Complete Notes – Beginner to Interview Level

> A practical SQL reference for learning database fundamentals, writing queries, practising problems, and preparing for interviews.
>
> **Dialect note:** Examples use mostly standard SQL and common MySQL/PostgreSQL syntax. Small differences exist between database systems; check your DBMS documentation when needed.

## Table of Contents

1. [Introduction to SQL](#1-introduction-to-sql)
2. [Database Basics](#2-database-basics)
3. [SQL Command Categories](#3-sql-command-categories)
4. [Create and Select a Database](#4-create-and-select-a-database)
5. [Create, Alter, and Drop Tables](#5-create-alter-and-drop-tables)
6. [SQL Data Types](#6-sql-data-types)
7. [Constraints](#7-constraints)
8. [Insert, Update, and Delete](#8-insert-update-and-delete)
9. [SELECT Queries](#9-select-queries)
10. [Filtering and Sorting](#10-filtering-and-sorting)
11. [Aggregate Functions and GROUP BY](#11-aggregate-functions-and-group-by)
12. [Joins](#12-joins)
13. [Subqueries](#13-subqueries)
14. [Set Operators](#14-set-operators)
15. [String, Numeric, and Date Functions](#15-string-numeric-and-date-functions)
16. [CASE Expression](#16-case-expression)
17. [Views](#17-views)
18. [Indexes](#18-indexes)
19. [Transactions and ACID](#19-transactions-and-acid)
20. [Keys and Relationships](#20-keys-and-relationships)
21. [Normalization](#21-normalization)
22. [Stored Procedures, Functions, and Triggers](#22-stored-procedures-functions-and-triggers)
23. [Common SQL Commands Cheat Sheet](#23-common-sql-commands-cheat-sheet)
24. [Practice Database and Queries](#24-practice-database-and-queries)
25. [Common Interview Questions](#25-common-interview-questions)
26. [SQL Learning Roadmap](#26-sql-learning-roadmap)

---

## 1. Introduction to SQL

**SQL (Structured Query Language)** is a language used to create, read, update, delete, and manage data in relational database systems.

### Why do we use SQL?

- Store and organize structured data.
- Retrieve required information from databases.
- Insert, update, and delete records.
- Connect related data from multiple tables.
- Control access and maintain data integrity.
- Generate reports and analyse information.

### Popular relational database systems

- MySQL
- PostgreSQL
- Microsoft SQL Server
- Oracle Database
- SQLite

**SQL vs MySQL:** SQL is the language. MySQL is a relational database management system (RDBMS) that uses SQL.

## 2. Database Basics

- **Data:** Raw facts, such as a name, age, or price.
- **Database:** An organized collection of data.
- **DBMS:** Software used to create and manage databases.
- **RDBMS:** A DBMS that stores related data in tables.
- **Table:** Data arranged in rows and columns.
- **Row / Record:** One individual entry in a table.
- **Column / Field:** An attribute describing the data in a table.
- **Schema:** The logical structure of a database, including tables and relationships.

Example `students` table:

| student_id | name | age | city |
|---:|---|---:|---|
| 1 | Asha | 21 | Madurai |
| 2 | Ravi | 22 | Chennai |
| 3 | Meera | 20 | Bengaluru |

Here, each row represents a student and each column represents an attribute.

## 3. SQL Command Categories

| Category | Full form | Purpose | Common commands |
|---|---|---|---|
| DDL | Data Definition Language | Defines database structures | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| DML | Data Manipulation Language | Changes table data | `INSERT`, `UPDATE`, `DELETE` |
| DQL | Data Query Language | Retrieves data | `SELECT` |
| DCL | Data Control Language | Controls permissions | `GRANT`, `REVOKE` |
| TCL | Transaction Control Language | Controls transactions | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

## 4. Create and Select a Database

```sql
-- Create a database
CREATE DATABASE college;

-- Select a database (MySQL)
USE college;

-- List databases (MySQL)
SHOW DATABASES;

-- Delete a database permanently
DROP DATABASE college;
```

`USE` and `SHOW DATABASES` are supported by MySQL but are not universal SQL commands. In PostgreSQL, connect to the database using the client or connection settings.

## 5. Create, Alter, and Drop Tables

### Create a table

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT,
    city VARCHAR(50)
);
```

### View table structure (DBMS-specific)

```sql
-- MySQL
DESCRIBE students;

-- Portable approach: inspect metadata using your DBMS tools
```

### Alter a table

```sql
-- Add a column
ALTER TABLE students ADD email VARCHAR(150);

-- Rename a column (syntax varies by DBMS)
ALTER TABLE students RENAME COLUMN name TO full_name;

-- Drop a column
ALTER TABLE students DROP COLUMN email;
```

### Rename and delete tables

```sql
-- Rename table (syntax varies by DBMS)
ALTER TABLE students RENAME TO learners;

-- Remove all rows but keep the table structure
TRUNCATE TABLE learners;

-- Remove the table structure and its data
DROP TABLE learners;
```

**Important difference:** `DELETE` removes selected rows and can use `WHERE`; `TRUNCATE` removes all rows; `DROP` removes the table itself. Transaction and identity-reset behaviour varies by DBMS.

## 6. SQL Data Types

Exact type names and supported ranges vary by database system.

| Type | Purpose | Example |
|---|---|---|
| `INT` / `INTEGER` | Whole numbers | `25` |
| `SMALLINT` / `BIGINT` | Smaller/larger integer ranges | `100000` |
| `DECIMAL(p,s)` | Exact decimal values | `DECIMAL(10,2)` |
| `FLOAT` / `REAL` | Approximate decimal values | `3.14` |
| `CHAR(n)` | Fixed-length text | `'IN'` |
| `VARCHAR(n)` | Variable-length text | `'Python'` |
| `TEXT` | Longer text | `'Description...'` |
| `DATE` | Calendar date | `'2026-11-30'` |
| `TIME` | Time of day | `'14:30:00'` |
| `TIMESTAMP` | Date and time | `'2026-11-30 14:30:00'` |
| `BOOLEAN` | True/false value | `TRUE` |

Use `DECIMAL` for values such as money when exact decimal precision is required. Floating-point types are approximate.

## 7. Constraints

Constraints enforce rules on table data.

| Constraint | Meaning |
|---|---|
| `NOT NULL` | Value cannot be `NULL` |
| `UNIQUE` | Values must be unique within the constrained column(s) |
| `PRIMARY KEY` | Uniquely identifies each row; cannot be `NULL` |
| `FOREIGN KEY` | Enforces a relationship with a referenced key |
| `CHECK` | Requires a condition to be true |
| `DEFAULT` | Supplies a value when one is not provided |

Example:

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    age INT CHECK (age >= 18),
    department VARCHAR(50) DEFAULT 'General'
);
```

Foreign key example:

```sql
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);

CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id INT,
    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);
```

## 8. INSERT, UPDATE, and DELETE

### INSERT

```sql
-- Insert one row
INSERT INTO students (student_id, name, age, city)
VALUES (1, 'Asha', 21, 'Madurai');

-- Insert multiple rows
INSERT INTO students (student_id, name, age, city)
VALUES
    (2, 'Ravi', 22, 'Chennai'),
    (3, 'Meera', 20, 'Bengaluru');
```

### UPDATE

```sql
UPDATE students
SET city = 'Coimbatore'
WHERE student_id = 1;
```

### DELETE

```sql
DELETE FROM students
WHERE student_id = 3;
```

**Warning:** Always check the `WHERE` clause before running `UPDATE` or `DELETE`. Without `WHERE`, every row may be affected.

## 9. SELECT Queries

`SELECT` retrieves data from one or more tables.

```sql
-- All columns
SELECT * FROM students;

-- Selected columns
SELECT name, city FROM students;

-- Give a column an alias
SELECT name AS student_name FROM students;

-- Return unique values
SELECT DISTINCT city FROM students;

-- Limit output (syntax varies by DBMS)
SELECT * FROM students LIMIT 5;
```

SQL keywords are generally case-insensitive, but writing them in uppercase can improve readability. String values are usually case-sensitive or case-insensitive depending on the database and collation.

## 10. Filtering and Sorting

### WHERE

```sql
SELECT * FROM students
WHERE age >= 21;
```

### Comparison operators

| Operator | Meaning |
|---|---|
| `=` | Equal to |
| `<>` or `!=` | Not equal to (`<>` is standard SQL) |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

### Logical operators

```sql
SELECT * FROM students
WHERE age >= 18 AND city = 'Madurai';

SELECT * FROM students
WHERE city = 'Madurai' OR city = 'Chennai';

SELECT * FROM students
WHERE NOT city = 'Chennai';
```

### BETWEEN, IN, LIKE, and NULL

```sql
-- Inclusive range
SELECT * FROM students WHERE age BETWEEN 18 AND 22;

-- Match any value in a list
SELECT * FROM students WHERE city IN ('Madurai', 'Chennai');

-- Pattern matching: starts with A
SELECT * FROM students WHERE name LIKE 'A%';

-- Contains 'ee'
SELECT * FROM students WHERE name LIKE '%ee%';

-- Check missing values
SELECT * FROM students WHERE city IS NULL;
SELECT * FROM students WHERE city IS NOT NULL;
```

`LIKE` wildcards: `%` matches zero or more characters; `_` matches exactly one character. Do not use `= NULL`; use `IS NULL` or `IS NOT NULL`.

### ORDER BY

```sql
-- Ascending order (default)
SELECT * FROM students ORDER BY age ASC;

-- Descending order
SELECT * FROM students ORDER BY age DESC;

-- Sort by multiple columns
SELECT * FROM students ORDER BY city ASC, age DESC;
```

## 11. Aggregate Functions and GROUP BY

Aggregate functions calculate a result from multiple rows.

| Function | Purpose |
|---|---|
| `COUNT()` | Counts rows or non-NULL values |
| `SUM()` | Adds numeric values |
| `AVG()` | Calculates average |
| `MIN()` | Finds minimum value |
| `MAX()` | Finds maximum value |

Example table: `employees(employee_id, name, department, salary)`.

```sql
SELECT COUNT(*) AS employee_count FROM employees;
SELECT SUM(salary) AS total_salary FROM employees;
SELECT AVG(salary) AS average_salary FROM employees;
SELECT MIN(salary) AS lowest_salary FROM employees;
SELECT MAX(salary) AS highest_salary FROM employees;
```

### GROUP BY

Groups rows that share the same value.

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department;

SELECT department, AVG(salary) AS average_salary
FROM employees
GROUP BY department;
```

### HAVING

Filters groups after aggregation.

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) >= 5;
```

**WHERE vs HAVING:** `WHERE` filters individual rows before grouping. `HAVING` filters grouped results after `GROUP BY`.

## 12. Joins

A **JOIN** combines rows from tables using a related column.

Assume these tables:

- `employees(employee_id, name, department_id)`
- `departments(department_id, department_name)`

### INNER JOIN

Returns only matching rows from both tables.

```sql
SELECT e.name, d.department_name
FROM employees AS e
INNER JOIN departments AS d
    ON e.department_id = d.department_id;
```

### LEFT JOIN (LEFT OUTER JOIN)

Returns every row from the left table and matching rows from the right table. Unmatched right-side columns are `NULL`.

```sql
SELECT e.name, d.department_name
FROM employees AS e
LEFT JOIN departments AS d
    ON e.department_id = d.department_id;
```

### RIGHT JOIN (RIGHT OUTER JOIN)

Returns every row from the right table and matching rows from the left table.

```sql
SELECT e.name, d.department_name
FROM employees AS e
RIGHT JOIN departments AS d
    ON e.department_id = d.department_id;
```

### FULL OUTER JOIN

Returns matched rows and unmatched rows from both tables. Not supported directly by every DBMS (for example, MySQL).

```sql
SELECT e.name, d.department_name
FROM employees AS e
FULL OUTER JOIN departments AS d
    ON e.department_id = d.department_id;
```

### CROSS JOIN

Returns the Cartesian product: every row from the first table paired with every row from the second.

```sql
SELECT e.name, d.department_name
FROM employees AS e
CROSS JOIN departments AS d;
```

### SELF JOIN

Joins a table to itself. Example: employees and their managers.

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees AS e
LEFT JOIN employees AS m
    ON e.manager_id = m.employee_id;
```

## 13. Subqueries

A **subquery** is a query nested inside another SQL query.

```sql
-- Employees earning more than the overall average salary
SELECT name, salary
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);

-- IN with a subquery
SELECT name
FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM departments
    WHERE department_name = 'IT'
);
```

### EXISTS

`EXISTS` checks whether a subquery returns at least one row.

```sql
SELECT d.department_name
FROM departments AS d
WHERE EXISTS (
    SELECT 1
    FROM employees AS e
    WHERE e.department_id = d.department_id
);
```

### Correlated subquery

A correlated subquery refers to a column from the outer query and is evaluated in relation to each outer row.

```sql
SELECT e.name, e.salary, e.department_id
FROM employees AS e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees AS e2
    WHERE e2.department_id = e.department_id
);
```

## 14. Set Operators

Set operators combine the results of compatible `SELECT` statements. The queries should return the same number of columns with compatible data types.

```sql
-- Combine results and remove duplicates
SELECT city FROM students
UNION
SELECT city FROM customers;

-- Keep duplicates
SELECT city FROM students
UNION ALL
SELECT city FROM customers;

-- Rows in the first result but not the second
SELECT city FROM students
EXCEPT
SELECT city FROM customers;

-- Rows common to both results
SELECT city FROM students
INTERSECT
SELECT city FROM customers;
```

`EXCEPT` and `INTERSECT` availability varies by DBMS. Oracle uses `MINUS` for the equivalent of `EXCEPT` in many versions.

## 15. String, Numeric, and Date Functions

Function names and syntax can vary by DBMS.

### String functions

```sql
SELECT UPPER('python');             -- PYTHON
SELECT LOWER('SQL');                -- sql
SELECT LENGTH('database');          -- character/byte behaviour varies
SELECT TRIM('  hello  ');            -- hello
SELECT CONCAT('Hello', ' ', 'SQL');  -- Hello SQL
SELECT SUBSTRING('DATABASE', 1, 4);  -- DATA (common syntax)
```

### Numeric functions

```sql
SELECT ABS(-25);       -- 25
SELECT ROUND(12.567, 2); -- 12.57
SELECT CEILING(4.2);   -- 5 (name may vary)
SELECT FLOOR(4.8);     -- 4
```

### Date and time functions

```sql
-- Current date/time (syntax varies)
SELECT CURRENT_DATE;
SELECT CURRENT_TIMESTAMP;

-- Extracting date parts varies by DBMS
-- Example in PostgreSQL:
SELECT EXTRACT(YEAR FROM CURRENT_DATE);
```

## 16. CASE Expression

`CASE` adds conditional logic to a query.

```sql
SELECT name, salary,
    CASE
        WHEN salary >= 80000 THEN 'High'
        WHEN salary >= 40000 THEN 'Medium'
        ELSE 'Low'
    END AS salary_category
FROM employees;
```

## 17. Views

A **view** is a named query that can be used like a virtual table. A regular view generally stores the query definition, not a separate copy of its result; materialized views are different.

```sql
CREATE VIEW it_employees AS
SELECT employee_id, name, salary
FROM employees
WHERE department_id = 2;

-- Query a view
SELECT * FROM it_employees;

-- Replace a view definition (support varies)
CREATE OR REPLACE VIEW it_employees AS
SELECT employee_id, name
FROM employees
WHERE department_id = 2;

-- Delete a view
DROP VIEW it_employees;
```

## 18. Indexes

An **index** is a data structure that can help a database find rows faster. Indexes can improve read performance but use storage and may slow down inserts, updates, and deletes.

```sql
-- Create an index
CREATE INDEX idx_employee_name
ON employees(name);

-- Create a unique index
CREATE UNIQUE INDEX idx_employee_email
ON employees(email);

-- Drop an index (syntax varies by DBMS)
DROP INDEX idx_employee_name;
```

Use indexes thoughtfully, especially on columns frequently used in joins, filters, and sorting. The database query planner and workload determine whether an index helps.

## 19. Transactions and ACID

A **transaction** is a group of database operations treated as one logical unit.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE account_id = 1;

UPDATE accounts
SET balance = balance + 500
WHERE account_id = 2;

COMMIT;
```

If something goes wrong before committing:

```sql
ROLLBACK;
```

Savepoint example:

```sql
BEGIN;

UPDATE employees SET salary = salary * 1.05;
SAVEPOINT salary_updated;

-- Undo changes after the savepoint
ROLLBACK TO SAVEPOINT salary_updated;

COMMIT;
```

Transaction syntax and autocommit behaviour differ among database systems and clients.

### ACID properties

| Property | Meaning |
|---|---|
| Atomicity | All transaction operations succeed or the transaction is rolled back |
| Consistency | A transaction preserves defined database rules and constraints |
| Isolation | Concurrent transactions are controlled to avoid invalid interference |
| Durability | Committed changes persist, including after a failure covered by the DBMS guarantees |

## 20. Keys and Relationships

- **Super key:** Any set of columns that uniquely identifies a row.
- **Candidate key:** A minimal super key.
- **Primary key:** The candidate key chosen as the main row identifier.
- **Alternate key:** A candidate key not selected as the primary key.
- **Foreign key:** Column(s) that reference a key in another (or the same) table.
- **Composite key:** A key made from more than one column.
- **Unique key/constraint:** Enforces uniqueness; treatment of `NULL` values varies by DBMS.

### Relationship types

1. **One-to-one:** One row in table A relates to at most one row in table B.
2. **One-to-many:** One row in table A relates to many rows in table B.
3. **Many-to-many:** Many rows in A relate to many rows in B, usually implemented with a junction table.

Example many-to-many design:

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE courses (
    course_id INT PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL
);

CREATE TABLE student_courses (
    student_id INT,
    course_id INT,
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
```

## 21. Normalization

**Normalization** is the process of structuring relational tables to reduce unnecessary duplication and avoid data anomalies.

- **1NF (First Normal Form):** Each column contains atomic values; there are no repeating groups.
- **2NF (Second Normal Form):** In 1NF, and every non-key attribute depends on the whole candidate key (no partial dependency on part of a composite candidate key).
- **3NF (Third Normal Form):** In 2NF, and non-key attributes do not have inappropriate transitive dependencies on candidate keys.
- **BCNF (Boyce–Codd Normal Form):** Every determinant is a candidate key (more precisely, every non-trivial functional dependency has a superkey as its determinant).

**Why normalize?** To reduce duplicate data and prevent insertion, update, and deletion anomalies. Some systems deliberately denormalize selected data for performance, with trade-offs.

## 22. Stored Procedures, Functions, and Triggers

These are programmable database features. Their syntax is highly DBMS-specific.

- **Stored procedure:** A named set of SQL statements stored in the database and invoked when needed.
- **Function:** A reusable routine that returns a value or table, depending on the DBMS.
- **Trigger:** Code that runs automatically in response to an event such as `INSERT`, `UPDATE`, or `DELETE`.

Conceptual examples (not portable across all DBMSs):

```sql
-- Trigger syntax differs substantially by database.
-- Check your DBMS documentation before using this pattern.

-- A trigger might record a row in an audit table
-- whenever an employee's salary is updated.
```

## 23. Common SQL Commands Cheat Sheet

| Command | Use |
|---|---|
| `CREATE DATABASE` | Create a database |
| `CREATE TABLE` | Create a table |
| `ALTER TABLE` | Change table structure |
| `DROP TABLE` | Delete a table |
| `TRUNCATE TABLE` | Remove all table rows |
| `INSERT INTO` | Add rows |
| `SELECT` | Read data |
| `UPDATE` | Modify rows |
| `DELETE` | Remove rows |
| `WHERE` | Filter rows |
| `ORDER BY` | Sort rows |
| `GROUP BY` | Group rows |
| `HAVING` | Filter groups |
| `DISTINCT` | Remove duplicate result rows |
| `JOIN` | Combine related tables |
| `UNION` | Combine results and remove duplicates |
| `CREATE VIEW` | Create a view |
| `CREATE INDEX` | Create an index |
| `COMMIT` | Save a transaction |
| `ROLLBACK` | Undo an uncommitted transaction |
| `GRANT` | Give privileges |
| `REVOKE` | Remove privileges |

## 24. Practice Database and Queries

Use this sample table to practise. Run the `CREATE TABLE` and `INSERT` statements in a test database.

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department VARCHAR(50),
    salary DECIMAL(10, 2),
    city VARCHAR(50)
);

INSERT INTO employees (employee_id, name, department, salary, city)
VALUES
    (1, 'Asha', 'IT', 65000, 'Madurai'),
    (2, 'Ravi', 'HR', 45000, 'Chennai'),
    (3, 'Meera', 'IT', 72000, 'Bengaluru'),
    (4, 'Arjun', 'Sales', 40000, 'Madurai'),
    (5, 'Divya', 'HR', 52000, 'Chennai');
```

### Beginner practice

```sql
-- 1. Display all employees.
SELECT * FROM employees;

-- 2. Display only employee names and salaries.
SELECT name, salary FROM employees;

-- 3. Find employees with a salary greater than 50000.
SELECT * FROM employees WHERE salary > 50000;

-- 4. Find employees who live in Chennai.
SELECT * FROM employees WHERE city = 'Chennai';

-- 5. Sort employees by salary from highest to lowest.
SELECT * FROM employees ORDER BY salary DESC;

-- 6. Find the total number of employees.
SELECT COUNT(*) FROM employees;

-- 7. Find the average salary.
SELECT AVG(salary) FROM employees;

-- 8. Count employees in each department.
SELECT department, COUNT(*)
FROM employees
GROUP BY department;
```

### Intermediate practice

```sql
-- 9. Find departments with an average salary above 50000.
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;

-- 10. Find the second-highest distinct salary.
SELECT MAX(salary) AS second_highest_salary
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- 11. Find employees earning more than the company average.
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- 12. Find the highest salary in each department.
SELECT department, MAX(salary) AS highest_salary
FROM employees
GROUP BY department;

-- 13. Find names beginning with 'A'.
SELECT * FROM employees WHERE name LIKE 'A%';
```

## 25. Common Interview Questions

1. What is SQL?
2. What is the difference between SQL and MySQL?
3. What is the difference between DBMS and RDBMS?
4. What are DDL, DML, DQL, DCL, and TCL?
5. What is a primary key?
6. What is a foreign key?
7. What is the difference between primary key and unique constraint?
8. What is the difference between `DELETE`, `TRUNCATE`, and `DROP`?
9. What is the difference between `WHERE` and `HAVING`?
10. What is the difference between `GROUP BY` and `ORDER BY`?
11. What are aggregate functions?
12. What is a JOIN? Explain its types.
13. What is a subquery?
14. What is the difference between `UNION` and `UNION ALL`?
15. What is an index? What are its trade-offs?
16. What is a view?
17. What is normalization? Explain 1NF, 2NF, and 3NF.
18. What are ACID properties?
19. What is a transaction?
20. What is the difference between `NULL`, zero, and an empty string?
21. What is the difference between `COUNT(*)` and `COUNT(column_name)`?
22. What is a self join?
23. What is a correlated subquery?
24. What is a composite key?
25. What is the purpose of `CASE`?

### Quick interview answers

- **SQL:** A language used to manage and query relational databases.
- **Primary key:** A column or set of columns that uniquely identifies each row and cannot contain `NULL`.
- **Foreign key:** A column or set of columns that enforces a reference to a key in another or the same table.
- **Index:** A data structure that can speed up data retrieval, at the cost of storage and write overhead.
- **View:** A named query that can be queried like a virtual table.
- **NULL:** Represents missing or unknown data; it is not the same as zero or an empty string.
- **COUNT(*):** Counts rows. **COUNT(column):** Counts non-NULL values in that column.

## 26. SQL Learning Roadmap

Follow this order:

1. Database, DBMS, RDBMS, and SQL fundamentals.
2. Data types, tables, and constraints.
3. `CREATE`, `INSERT`, `SELECT`, `UPDATE`, and `DELETE`.
4. Filtering with `WHERE`, `LIKE`, `IN`, `BETWEEN`, and `NULL`.
5. Sorting, aggregate functions, `GROUP BY`, and `HAVING`.
6. All major JOIN types.
7. Subqueries, set operators, and `CASE`.
8. Views, indexes, and transactions.
9. Keys, relationships, normalization, and query performance.
10. Solve SQL interview problems and build a small database project.

---

## Recommended Practice Resources

- [SQLBolt – Interactive SQL lessons](https://sqlbolt.com/)
- [W3Schools SQL Tutorial](https://www.w3schools.com/sql/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [LeetCode Database Problems](https://leetcode.com/problemset/database/)

## Final Study Tips

- Practise queries by typing them yourself instead of only reading them.
- Learn JOINs, GROUP BY, subqueries, and window functions for interview preparation.
- Use a test database before running `UPDATE`, `DELETE`, `DROP`, or `TRUNCATE`.
- Learn the SQL dialect used by your target company or project.
- Keep adding solved problems and examples to this notes file.

**Happy Learning!**

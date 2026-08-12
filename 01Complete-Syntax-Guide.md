# The Complete SQL Syntax Reference Guide

A comprehensive, example-driven reference covering every major category of SQL operation — from basic queries to advanced analytics. Use this as a lookup guide while solving problems (like HackerRank, LeetCode, or real-world database work).

---

## Table of Contents

1. [Basic SELECT Queries](#1-basic-select-queries)
2. [Filtering with WHERE](#2-filtering-with-where)
3. [Sorting with ORDER BY](#3-sorting-with-order-by)
4. [Limiting Results](#4-limiting-results)
5. [Aggregate Functions](#5-aggregate-functions)
6. [GROUP BY and HAVING](#6-group-by-and-having)
7. [CASE Statements (Conditional Logic)](#7-case-statements-conditional-logic)
8. [JOINs](#8-joins)
9. [Subqueries](#9-subqueries)
10. [Common Table Expressions (CTEs)](#10-common-table-expressions-ctes)
11. [Set Operations](#11-set-operations)
12. [String Functions](#12-string-functions)
13. [Date & Time Functions](#13-date--time-functions)
14. [Numeric / Math Functions](#14-numeric--math-functions)
15. [Window Functions](#15-window-functions)
16. [NULL Handling](#16-null-handling)
17. [Data Definition Language (DDL)](#17-data-definition-language-ddl)
18. [Data Manipulation Language (DML)](#18-data-manipulation-language-dml)
19. [Constraints](#19-constraints)
20. [Indexes](#20-indexes)
21. [Views](#21-views)
22. [Transactions](#22-transactions)
23. [Common Problem-Solving Patterns](#23-common-problem-solving-patterns)

---

## 1. Basic SELECT Queries

```sql
-- Select specific columns
SELECT column1, column2 FROM table_name;

-- Select all columns
SELECT * FROM table_name;

-- Select with alias (renaming output column)
SELECT column1 AS alias_name FROM table_name;

-- Select distinct (unique) values
SELECT DISTINCT column1 FROM table_name;

-- Select a computed/derived column
SELECT price, quantity, price * quantity AS total_cost FROM orders;
```

**Example:**
```sql
SELECT name, salary AS monthly_salary
FROM employees;
```
Returns each employee's name and salary, with the salary column relabeled as `monthly_salary` in the output.

---

## 2. Filtering with WHERE

```sql
SELECT * FROM table_name WHERE condition;
```

### Comparison operators
```sql
WHERE age = 25
WHERE age != 25        -- or <>
WHERE age > 25
WHERE age >= 25
WHERE age < 25
WHERE age <= 25
```

### Logical operators
```sql
WHERE age > 20 AND city = 'Delhi'
WHERE age > 20 OR city = 'Delhi'
WHERE NOT city = 'Delhi'
```

### Range and set filtering
```sql
WHERE age BETWEEN 20 AND 30        -- inclusive both ends
WHERE city IN ('Delhi', 'Mumbai', 'Patna')
WHERE city NOT IN ('Delhi', 'Mumbai')
```

### Pattern matching
```sql
WHERE name LIKE 'A%'      -- starts with A
WHERE name LIKE '%a'      -- ends with a
WHERE name LIKE '%an%'    -- contains 'an'
WHERE name LIKE '_ohn'    -- single-char wildcard (matches John, Sohn, etc.)
```

### NULL checks
```sql
WHERE column_name IS NULL
WHERE column_name IS NOT NULL
```

**Example:**
```sql
SELECT * FROM students
WHERE age BETWEEN 18 AND 25 AND city IN ('Patna', 'Delhi');
```
Returns all students aged 18–25 living in Patna or Delhi.

---

## 3. Sorting with ORDER BY

```sql
SELECT * FROM table_name ORDER BY column1 ASC;   -- ascending (default)
SELECT * FROM table_name ORDER BY column1 DESC;  -- descending

-- Multiple columns (sorts by first, then breaks ties with second)
SELECT * FROM table_name ORDER BY column1 ASC, column2 DESC;
```

**Example:**
```sql
SELECT name, marks FROM students
ORDER BY marks DESC, name ASC;
```
Sorts students by marks (highest first); if marks tie, sorts those alphabetically by name.

---

## 4. Limiting Results

```sql
-- MySQL / PostgreSQL / SQLite
SELECT * FROM table_name LIMIT 5;
SELECT * FROM table_name LIMIT 5 OFFSET 10;   -- skip 10, then take 5

-- SQL Server
SELECT TOP 5 * FROM table_name;

-- Oracle (12c+)
SELECT * FROM table_name FETCH FIRST 5 ROWS ONLY;
```

**Example:**
```sql
SELECT name, salary FROM employees
ORDER BY salary DESC
LIMIT 3;
```
Returns the top 3 highest-paid employees.

---

## 5. Aggregate Functions

| Function | Purpose |
|---|---|
| `COUNT()` | number of rows |
| `SUM()` | total of numeric values |
| `AVG()` | average value |
| `MIN()` | smallest value |
| `MAX()` | largest value |

```sql
SELECT COUNT(*) FROM employees;
SELECT COUNT(DISTINCT department) FROM employees;
SELECT SUM(salary) FROM employees;
SELECT AVG(salary) FROM employees;
SELECT MIN(salary), MAX(salary) FROM employees;
```

**Example:**
```sql
SELECT AVG(salary) AS avg_salary, COUNT(*) AS total_employees
FROM employees
WHERE department = 'Engineering';
```
Returns the average salary and headcount of the Engineering department.

---

## 6. GROUP BY and HAVING

`GROUP BY` collapses rows sharing a value into a single summary row — always paired with aggregate functions.
`HAVING` filters those grouped results (like `WHERE`, but applied *after* aggregation).

```sql
SELECT column1, AGG_FUNC(column2)
FROM table_name
GROUP BY column1;

SELECT column1, AGG_FUNC(column2)
FROM table_name
GROUP BY column1
HAVING condition_on_aggregate;
```

**Example:**
```sql
SELECT department, COUNT(*) AS emp_count, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING COUNT(*) > 5
ORDER BY avg_salary DESC;
```
Groups employees by department, keeps only departments with more than 5 employees, and sorts by average salary.

> **Key rule:** `WHERE` filters rows *before* grouping; `HAVING` filters groups *after* aggregation. You cannot use aggregate functions inside `WHERE`.

**Clause order (must be written in this sequence):**
```sql
SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY ... LIMIT ...
```

---

## 7. CASE Statements (Conditional Logic)

```sql
-- Searched CASE (condition-based)
SELECT column,
    CASE
        WHEN condition1 THEN 'result1'
        WHEN condition2 THEN 'result2'
        ELSE 'default_result'
    END AS new_column
FROM table_name;

-- Simple CASE (value-matching)
SELECT
    CASE column_name
        WHEN 'value1' THEN 'output1'
        WHEN 'value2' THEN 'output2'
        ELSE 'other'
    END AS new_column
FROM table_name;
```

**Example (grading system):**
```sql
SELECT name, marks,
    CASE
        WHEN marks >= 90 THEN 'A'
        WHEN marks >= 75 THEN 'B'
        WHEN marks >= 60 THEN 'C'
        ELSE 'Fail'
    END AS grade
FROM students;
```
Classifies each student into a grade band based on marks. Conditions are checked top-down; the first true condition wins.

---

## 8. JOINs

Used to combine rows from two or more tables based on a related column.

```sql
-- INNER JOIN: only matching rows from both tables
SELECT a.col, b.col
FROM table_a a
INNER JOIN table_b b ON a.id = b.a_id;

-- LEFT JOIN: all rows from left table, matched rows from right (NULL if no match)
SELECT a.col, b.col
FROM table_a a
LEFT JOIN table_b b ON a.id = b.a_id;

-- RIGHT JOIN: all rows from right table, matched rows from left
SELECT a.col, b.col
FROM table_a a
RIGHT JOIN table_b b ON a.id = b.a_id;

-- FULL OUTER JOIN: all rows from both, matched where possible
SELECT a.col, b.col
FROM table_a a
FULL OUTER JOIN table_b b ON a.id = b.a_id;

-- CROSS JOIN: Cartesian product (every row × every row)
SELECT a.col, b.col
FROM table_a a
CROSS JOIN table_b b;

-- SELF JOIN: table joined with itself
SELECT e1.name AS employee, e2.name AS manager
FROM employees e1
JOIN employees e2 ON e1.manager_id = e2.id;
```

**Example:**
```sql
SELECT students.name, courses.course_name
FROM students
INNER JOIN enrollments ON students.id = enrollments.student_id
INNER JOIN courses ON enrollments.course_id = courses.id;
```
Chains two joins to connect students → enrollments → courses, returning which courses each student is enrolled in.

**Visual cheat sheet:**
| Join Type | Returns |
|---|---|
| INNER JOIN | Only rows with matches in both tables |
| LEFT JOIN | All left rows + matched right rows (else NULL) |
| RIGHT JOIN | All right rows + matched left rows (else NULL) |
| FULL OUTER JOIN | All rows from both, matched where possible |
| CROSS JOIN | Every combination of rows (no ON clause) |

---

## 9. Subqueries

A query nested inside another query.

```sql
-- Subquery in WHERE
SELECT name FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- Subquery with IN
SELECT name FROM employees
WHERE department_id IN (SELECT id FROM departments WHERE location = 'Delhi');

-- Subquery in FROM (derived table) -- must be aliased
SELECT dept, avg_sal
FROM (SELECT department AS dept, AVG(salary) AS avg_sal FROM employees GROUP BY department) AS dept_avg
WHERE avg_sal > 50000;

-- Correlated subquery (references the outer query's row)
SELECT name, salary FROM employees e1
WHERE salary > (SELECT AVG(salary) FROM employees e2 WHERE e2.department = e1.department);

-- EXISTS
SELECT name FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
```

**Example:**
```sql
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
Returns employees who earn more than the company-wide average salary.

---

## 10. Common Table Expressions (CTEs)

A named temporary result set — makes complex queries readable by breaking them into steps.

```sql
WITH cte_name AS (
    SELECT column1, column2
    FROM table_name
    WHERE condition
)
SELECT * FROM cte_name WHERE another_condition;

-- Multiple CTEs
WITH cte1 AS (SELECT ... FROM ...),
     cte2 AS (SELECT ... FROM ...)
SELECT * FROM cte1 JOIN cte2 ON cte1.id = cte2.id;

-- Recursive CTE (e.g., for hierarchies like org charts)
WITH RECURSIVE emp_hierarchy AS (
    SELECT id, name, manager_id, 1 AS level
    FROM employees WHERE manager_id IS NULL       -- anchor member
    UNION ALL
    SELECT e.id, e.name, e.manager_id, eh.level + 1
    FROM employees e
    JOIN emp_hierarchy eh ON e.manager_id = eh.id  -- recursive member
)
SELECT * FROM emp_hierarchy;
```

**Example:**
```sql
WITH dept_avg AS (
    SELECT department, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department
)
SELECT e.name, e.salary, d.avg_salary
FROM employees e
JOIN dept_avg d ON e.department = d.department
WHERE e.salary > d.avg_salary;
```
Computes each department's average salary first (as `dept_avg`), then finds employees earning above their own department's average.

---

## 11. Set Operations

Combine results of two or more `SELECT` queries. Column count and compatible data types are required.

```sql
-- UNION: combines and removes duplicates
SELECT name FROM table_a
UNION
SELECT name FROM table_b;

-- UNION ALL: combines and keeps duplicates (faster)
SELECT name FROM table_a
UNION ALL
SELECT name FROM table_b;

-- INTERSECT: only rows common to both
SELECT name FROM table_a
INTERSECT
SELECT name FROM table_b;

-- EXCEPT / MINUS: rows in first query not in second
SELECT name FROM table_a
EXCEPT                       -- Oracle uses MINUS instead
SELECT name FROM table_b;
```

**Example:**
```sql
SELECT city FROM customers
UNION
SELECT city FROM suppliers;
```
Returns a single, deduplicated list of all cities that appear in either table.

---

## 12. String Functions

```sql
SELECT CONCAT(first_name, ' ', last_name) AS full_name FROM employees;  -- concatenation
SELECT UPPER(name), LOWER(name) FROM employees;                          -- case conversion
SELECT LENGTH(name) FROM employees;                                      -- string length
SELECT TRIM(name) FROM employees;                                        -- remove leading/trailing spaces
SELECT SUBSTRING(name, 1, 3) FROM employees;                             -- extract substring (start, length)
SELECT REPLACE(name, 'John', 'Jon') FROM employees;                      -- find & replace
SELECT LEFT(name, 3), RIGHT(name, 3) FROM employees;                     -- first/last N chars
SELECT LPAD(id, 5, '0') FROM employees;                                  -- pad left with zeros
```

**Example:**
```sql
SELECT CONCAT(UPPER(LEFT(name, 1)), LOWER(SUBSTRING(name, 2))) AS proper_case
FROM employees;
```
Capitalizes just the first letter of each name (title-case formatting).

---

## 13. Date & Time Functions

```sql
SELECT CURRENT_DATE;                      -- today's date
SELECT NOW();                             -- current date and time
SELECT EXTRACT(YEAR FROM order_date) AS yr FROM orders;   -- pull out year/month/day
SELECT DATEDIFF(end_date, start_date) FROM projects;      -- difference in days (MySQL)
SELECT DATE_ADD(order_date, INTERVAL 7 DAY) FROM orders;  -- add days
SELECT DATE_FORMAT(order_date, '%Y-%m-%d') FROM orders;   -- format date as string
```

**Example:**
```sql
SELECT name, order_date
FROM orders
WHERE order_date >= DATE_SUB(CURRENT_DATE, INTERVAL 30 DAY);
```
Returns orders placed within the last 30 days.

---

## 14. Numeric / Math Functions

```sql
SELECT ROUND(price, 2) FROM products;     -- round to 2 decimal places
SELECT CEIL(price), FLOOR(price) FROM products;   -- round up / down
SELECT ABS(-15);                          -- absolute value
SELECT POWER(2, 3);                       -- exponent → 8
SELECT SQRT(16);                          -- square root → 4
SELECT MOD(10, 3);                        -- remainder → 1 (or use %)
```

**Example:**
```sql
SELECT product_name, ROUND(price * 1.18, 2) AS price_with_tax
FROM products;
```
Computes price after 18% tax, rounded to 2 decimals.

---

## 15. Window Functions

Perform calculations across a set of rows *related to the current row*, without collapsing them like `GROUP BY` does.

```sql
SELECT column,
    FUNCTION() OVER (
        PARTITION BY column_a   -- optional: divides rows into groups
        ORDER BY column_b       -- optional: defines row order within group
    ) AS result
FROM table_name;
```

### Common window functions
```sql
ROW_NUMBER() OVER (ORDER BY salary DESC)                       -- unique sequential rank
RANK() OVER (ORDER BY salary DESC)                              -- rank, skips numbers after ties
DENSE_RANK() OVER (ORDER BY salary DESC)                        -- rank, no gaps after ties
NTILE(4) OVER (ORDER BY salary DESC)                             -- divide rows into 4 buckets
LAG(salary, 1) OVER (ORDER BY hire_date)                         -- previous row's value
LEAD(salary, 1) OVER (ORDER BY hire_date)                        -- next row's value
SUM(salary) OVER (PARTITION BY department)                       -- running/group total per row
AVG(salary) OVER (PARTITION BY department ORDER BY hire_date)    -- running average
```

**Example:**
```sql
SELECT name, department, salary,
    RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dept_rank
FROM employees;
```
Ranks employees by salary *within each department* separately (rank resets for each new department).

---

## 16. NULL Handling

```sql
SELECT COALESCE(phone, email, 'No Contact') FROM customers;  -- first non-null value
SELECT IFNULL(phone, 'N/A') FROM customers;                  -- MySQL: replace null with default
SELECT ISNULL(phone, 'N/A') FROM customers;                  -- SQL Server equivalent
SELECT NULLIF(a, b) FROM table_name;                         -- returns NULL if a = b, else a
```

**Example:**
```sql
SELECT name, COALESCE(phone, 'Not Provided') AS contact_number
FROM customers;
```
Shows the phone number, or "Not Provided" if it's `NULL`.

---

## 17. Data Definition Language (DDL)

Commands that define/alter database structure.

```sql
-- Create table
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    salary DECIMAL(10,2),
    department_id INT,
    FOREIGN KEY (department_id) REFERENCES departments(id)
);

-- Alter table: add / modify / drop column
ALTER TABLE employees ADD COLUMN email VARCHAR(100);
ALTER TABLE employees MODIFY COLUMN salary DECIMAL(12,2);   -- MySQL syntax
ALTER TABLE employees DROP COLUMN email;

-- Rename table
ALTER TABLE employees RENAME TO staff;

-- Drop table (removes structure + data permanently)
DROP TABLE employees;

-- Truncate table (removes all rows, keeps structure — faster than DELETE)
TRUNCATE TABLE employees;
```

**Example:**
```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    age INT CHECK (age > 0),
    city VARCHAR(50) DEFAULT 'Unknown'
);
```
Creates a `students` table with an auto-incrementing ID, a required name, an age constraint, and a default city.

---

## 18. Data Manipulation Language (DML)

Commands that manipulate the actual data.

```sql
-- Insert single row
INSERT INTO employees (name, salary, department_id)
VALUES ('Riya', 55000, 2);

-- Insert multiple rows
INSERT INTO employees (name, salary, department_id)
VALUES ('Aman', 60000, 1), ('Sara', 58000, 2);

-- Update rows
UPDATE employees
SET salary = salary * 1.10
WHERE department_id = 2;

-- Delete rows
DELETE FROM employees
WHERE id = 5;

-- Insert from another table (copy data)
INSERT INTO archive_employees (id, name, salary)
SELECT id, name, salary FROM employees WHERE department_id = 3;
```

**Example:**
```sql
UPDATE employees
SET salary = salary * 1.05
WHERE performance_rating = 'Excellent';
```
Gives a 5% raise to all employees rated "Excellent".

> **Caution:** Always pair `UPDATE`/`DELETE` with a `WHERE` clause — omitting it applies the change to *every row* in the table.

---

## 19. Constraints

Rules enforced on table columns to maintain data integrity.

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,                      -- unique row identifier
    customer_id INT NOT NULL,                       -- cannot be null
    email VARCHAR(100) UNIQUE,                       -- no duplicate values
    quantity INT CHECK (quantity > 0),               -- must satisfy condition
    status VARCHAR(20) DEFAULT 'Pending',            -- default value if not specified
    customer_ref INT,
    FOREIGN KEY (customer_ref) REFERENCES customers(id)  -- must reference valid row in another table
);
```

| Constraint | Purpose |
|---|---|
| `PRIMARY KEY` | Uniquely identifies each row (implies NOT NULL + UNIQUE) |
| `FOREIGN KEY` | Links to a primary key in another table |
| `NOT NULL` | Column cannot be empty |
| `UNIQUE` | No duplicate values allowed |
| `CHECK` | Value must satisfy a boolean condition |
| `DEFAULT` | Fallback value if none is provided |

---

## 20. Indexes

Speed up data retrieval at the cost of extra storage and slower writes.

```sql
CREATE INDEX idx_name ON employees(name);              -- single-column index
CREATE INDEX idx_dept_sal ON employees(department, salary); -- composite index
CREATE UNIQUE INDEX idx_email ON employees(email);      -- enforces uniqueness too
DROP INDEX idx_name ON employees;                       -- MySQL syntax
```

**Example:**
```sql
CREATE INDEX idx_customer_email ON customers(email);
```
Speeds up queries that filter or join on the `email` column.

---

## 21. Views

A saved, reusable virtual table based on a query.

```sql
CREATE VIEW view_name AS
SELECT column1, column2
FROM table_name
WHERE condition;

-- Use it like a table
SELECT * FROM view_name;

-- Update a view
CREATE OR REPLACE VIEW view_name AS SELECT ...;

-- Delete a view
DROP VIEW view_name;
```

**Example:**
```sql
CREATE VIEW high_earners AS
SELECT name, department, salary
FROM employees
WHERE salary > 100000;
```
Now `SELECT * FROM high_earners;` always returns current high earners without rewriting the filter logic each time.

---

## 22. Transactions

Group multiple statements so they succeed or fail together (atomicity).

```sql
BEGIN TRANSACTION;   -- or START TRANSACTION;

UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;

COMMIT;      -- save changes permanently
-- or
ROLLBACK;    -- undo all changes since BEGIN if something went wrong

-- Savepoints (partial rollback)
SAVEPOINT sp1;
-- ... more statements ...
ROLLBACK TO sp1;
```

**Example:**
```sql
BEGIN TRANSACTION;
UPDATE inventory SET stock = stock - 1 WHERE product_id = 101;
INSERT INTO orders (product_id, quantity) VALUES (101, 1);
COMMIT;
```
Ensures the stock deduction and order insertion either both happen or neither does — preventing inconsistent data if one step fails.

---

## 23. Common Problem-Solving Patterns

Quick-reference templates for frequently asked query types.

### Find the Nth highest value
```sql
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET N-1;      -- e.g., OFFSET 2 for 3rd highest

-- Alternative using window function
SELECT salary FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
) t WHERE rnk = N;
```

### Find duplicate rows
```sql
SELECT column1, COUNT(*)
FROM table_name
GROUP BY column1
HAVING COUNT(*) > 1;
```

### Find records in one table but not another
```sql
SELECT a.* FROM table_a a
LEFT JOIN table_b b ON a.id = b.id
WHERE b.id IS NULL;
```

### Running total / cumulative sum
```sql
SELECT order_date, amount,
    SUM(amount) OVER (ORDER BY order_date) AS running_total
FROM orders;
```

### Pivot-style conditional aggregation
```sql
SELECT
    SUM(CASE WHEN gender = 'M' THEN 1 ELSE 0 END) AS male_count,
    SUM(CASE WHEN gender = 'F' THEN 1 ELSE 0 END) AS female_count
FROM students;
```

### Percentage of total
```sql
SELECT department,
    SUM(salary) AS dept_total,
    SUM(salary) * 100.0 / (SELECT SUM(salary) FROM employees) AS pct_of_total
FROM employees
GROUP BY department;
```

### Classification / bucketing (like the triangle problem)
```sql
SELECT
    CASE
        WHEN <invalid condition>       THEN 'Reject'
        WHEN <most specific match>     THEN 'Label A'
        WHEN <less specific match>     THEN 'Label B'
        ELSE 'Default Label'
    END AS classification
FROM table_name;
```

---

## Master Clause Order Cheat Sheet

SQL clauses must be **written** in this order:

```sql
SELECT ...
FROM ...
JOIN ...
WHERE ...
GROUP BY ...
HAVING ...
ORDER BY ...
LIMIT ...
```

But they are **logically executed** in this order:

```
FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```

This is why you can't reference a `SELECT` alias in `WHERE` (it hasn't been computed yet), but you often can in `ORDER BY` (it has, by that point).

---

*This guide covers standard SQL (ANSI SQL) with notes where MySQL, PostgreSQL, SQL Server, or Oracle syntax differs. Practice each pattern against a real table to build intuition.*
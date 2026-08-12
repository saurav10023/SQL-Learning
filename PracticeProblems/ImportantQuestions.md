# 50 Classic SQL Interview Problems — Practice & Review

Moderate → Advanced level problems, grouped by pattern. Each entry has: **Problem**, **Key Idea** (the trick/technique), and **Solution**. Work through them top to bottom — later sections build on techniques from earlier ones.

Assume a generic `employees(id, name, salary, department_id, manager_id, hire_date)` table unless a problem states otherwise.

---

## Section A — Ranking, Nth Highest & Top-N (1–8)

### 1. Find the Nth highest salary
**Key Idea:** `DENSE_RANK()` handles ties correctly (unlike `LIMIT/OFFSET`, which mis-ranks when duplicates exist).
```sql
SELECT salary FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
) t
WHERE rnk = 3;   -- 3rd highest
```

### 2. Find top 3 earners in each department
**Key Idea:** `PARTITION BY` resets ranking per group.
```sql
SELECT * FROM (
    SELECT name, department_id, salary,
        DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rnk
    FROM employees
) t
WHERE rnk <= 3;
```

### 3. Find the employee(s) with the highest salary in each department
**Key Idea:** Same as #2 but `rnk = 1` — handles ties by returning multiple winners.
```sql
SELECT * FROM (
    SELECT name, department_id, salary,
        RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rnk
    FROM employees
) t
WHERE rnk = 1;
```

### 4. Find the 2nd highest salary WITHOUT using LIMIT/OFFSET/TOP
**Key Idea:** Classic no-window-function fallback — filter out the max, then take max of the rest.
```sql
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

### 5. Rank products by sales within each category, breaking ties alphabetically
**Key Idea:** Add a second `ORDER BY` key inside the window function.
```sql
SELECT product_name, category, sales,
    ROW_NUMBER() OVER (PARTITION BY category ORDER BY sales DESC, product_name ASC) AS rnk
FROM products;
```

### 6. Find employees who earn more than their own manager
**Key Idea:** Self-join on `manager_id = id`.
```sql
SELECT e.name AS employee, e.salary, m.name AS manager, m.salary AS manager_salary
FROM employees e
JOIN employees m ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

### 7. Find each customer's 2 most recent orders
**Key Idea:** `ROW_NUMBER` partitioned by customer, ordered by date descending.
```sql
SELECT * FROM (
    SELECT customer_id, order_id, order_date,
        ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC) AS rn
    FROM orders
) t
WHERE rn <= 2;
```

### 8. Find the department with the highest average salary
**Key Idea:** Aggregate, then sort and limit to 1 — or use `RANK()` if ties matter.
```sql
SELECT department_id, AVG(salary) AS avg_salary
FROM employees
GROUP BY department_id
ORDER BY avg_salary DESC
LIMIT 1;
```

---

## Section B — Duplicates (9–13)

### 9. Find duplicate rows (same value repeated)
**Key Idea:** `GROUP BY` the column(s), filter with `HAVING COUNT(*) > 1`.
```sql
SELECT email, COUNT(*) AS cnt
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;
```

### 10. Delete duplicate rows, keeping only one copy
**Key Idea:** Rank duplicates with `ROW_NUMBER()`, delete everything except `rn = 1`.
```sql
WITH ranked AS (
    SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
    FROM customers
)
DELETE FROM customers
WHERE id IN (SELECT id FROM ranked WHERE rn > 1);
```

### 11. Find emails that appear more than once, listing the duplicate IDs
**Key Idea:** Combine `COUNT() OVER()` as a window function instead of collapsing rows.
```sql
SELECT id, email FROM (
    SELECT id, email, COUNT(*) OVER (PARTITION BY email) AS cnt
    FROM customers
) t
WHERE cnt > 1;
```

### 12. Count how many times each value repeats **consecutively** in a sequence (e.g., login status)
**Key Idea:** Use `LAG()` to detect where the value changes, then a running sum to create group IDs, then count.
```sql
WITH flagged AS (
    SELECT *, CASE WHEN status = LAG(status) OVER (ORDER BY event_time) THEN 0 ELSE 1 END AS is_new_group
    FROM events
),
grouped AS (
    SELECT *, SUM(is_new_group) OVER (ORDER BY event_time) AS grp
    FROM flagged
)
SELECT status, grp, COUNT(*) AS consecutive_count
FROM grouped
GROUP BY status, grp;
```

### 13. Find rows that are full duplicates across multiple columns
**Key Idea:** Group by every column that defines "duplicate," not just one.
```sql
SELECT name, city, phone, COUNT(*)
FROM customers
GROUP BY name, city, phone
HAVING COUNT(*) > 1;
```

---

## Section C — Self-Joins & Row Comparisons (14–19)

### 14. Find pairs of employees with the same salary
**Key Idea:** Self-join with `e1.id < e2.id` to avoid duplicate pairs and self-pairing.
```sql
SELECT e1.name AS emp1, e2.name AS emp2, e1.salary
FROM employees e1
JOIN employees e2 ON e1.salary = e2.salary AND e1.id < e2.id;
```

### 15. Find managers who have more than 5 direct reports
**Key Idea:** Self-join or group directly by `manager_id`.
```sql
SELECT m.name AS manager, COUNT(e.id) AS direct_reports
FROM employees e
JOIN employees m ON e.manager_id = m.id
GROUP BY m.name
HAVING COUNT(e.id) > 5;
```

### 16. Compare each employee's salary to the previous hire's salary
**Key Idea:** `LAG()` fetches the prior row's value in an ordered sequence.
```sql
SELECT name, hire_date, salary,
    LAG(salary) OVER (ORDER BY hire_date) AS prev_salary,
    salary - LAG(salary) OVER (ORDER BY hire_date) AS salary_diff
FROM employees;
```

### 17. Find users who logged in on 3 or more **consecutive** days
**Key Idea:** Date minus `ROW_NUMBER()` (as an integer) stays constant for consecutive dates — this is the core "islands" trick.
```sql
WITH numbered AS (
    SELECT user_id, login_date,
        ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) AS rn
    FROM logins
),
grouped AS (
    SELECT user_id, login_date, DATE_SUB(login_date, INTERVAL rn DAY) AS grp
    FROM numbered
)
SELECT user_id, MIN(login_date) AS streak_start, MAX(login_date) AS streak_end, COUNT(*) AS streak_len
FROM grouped
GROUP BY user_id, grp
HAVING COUNT(*) >= 3;
```

### 18. Find employees who joined in the same month as their manager
**Key Idea:** Self-join, compare `EXTRACT(MONTH FROM ...)`.
```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
JOIN employees m ON e.manager_id = m.id
WHERE EXTRACT(MONTH FROM e.hire_date) = EXTRACT(MONTH FROM m.hire_date);
```

### 19. Find product pairs frequently bought together (market basket)
**Key Idea:** Self-join `order_items` on `order_id`, forcing `product_id_1 < product_id_2` to avoid duplicate/reversed pairs.
```sql
SELECT a.product_id AS product_1, b.product_id AS product_2, COUNT(*) AS times_bought_together
FROM order_items a
JOIN order_items b ON a.order_id = b.order_id AND a.product_id < b.product_id
GROUP BY a.product_id, b.product_id
ORDER BY times_bought_together DESC;
```

---

## Section D — Gaps & Islands (20–24)

### 20. Find missing IDs in a sequence (e.g., 1,2,4,5 → missing 3)
**Key Idea:** Compare each ID to the previous ID using `LAG()`; a gap exists where the difference isn't 1.
```sql
SELECT (prev_id + 1) AS missing_start, (id - 1) AS missing_end
FROM (
    SELECT id, LAG(id) OVER (ORDER BY id) AS prev_id
    FROM records
) t
WHERE id - prev_id > 1;
```

### 21. Group consecutive integers into ranges (islands)
**Key Idea:** `id - ROW_NUMBER()` is constant within a consecutive run — same trick as Problem 17.
```sql
SELECT MIN(id) AS range_start, MAX(id) AS range_end
FROM (
    SELECT id, id - ROW_NUMBER() OVER (ORDER BY id) AS grp
    FROM records
) t
GROUP BY grp;
```

### 22. Find users with a login streak of 5+ consecutive days (generalized version of #17)
**Key Idea:** Identical pattern to #17, just changing the threshold — shows the pattern is reusable.
```sql
-- Reuse the CTE structure from Problem 17, change HAVING COUNT(*) >= 5
```

### 23. Find gaps between orders (days with zero orders) for a business
**Key Idea:** Same as #20 but applied to dates instead of IDs.
```sql
SELECT prev_date, order_date,
    DATEDIFF(order_date, prev_date) AS gap_days
FROM (
    SELECT order_date, LAG(order_date) OVER (ORDER BY order_date) AS prev_date
    FROM (SELECT DISTINCT order_date FROM orders) d
) t
WHERE DATEDIFF(order_date, prev_date) > 1;
```

### 24. Merge overlapping date ranges (e.g., booking periods)
**Key Idea:** Flag a new group whenever the current start_date is later than the running max end_date seen so far.
```sql
WITH flagged AS (
    SELECT *,
        CASE WHEN start_date > MAX(end_date) OVER (ORDER BY start_date ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING)
             THEN 1 ELSE 0 END AS is_new_group
    FROM bookings
),
grouped AS (
    SELECT *, SUM(is_new_group) OVER (ORDER BY start_date) AS grp
    FROM flagged
)
SELECT grp, MIN(start_date) AS merged_start, MAX(end_date) AS merged_end
FROM grouped
GROUP BY grp;
```

---

## Section E — Running Totals & Cumulative Aggregates (25–29)

### 25. Running total of daily sales
**Key Idea:** `SUM() OVER (ORDER BY ...)` without `PARTITION BY` accumulates across all rows.
```sql
SELECT order_date, daily_sales,
    SUM(daily_sales) OVER (ORDER BY order_date) AS running_total
FROM sales;
```

### 26. Running total per category (cumulative sum resets each group)
**Key Idea:** Add `PARTITION BY category` so the running sum restarts for each category.
```sql
SELECT category, order_date, sales,
    SUM(sales) OVER (PARTITION BY category ORDER BY order_date) AS running_total
FROM sales;
```

### 27. 3-day moving average of sales
**Key Idea:** `ROWS BETWEEN` defines a sliding frame instead of "everything so far".
```sql
SELECT order_date, sales,
    AVG(sales) OVER (ORDER BY order_date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS moving_avg_3d
FROM sales;
```

### 28. Find each customer's first purchase date and the amount
**Key Idea:** `ROW_NUMBER` partitioned by customer, ordered by date ascending, take `rn = 1`.
```sql
SELECT customer_id, order_date, amount
FROM (
    SELECT customer_id, order_date, amount,
        ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date ASC) AS rn
    FROM orders
) t
WHERE rn = 1;
```

### 29. Find the date on which cumulative sales first crossed 1,000,000
**Key Idea:** Compute running total, then filter to the first row where it exceeds the threshold.
```sql
SELECT order_date, running_total FROM (
    SELECT order_date,
        SUM(daily_sales) OVER (ORDER BY order_date) AS running_total
    FROM sales
) t
WHERE running_total >= 1000000
ORDER BY order_date
LIMIT 1;
```

---

## Section F — Date & Time Problems (30–34)

### 30. Calculate month-over-month revenue growth %
**Key Idea:** `LAG()` fetches last month's value; compute percentage change directly.
```sql
SELECT month, revenue,
    LAG(revenue) OVER (ORDER BY month) AS prev_month_revenue,
    ROUND((revenue - LAG(revenue) OVER (ORDER BY month)) * 100.0 / LAG(revenue) OVER (ORDER BY month), 2) AS growth_pct
FROM monthly_revenue;
```

### 31. Find average time gap between consecutive orders, per customer
**Key Idea:** `LAG()` on order_date, then average the differences.
```sql
WITH gaps AS (
    SELECT customer_id, order_date,
        DATEDIFF(order_date, LAG(order_date) OVER (PARTITION BY customer_id ORDER BY order_date)) AS gap_days
    FROM orders
)
SELECT customer_id, AVG(gap_days) AS avg_days_between_orders
FROM gaps
WHERE gap_days IS NOT NULL
GROUP BY customer_id;
```

### 32. Find employees whose check-out is more than 8 hours after check-in
**Key Idea:** Simple time arithmetic — `TIMESTAMPDIFF`/subtraction depending on dialect.
```sql
SELECT employee_id, check_in, check_out,
    TIMESTAMPDIFF(HOUR, check_in, check_out) AS hours_worked
FROM attendance
WHERE TIMESTAMPDIFF(HOUR, check_in, check_out) > 8;
```

### 33. Compare weekend vs weekday average sales
**Key Idea:** `CASE` classifies the day, then aggregate per bucket.
```sql
SELECT
    CASE WHEN DAYOFWEEK(order_date) IN (1,7) THEN 'Weekend' ELSE 'Weekday' END AS day_type,
    AVG(amount) AS avg_sales
FROM orders
GROUP BY day_type;
```

### 34. Find users who were active every single day in a given month (no gaps)
**Key Idea:** Count distinct active days per user and compare against the total days in that month.
```sql
SELECT user_id
FROM activity
WHERE MONTH(activity_date) = 6 AND YEAR(activity_date) = 2026
GROUP BY user_id
HAVING COUNT(DISTINCT activity_date) = DAY(LAST_DAY('2026-06-01'));
```

---

## Section G — String Manipulation (35–38)

### 35. Extract the domain from an email address
**Key Idea:** `SUBSTRING` + `LOCATE`/`POSITION` to split on `@`.
```sql
SELECT email, SUBSTRING(email, LOCATE('@', email) + 1) AS domain
FROM customers;
```

### 36. Find names that contain only vowels or have a repeated character pattern
**Key Idea:** `REGEXP` (MySQL/Postgres) for pattern-based filtering — more powerful than `LIKE`.
```sql
SELECT name FROM employees
WHERE name REGEXP '^[AEIOUaeiou]+$';          -- only vowels

SELECT name FROM employees
WHERE name REGEXP '(.)\\1';                    -- has any repeated consecutive character
```

### 37. Count how many times a substring appears within a column value
**Key Idea:** Trick — subtract the length of the string after removing the substring from the original length, then divide by substring length.
```sql
SELECT description,
    (LENGTH(description) - LENGTH(REPLACE(description, 'sql', ''))) / LENGTH('sql') AS occurrences
FROM articles;
```

### 38. Reverse a string without using REVERSE()
**Key Idea:** Recursive CTE that peels off characters one at a time — tests recursive thinking, not just syntax memory.
```sql
WITH RECURSIVE reversed AS (
    SELECT name, RIGHT(name, 1) AS rev_str, LENGTH(name) - 1 AS remaining
    FROM employees
    UNION ALL
    SELECT name, rev_str || SUBSTRING(name, remaining, 1), remaining - 1
    FROM reversed
    WHERE remaining > 0
)
SELECT name, rev_str FROM reversed WHERE remaining = 0;
```

---

## Section H — Tricky Aggregation & Pivoting (39–44)

### 39. Find the department contributing the highest total salary cost
**Key Idea:** Straightforward `SUM` + `GROUP BY` + sort — the "trick" is not overcomplicating it.
```sql
SELECT department_id, SUM(salary) AS total_cost
FROM employees
GROUP BY department_id
ORDER BY total_cost DESC
LIMIT 1;
```

### 40. Find employees earning above their own department's average (without a CTE)
**Key Idea:** Correlated subquery — the inner query re-runs per outer row, filtered by matching department.
```sql
SELECT e1.name, e1.salary, e1.department_id
FROM employees e1
WHERE e1.salary > (
    SELECT AVG(e2.salary) FROM employees e2 WHERE e2.department_id = e1.department_id
);
```

### 41. Pivot rows into columns (e.g., yearly sales per product as columns)
**Key Idea:** Conditional aggregation — `SUM(CASE WHEN ...)` per target column, since standard SQL has no universal PIVOT.
```sql
SELECT product_id,
    SUM(CASE WHEN year = 2024 THEN sales ELSE 0 END) AS sales_2024,
    SUM(CASE WHEN year = 2025 THEN sales ELSE 0 END) AS sales_2025,
    SUM(CASE WHEN year = 2026 THEN sales ELSE 0 END) AS sales_2026
FROM yearly_sales
GROUP BY product_id;
```

### 42. Unpivot columns into rows (opposite of #41)
**Key Idea:** `UNION ALL` one SELECT per original column, each labeling which column it came from.
```sql
SELECT product_id, '2024' AS year, sales_2024 AS sales FROM sales_wide
UNION ALL
SELECT product_id, '2025' AS year, sales_2025 AS sales FROM sales_wide
UNION ALL
SELECT product_id, '2026' AS year, sales_2026 AS sales FROM sales_wide;
```

### 43. Calculate each product's % contribution to total category revenue
**Key Idea:** Window `SUM() OVER (PARTITION BY ...)` gives the group total *on the same row* — no self-join needed.
```sql
SELECT product_name, category, revenue,
    ROUND(revenue * 100.0 / SUM(revenue) OVER (PARTITION BY category), 2) AS pct_of_category
FROM products;
```

### 44. Find the median salary (no built-in MEDIAN function)
**Key Idea:** Rank rows, then average the middle one/two depending on odd/even count.
```sql
WITH ordered AS (
    SELECT salary,
        ROW_NUMBER() OVER (ORDER BY salary) AS rn,
        COUNT(*) OVER () AS total
    FROM employees
)
SELECT AVG(salary) AS median_salary
FROM ordered
WHERE rn IN ((total + 1) / 2, (total + 2) / 2);
```

---

## Section I — Hierarchy & Advanced Graph-Style Problems (45–50)

### 45. Find all subordinates (direct + indirect) of a given manager
**Key Idea:** Recursive CTE — anchor on the manager, recursively join to find each level of reports.
```sql
WITH RECURSIVE subordinates AS (
    SELECT id, name, manager_id FROM employees WHERE manager_id = 101   -- starting manager's ID
    UNION ALL
    SELECT e.id, e.name, e.manager_id
    FROM employees e
    JOIN subordinates s ON e.manager_id = s.id
)
SELECT * FROM subordinates;
```

### 46. Find the reporting chain (path to the top) for a given employee
**Key Idea:** Recursive CTE going upward instead of downward — join on `manager_id` in the opposite direction.
```sql
WITH RECURSIVE chain AS (
    SELECT id, name, manager_id, 1 AS level FROM employees WHERE id = 55   -- starting employee
    UNION ALL
    SELECT e.id, e.name, e.manager_id, c.level + 1
    FROM employees e
    JOIN chain c ON e.id = c.manager_id
)
SELECT * FROM chain ORDER BY level DESC;
```

### 47. Friend recommendation: find "friends of friends" who aren't already friends
**Key Idea:** Two-hop self-join on a `friends(user_id, friend_id)` table, then exclude existing direct friendships.
```sql
SELECT DISTINCT f1.user_id, f2.friend_id AS suggested_friend
FROM friends f1
JOIN friends f2 ON f1.friend_id = f2.user_id
WHERE f1.user_id != f2.friend_id
AND NOT EXISTS (
    SELECT 1 FROM friends f3
    WHERE f3.user_id = f1.user_id AND f3.friend_id = f2.friend_id
);
```

### 48. Find employees whose salary is a "local maximum" (higher than the row before and after, ordered by hire_date)
**Key Idea:** Combine `LAG` and `LEAD` in one filter condition.
```sql
SELECT name, hire_date, salary FROM (
    SELECT name, hire_date, salary,
        LAG(salary) OVER (ORDER BY hire_date) AS prev_sal,
        LEAD(salary) OVER (ORDER BY hire_date) AS next_sal
    FROM employees
) t
WHERE salary > prev_sal AND salary > next_sal;
```

### 49. Rank employees by salary with NO gaps after ties (dense ranking) and show how many share each rank
**Key Idea:** Combine `DENSE_RANK()` with a `COUNT() OVER (PARTITION BY ...)` on the rank itself.
```sql
SELECT name, salary, drnk,
    COUNT(*) OVER (PARTITION BY drnk) AS tied_with_count
FROM (
    SELECT name, salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS drnk
    FROM employees
) t;
```

### 50. Find customers who have purchased every single product in the catalog ("relational division")
**Key Idea:** Classic relational-division pattern — count distinct products each customer bought, and compare to the total product count.
```sql
SELECT customer_id
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY customer_id
HAVING COUNT(DISTINCT oi.product_id) = (SELECT COUNT(*) FROM products);
```

---

## How to Use This File for Review

1. **First pass:** Read only the "Problem" and "Key Idea" for each — try to write the query yourself before looking at the solution.
2. **Second pass:** Focus on Sections C, D, and I (self-joins, gaps/islands, hierarchy) — these trip up most candidates because the trick isn't obvious from syntax alone.
3. **Pattern recognition, not memorization:** Notice how the *same* techniques repeat:
   - `ROW_NUMBER()` + subtraction → gaps & islands (Problems 17, 21, 22)
   - `LAG()`/`LEAD()` → comparing adjacent rows (Problems 6, 16, 30, 31, 48)
   - `PARTITION BY` + window aggregate → per-group stats without collapsing rows (Problems 2, 26, 43)
   - Self-join with `id1 < id2` → avoiding duplicate/reversed pairs (Problems 14, 19)
   - Recursive CTE → any hierarchy or "chain" traversal (Problems 45, 46)
4. **Explain out loud:** In real interviews, narrate your *approach* before writing SQL — interviewers weight reasoning as much as correct syntax.

*Pairs with: `SQL_Complete_Syntax_Guide.md` for the underlying clause/function reference.*
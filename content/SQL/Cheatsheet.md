
Random point:
- MYSQL is case sensitive at some places. Like table name in windows it isnt but linux/unix it is.(Because MySQL stores databases and tables as directories and files on the hard drive, its identifier case sensitivity mirrors the underlying host operating system).Column names, column aliases, and index names are **case-insensitive** across all operating systems and versions.  Most default MySQL installations use a collation ending in `_ci` (such as `utf8mb4_0900_ai_ci`), meaning **Case-Insensitive**. A search for 'John' matches 'john', 'JOHN', and 'JoHn'
- 

1. Basic filtering + CASE
Involves 
`WHERE`, `LIKE`, `BETWEEN`, `CASE WHEN`, null handling

CASE SYNTAX

```sql 

SELECT 
  employee_id,
  CASE status
    WHEN 'active' THEN 'Currently Working'
    WHEN 'inactive' THEN 'Not Working'
    WHEN 'retired' THEN 'Retired'
    ELSE 'Unknown'
  END AS status_label
FROM Employees

```

How to handle nulls
```sql
-- Option 1: Check for NULL explicitly
CASE
  WHEN employee_id IS NULL THEN 0
  WHEN employee_id % 2 = 1 AND name NOT LIKE 'M%' THEN salary
  ELSE 0
END

-- Option 2: Use COALESCE to replace NULL with default
CASE
  WHEN COALESCE(employee_id, 0) % 2 = 1 AND name NOT LIKE 'M%' THEN salary
  ELSE 0
END

-- Option 3: Use IFNULL
CASE
  WHEN IFNULL(employee_id, 0) % 2 = 1 AND name NOT LIKE 'M%' THEN salary
  ELSE 0
END

```

How is Null counted:

Given:

|value|
|---|
|10|
|NULL|
|20|

COUNT(*)        -- 3  - Count(*)  
COUNT(value)    -- 2
SUM(value)      -- 30
AVG(value)      -- 15
MIN(value)      -- 10
MAX(value)      -- 20

price * quantity - If either is NULL, the result is NULL.

NULL = NULL      -- unknown, not true
NULL <> 5        -- unknown
NULL > 10        -- unknown

NULLs in `NOT IN` can break your query

```sql
SELECT user_id
FROM users
WHERE user_id NOT IN (
  SELECT user_id
  FROM banned_users
);

```


```sql
SELECT u.user_id FROM users u WHERE NOT EXISTS (  SELECT 1  FROM banned_users b  WHERE b.user_id = u.user_id);
```

NULLs in grouping

```sql
SELECT city, COUNT(*)
FROM users
GROUP BY city;
```

All rows where `city IS NULL` form one group.


2. Joins

INNER JOIN
LEFT JOIN
RIGHT JOIN
FULL OUTER JOIN
CROSS JOIN
SELF JOIN
ANTI JOIN - Find rows in one table that do **not** exist in another.

```sql
SELECT c.customer_id
FROM customers c
LEFT JOIN orders o
  ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;

OTHERWISE SAFER

SELECT c.customer_id
FROM customers c
WHERE NOT EXISTS (
  SELECT 1
  FROM orders o
  WHERE o.customer_id = c.customer_id
);

```


  [1907. Count Salary Categories](https://leetcode.com/problems/count-salary-categories/)
  
  When you want the output to have 0 count also you cannot use group by 
```sql
select "High Salary" as category,
SUM(CASE WHEN income>50000 THEN 1 ELSE 0 END) AS accounts_count
FROM
ACCOUNTS
UNION
select "Average Salary" as category,
SUM(CASE WHEN income>=20000 AND INCOME<=50000 THEN 1 ELSE 0 END) AS accounts_count
FROM
ACCOUNTS
UNION
select "Low Salary" as category,
SUM(CASE WHEN income<20000 THEN 1 ELSE 0 END) AS accounts_count
FROM
ACCOUNTS
```


 extract date in a format - DATE_FORMAT(trans_date, '%Y-%m') AS month 


explain these

ROW_NUMBER, RANK, DENSE_RANK; top-N per group


```sql
select
(
select distinct salary as SecondHighestSalary
from Employee
order by Salary desc
limit 1 offset 1 
) 
as SecondHighestSalary
```


Important: even if two people have the same sales, `ROW_NUMBER()` still gives different numbers.
Use it when ties should share the same rank and you care about real competition-style ranking.
`DENSE_RANK()` also gives the same rank to ties, but does **not** skip numbers.

ROW_NUMBER = no ties, always unique  
RANK = ties share rank, skips numbers  
DENSE_RANK = ties share rank, no skipped numbers

```sql
LAG(amount, 2, 0) OVER (
    PARTITION BY user_id
    ORDER BY transaction_date
) AS amount_two_rows_before
```

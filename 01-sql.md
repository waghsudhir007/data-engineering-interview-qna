# SQL Interview Questions

Simple answers for a junior data engineer interview. Practice speaking the "Say this" lines out loud, then understand the Hindi meaning.

### Q1. What are the types of JOINs in SQL?
**Say this:** "A JOIN combines rows from two tables using a common column. INNER JOIN gives only matching rows. LEFT JOIN gives all rows from the left table, and matching rows from the right table. RIGHT JOIN and FULL JOIN work in a similar way."
**Matlab (Hindi):** JOIN do table ko common column se jodta hai. INNER me sirf match wale rows aate hain. LEFT me left table ke sab rows aate hain, match na ho to right side NULL aata hai.
**Example:**
```sql
SELECT e.name, d.dept_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id;
```
**Follow-up trap:** They may ask which JOIN you used in practice — answer honestly, for example INNER and LEFT JOIN in your practice projects.

### Q2. What is the difference between WHERE and HAVING?
**Say this:** "WHERE filters rows before grouping. HAVING filters groups after GROUP BY. So WHERE cannot use aggregate functions like SUM or COUNT, but HAVING can."
**Matlab (Hindi):** WHERE pehle ek-ek row ko filter karta hai. HAVING group banne ke baad filter karta hai, isliye HAVING me SUM, COUNT chal sakta hai.
**Example:**
```sql
SELECT city, SUM(amount) AS total
FROM sales
WHERE amount > 40
GROUP BY city
HAVING SUM(amount) > 100;
```

### Q3. What does GROUP BY do?
**Say this:** "GROUP BY puts rows with the same value into one group. Then we use functions like COUNT, SUM and AVG on each group. For example, total sales for each city."
**Matlab (Hindi):** GROUP BY same value wale rows ko ek group me rakhta hai. Phir har group par total, count ya average nikal sakte hain.
**Example:**
```sql
SELECT city, COUNT(*) AS orders, SUM(amount) AS total
FROM sales
GROUP BY city;
```
**Follow-up trap:** Every column in SELECT that is not inside an aggregate should normally be in GROUP BY.

### Q4. What is the difference between DELETE, TRUNCATE and DROP?
**Say this:** "DELETE removes selected rows, and we can use WHERE with it. TRUNCATE removes all rows quickly, but keeps the table structure. DROP removes the full table, including its structure."
**Matlab (Hindi):** DELETE chune hue rows hatata hai. TRUNCATE saare rows hatata hai lekin table bacha rehta hai. DROP pura table hi hata deta hai.
**Follow-up trap:** In SQL Server, TRUNCATE usually cannot be used if a foreign key references the table — say you would check before using it.

### Q5. What is the difference between a primary key and a foreign key?
**Say this:** "A primary key uniquely identifies each row in a table. It cannot be NULL and cannot repeat. A foreign key is a column in one table that points to the primary key of another table. It keeps the relation between tables correct."
**Matlab (Hindi):** Primary key har row ki unique pehchan hai, repeat ya NULL nahi hota. Foreign key dusri table ki primary key se link karta hai.

### Q6. How do you find and remove duplicate rows?
**Say this:** "First I find duplicates using GROUP BY and HAVING COUNT greater than one. Then I keep one row, for example the smallest id, and delete the extra rows. I always check the data first before deleting anything."
**Matlab (Hindi):** Pehle GROUP BY se duplicate dhoondho. Phir ek row rakho, baaki extra rows delete karo. Delete se pehle data check karna zaroori hai.
**Example:**
```sql
-- Find duplicates (standard SQL / SQLite)
SELECT customer, amount, COUNT(*) AS c
FROM orders
GROUP BY customer, amount
HAVING COUNT(*) > 1;

-- Keep only one row per duplicate group
SELECT MIN(id) AS id, customer, amount
FROM orders
GROUP BY customer, amount;
```

### Q7. How do you find the second highest salary?
**Say this:** "I find the maximum salary first. Then I find the maximum salary that is smaller than that maximum. This also works correctly if two people have the same highest salary."
**Matlab (Hindi):** Pehle sabse zyada salary nikalo. Phir usse chhoti sabse zyada salary nikalo — wahi second highest hai.
**Example:**
```sql
-- Standard SQL / SQLite (also works in SQL Server)
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```
In SQL Server (T-SQL), another way is `SELECT TOP 1 salary FROM (SELECT DISTINCT TOP 2 salary FROM employees ORDER BY salary DESC) t ORDER BY salary ASC;` — note `TOP` is T-SQL, while SQLite/PostgreSQL use `LIMIT ... OFFSET 1`.
**Follow-up trap:** If they ask for the employee name also, first find the salary value, then match it back to the employees table.

### Q8. What is the difference between UNION and UNION ALL?
**Say this:** "Both combine the results of two SELECT queries. UNION removes duplicate rows. UNION ALL keeps all rows, so it is usually faster. Both queries must have the same number of columns."
**Matlab (Hindi):** Dono do result ko jodte hain. UNION duplicate hata deta hai, UNION ALL sab rows rakhta hai isliye tez hota hai.
**Example:**
```sql
SELECT city FROM customers
UNION ALL
SELECT city FROM suppliers;
```

### Q9. What is the difference between a subquery and a JOIN?
**Say this:** "A subquery is a query inside another query. A JOIN combines two tables side by side. I use a JOIN when I need columns from both tables, and a subquery when I only need a value or a filtered list."
**Matlab (Hindi):** Subquery matlab ek query ke andar dusri query. JOIN matlab do table ko side-by-side jodna. Dono table ke column chahiye to JOIN, sirf value chahiye to subquery.

### Q10. What are window functions? Explain ROW_NUMBER and RANK.
**Say this:** "A window function does a calculation over a set of rows, but it does not collapse them into one row like GROUP BY. ROW_NUMBER gives a unique number to every row. RANK gives the same rank to equal values, and then skips the next number."
**Matlab (Hindi):** Window function har row ko rakhta hai, group ki tarah ek row nahi banata. ROW_NUMBER har row ko alag number deta hai. RANK barabar value ko same rank deta hai.
**Example:**
```sql
SELECT name, salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn,
       RANK()       OVER (ORDER BY salary DESC) AS rnk
FROM employees;
```
**Follow-up trap:** DENSE_RANK is like RANK but does not skip numbers after a tie.

### Q11. How do you use CASE in SQL?
**Say this:** "CASE works like if-else inside a query. It checks conditions one by one and returns a value. I use it to make categories, for example High or Normal salary."
**Matlab (Hindi):** CASE query ke andar if-else jaisa hai. Condition check karke alag-alag value deta hai, jaise category banana.
**Example:**
```sql
SELECT name,
       CASE WHEN salary >= 60000 THEN 'High'
            ELSE 'Normal'
       END AS salary_band
FROM employees;
```

### Q12. How do you handle NULL values in SQL?
**Say this:** "NULL means the value is missing or unknown. We cannot check it with equal to, we use IS NULL or IS NOT NULL. To show a default value instead of NULL, I use COALESCE."
**Matlab (Hindi):** NULL matlab value nahi hai. Isko `= NULL` se check nahi karte, `IS NULL` use karte hain. Default value dikhane ke liye COALESCE use hota hai.
**Example:**
```sql
SELECT name, COALESCE(phone, 'Not available') AS phone
FROM employees
WHERE phone IS NOT NULL;
```
Note: `COALESCE` works in standard SQL, SQLite and SQL Server. SQL Server also has `ISNULL(phone, 'Not available')` for two values.
**Follow-up trap:** `COUNT(column)` skips NULLs, but `COUNT(*)` counts all rows.

### Q13. What is an index in SQL? Why is it used?
**Say this:** "An index helps the database find rows faster, like an index page in a book. It makes SELECT queries faster on big tables. But it takes extra space, and INSERT or UPDATE can become a little slower."
**Matlab (Hindi):** Index book ke index page jaisa hai — data jaldi milta hai. Lekin jagah zyada lagti hai aur data daalna thoda slow ho sakta hai.
**Follow-up trap:** Do not say "index on every column" — indexes help most on columns used often in WHERE and JOIN.

### Q14. What is the order of execution of a SQL query?
**Say this:** "SQL does not run in the order we write it. First FROM and JOIN, then WHERE, then GROUP BY, then HAVING, then SELECT, and ORDER BY and LIMIT come last. This is why we cannot use a SELECT alias in WHERE."
**Matlab (Hindi):** Query likhne ke order me nahi chalti. Pehle table (FROM), phir WHERE, GROUP BY, HAVING, phir SELECT, aur sabse last me ORDER BY aata hai.
**Example:**
```sql
-- Written order: SELECT -> FROM -> WHERE -> GROUP BY -> HAVING -> ORDER BY
-- Runs roughly:  FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> ORDER BY
SELECT city, SUM(amount) AS total
FROM sales
WHERE amount > 40
GROUP BY city
HAVING SUM(amount) > 100
ORDER BY total DESC;
```
Note: In SQL Server (T-SQL), use `SELECT TOP 10 ...` instead of `LIMIT 10` at the end.

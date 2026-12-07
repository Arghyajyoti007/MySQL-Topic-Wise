# SQL Day 1 -- Diagnostic Mock Interview

**Target:** Data Analyst / BI Analyst interviews\
**SQL dialect:** MySQL\
**Result:** **88/100 -- Ready range**\
**Format:** 20-question diagnostic, with answers, corrections and key
takeaways.

> Note: The submitted answers below are reproduced where the exact query
> was available in the session; otherwise, they are concise summaries of
> the submitted approach. Corrected queries show the interview-ready
> version.

------------------------------------------------------------------------

## 1. SQL Fundamentals

### Q1. Retrieve IT employees earning more than 60,000.

**Your answer**

``` sql
SELECT employee_name
FROM Employee
WHERE department = "IT" AND salary > 60,000;
```

**Correction**

``` sql
SELECT employee_name
FROM Employees
WHERE department = 'IT'
  AND salary > 60000;
```

**Feedback:** Correct filtering logic. `60,000` is not a valid numeric
literal in SQL; write `60000`. Single quotes are the standard delimiter
for string values.

**Score:** 3.5/4

### Q2. Find the second-highest distinct salary.

**Your answer:** Used a CTE with
`DENSE_RANK() OVER (ORDER BY salary DESC)` and filtered for rank 2.

**Correct pattern**

``` sql
WITH salary_ranks AS (
    SELECT employee_name, salary,
           DENSE_RANK() OVER (ORDER BY salary DESC) AS salary_rank
    FROM Employees
)
SELECT employee_name, salary
FROM salary_ranks
WHERE salary_rank = 2;
```

**Feedback:** Correct. `DENSE_RANK()` gives tied salaries the same rank
and does not skip the next rank.

**Score:** 4/4

### Q3. Explain `COUNT(*)` versus `COUNT(salary)`.

**Your answer:** Correctly explained that `COUNT(*)` counts rows, while
`COUNT(salary)` counts non-NULL salary values.

**Correction / key point:** No query correction needed. For the
diagnostic data, the counts were 6 rows versus 4 non-NULL salary values.

**Score:** 4/4

### Q4. Explain `DELETE`, `TRUNCATE` and `DROP`.

**Your answer:** Correctly distinguished deleting rows, truncating table
data and dropping the table.

**Correction / key points:** - `DELETE` supports `WHERE`; table
structure remains. - `TRUNCATE` removes all rows; table structure
remains. - `DROP` removes the table itself. - In MySQL, `TRUNCATE` and
`DROP` are DDL operations with implicit-commit behaviour; ordinary
transaction rollback generally cannot undo them. `DELETE` may be rolled
back before commit when using a transactional engine such as InnoDB.

**Score:** 3/4

### Q5. Find employees whose salary is between 50,000 and 70,000.

**Your answer:** Correctly used `BETWEEN 50000 AND 70000`.

**Correct pattern**

``` sql
SELECT employee_name, salary
FROM Employees
WHERE salary BETWEEN 50000 AND 70000;
```

**Feedback:** `BETWEEN` is inclusive at both ends. The expected result
contains four employees.

**Score:** 4/4

------------------------------------------------------------------------

## 2. Joins and Aggregations

### Q6. Return employees and their department names using an INNER JOIN.

**Your answer**

``` sql
SELECT e.employee_name, d.department_name
FROM Employees e
INNER JOIN Departments d
    ON e.department_id = d.department_id;
```

**Correction / feedback:** The query is correct, but an `INNER JOIN`
excludes employees without a matching department. Karan's unmatched
record does **not** appear with a NULL department; it is excluded.

**Score:** 4/5

### Q7. Return every employee, including employees without an assigned department.

**Your answer**

``` sql
SELECT e.employee_name, d.department_name
FROM Employees e
LEFT JOIN Departments d
    ON e.department_id = d.department_id;
```

**Feedback:** Correct. Karan remains in the result with a NULL
department name. Departments with no employees are not included because
`Employees` is the left table.

**Score:** 5/5

### Q8. Join Employees, Departments and Managers, retaining employees without a manager.

**Your answer:** Used an `INNER JOIN` to Departments and a `LEFT JOIN`
to Managers.

**Correct pattern**

``` sql
SELECT e.employee_name,
       d.department_name,
       m.manager_name
FROM Employees e
INNER JOIN Departments d
    ON e.department_id = d.department_id
LEFT JOIN Managers m
    ON e.manager_id = m.manager_id;
```

**Feedback:** Correct join strategy. Employees without a matching
manager remain in the output, with NULL manager details.

**Score:** 5/5

### Q9. Calculate average salary by department.

**Your answer:** Correctly used `AVG(salary)` with
`GROUP BY department`.

**Correct pattern**

``` sql
SELECT department, AVG(salary) AS avg_salary
FROM Employees
GROUP BY department;
```

**Feedback:** `GROUP BY` creates one result row per department. `AVG()`
ignores NULL salary values.

**Score:** 5/5

### Q10. Return departments whose average salary is above 50,000.

**Your answer:** Correctly used `HAVING AVG(salary) > 50000`.

**Correct pattern**

``` sql
SELECT department, AVG(salary) AS avg_salary
FROM Employees
GROUP BY department
HAVING AVG(salary) > 50000;
```

**Feedback:** `WHERE` filters individual rows before grouping; `HAVING`
filters groups after aggregation.

**Score:** 5/5

### Q11. Return departments with more than two employees.

**Your answer:** Correctly used `COUNT(employee_id)`, `GROUP BY` and
`HAVING`.

**Correct pattern**

``` sql
SELECT department, COUNT(employee_id) AS employee_count
FROM Employees
GROUP BY department
HAVING COUNT(employee_id) > 2;
```

**Feedback:** Correct. `COUNT(employee_id)` ignores NULL employee IDs;
`COUNT(*)` counts rows. They are equivalent here if `employee_id` is a
non-NULL primary key.

**Score:** 5/5

------------------------------------------------------------------------

## 3. Subqueries and CTEs

### Q12. Find employees earning more than the company's overall average salary.

**Your answer:** Tried a CTE and a scalar subquery. The final attempt
referenced `overall_avg_salary` as though it were a table/CTE, but it
had not been defined.

**Correct query**

``` sql
SELECT employee_name, salary
FROM Employees
WHERE salary > (
    SELECT AVG(salary)
    FROM Employees
);
```

**Feedback:** The inner query returns one scalar value: the company's
average salary. The outer query compares each employee's salary against
that value. For the diagnostic data, the average is 57,500.

**Score:** 3/5

### Q13. Find employees earning more than their own department's average salary, using a correlated subquery.

**Your answer:** Used a valid JOIN to a derived table containing
department averages, rather than a correlated subquery.

**Correct correlated-subquery version**

``` sql
SELECT e1.employee_name, e1.department, e1.salary
FROM Employees e1
WHERE e1.salary > (
    SELECT AVG(e2.salary)
    FROM Employees e2
    WHERE e2.department = e1.department
);
```

**Feedback:** Your JOIN approach can solve the business problem, but it
does not meet the specific correlated-subquery requirement. A subquery
is correlated when it references a column from the outer query
(`e1.department` here).

**Score:** 3.5/5

------------------------------------------------------------------------

## 4. Window Functions

### Q14. Use a CTE and `DENSE_RANK()` to return employees with the second-highest salary overall.

**Your answer**

``` sql
WITH salary_ranks AS (
    SELECT employee_name, salary, department,
           DENSE_RANK() OVER (
               ORDER BY salary DESC
           ) AS salary_rank
    FROM Employees
)
SELECT employee_name, salary
FROM salary_ranks
WHERE salary_rank = 2;
```

**Feedback:** Correct. `DENSE_RANK()` assigns equal salaries the same
rank. The result includes both employees tied at the second-highest
salary.

**Score:** 4.5/5

### Q15. Rank employees separately within each department.

**Your answer**

``` sql
SELECT employee_name, department, salary,
       DENSE_RANK() OVER (
           PARTITION BY department
           ORDER BY salary DESC
       ) AS dept_salary_rank
FROM Employees;
```

**Feedback:** Correct. `PARTITION BY` resets the ranking for each
department. It does not remove rows; every employee remains in the
result.

**Score:** 4.5/5

### Q16. Return the highest-paid employee in each department using `ROW_NUMBER()`.

**Your answer:** Used a CTE with `ROW_NUMBER()` partitioned by
department and filtered for row number 1.

**Correct pattern**

``` sql
WITH ranked_employees AS (
    SELECT employee_id, employee_name, department, salary,
           ROW_NUMBER() OVER (
               PARTITION BY department
               ORDER BY salary DESC, employee_id ASC
           ) AS rn
    FROM Employees
)
SELECT employee_name, department, salary
FROM ranked_employees
WHERE rn = 1;
```

**Feedback:** `ROW_NUMBER()` assigns a unique sequence, so only one row
is selected per department. Add a tie-breaker such as `employee_id` to
make the choice deterministic. Use `DENSE_RANK()` instead if all
employees tied for the highest salary should be returned.

**Score:** 4/5

### Q17. Show each employee alongside their department's average salary.

**Your answer**

``` sql
SELECT employee_name, department, salary,
       AVG(salary) OVER (
           PARTITION BY department
       ) AS dept_salary_avg
FROM Employees;
```

**Feedback:** Correct. Unlike a grouped aggregate, the window function
retains every employee row and adds the department average alongside it.

**Score:** 4.5/5

### Q18. Return employees with the second-highest salary in each department using `DENSE_RANK()`.

**Your answer**

``` sql
WITH salary_ranks AS (
    SELECT employee_name,
           department,
           salary,
           DENSE_RANK() OVER (
               PARTITION BY department
               ORDER BY salary DESC
           ) AS dept_salary_rank
    FROM Employees
)
SELECT employee_name,
       department,
       salary,
       dept_salary_rank
FROM salary_ranks
WHERE dept_salary_rank = 2;
```

**Feedback:** Fully correct. If two employees share the second-highest
salary, both receive rank 2 and both are returned. A department with
fewer than two distinct salary values has no rank 2.

**Score:** 5/5

### Q19. Use `LAG()` to compare each employee's salary with the previous salary in their department.

**Your answer**

``` sql
WITH salary_details AS (
    SELECT employee_name,
           department,
           salary,
           LAG() OVER (
               PARTITION BY department
               ORDER BY salary DESC
           ) AS prev_salary
    FROM Employees
)
SELECT employee_name,
       department,
       salary,
       prev_salary,
       COALESCE(prev_salary - salary, 0) AS salary_diff
FROM salary_details;
```

**Correction**

``` sql
WITH salary_details AS (
    SELECT employee_id,
           employee_name,
           department,
           salary,
           LAG(salary) OVER (
               PARTITION BY department
               ORDER BY salary DESC, employee_id ASC
           ) AS prev_salary
    FROM Employees
)
SELECT employee_name,
       department,
       salary,
       prev_salary,
       prev_salary - salary AS salary_diff
FROM salary_details;
```

**Feedback:** Your explanation of `LAG()` was correct: it retrieves a
value from a preceding row in the window. The function needs the column
argument, `LAG(salary)`. The first row in each department has no
preceding row, so the result is NULL. Keeping the difference NULL
preserves that meaning; use `COALESCE(..., 0)` only if the business
requirement explicitly wants zero.

**Score:** 3/5

------------------------------------------------------------------------

## 5. Business Scenario

### Q20. Find employees earning above their department average and calculate the percentage above average.

**Your answer**

``` sql
WITH salary_avgs AS (
    SELECT employee_name,
           department,
           salary,
           AVG(salary) OVER (
               PARTITION BY department
               ORDER BY salary DESC
           ) AS dept_salary_avg
    FROM Employees
)
SELECT employee_name,
       department,
       salary,
       dept_salary_avg,
       ROUND(
           ((salary - dept_salary_avg) / dept_salary_avg) * 100,
           2
       ) AS percent_above
FROM salary_avgs;
```

**Correction**

``` sql
WITH salary_avgs AS (
    SELECT employee_name,
           department,
           salary,
           AVG(salary) OVER (
               PARTITION BY department
           ) AS dept_salary_avg
    FROM Employees
)
SELECT employee_name,
       department,
       salary,
       ROUND(dept_salary_avg, 2) AS dept_salary_avg,
       ROUND(
           ((salary - dept_salary_avg) / dept_salary_avg) * 100,
           2
       ) AS percent_above
FROM salary_avgs
WHERE salary > dept_salary_avg;
```

**Feedback:** - Remove `ORDER BY` from the `AVG()` window. With an
ordered window, MySQL's default frame can produce a cumulative average
rather than the full department average. - Add
`WHERE salary > dept_salary_avg` to meet the requirement to return only
employees above the department average. - Your percentage formula is
correct. - A window function is appropriate because it calculates a
department-level value while retaining employee-level rows.

**Score:** 8.5/10

------------------------------------------------------------------------

## Final Diagnostic Summary

**Final score: 88/100**

  Area                     Assessment
  ------------------------ ---------------------------------------------------
  SQL fundamentals         Strong
  Joins and aggregations   Strong
  Subqueries and CTEs      Needs focused revision
  Window functions         Strong; review window frames and syntax precision
  Business SQL             Strong; improve requirement validation

### Priority revision topics

1.  Scalar subqueries versus correlated subqueries.
2.  CTE structure and column scope.
3.  `ROW_NUMBER()` versus `RANK()` versus `DENSE_RANK()`.
4.  `LAG()` / `LEAD()` syntax and deterministic ordering.
5.  Window frames: full-partition calculations versus ordered cumulative
    calculations.
6.  Checking that the final `WHERE` clause matches the exact business
    requirement.

### Overall feedback

You demonstrated strong SQL reasoning, especially in joins, aggregations
and ranking/window functions. The main gaps are subquery precision,
window-frame behaviour and a few syntax details. Focus on those areas
rather than rebuilding the fundamentals.

**Next session:** SQL Day 2 -- a fresh assessment, followed by targeted
feedback on the weak areas.

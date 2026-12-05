# SQL Interview Preparation --- Two-Day Review

**Focus:** MySQL, subqueries, CTEs, aggregation, `EXISTS`, and window
functions\
**Purpose:** Record the targeted practice and interview simulation
completed after the initial SQL diagnostic.\
**Note:** This report supplements the separate SQL Day 1 Diagnostic
README; it does not reproduce that diagnostic. The final challenge
question (Question 5 of the timed simulation) is intentionally excluded,
as requested.

------------------------------------------------------------------------

## 1. Summary

The two-day SQL preparation cycle began with a 20-question diagnostic.
The diagnostic score was **88/100**. Strong areas were SQL fundamentals,
joins and aggregations, window functions, and business-oriented SQL. The
main improvement area was subqueries and CTEs.

The follow-up practice concentrated on: - Scalar and correlated
subqueries - `EXISTS` and `NOT EXISTS` - `IN` / `NOT IN` and NULL
behaviour - Multiple CTEs and derived tables - Nested aggregation -
`DENSE_RANK()` with department-level partitions - Translating business
requirements into SQL filters

The later timed simulation showed clear progress in CTEs, nested
aggregation, and window-function combinations. The main conceptual gap
that remains is explaining `EXISTS` / `NOT EXISTS` precisely.

## 2. Targeted practice

### Exercise 1 --- Scalar subquery: salary above IT average

**Task:** Find employees in IT earning more than the IT department
average.

``` sql
SELECT employee_name, department, salary
FROM Employees
WHERE salary > (
    SELECT AVG(salary)
    FROM Employees
    WHERE department = 'IT'
)
AND department = 'IT';
```

**Result:** Correct.

**Key learning:** The outer department filter is needed only when the
requirement asks for employees *within IT*. If the requirement asks for
all employees earning more than the IT average, remove the outer
`AND department = 'IT'`.

### Exercise 2 --- Correlated subquery: salary above own department average

``` sql
SELECT employee_name, department, salary
FROM Employees e1
WHERE salary > (
    SELECT AVG(salary)
    FROM Employees e2
    WHERE e1.department = e2.department
);
```

**Result:** Correct.

**Key learning:** The inner query references `e1.department` from the
outer query. That outer-row reference makes the subquery correlated.

### Exercise 3 --- EXISTS: departments with employees

``` sql
SELECT department_name
FROM Departments d
WHERE EXISTS (
    SELECT 1
    FROM Employees e
    WHERE e.department_id = d.department_id
);
```

**Key learning:** `EXISTS` checks whether the subquery returns at least
one row. `SELECT 1` is conventional because the selected value is not
what matters; row existence is.

### Exercise 4 --- NOT EXISTS: employees without a valid department

``` sql
SELECT employee_id, employee_name, department_id
FROM Employees e
WHERE NOT EXISTS (
    SELECT 1
    FROM Departments d
    WHERE d.department_id = e.department_id
);
```

**Result:** Correct.

**Key learning:** `NOT EXISTS` returns true when the correlated subquery
returns no rows. It does not rely on evaluating a comparison as
`UNKNOWN`.

### Exercise 5 --- IN: employees assigned to a valid department

``` sql
SELECT employee_name
FROM Employees e
WHERE e.department_id IN (
    SELECT department_id
    FROM Departments
);
```

**Key learning:** Ensure that the compared columns represent the same
key. In this schema, `Employees.department_id` must be compared with
`Departments.department_id`, not with the department name.

### Exercise 6 --- NOT IN and NULL

**Concept tested:** A NULL in a `NOT IN` subquery can cause comparisons
to evaluate to `UNKNOWN`. Since `WHERE` retains only TRUE, this can
unexpectedly exclude rows.

For example, `30 NOT IN (10, 20, NULL)` does not evaluate to TRUE; it
evaluates to UNKNOWN.

**Preferred practical alternative when NULLs may exist:** Use
`NOT EXISTS` for anti-join logic.

### Exercise 7 --- Multiple CTEs: employees above department average and percentage difference

``` sql
WITH department_wise_average_salary AS (
    SELECT department, AVG(salary) AS avg_salary
    FROM Employees
    GROUP BY department
),
employee_department_avg AS (
    SELECT
        e.employee_name,
        e.department,
        e.salary,
        da.avg_salary
    FROM Employees e
    JOIN department_wise_average_salary da
        ON e.department = da.department
)
SELECT
    employee_name,
    department,
    salary,
    avg_salary,
    ROUND(((salary - avg_salary) / avg_salary) * 100, 2)
        AS percentage_above
FROM employee_department_avg
WHERE salary > avg_salary;
```

**Result:** Correct.

**Key learning:** The first CTE calculates one average per department;
the second attaches that average to each employee; the final query
filters and calculates the percentage difference.

### Exercise 8 --- CTE + DENSE_RANK: second-highest salary by department

``` sql
WITH salary_ranks AS (
    SELECT
        employee_name,
        department,
        salary,
        DENSE_RANK() OVER (
            PARTITION BY department
            ORDER BY salary DESC
        ) AS ranked_salary
    FROM Employees
)
SELECT employee_name, department, salary, ranked_salary
FROM salary_ranks
WHERE ranked_salary = 2;
```

**Result:** Correct.

**Key learning:** A CTE or derived table lets the outer query filter on
a window-function result. `DENSE_RANK()` assigns the same rank to tied
salaries and does not skip the next rank.

### Exercise 9 --- Company average vs department averages

**Task:** Return departments whose average salary exceeds the
company-wide average.

``` sql
WITH org_avg_salary AS (
    SELECT AVG(salary) AS avg_salary
    FROM Employees
),
dept_avg AS (
    SELECT department, AVG(salary) AS dept_avg_salary
    FROM Employees
    GROUP BY department
)
SELECT
    da.department,
    da.dept_avg_salary,
    oa.avg_salary
FROM dept_avg da
CROSS JOIN org_avg_salary oa
WHERE da.dept_avg_salary > oa.avg_salary;
```

**Result:** Correct after removing an unnecessary join back to
`Employees`.

**Key learning:** Both expressions use the aggregate function `AVG()`.
The company-level CTE returns one row because there is no `GROUP BY`;
the department-level CTE returns one row per department because it
groups by department. The department average is an aggregate, not a
window function.

### Exercise 10 --- Departments with at least two employees above company average

``` sql
WITH org_avg_salary AS (
    SELECT AVG(salary) AS avg_salary
    FROM Employees
),
employees_above_org_avg AS (
    SELECT
        e.employee_name,
        e.salary,
        e.department
    FROM Employees e
    CROSS JOIN org_avg_salary oa
    WHERE e.salary > oa.avg_salary
)
SELECT
    department,
    COUNT(*) AS employee_count
FROM employees_above_org_avg
GROUP BY department
HAVING COUNT(*) >= 2;
```

**Result:** Correct after changing `> 2` to `>= 2`.

**Key learning:** - `WHERE` filters individual employee rows before
grouping. - `HAVING` filters department groups after aggregation. - "At
least two" means `>= 2`, not `> 2`.

------------------------------------------------------------------------

## 3. Timed SQL interview simulation

The simulation used one question at a time, with the candidate expected
to submit SQL and explain the logic before receiving feedback.

  ------------------------------------------------------------------------
  Question              Topic                                        Score
  --------------------- --------------------- ----------------------------
  1                     Correlated subquery:                          7/10
                        employee salary above 
                        own department        
                        average               

  2                     `NOT EXISTS` and                              6/10
                        `LEFT JOIN`:          
                        departments with no   
                        employees             

  3                     Nested aggregation:                          10/10
                        department            
                        expenditure above     
                        average department    
                        expenditure           

  4                     Multiple CTEs +                              10/10
                        `DENSE_RANK()`:       
                        highest-paid employee 
                        in qualifying         
                        departments           

  **Total**             **Questions 1--4**                       **33/40**
  ------------------------------------------------------------------------

*The fifth and final challenge question is intentionally omitted from
this report.*

### Question 1 --- Correlated subquery

The candidate provided both a CTE + JOIN solution and a
correlated-subquery solution. Both calculated the department average,
but neither initially applied the required salary-above-average filter.

**Improvement:** Check that every business condition appears in the
final query.

### Question 2 --- NOT EXISTS and LEFT JOIN

The candidate correctly identified the anti-join requirement and wrote
the `NOT EXISTS` structure. The department alias was missing, and the
explanation incorrectly described `NOT EXISTS` as handling `UNKNOWN`.

**Correct principle:** `EXISTS` / `NOT EXISTS` test whether the subquery
returns rows. They do not evaluate a scalar comparison using
TRUE/FALSE/UNKNOWN in the same way as `IN` or `NOT IN`.

Equivalent `LEFT JOIN` pattern:

``` sql
SELECT d.department_name
FROM Departments d
LEFT JOIN Employees e
    ON d.department_id = e.department_id
WHERE e.employee_id IS NULL;
```

### Question 3 --- Nested aggregation

The candidate correctly calculated department-level salary totals in a
derived table, then averaged those totals and compared each department
total with that average.

**Result:** 10/10.

**Key distinction:** `AVG(salary)` calculates average individual
employee salary. `AVG(dept_total)` over grouped `SUM(salary)` values
calculates the average department expenditure.

### Question 4 --- Multiple CTEs and window functions

The candidate correctly: 1. Calculated the company-wide average. 2.
Calculated department-level averages. 3. Ranked employees by salary
within each department using `DENSE_RANK()`. 4. Returned rank 1
employees only from departments whose average exceeded the company
average.

**Result:** 10/10.

**Tie handling:** `DENSE_RANK()` ensures all employees tied for the
highest salary receive rank 1.

------------------------------------------------------------------------

## 4. Overall assessment and next steps

### Strengths demonstrated

-   Strong CTE construction and chaining
-   Correct use of scalar and correlated subqueries
-   Nested aggregation across grouped results
-   Window-function partitioning and ranking
-   Combining CTEs, joins, and business filters
-   Translating multi-condition business requirements into SQL

### Areas to reinforce

1.  Explain `EXISTS` and `NOT EXISTS` in terms of row existence, not
    NULL/UNKNOWN handling.
2.  Distinguish aggregate functions from window functions.
3.  Validate every business condition in the final `WHERE` or `HAVING`.
4.  Continue practising under time limits and explain query choices
    clearly.

### Next session plan

The next SQL session should begin with a fresh final assessment
covering: - SQL fundamentals and joins - Aggregations and `HAVING` -
Scalar and correlated subqueries - CTEs and nested aggregation -
`EXISTS` / `NOT EXISTS` and NULL behaviour - Window functions and
ranking - Mixed business scenarios

After the final assessment, review the score and weak areas before
moving to the next subject in the broader interview-preparation plan.

------------------------------------------------------------------------

## 5. Reference dataset

For the department-average and company-average exercises, the following
`Employees` table was used:

    employee_id employee_name   department     salary
  ------------- --------------- ------------ --------
            101 Rahul           IT              60000
            102 Priya           HR              45000
            103 Amit            IT              75000
            104 Sneha           Finance         55000
            105 Karan           HR              50000
            106 Neha            IT              60000

Calculated values: - Company-wide average salary: **57,500** - IT
average salary: **65,000** - HR average salary: **47,500** - Finance
average salary: **55,000**

A separate join exercise used `Employees.department_id` and
`Departments.department_id`; that schema included an unmatched employee
department ID and a department with no employees. Do not mix that schema
with the text-based `department` column in the reference table above.

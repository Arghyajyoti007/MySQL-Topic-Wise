# SQL Final Assessment — Results & Review

**Assessment date:** 7 December 2026  
**Platform:** MySQL 8.0+  
**Format:** 20 questions · 100 marks · one question at a time

## Final result  

| Metric | Result |
|---|---:|
| Final score | **95/100** |
| Accuracy | **95%** |
| Questions attempted | 20/20 |
| Overall assessment | Strong SQL foundation; ready to progress to Advanced Excel |

## Section-wise performance

| Section | Topics | Score | Accuracy |
|---|---|---:|---:|
| 1. Fundamentals & Filtering | WHERE, BETWEEN, AND/OR, LIKE, NULL, ranking | 19/20 | 95% |
| 2. Joins & Aggregation | LEFT JOIN, GROUP BY, HAVING, CTEs, window counts | 20/20 | 100% |
| 3. Subqueries & CTEs | Scalar and correlated subqueries, EXISTS, NOT EXISTS, nested aggregation | 24/25 | 96% |
| 4. Window Functions | DENSE_RANK, LAG, running totals, partitions | 20/20 | 100% |
| 5. Business Scenarios | Self-joins, multi-level salary analysis, ranking with exclusions | 12/15 | 80% |
| **Total** | | **95/100** | **95%** |

## Question-by-question scorecard

| Q | Topic / task | Score | Evaluation |
|---:|---|---:|---|
| 1 | Filter by salary range and joining date | 4/5 | Correct filter; selected fewer columns than requested |
| 2 | Combine OR conditions with a date restriction | 5/5 | Correct parentheses and logic |
| 3 | LIKE, department filter, and NULL exclusion | 5/5 | Correct |
| 4 | Top three distinct company salary levels | 5/5 | Correct use of DENSE_RANK; final ordering was omitted but not deducted |
| 5 | Employee-to-department LEFT JOIN | 5/5 | Correct |
| 6 | Department employee count and average salary | 5/5 | Correct CTE, aggregation, and threshold |
| 7 | Department average compared with company average | 5/5 | Correct two-CTE and CROSS JOIN approach |
| 8 | Return employees in departments with at least three employees | 5/5 | Correct window COUNT with PARTITION BY |
| 9 | Employees above their department average | 5/5 | Correct window AVG and CTE |
| 10 | Departments with at least one employee | 4/5 | Correct result; query shape was less direct than an existence check |
| 11 | Employees with NULL or invalid department assignment | 5/5 | Correct correlated NOT EXISTS |
| 12 | Employees above company average | 5/5 | Correct scalar subquery |
| 13 | Departments with at least two employees above company average | 5/5 | Correct WHERE, GROUP BY, and HAVING |
| 14 | Salary ranking within each department | 5/5 | Correct DENSE_RANK |
| 15 | Previous employee salary by department | 5/5 | Correct LAG |
| 16 | Department-wise running salary total | 5/5 | Correct window SUM |
| 17 | Second-highest distinct salary per department | 5/5 | Correct DENSE_RANK and tie handling |
| 18 | Employees earning more than their manager | 4/5 | Correct comparison; final output included an extra column and did not exactly match requested labels |
| 19 | Salary above department average but below company average | 3/5 | Intended filtering logic was right, but submitted SQL referenced `c2.org_avg` without assigning alias `c2` to CTE2; requested rounding was also omitted |
| 20 | Top two distinct salaries after excluding HR | 5/5 | Correctly excluded HR before ranking |

## Important correction to Q19's expected result

The earlier feedback for Q19 contained an arithmetic/output mistake. Recalculating the supplied nine salaries:

- Company average = **₹683,333.33**
- HR average = **₹683,333.33**
- IT average = **₹750,000.00**
- Finance average = **₹616,666.67**

No employee satisfies both strict conditions (`salary > department average` and `salary < company average`). Therefore, the correct result for the supplied data is **zero rows**. The Q19 score remains 3/5 because the submitted query was not executable as written and omitted the requested rounding.

A corrected query structure would be:

```sql
WITH department_stats AS (
    SELECT
        employee_id,
        employee_name,
        department,
        salary,
        AVG(salary) OVER (
            PARTITION BY department
        ) AS department_average_salary
    FROM Employees
),
company_stats AS (
    SELECT AVG(salary) AS company_average_salary
    FROM Employees
)
SELECT
    d.employee_id,
    d.employee_name,
    d.department,
    d.salary,
    ROUND(d.department_average_salary, 2) AS department_average_salary,
    ROUND(c.company_average_salary, 2) AS company_average_salary
FROM department_stats d
CROSS JOIN company_stats c
WHERE d.salary > d.department_average_salary
  AND d.salary < c.company_average_salary;
```

With the assessment data, this correctly returns no rows.

## Key strengths demonstrated

### 1. Window functions
You consistently used window functions appropriately:
- `DENSE_RANK()` for distinct salary ranks and ties.
- `LAG()` for previous-row comparisons.
- `AVG() OVER (PARTITION BY ...)` for department-level averages.
- `COUNT() OVER (PARTITION BY ...)` for department employee counts.
- `SUM() OVER (PARTITION BY ... ORDER BY ...)` for running totals.

### 2. Joins and aggregation
You selected appropriate joins and used aggregation correctly:
- `LEFT JOIN` when all employees must be retained.
- `GROUP BY` for department-level summaries.
- `HAVING` for aggregate filters.
- `CROSS JOIN` to attach a one-row company-wide aggregate to each department or employee row.

### 3. Subqueries and CTEs
You demonstrated good working knowledge of:
- Scalar subqueries.
- Correlated subqueries.
- `EXISTS` / `NOT EXISTS`.
- Multiple CTEs.
- Nested aggregation and company-versus-department comparisons.

## Areas to improve

1. **Output contract:** Match requested columns and aliases exactly; avoid adding unrequested fields.
2. **Execution validation:** Check every CTE alias and column reference before submitting. Q19's `CROSS JOIN CTE2` was not paired with the `c2` alias used in the SELECT.
3. **Formatting requirements:** Apply requested rounding and final ordering.
4. **Existence logic:** When the requirement asks whether a matching row exists, consider `EXISTS` or `NOT EXISTS` directly. Q10's query produced the right result but started from the employee table, making it less direct for identifying departments.
5. **Final query review:** Verify syntax, output columns, filters, NULL behaviour, ties, and sort order.

## Recommended next steps

The result supports moving on to **Advanced Excel** rather than repeating a full SQL fundamentals cycle.

Keep SQL active with short practice sessions focused on:
- Correlated subqueries and `EXISTS` / `NOT EXISTS`.
- CTE aliasing and nested aggregation.
- Window-function frames and deterministic ordering.
- Timed business questions.
- Running queries and checking exact output schemas.

For interviews, practise explaining not only what a query does, but why you selected a particular join, subquery, CTE, or window function.

---

**Readiness conclusion:** Your SQL foundation is interview-ready for many Data Analyst screening rounds. Continue targeted practice while progressing to Excel, Power BI, and Python preparation.

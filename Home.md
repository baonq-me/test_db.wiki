Welcome to the test_db wiki!

# Get salaries of 10 newest employees 

Execution time ~ 1.7 seconds
`employees` table: ~300K rows
`salaries` table: ~2.8M rows
Server: Google Cloud Platform - f1-micro package (1 shared CPU, 0.6GB RAM, 30GB persistence disk)

```
# https://stackoverflow.com/questions/12102200/get-records-with-max-value-for-each-group-of-grouped-sql-results
# https://stackoverflow.com/questions/17892762/mysql-this-version-of-mysql-doesnt-yet-support-limit-in-all-any-some-subqu/17892886

SELECT employees.emp_no, employees.full_name, salary, from_date, to_date, employees.hire_date
FROM (
    SELECT o.*
    FROM salaries o
      LEFT JOIN salaries b
          ON o.emp_no = b.emp_no AND o.from_date < b.from_date
    WHERE b.emp_no is NULL
) AS newest_saleries
INNER JOIN (
    SELECT emp_no, concat(first_name, ' ', last_name) AS full_name, hire_date
    FROM employees
    ORDER BY hire_date DESC
    LIMIT 10
) AS employees ON newest_saleries.emp_no = employees.emp_no
ORDER BY employees.hire_date DESC 

```
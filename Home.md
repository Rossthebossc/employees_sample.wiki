Welcome to the employees_sample wiki!

The purpose of this project is to take a large data set, using the "employees.sql" database and provide sample SQL query scripts.

1) dept_manager.sql - Performs a query to provide the Employee Number (emp_no), First Name (first_name), Last Name (last_name), Department Number (dept_no), Department Name (dept_name) and Active Status for all current employees who are active managers for each respective department. This query incorporates the use of 2 joins in order to tie an employee's name to whether or not they are a manager and if so, to which department they currently manage. For the sake of this query, it is displaying active managers only, not previous managers. A 'CASE' function is used as well to provide a result of 'Active' based on a '9999' end date as that implies active employment.

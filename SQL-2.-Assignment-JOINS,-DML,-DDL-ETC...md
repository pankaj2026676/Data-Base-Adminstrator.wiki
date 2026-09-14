**********1. Write a query to display employee names and their department names.**********

**First we had to connect from HR user and saw how many tables are there and we fetched employee table frist and aaplied joins**
<img width="1634" height="552" alt="image" src="https://github.com/user-attachments/assets/920bd205-f0f3-4c96-9a14-c8f3601b0132" />

**To solve this query we need to apply joins because we only have employee table and there is no department name so we fetched department name through join.**
<img width="705" height="458" alt="image" src="https://github.com/user-attachments/assets/88141e8a-bda1-4033-87ea-d90f9288ce4a" />

****2. Display employee name, job title, and department name for all employees.****

****For the EMPLOYEES table, we have FIRST_NAME, LAST_NAME, and JOB_ID, but job title and department name are stored in separate tables. This is a 3-table JOIN question.****
<img width="1072" height="785" alt="image" src="https://github.com/user-attachments/assets/def5c269-2038-4b24-8090-cb1083d1e2c2" />

****3. List all employees who do not belong to any department.****
<img width="781" height="151" alt="image" src="https://github.com/user-attachments/assets/b69b630c-8f87-400d-a456-d3dc3a15d05a" />

****4. Write a query to show department names along with the city they are located in.*****

**Again this is two table join Department table and Location table**
**Deparmtne name = Departments table, City = Loaction,  Department Name + City = 2 tables**
<img width="786" height="489" alt="image" src="https://github.com/user-attachments/assets/d71e9ea7-8803-4224-8f96-516d735a2815" />

****5. Display employee name, manager name, and department name.****

For this question, we need only 2 tables are required:

EMPLOYEES → employee name and manager ID
DEPARTMENTS → department name
But to get the manager's name, we join the EMPLOYEES table to itself. This is called a SELF JOIN.
Why LEFT JOIN for manager?
Some employees, such as the President/top-level employee, may have MANAGER_ID as NULL. LEFT JOIN ensures that employee is still displayed.
employees is joined with itself to get the manager name (e.manager_id = m.employee_id), and then joined with departments (table) to get the department name (e.department_id = d.department_id).
e = employee, m = manager, d = department; this is a Self Join + Department Join.

<img width="1250" height="783" alt="image" src="https://github.com/user-attachments/assets/9af8fbbd-723a-4ef4-bd98-baec77297049" />


****6. List all employees who work in the same department as their manager.****

For your HR EMPLOYEES table, use a self-join because the employee and manager are both in the same table:
******SELECT e.employee_id,******
       ******e.first_name,******
       ******e.last_name,******
       ******e.department_id,******
       ******e.manager_id******
******FROM employees e******
******JOIN employees m******
  ******ON e.manager_id = m.employee_id******
******WHERE e.department_id = m.department_id;******
Easy explanation
e = employee
m = manager
e.manager_id = m.employee_id → finds the employee's manager.
e.department_id = m.department_id → checks that both belong to the same department.

<img width="814" height="788" alt="image" src="https://github.com/user-attachments/assets/cda59705-551b-4470-a905-c9da1d739b35" />


******7. Show employees whose salary is greater than their manager’s salary.******

Use a self-join because both the employee and manager are in the EMPLOYEES table:
Easy explanation
e = Employee
m = Manager
e.manager_id = m.employee_id → finds the employee's manager.
e.salary > m.salary → employee earns more than their manager.

******SELECT e.employee_id,******
       ******e.first_name,******
       ******e.last_name,******
       ******e.salary,******
       ******m.first_name AS manager_name,******
       ******m.salary AS manager_salary******
******FROM employees e******
******JOIN employees m******
  ******ON e.manager_id = m.employee_id******
******WHERE e.salary > m.salary;******

<img width="1247" height="753" alt="image" src="https://github.com/user-attachments/assets/5b0b8fb0-a340-4842-b3e5-7c81818188d9" />


******8. Display department name and the number of employees in each department.******

For the HR schema, we need DEPARTMENTS + EMPLOYEES and GROUP BY.

****SELECT d.department_name,****
       ****COUNT(e.employee_id) AS employee_count****
****FROM departments d****
****LEFT JOIN employees e****
  ****ON d.department_id = e.department_id****
****GROUP BY d.department_name;****
Easy explanation
JOIN → connects departments with employees.
COUNT(e.employee_id) → counts employees in each department.
GROUP BY d.department_name → makes one result for each department.
LEFT JOIN → also shows departments having 0 employees.

<img width="660" height="667" alt="image" src="https://github.com/user-attachments/assets/61e3475a-c71b-493b-9a17-7659c05d82b2" />



******9. Write a query to show employees and their job grades based on salary range******

If you are using the HR EMPLOYEES table, you can assign job grades based on salary using CASE.
********SELECT first_name,********
       ********last_name,********
       ********salary,********
       ********CASE********
           ********WHEN salary < 5000 THEN 'Grade C'********
           ********WHEN salary BETWEEN 5000 AND 9999 THEN 'Grade B'********
           ********WHEN salary >= 10000 THEN 'Grade A'********
       ********END AS job_grade********
FROM employees;
Easy explanation
CASE checks the employee's salary range.
Based on the salary, it assigns Grade A, B, or C.
****The salary ranges above are examples. If question gives specific salary ranges/grades, use those ranges in the CASE.****

<img width="645" height="757" alt="image" src="https://github.com/user-attachments/assets/225ca2e8-6f3b-4d6a-b4ac-2cfccb8a997d" />



10. List all departments, including those with no employees.

For HR schema, use a LEFT JOIN:

****SELECT d.department_id,****
       ****d.department_name****
****FROM departments d****
****LEFT JOIN employees e****
  ****ON d.department_id = e.department_id****
****GROUP BY d.department_id, d.department_name;****
****Easy explanation****
****DEPARTMENTS is the left table.****
****LEFT JOIN ensures all departments are displayed.****
****Even if a department has no employees, it will still appear.****

********Shorter version:********

********SELECT department_id, department_name********
********FROM departments;********

********Actually, for this exact question, the shorter query is enough because you're only asked to list departments, not employee counts.********

<img width="457" height="583" alt="image" src="https://github.com/user-attachments/assets/dcc52ff3-30f1-43d4-898d-78985b85a70b" />


******11. Display employees hired after their manager was hired.******

Use a self-join because the employee and manager are both in the EMPLOYEES table.
Easy explanation
e = Employee
m = Manager
e.manager_id = m.employee_id → finds the employee's manager.
e.hire_date > m.hire_date → employee was hired after the manager.

******SELECT e.employee_id,******
       ******e.first_name,******
       ******e.hire_date,******
       ******m.first_name AS manager_name,******
       ******m.hire_date AS manager_hire_date******
******FROM employees e******
******JOIN employees m******
  ******ON e.manager_id = m.employee_id******
******WHERE e.hire_date > m.hire_date;******

<img width="1223" height="795" alt="image" src="https://github.com/user-attachments/assets/9668496b-ec59-461a-9786-3191b443354a" />







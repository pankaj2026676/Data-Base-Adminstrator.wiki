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

















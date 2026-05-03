🗄️ Employee Management System (SQL Project)

This project is a relational database system built using SQL to manage employees, departments, projects, and timesheets. It demonstrates strong skills in database design, data manipulation, and query writing.

📌 Project Overview
Designed a structured database for managing organizational data
Implemented relationships between multiple tables using foreign keys
Performed real-world business queries for data analysis
Created views and complex queries for reporting
🧱 Database Schema

The project consists of the following tables:

1. Departments
Stores department name and location
Includes salary structure for each department
2. Employees
Contains employee details such as name, email, job role
Linked to departments via foreign key
3. Projects
Stores project details including name, description, and timeline
Associated with departments
4. Timesheets
Tracks employee work hours on projects
Connects employees and projects
🔗 Relationships
One-to-Many: Department → Employees
One-to-Many: Department → Projects
Many-to-Many: Employees ↔ Projects (via Timesheets)
⚙️ Key Features
✅ Database creation and table design
✅ Data insertion with sample records
✅ Use of JOINs (INNER, LEFT)
✅ Aggregation functions (SUM, AVG)
✅ Subqueries and nested queries
✅ Window functions (RANK)
✅ Views for reusable queries
✅ Data updates using CASE statements
📊 Important SQL Queries

Some business insights implemented:

Find employee working locations
Identify projects assigned to employees
Calculate total hours worked per employee/project
Detect employees with no project assignments
Find employees working more than 20 hours on a project
Rank employees based on total hours worked
Identify departments with highest salaries
👁️ Views Created
employee_dep_salary → Employee + Department + Salary
emp_pr_allocated → Projects allocated to employees
🚀 How to Run
Open MySQL / SQL environment
Run the SQL script:
source emp_project.sql;
Use database:
USE emp_details;
🛠️ Technologies Used
SQL (MySQL)
Relational Database Concepts
📌 Learning Outcomes
Strong understanding of database normalization & relationships
Hands-on experience with real-world SQL queries
Improved skills in data analysis using SQL
👨‍💻 Author
Ritik
(B.Com Graduate | M.Com Pursuing | Data Analytics & Japanese Language Learner)
🔮 Future Improvements
Add stored procedures & triggers
Integrate with a frontend (Power BI / Web App)
Optimize queries for large datasets

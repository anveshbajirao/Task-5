# Task 5: Aggregate Functions & GROUP BY using SQL

## 📌 Objective
The objective of this task is to understand how to **analyze datasets statistically** using SQL aggregate functions and the `GROUP BY` clause.  
This task enables interns to summarize large datasets and extract meaningful insights for real-world reporting and analytics.

---

## 🛠 Tools Used
- **Primary Tool:** MySQL Workbench  
- **Alternatives:** PostgreSQL, BigQuery Sandbox  

> The SQL queries used in this task are compatible with MySQL and PostgreSQL.

---

## 🗂 Database Table Used
**Table Name:** `teachers`

### Assumed Schema
```sql
teachers
---------
teacher_id INT
teacher_name VARCHAR(100)
department VARCHAR(50)
salary DECIMAL(10,2)
hire_date Date
status VARCHAR(20)


🎯 Objective

Learn how to use subqueries in SELECT, WHERE, and FROM clauses to extract meaningful insights from data.

Schema
Employees Table
Column	Type	Description
EmpID	INTEGER	Primary Key
FirstName	TEXT	Employee’s first name
LastName	TEXT	Employee’s last name
Department	TEXT	Department name
Salary	INTEGER	Employee salary
JoinDate	DATE	Date of joining

Sample Data
INSERT INTO Employees (EmpID, FirstName, LastName, Department, Salary, JoinDate) VALUES
(1, 'John', 'Doe', 'HR', 45000, '2022-05-10'),
(2, 'Jane', 'Smith', 'IT', 60000, '2021-03-15'),
(3, 'Robert', 'Brown', 'Finance', 55000, '2020-07-22'),
(4, 'Emily', 'Davis', 'IT', 65000, '2019-11-01'),
(5, 'Michael', 'Wilson', 'HR', 48000, '2023-01-19'),
(6, 'Sophia', 'Taylor', 'Finance', 70000, '2021-06-30'),
(7, 'David', 'Lee', 'Marketing', 52000, '2020-09-05');

Queries & Outputs
1. Subquery in WHERE

Employees with salary greater than average salary:

SELECT FirstName, LastName, Salary
FROM Employees
WHERE Salary > (SELECT AVG(Salary) FROM Employees);


 Expected Output:

FirstName	LastName	Salary
Jane	Smith	60000
Emily	Davis	65000
Sophia	Taylor	70000
2. Subquery in SELECT

Each employee’s salary with the highest salary in company:

SELECT FirstName, LastName, Salary,
       (SELECT MAX(Salary) FROM Employees) AS HighestSalary
FROM Employees;


 Expected Output:

FirstName	LastName	Salary	HighestSalary
John	Doe	45000	70000
Jane	Smith	60000	70000
Robert	Brown	55000	70000
Emily	Davis	65000	70000
Michael	Wilson	48000	70000
Sophia	Taylor	70000	70000
David	Lee	52000	70000
3. Subquery in FROM

Average salary per department:

SELECT Department, DeptAvgSalary
FROM (SELECT Department, AVG(Salary) AS DeptAvgSalary
      FROM Employees
      GROUP BY Department) AS DeptSalary;


 Expected Output:

Department	DeptAvgSalary
HR	46500.0
IT	62500.0
Finance	62500.0
Marketing	52000.0
4. Correlated Subquery

Employees earning more than their department’s average:

SELECT FirstName, LastName, Department, Salary
FROM Employees e
WHERE Salary > (
    SELECT AVG(Salary)
    FROM Employees
    WHERE Department = e.Department
);


 Expected Output:

FirstName	LastName	Department	Salary
Jane	Smith	IT	60000
Sophia	Taylor	Finance	70000

 How to Run

Open DB Fiddle.

Choose PostgreSQL 15 (recommended).

Paste schema + data + queries.

Run queries one by one.
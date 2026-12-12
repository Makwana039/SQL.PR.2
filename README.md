# PR.2 -- Data Transformer

A beginner-friendly SQL project focused on transforming and analyzing
relational data using **MySQL**. This project creates customer, order,
and employee tables, then demonstrates joins, subqueries, date
functions, string functions, window functions, and conditional logic.

## Project Overview

The project uses three tables:

-   **Customers** -- stores customer details and registration dates.
-   **Orders** -- stores order dates, amounts, and the customer
    associated with each order.
-   **Employees** -- stores employee details, departments, hire dates,
    and salaries.

Sample records are inserted into each table so the SQL queries can be
executed and tested.

## Database Structure

### 1. Customers

  Column              Data type           Description
  ------------------- ------------------- ----------------------------
  Customer_ID         INT (Primary Key)   Unique customer identifier
  First_Name          VARCHAR(50)         Customer's first name
  Last_Name           VARCHAR(100)        Customer's last name
  Email               VARCHAR(200)        Customer's email address
  Registration_Date   DATE                Customer registration date

### 2. Orders

  Column         Data type           Description
  -------------- ------------------- ------------------------------------
  Order_ID       INT (Primary Key)   Unique order identifier
  Customer_ID    INT                 Customer associated with the order
  Order_Date     DATE                Date the order was placed
  Total_Amount   INT                 Total order amount

`Customer_ID` connects the `Orders` table to the `Customers` table. It
is used as the join column in this project.

### 3. Employees

  Column        Data type           Description
  ------------- ------------------- ----------------------------
  Employee_ID   INT (Primary Key)   Unique employee identifier
  First_Name    VARCHAR(50)         Employee's first name
  Last_Name     VARCHAR(100)        Employee's last name
  Department    VARCHAR(200)        Employee's department
  Hire_Date     DATE                Employee's hiring date
  Salary        INT                 Employee's salary

## SQL Concepts Covered

### 1. Table Creation and Data Insertion

-   `CREATE TABLE` to create database tables.
-   `INSERT INTO` to add sample records.
-   `SELECT *` to display table data.

### 2. Joins

-   **INNER JOIN** -- returns rows with matching customer IDs in both
    tables.
-   **LEFT JOIN** -- returns every customer and matching order details,
    if available.
-   **RIGHT JOIN** -- returns every order and matching customer details,
    if available.
-   **FULL OUTER JOIN (using UNION)** -- combines the results of LEFT
    JOIN and RIGHT JOIN to include unmatched rows from either side.

> **MySQL note:** MySQL does not directly support `FULL OUTER JOIN`. The
> project simulates it by combining `LEFT JOIN` and `RIGHT JOIN` with
> `UNION`.

### 3. Subqueries

-   Finds orders with an amount greater than the average order amount.
-   Finds employees whose salaries are above the average employee
    salary.

### 4. Date Functions

-   `YEAR()` -- extracts the year from an order date.
-   `MONTH()` -- extracts the month from an order date.
-   `CURDATE()` -- returns the current date.
-   `DATEDIFF()` -- calculates the difference between two dates.
-   `DATE_FORMAT()` -- displays a date in a chosen format.

### 5. String Functions

-   `CONCAT()` -- combines first and last names.
-   `REPLACE()` -- replaces part of a string.
-   `UPPER()` -- converts text to uppercase.
-   `LOWER()` -- converts text to lowercase.
-   `TRIM()` -- removes leading and trailing spaces.

### 6. Window Functions

-   `SUM() OVER()` -- calculates a running total of order amounts.
-   `RANK() OVER()` -- ranks orders by total amount, from highest to
    lowest.

### 7. Conditional Logic

-   `CASE` assigns a discount label based on an order amount.
-   `CASE` categorizes employee salaries as High, Medium, or Low.

## How to Run the Project

1.  Open MySQL Workbench, your MySQL command-line client, or a
    MySQL-compatible online SQL editor.
2.  Create or select the database you want to use.
3.  Open the SQL script for this project.
4.  Execute the script from top to bottom.
5.  Run the `SELECT` queries to view and verify the results.

**Note:** If you execute the script more than once, the `CREATE TABLE`
statements may report that the tables already exist. Drop the existing
tables or use a fresh database before rerunning the full script.

## Sample Analysis Questions

After running the script, try answering these questions:

1.  Which customers have placed orders?
2.  Which orders are above the average order amount?
3.  Which employees earn more than the average salary?
4.  What is the running total of order amounts?
5.  Which order has the highest rank by amount?
6.  What year and month was each order placed?
7.  Which employees belong to the IT department?
8.  What salary category is assigned to each employee?

## Skills Practiced

-   Relational database fundamentals
-   SQL table creation and data insertion
-   Joining multiple tables
-   Writing subqueries
-   Working with date and string functions
-   Using aggregate and window functions
-   Applying conditional logic with `CASE`
-   Reading and analyzing query results

## Tools

-   **Database:** MySQL
-   **Language:** SQL
-   **Suggested environment:** MySQL Workbench or a MySQL-compatible
    online SQL editor

## Project Learning Outcome

This project provides practical experience in combining related data and
transforming it into useful information with SQL. It builds a foundation
for more advanced database querying and data analysis projects.

------------------------------------------------------------------------

**Project:** PR.2 -- Data Transformer\

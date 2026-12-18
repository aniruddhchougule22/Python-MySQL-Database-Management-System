# Python MySQL Database Management System

A beginner-friendly database management project that connects Python with MySQL using the mysql-connector-python library. The application creates a MySQL database and a person table, inserts individual and multiple records, retrieves stored information, and searches for a person's age and salary by name.

# Project Overview
This project demonstrates how Python applications can interact with a relational database. It uses SQL statements executed through a MySQL cursor to create database objects, insert records, and retrieve data. Transaction changes are saved with commit(), while parameterized queries are used when accepting a person name from the user.

# Features
- Connects Python to a local MySQL server.
- Creates the py_demo database if it does not already exist.
- Creates the person table if it does not already exist.
- Inserts a single person record using INSERT.
- Inserts multiple person records using executemany().
- Saves inserted records using commit().
- Retrieves all records using SELECT and fetchall().
- Displays selected columns, such as person name and salary.
- Searches for a person's age and salary using their name.
- Uses parameterized SQL queries for user input.

# Technologies Used
- Python – application logic and database connectivity.
- MySQL – relational database for storing person records.
- mysql-connector-python – Python library used to connect to MySQL.
- SQL – database and table creation, insertion, and retrieval queries.

# Database Structure

Database: py_demo
Table: person
Column	Data type	Description
p_name	VARCHAR(50)	Person's name; cannot be NULL
age	INT	Person's age
salary	DECIMAL(8,2)	Person's salary, stored with two decimal places

# Prerequisites
Before running the project, make sure you have:
1. Python installed.
2. MySQL Server installed and running.
3. A MySQL account with permission to create databases and tables.
4. A Python environment with the MySQL connector package installed.

# Installation
Install the required Python package:
pip install mysql-connector-python

# Configuration
Update the connection settings in your Python code to match your local MySQL setup. Do not publish your database password in source code or commit it to GitHub. A safer approach is to read it from an environment variable:

import os
import mysql.connector

con = mysql.connector.connect(
    host="localhost",
    user="root",
    password=os.getenv("MYSQL_PASSWORD"),
    database="py_demo")

Set the MYSQL_PASSWORD environment variable on your computer before running the program. For the initial connection that creates the database, omit the database argument because py_demo may not exist yet.

# How to Run
1. Start your MySQL Server.
2. Install mysql-connector-python.
3. Configure your MySQL host, username, and password securely.
4. Run the Python script or execute the notebook cells in order.
5. The program creates the database and table, inserts sample records, and displays the retrieved data.
6. Enter a person's name when prompted to retrieve that person's age and salary.

SQL Operations Demonstrated
1. Create a database
CREATE DATABASE IF NOT EXISTS py_demo;
2. Create a table
CREATE TABLE IF NOT EXISTS person
(p_name VARCHAR(50) NOT NULL,
    age INT,
    salary DECIMAL(8,2));
4. Insert one or more records
The project uses execute() to insert one record and executemany() to insert multiple records with the same parameterized SQL statement.
5. Retrieve all records
SELECT * FROM person;
6. Search by person name
SELECT age, salary
FROM person
WHERE p_name = %s;
The %s placeholder is supplied separately through the connector, rather than directly joining user input into the SQL string.

# Learning Outcomes
By completing this project, you can practice:
- Connecting Python applications to a MySQL database.
- Creating databases and tables with SQL.
- Inserting single and multiple records.
- Committing transactions to save changes.
- Fetching and displaying query results.
- Using parameterized queries to handle user input more safely.
- Managing database cursors and connections.

# Current Scope and Future Enhancements
The current code demonstrates database creation, table creation, record insertion, and record retrieval. It does not yet implement update or delete operations, input validation, or a complete interactive CRUD menu.

# Possible future enhancements include:
- Add update and delete functionality.
- Add input validation for names, ages, and salaries.
- Add duplicate-record checks and clearer error handling.
- Close cursors and connections reliably using try/finally or context managers.
- Build a menu-driven interface for managing person records.

# Author
Aniruddh Chougule

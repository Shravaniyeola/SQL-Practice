SQL Practice

About This Repository

This repository contains SQL practice queries written using sample
employee (EMP) and department (DEPT) tables. It is a hands-on
collection of SQL exercises covering data retrieval, filtering,
aggregation, subqueries, joins, and built-in functions.

The SQL file creates a DEMO database, defines and populates the sample
tables, and then uses them to practise different SQL concepts.

Database and Tables

The practice database contains two tables:

- DEPT -- department details, including department number,
  department name, and location.
- EMP -- employee details, including employee number, name, job,
  manager, hire date, salary, commission, and department number.
  
Sample records are inserted into both tables to support the exercises.

Topics Covered

1. Basic Queries and Filtering
- Selecting records using SELECT
- Filtering rows with WHERE
- Comparison and logical operators
- IN and NOT IN
- LIKE and NOT LIKE pattern matching
- BETWEEN and NOT BETWEEN
- Checking NULL values
  
2. Clauses and Aggregate Functions
- MIN() and MAX()
- SUM() and COUNT()
- GROUP BY
- HAVING
- ORDER BY
- Using aliases for calculated columns
  
3. Subqueries
- Single-condition subqueries
- Subqueries with IN and NOT IN
- Subqueries using grouped and aggregated results
- Retrieving related employee and department information

4. Joins
- Combining employee and department data
- Matching records through the department number
- Filtering joined results

5. Special and Built-in Functions
- UPPER() and LOWER()
- SYSDATE
- LENGTH()
- REPLACE()
- MOD()
- TO_CHAR()
- String concatenation
- Basic arithmetic expressions

File Structure

SQL-Practice/
└── SQL.sql


How to Practise

1. Open SQL.sql in a SQL editor or database environment.
2. Create the sample database and tables.
3. Insert the sample records.
4. Execute the queries topic by topic.
5. Review the output and modify the conditions to practise further.
   
Objective

The objective of this repository is to strengthen SQL fundamentals
through practical query writing and to build confidence in retrieving,
filtering, grouping, and combining data from relational tables.

# SQL
Structured query language (SQL) is a programming language for storing and processing information in a relational database. A relational database stores information in tabular form, with rows and columns representing different data attributes and the various relationships between the data values.

## Select Statement
Most of the actions you need to perform on a database are done with SQL commands.
Here is an example of basic syntax for querying data from a table:

```
SELECT column1, column2, ...
FROM table_name
WHERE condition;
 ```

* SELECT is used to select the columns that you want to retrieve from the table.
* FROM is used to specify the table from which you want to retrieve the data.
* WHERE is used to filter the data based on a condition.

Select Distinct Statement

The SELECT DISTINCT statement is used to return only different values.

``` 
SELECT DISTINCT Syntax
SELECT DISTINCT column1, column2, ...
FROM table_name;
```

## Create Table
```
Create a table in a database using the CREATE TABLE statement. Here is an example:
CREATE TABLE table_name (
column1 datatype,
column2 datatype,
...
); 
```

## Inserting Data
The INSERT INTO statement is used to insert new records in a table.

It is possible to write the INSERT INTO statement in two ways:

1. Specify both the column names and the values to be inserted:

```
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);
```

2. If you are adding values for all the columns of the table, you do not need to specify the column names in the SQL query.
make sure the order of the values is in the same order as the columns in the table.

```
INSERT INTO table_name
VALUES (value1, value2, value3, ...);
```

## WHERE
The WHERE clause is used to filter the data based on a condition. It is used to retrieve only the records that meet a certain condition.

```
SELECT column_name
FROM table_name
WHERE condition;
```

## Update Table
You can update data in a table using the UPDATE statement.

```UPDATE table_name
SET column1 = new_value1, column2 = new_value2, ...
WHERE condition;
```

## Deleting Data

You can delete data from a table using the DELETE FROM statement.

``` 
DELETE FROM table_name
WHERE condition;
```

## AND, OR, NOT

The AND and OR operators are used to filter records based on more than one condition

1. The AND operator displays a record if all the conditions separated by AND are TRUE.

```
SELECT column1, column2, ...
FROM table_name
WHERE condition1 AND condition2 AND condition3 ...;
```

2. The OR operator displays a record if any of the conditions separated by OR is TRUE.

```SELECT column1, column2, ...
FROM table_name
WHERE condition1 OR condition2 OR condition3 ...;
```

3. The NOT operator displays a record if the condition(s) is NOT TRUE.
```
SELECT column1, column2, ...
FROM table_name
WHERE NOT condition;
```

## ORDER BY
The ORDER BY clause is used to sort the data in ascending or descending order based on one or more columns.

```
SELECT column_name
FROM table_name
ORDER BY column_name ASC|DESC;
```

## LIMIT
The LIMIT clause is used to limit the number of records returned by a query. It is useful when you want to retrieve only a subset of the data. Here is an 
example:
```
SELECT column_name 
FROM table_name
LIMIT 3;
```



## GROUP BY
The GROUP BY clause is used to group the data by one or more columns. It is used with aggregate functions, such as SUM, COUNT, AVG, MIN, and MAX, to calculate summary information for each group.

```
SELECT column_name, SUM(column_name)
FROM table_name
GROUP BY column_name;
```

## HAVING
The HAVING clause is used to filter the results of a GROUP BY query based on a condition. It is used to retrieve only the groups that meet a certain condition.

```
SELECT column_name, SUM(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

## MIN and MAX

The MIN and MAX functions are used to retrieve the smallest and largest values from a column in a database table. 
Syntax:

```
SELECT MIN(column_name)
FROM table_name;
```

```
SELECT MAX(column_name)
FROM table_name;
```

In the above syntax, column_name is the name of the column from which you want to retrieve the minimum or maximum values ,table_name is the name of the table that contains the column.

## COUNT, AVG, and SUM
The COUNT, AVG, and SUM functions are used to perform calculations on a set of data in a column of a database table.
```
SELECT COUNT(column_name)
FROM table_name;
```

```
SELECT AVG(column_name)
FROM table_name;
```

```
SELECT SUM(column_name)
FROM table_name;
```

In the above syntax, column_name is the name of the column on which you want to perform the calculation,table_name is the name of the table that contains the column.


## LIKE and Wildcard

The LIKE operator is used to search for a specified pattern in a column of a database table. 

There are two wildcards often used in conjunction with the LIKE operator:

* The percent sign (%) represents zero, one, or multiple characters
* The underscore sign (_) represents one, single character

<table class="ws-table-all notranslate">
  <tbody><tr>
    <th>LIKE Operator</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>WHERE CustomerName LIKE 'a%'</td>
    <td>Finds any values that start with "a"</td>
  </tr>
  <tr>
    <td>WHERE CustomerName LIKE '%a'</td>
    <td>Finds any values that end with "a"</td>
  </tr>
  <tr>
    <td>WHERE CustomerName LIKE '%or%'</td>
    <td>Finds any values that have "or" in any position</td>
  </tr>
  <tr>
    <td>WHERE CustomerName LIKE '_r%'</td>
    <td>Finds any values that have "r" in the second position</td>
  </tr>
  <tr>
    <td>WHERE CustomerName LIKE 'a_%'</td>
    <td>Finds any values that start with "a" and are at least 2 characters in length</td>
  </tr>
  <tr>
    <td>WHERE CustomerName LIKE 'a__%'</td>
    <td>Finds any values that start with "a" and are at least 3 characters in length</td>
  </tr>
  <tr>
    <td>WHERE ContactName LIKE 'a%o'</td>
    <td>Finds any values that start with "a" and ends with "o"</td>
  </tr>
</tbody></table>

**Syntax:**

```
SELECT column_name
FROM table_name
WHERE column_name LIKE 'pattern%';
```
In the above syntax, column_name is the name of the column that you want to search, table_name is the name of the table that contains the column, and pattern is the string pattern that you want to search for.


## IN and BETWEEN
The IN operator is used to specify multiple values in a WHERE clause. It is often used to filter data based on a list of values.

```
SELECT column_name
FROM table_name
WHERE column_name IN (value1, value2, ...);
```

The BETWEEN operator is used to filter data based on a range of values. It is often used to filter data based on a range of dates or numerical values.
```
SELECT column_name
FROM table_name
WHERE column_name BETWEEN value1 AND value2;
```
_Between Operator includes the value1 while getting but excludes the value2 from range._

In above, column_name is the name of the column that you want to filter, table_name is the name of the table that contains the column, and value1 and value2 are the lower and upper bounds of the range.

## Aliases
* SQL aliases are used to give a table, or a column in a table, a temporary name.
* Aliases are often used to make column names more readable.
* An alias only exists for the duration of that query.

```
SELECT column_name AS alias_name
FROM table_name AS alias_name;
```

## Union
The UNION operator is used to combine the results of two or more SELECT statements into a single result set.
It is neccesary that both table have same number of columns

```
SELECT column1, column2
FROM table1
UNION
SELECT column1, column2
FROM table2;
```
In the above syntax, column1 and column2 are the columns that you want to select, and table1 and table2 are the names of the tables that you want to combine.

## UNION ALL
The UNION ALL command combines the result set of two or more SELECT statements (allows duplicate values).
```
SELECT column1, column2
FROM table1
UNION ALL
SELECT column1, column2
FROM table2;
```

## EXIST OPERAOTOR

The EXISTS operator is used to test for the existence of any record in a subquery.
The EXISTS operator returns TRUE if the subquery returns one or more records.

```
SELECT column_name(s)
FROM table_name
WHERE EXISTS
(SELECT column_name FROM table_name WHERE condition);
```

## ANY and ALL
The ANY and ALL operators allow you to perform a comparison between a single column value and a range of other values.

ANY operator:
SQL ANY compares a value of the first table with all values of the second table and returns the row if there is a match with any value.
ANY means that the condition will be true if the operation is true for any of the values in the range.

Syntax:
```
SELECT column_name(s)
FROM table_name
WHERE column_name operator ANY
  (SELECT column_name
  FROM table_name
  WHERE condition);
```

ALL Operator:
SQL ALL compares a value of the first table with all values of the second table and returns the row if there is a match with all values.
Syntax:
```
SELECT ALL column_name(s)
FROM table_name
WHERE condition;
```

## CASE
The CASE is a statement that operates if-then-else type of logical queries. This statement returns the value when the specified condition evaluates to True. When no condition evaluates to True, it returns the value of the ELSE part.

**Syntax:**

```
CASE <expression>  
  
WHEN condition_1 THEN statement_1  
WHEN condition_2 THEN statement_2 …….  
WHEN condition_N THEN statement_N  
  
ELSE result  
  
END;  
```

**Example:**

```
SELECT Roll_No, Stu_Name, Stu_Subject, Stu_marks,  
CASE  
WHEN Marks >= 50 THEN 'Student_Passed'  
ELSE 'Student_Failed'  
END AS Student_Result  
FROM Student_Details;  
```

## Comment
Comments are used to explain sections of SQL statements, or to prevent execution of SQL statements.

* Single-line comments: Single line comments start with --.
* Multi-line comments: Multi-line comments start with /* and end with */.

## Stored Procedure
A stored procedure is a prepared SQL code that you can save, so the code can be reused over and over again.
So if you have an SQL query that you write over and over again, save it as a stored procedure, and then just call it to execute it.

You can also pass parameters to a stored procedure, so that the stored procedure can act based on the parameter value(s) that is passed.

**Syntax:**
```
CREATE PROCEDURE procedure_name
AS
sql_statement
GO;
```

**Execute a Stored Procedure**
```
EXEC procedure_name;
```


## JOINS
Joins are used to combine data from two or more tables based on a common column. There are four types of joins:

1. INNER JOIN
2. LEFT JOIN
3. RIGHT JOIN
4. FULL OUTER JOIN

1.INNER JOIN: The SQL INNER JOIN joins two tables based on a common column, and selects records that have matching values in these columns.

![image](https://user-images.githubusercontent.com/109821019/229991177-73513cb7-07fc-4fad-9a22-a7577cb601e1.png)

Syntax:

```
SELECT column_name(s)
FROM table1
INNER JOIN table2
ON table1.column_name = table2.column_name;
```

2. LEFT JOIN: 
The SQL LEFT JOIN joins two tables based on a common column, and selects records that have matching values in these columns and remaining rows from the left table.

![image](https://user-images.githubusercontent.com/109821019/229991509-6bd263a1-132d-4716-89c5-987d992887c6.png)

Syntax:
```
SELECT column_name(s)
FROM table1
LEFT JOIN table2
ON table1.column_name = table2.column_name;
```

3. RIGHT JOIN:
The SQL RIGHT JOIN joins two tables based on a common column, and selects records that have matching values in these columns and remaining rows from the right table.

![image](https://user-images.githubusercontent.com/109821019/229990476-59ab67cb-4567-484e-99ec-2766565c46e2.png)

Syntax:

```
SELECT column_name(s)
FROM table1
RIGHT JOIN table2
ON table1.column_name = table2.column_name;
```

4. FULL OUTER JOIN/FULL OUTER JOIN: The SQL FULL OUTER JOIN joins two tables based on a common column, and selects records that have matching values in these columns and remaining rows from both of the tables.

![image](https://user-images.githubusercontent.com/109821019/229990561-aaf161a8-237e-4960-b85b-05fd168e8a51.png)

Syntax:
```
SELECT column_name(s)
FROM table1
FULL OUTER JOIN table2
ON table1.column_name = table2.column_name
WHERE condition;
```

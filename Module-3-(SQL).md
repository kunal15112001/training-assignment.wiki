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


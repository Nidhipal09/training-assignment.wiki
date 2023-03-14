# MYSQL
* Most popular database management system software used for managing the relational database.   
* It is open-source database software, which is supported by Oracle Company. It is fast, scalable, and easy to use database management system in comparison with Microsoft SQL Server and Oracle Database.      
* It is written in C and C++ programming languages.     
* MySql implements a database as a directory that stores all files in the form of a table. It allows us to create a database mainly in two ways:

    1. MySQL Command Line Client
    2. MySQL Workbench

# Data Types in Mysql   
### Numeric Data Types:

* INT: a whole number from -2147483648 to 2147483647.     
* BIGINT: a large whole number from -9223372036854775808 to 9223372036854775807.  
* DECIMAL: a fixed-point decimal number, with a maximum of 65 total digits, and up to 30 digits after the decimal point. 

### Date and Time Data Types:

* DATE: a date in the format YYYY-MM-DD.         
* TIME: a time in the format HH:MM:SS.      
* DATETIME: a date and time in the format YYYY-MM-DD HH:MM:SS.         

### String Data Types:

* CHAR: a fixed-length string up to 255 characters.     
* VARCHAR: a variable-length string up to 65,535 characters.        
* TEXT: a long text string up to 4GB.    

### Boolean Data Type:

* BOOLEAN or BOOL: a true/false value.      

### Binary Data Types:

* BLOB: a binary large object up to 4GB.     
* BINARY: a fixed-length binary string up to 255 bytes.     
* VARBINARY: a variable-length binary string up to 65,535 bytes.      

### Enumerated Data Types:

* ENUM: a list of possible values.       

### Set Data Types:

* SET: a list of possible values, where multiple values can be selected.      

# MySQL Database
## MySQL Create Database

 ```sql
 CREATE DATABASE database_name; 
 ```  
   
 with charset and collation name
 ```sql           
 SHOW CREATE DATABASE database_name; 
 ```

## MySQL Select Database

 ```sql
 USE database_name;    
 ``` 

## MySQL Show Databases

```sql
SHOW DATABASES;
```

## MySQL Drop Database- 

 [IF EXISTS] prevents an error if the database doesn't exist.
 ```sql
 DROP DATABASE [IF EXISTS] database_name;  
 ```

In MySQL, we can also use the below syntax for deleting the database. It is because the schema is the synonym for the database, so we can use them interchangeably.

 ```sql
 DROP SCHEMA [IF EXISTS] database_name;          
 ```

# Tables
## MySQL CREATE Table

A table creation command requires three things:

1. Name of the table
2. Names of fields
3. Definitions for each field

  ```sql
  CREATE TABLE [IF NOT EXISTS] table_name(         
        column_definition1,  
        column_definition2,  
        ........,  
        table_constraints  
    );  
  ```

## MySQL ALTER Table
MySQL ALTER statement is used when you want to change the name of your table or any table field. It is also used to add or delete an existing column in a table.

The ALTER statement is always used with "ADD", "DROP" and "MODIFY" commands according to the situation.

  1. add a column       
  FIRST- add a column at the start of a table, AFTER- add a column after a column
  ```sql
  ALTER TABLE table_name  
  ADD new_column_name column_definition  
  [ FIRST | AFTER column_name ];     
  ```

 2. drop a column
 ```sql
 ALTER TABLE table_name
 DROP COLUMN column_name; 
 ```
 
 3. rename a column
 ```sql
 ALTER TABLE table_name
 RENAME COLUMN old_name to new_name; 
 ```
 
 4. modify a column's data type
 ```sql
 ALTER TABLE table_name
 MODIFY COLUMN column_name datatype; 
 ```

## MySQL Show Tables 
list of tables of a database
  
  ```sql
  SHOW TABLES; 
  ```

## MySQL Rename Table

  ```sql
  RENAME TABLE old_table TO new_table; 
  ```

## MySQL TRUNCATE Table
Deletes records of a table not its columns and their definitions

  ```sql
  TRUNCATE TABLE table_name; 
  ```

## MySQL Describe Table
Columns and their definitions(constraints like not null, primary key etc.)

  ```sql
  {DESCRIBE | DESC} table_name;  
  ```

## MySQL DROP Table

  ```sql
  DROP TABLE  table_name;  
  OR,  
  DROP TABLE  schema_name.table_name;  (to delete a table of another database)
  ```

## MySQL Temporary Table

MySQL has a feature to create a special table called a Temporary Table that allows us to keep temporary data. We can reuse this table several times in a particular session. 
This table is visible and accessible only for the current session. MySQL deletes this table automatically as long as the current session is closed or the user terminates the connection. 

  ```sql
  CREATE TEMPORARY TABLE table_name (  
     column_1, column_2, ..., table_constraints  
  );  

  CREATE TEMPORARY TABLE temporary_table_name 
  SELECT * FROM original_table_name;

  DROP TEMPORARY TABLE table_name; 
 ```

# MySQL Views
A view is a database object that has no values. Its contents are based on the base table. It contains rows and columns similar to the real table. In MySQL, the View is a virtual table created by a query by joining one or more tables. It is operated similarly to the base table but does not contain any data of its own. The View and table have one main difference that the views are definitions built on top of other tables (or views). If any changes occur in the underlying table, the same changes reflected in the View also.

```sql
  CREATE [OR REPLACE] VIEW view_name AS    
  SELECT columns    
  FROM tables    
  [WHERE conditions]; 
```

**OR REPLACE:** It is optional. It is used when a VIEW already exists. If you do not specify this clause and the VIEW already exists, the CREATE VIEW statement will return an error.

# MySQL Table Locking

A lock is a mechanism associated with a table used to restrict the unauthorized access of the data in a table. MySQL allows a client session to acquire a table lock explicitly to cooperate with other sessions to access the table's data. MySQL also allows table locking to prevent it from unauthorized modification into the same table during a specific period.

A session in MySQL can acquire or release locks on the table only for itself. Therefore, one session cannot acquire or release table locks for other sessions. It is to note that we must have a TABLE LOCK and SELECT privileges for table locking.

Table Locking in MySQL is mainly used to solve concurrency problems. It will be used while running a transaction, i.e., first read a value from a table (database) and then write it into the table (database).

MySQL provides two types of locks onto the table, which are:

**READ LOCK:** This lock allows a user to only read the data from a table. If e try to write in a table having READ LOCK then its going to throw       
this error - "Table 'table_name' was locked with a READ lock and can't be updated".   
Thus, we can see that once the READ lock is acquired on to the table, we cannot write data to the table in the same session.  

**WRITE LOCK:** This lock allows a user to do both reading and writing into a table. All other sessions cannot access the data of the table until
WRITE lock is released.    

```sql
    LOCK TABLES table_name [READ | WRITE]; 

    UNLOCK TABLES;  
```

## MySQL Account Lock

```sql
  CREATE USER account_name IDENTIFIED BY 'password' ACCOUNT LOCK;

  ALTER USER account_name IDENTIFIED BY 'password' ACCOUNT LOCK;  
```

The ACCOUNT LOCK clause specifies the initial locking state for a new user account. If we do not specify this clause with the statement, then a newly created user is stored in an unlocked state by default. If we have enabled the validate_password plugin during user creation, we cannot create an account without a password, even if it is locked.

If we want to release a lock from the existing user account, we need to use the ALTER USER… ACCOUNT UNLOCK statement as follows:

```sql
  ALTER USER [IF EXISTS] user_account_name ACCOUNT UNLOCK;  
```

SHOW CREATE USER statement to validate whether the account is unlocked or locked. If this column value is Y, it means the account is locked. If it contains N, it means the account is unlocked.

## MySQL Unlock Account

```sql
    ALTER USER [IF EXISTS] user_account_name ACCOUNT UNLOCK;  
```

# MySQL Constraints

The constraint in MySQL is used to specify the rule that allows or restricts what values/data will be stored in the table. They provide a suitable method to ensure data accuracy and integrity inside the table. It also helps to limit the type of data that will be inserted inside the table. If any interruption occurs between the constraint and data action, the action is failed.

The following are the most common constraints used in the MySQL:

## NOT NULL- 
Ensures that a column cannot have a NULL value 

```sql
ALTER TABLE Persons
MODIFY COLUMN Age int NOT NULL; 
```
   
## UNIQUE- 
Ensures that all values in a column are different    

```sql
ALTER TABLE Persons
ADD UNIQUE (ID); 
```

to name a constraint-

```sql
ALTER TABLE Persons
ADD CONSTRAINT UC_Person UNIQUE (ID,LastName); 

drop a constraint-
ALTER TABLE Persons
DROP INDEX UC_Person; 
```

## PRIMARY KEY- 
A combination of a NOT NULL and UNIQUE. Uniquely identifies each row in a table    

```sql
ALTER TABLE Persons
ADD PRIMARY KEY (ID);

ALTER TABLE Persons
DROP PRIMARY KEY; 
```

## FOREIGN KEY- 
Prevents actions that would destroy links between tables   

```sql
ALTER TABLE Orders
ADD FOREIGN KEY (PersonID) REFERENCES Persons(PersonID); 

ALTER TABLE Orders
DROP FOREIGN KEY FK_PersonOrder; 
```

## CHECK- 
Ensures that the values in a column satisfies a specific condition    

```sql
ALTER TABLE Persons
ADD CHECK (Age>=18); 

ALTER TABLE Persons
DROP CHECK CHK_PersonAge; 
```

## DEFAULT- 
Sets a default value for a column if no value is specified   

```sql
ALTER TABLE Persons
ALTER City SET DEFAULT 'Sandnes'; 

ALTER TABLE Persons
ALTER City DROP DEFAULT; 
```

## AUTO INCREMENT- 
A unique number to be generated automatically when a new record is inserted into a table.

```sql
ALTER TABLE Persons AUTO_INCREMENT=100; 
```

# MySQL records commands-
## MySQL INSERT Record
1. Specify both the column names and the values to be inserted:

```sql
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value, ...); 
```

2. If you are adding values for all the columns of the table, you do not need to specify the column names.

```sql
INSERT INTO table_name
VALUES (value1, value2, value, ...);
``` 

## MySQL UPDATE Record

```sql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition; 
```

## MySQL DELETE Record

```sql
DELETE FROM table_name WHERE condition;  
```

## MySQL SELECT Record

```sql
  SELECT * FROM tables [WHERE conditions]  
  [GROUP BY fieldName(s)]  
  [HAVING condition]   
  [ORDER BY fieldName(s)]  
  [LIMIT N];  
```

## Insert Into Select- 
Copies data from one table and inserts it into another table.

```sql
INSERT INTO table2 (column1, column2, column3, ...)
SELECT column1, column2, column3, ...
FROM table1
WHERE condition; 
```

# MySQL Clauses
## MySQL WHERE
to filter records.
It is used to extract only those records that fulfill a specified condition.

```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

Note: The WHERE clause is not only used in SELECT statements, it is also used in UPDATE, DELETE, etc.!

## MySQL DISTINCT
Inside a table, a column often contains many duplicate values; and sometimes you only want to list the different (distinct) values.

```sql
SELECT DISTINCT column1, column2, ...
FROM table_name; 
```

The following SQL statement lists the number of different (distinct) customer countries:

```sql
SELECT COUNT(DISTINCT Country) FROM Customers;
```

## MySQL ORDER BY
Sort the result-set in ascending or descending order.
Sorts the records in ascending order by default. To sort the records in descending order, use the DESC keyword.

```sql
SELECT column1, column2, ...
FROM table_name
ORDER BY column1, column2, ... ASC|DESC; 
```

## MySQL GROUP BY
Groups rows that have the same values into summary rows, like "find the number of customers in each country".
The GROUP BY statement is often used with aggregate functions (COUNT(), MAX(), MIN(), SUM(), AVG()) to group the result-set by one or more columns.

```sql
SELECT column_name(s)
FROM table_name
WHERE condition
GROUP BY column_name(s)
ORDER BY column_name(s); 
```
 
If multiple columns are specified then It groups records having same values in both the columns

## MySQL HAVING
The HAVING clause was added to SQL because the WHERE keyword cannot be used with aggregate functions.

```sql
SELECT column_name(s)
FROM table_name
WHERE condition
GROUP BY column_name(s)
HAVING condition
```

# Aggregate functions-
1. MIN() function returns the smallest value of the selected column.
2. MAX() function returns the largest value of the selected column.
3. COUNT() function returns the number of rows that matches a specified criterion.
4. AVG() function returns the average value of a numeric column. 
5. SUM() function returns the total sum of a numeric column. 

# SQL JOIN-
JOIN clause is used to combine rows from two or more tables, based on a related column between them.

Different Types of SQL JOINs:

1. **(INNER) JOIN:** Returns records that have matching values in both tables
2. **LEFT (OUTER) JOIN:** Returns all records from the left table, and the matched records from the right table
3. **RIGHT (OUTER) JOIN:** Returns all records from the right table, and the matched records from the left table
4. **FULL (OUTER) JOIN:** Returns all records when there is a match in either left or right table

![image](https://user-images.githubusercontent.com/89642500/224609536-35eaf275-7fa5-46f2-a04b-f364f10f38f3.png)
![image](https://user-images.githubusercontent.com/89642500/224609550-de62f367-06e8-4309-a77c-7bba82949f58.png)
![image](https://user-images.githubusercontent.com/89642500/224609559-faa52f93-7903-40ff-b3c6-27596a2a3c8a.png)
![image](https://user-images.githubusercontent.com/89642500/224609574-9ea631b7-5bd6-4d1d-a67e-04c13223e6ce.png)

To understand Inner join, Left join, Right join- we will take references of the following tables-          
![image](https://user-images.githubusercontent.com/89642500/224613553-480f83cf-6069-4191-a24f-363fb71d9945.png)    

## INNER JOIN- 
Selects records that have matching values in both tables.

**find customers with salespeople who serve them.**

```sql
SELECT cname, same 
FROM customers c 
INNER JOIN 
salespeople s 
ON s.snum=c.snum;
```

`+----------+---------+`   
`| cname    | sname   |`  
`+----------+---------+`  
`| Hoffman  | Peel    |`   
`| Giovanni | AxelRod |`  
`| Liu      | Serres  |`  
`| Grass    | Serres  |`   
`| Clemens  | Peel    |`   
`| Cisneros | Rifkin  |`  
`| Pereira  | Motika  |`  
`+----------+---------+`   

## LEFT JOIN-
Returns all records from the left table (table1), and the matching records from the right table (table2). The result is null records from the right side, if there is no match.

**find all salespeople with customers served by them.**

```sql
SELECT cname, same 
FROM salespeople s 
LEFT JOIN 
customers c 
ON s.snum=c.snum;
```

`+----------+---------+`  
`| cname    | sname   |`  
`+----------+---------+`  
`| Clemens  | Peel    |`    
`| Hoffman  | Peel    |`  
`| Grass    | Serres  |`     
`| Liu      | Serres  |`   
`| Giovanni | AxelRod |`      
`| Pereira  | Motika  |`  
`| Cisneros | Rifkin  |`   
`| NULL     | Fran    |`  
`+----------+---------+`  

## RIGHT JOIN-
Returns all records from the right table (table2), and the matching records from the left table (table1). The result is null records from the left side, if there is no match.

**find all salespeople with customers served by them.**

```sql
SELECT onum, same 
FROM orders o 
RIGHT JOIN 
salespeople s 
ON s.snum=o.snum;
```

`+------+---------+`  
`| onum | sname   |`  
`+------+---------+`  
`| 3011 | Peel    |`       
`| 3008 | Peel    |`     
`| 3003 | Peel    |`        
`| 3010 | Serres  |`      
`| 3007 | Serres  |`      
`| 3005 | Serres  |`    
`| 3009 | AxelRod |`  
`| 3002 | Motika  |`  
`| 3006 | Rifkin  |`  
`| 3001 | Rifkin  |`  
`| NULL | Fran    |`  
`+------+---------+`  

## FULL OUTER JOIN- 
Returns all records when there is a match in left (table1) or right (table2) table records.

![image](https://user-images.githubusercontent.com/89642500/224626431-fa5b1574-339a-48e3-9a9b-1707a83b26c0.png)

**find all customers with the order they have placed.**

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
FULL OUTER JOIN Orders ON Customers.CustomerID=Orders.CustomerID
ORDER BY Customers.CustomerName;
```

`CustomerName                       | OrderID`  
   
`Null                               | 10309`  
`Null                               | 10310`  
`Alfreds Futterkiste                | Null`  
`Ana Trujillo Emparedados y helados | 10308`  
`Antonio Moreno Taquería            | Null`  

## Self Join-
A regular join, but the table is joined with itself.

**Select all the possible combinations of customers you can assign.**

```sql
SELECT 
  c1.cname 'customer_1', 
  c2.cname 'customer_2' 
FROM 
  customers c1, 
  customers c2 
WHERE 
  NOT c1.cnum = c2.cnum 
  AND c1.snum = c2.snum;
```

`+------------+------------+`  
`| customer_1 | customer_2 |`  
`+------------+------------+`  
`| Clemens    | Hoffman    |`     
`| Grass      | Liu        |`     
`| Liu        | Grass      |`     
`| Hoffman    | Clemens    |`     
`+------------+------------+`   

## SQL UNION- 

The UNION operator is used to combine the result-set of two or more SELECT statements.

1. Every SELECT statement within UNION must have the same number of columns
2. The columns must also have similar data types
3. The columns in every SELECT statement must also be in the same order

**find all orders taken on October 3 or October 4.**

```sql
SELECT 
  onum, 
  amt, 
  odate 
FROM 
  Orders 
WHERE 
  odate = '1990-10-03' 
UNION 
SELECT 
  onum, 
  amt, 
  odate 
FROM 
  Orders 
WHERE 
  odate = '1990-10-04';
```

`+------+---------+------------+`  
`| onum | amt     | odate      |`  
`+------+---------+------------+`  
`| 3001 |   18.69 | 1990-10-03 |`  
`| 3003 |  767.19 | 1990-10-03 |`  
`| 3002 | 1900.10 | 1990-10-03 |`  
`| 3005 | 5160.45 | 1990-10-03 |`  
`| 3006 | 1098.16 | 1990-10-03 |`  
`| 3009 | 1713.23 | 1990-10-04 |`  
`| 3007 |   75.75 | 1990-10-04 |`  
`+------+---------+------------+`  

_The UNION operator selects only distinct values by default. To allow duplicate values, use UNION ALL_

### Difference between = and IN operators

1. = - gives an error if the subquery returns more than one value.   
   IN - doesn't give any error.     

2. There is no difference between the following: **both are functionally equivalent and equally efficient.   ** 

```sql
SELECT COUNT (*)
   FROM products
      WHERE t2 IN ('?', 'P?', 'P??')

SELECT COUNT (*)
   FROM products
      WHERE (t2 = '?' OR t2 = 'P?' OR t2 = 'P??')
```

The former gets rewritten as the latter during processing by the optimiser.   

3.  INs of this form limits to 1000 items, ORs don't have such a limitation.   

# NULL Value-
a NULL value is a field with no value.

****How to Test for NULL Values?
IS NULL and IS NOT NULL operators

### IFNULL()- to replace null values

```sql
SELECT sname, IFNULL(amt,0) amt 
FROM orders o 
RIGHT JOIN salespeople s 
ON s.snum=o.snum;
```

`+---------+---------+`  
`| sname   | amt     |`   
`+---------+---------+`   
`| Peel    | 9891.88 |`   
`| Peel    | 4723.00 |`   
`| Peel    |  767.19 |`   
`| Serres  | 1309.95 |`  
`| Serres  |   75.75 |`  
`| Serres  | 5160.45 |`  
`| AxelRod | 1713.23 |`  
`| Motika  | 1900.10 |`  
`| Rifkin  | 1098.16 |`  
`| Rifkin  |   18.69 |`  
`| Fran    |    0.00 |`  
`+---------+---------+`  

# ANY Operator- 
The ANY operator:
1. returns a boolean value as a result
2. returns TRUE if ANY of the subquery values meet the condition

**Find all orders with amounts smaller than any amount for a customer in SanJose. **

```sql
SELECT 
  onum, 
  amt 
FROM 
  orders 
WHERE 
  amt < ANY(
    SELECT 
      o.amt 
    FROM 
      orders o 
      INNER JOIN customers c ON c.cnum = o.cnum 
    WHERE 
      c.city = 'SanJose'
  );
```

`+------+---------+`      
`| onum | amt     |`   
`+------+---------+`   
`| 3001 |   18.69 |`    
`| 3003 |  767.19 |`   
`| 3002 | 1900.10 |`   
`| 3006 | 1098.16 |`   
`| 3009 | 1713.23 |`   
`| 3007 |   75.75 |`   
`| 3008 | 4723.00 |`   
`| 3010 | 1309.95 |`   
`+------+---------+`      

# ALL Operator-
The ALL operator:
1. returns a boolean value as a result
2. returns TRUE if ALL of the subquery values meet the condition
3. is used with SELECT, WHERE and HAVING statements

**Write a query using ANY or ALL that will find all salespeople who have no customers located in their city. **

```sql
SELECT 
  snum, 
  sname 
FROM 
  salespeople s 
WHERE 
  s.city <> ALL (
    SELECT 
      c.city 
    FROM 
      customers c 
    WHERE 
      c.snum = s.snum
  );
```

`+------+---------+`  
`| snum | sname   |`  
`+------+---------+`  
`| 1003 | AxelRod |`  
`| 1004 | Motika  |`  
`| 1007 | Rifkin  |`  
`| 1008 | Fran    |`  
`+------+---------+`     

# EXISTS Operator-
Used to test for the existence of any record in a subquery.
The EXISTS operator returns TRUE if the subquery returns one or more records.

**Write a query using the EXISTS operator that selects all salespeople with customers located in their cities who are not assigned to them. **

```sql
SELECT 
  snum, 
  sname 
FROM 
  salespeople s 
WHERE 
  EXISTS (
    SELECT 
      snum 
    FROM 
      customers c 
    WHERE 
      c.city = s.city 
      AND s.snum != c.snum
  );
```

`+------+--------+`  
`| snum | sname  |`  
`+------+--------+`  
`| 1002 | Serres |`  
`| 1004 | Motika |`  
`| 1008 | Fran   |`  
`+------+--------+`  

# LIKE Operator-
Used in a WHERE clause to search for a specified pattern in a column.

There are two wildcards often used in conjunction with the LIKE operator:
1. The percent sign (%) represents zero, one, or multiple characters
2. The underscore sign (_) represents one, single character

LIKE Operator examples and their description-
       
* **WHERE CustomerName LIKE 'a%'-**   Finds any values that start with "a"      
* **WHERE CustomerName LIKE '%a'-**   Finds any values that end with "a"         
* **WHERE CustomerName LIKE '%or%'-** Finds any values that have "or" in any position        
* **WHERE CustomerName LIKE '_r%'-**  Finds any values that have "r" in the second position         
* **WHERE CustomerName LIKE 'a_%'-**  Finds any values that start with "a" and are at least 2 characters in length       
* **WHERE CustomerName LIKE 'a__%'-** Finds any values that start with "a" and are at least 3 characters in length       
* **WHERE ContactName LIKE 'a%o'-**   Finds any values that start with "a" and ends with "o"         
    
**Write a query that selects the first customer in alphabetical order whose name begins with ‘G’. **

```sql
SELECT 
  cname 
FROM 
  customers 
WHERE 
  cname LIKE 'G%' 
ORDER BY 
  cname 
LIMIT 
  1;
```
	
`+----------+`   
`| cname    |`    
`+----------+`    
`| Giovanni |`    
`+----------+`     

# IN Operator- 
A shorthand for multiple OR conditions.

**Find all customers located in cities where Serres has customers. **

```sql
SELECT 
  cnum, 
  cname, 
  city 
FROM 
  customers 
WHERE 
  city IN (
    SELECT 
      c.city 
    FROM 
      customers c, 
      salespeople s 
    WHERE 
      c.snum = s.snum 
      AND s.sname = 'Serres'
  );
```

`+------+----------+---------+`    
`| cnum | cname    | city    |`    
`+------+----------+---------+`    
`| 2003 | Liu      | SanJose |`    
`| 2004 | Grass    | Berlin  |`    
`| 2008 | Cisneros | SanJose |`    
`+------+----------+---------+`    

# BETWEEN Operator-
Selects values within a given range. The values can be numbers, text, or dates.
The BETWEEN operator is inclusive: begin and end values are included. 

**Find all orders whose amount lies in between 500 and 1000.**

```sql
SELECT onum, amt 
FROM orders 
WHERE amt BETWEEN 500 and 1000; 
```

`+------+--------+`   
`| onum | amt    |`  
`+------+--------+`   
`| 3003 | 767.19 |`   
`+------+--------+`      

# Aliases-
Used to give a table, or a column in a table, a temporary name.
An alias is created with the AS keyword.

**Find max amount from the orders table.**
SELECT MAX(amt) AS "max amount" 
FROM orders;

`+------------+`  
`| max amount |`  
`+------------+`  
`| 9891.88    |`  
`+------------+`  

# AND, OR and NOT Operators-
The AND and OR operators are used to filter records based on more than one condition:

* The AND operator displays a record if all the conditions separated by AND are TRUE.

**Find all customers served by salespeople having snum 1001 and rating 100.**
SELECT cname 
FROM customers 
WHERE snum=1001 AND rating=100;

```sql
`+---------+`   
`| cname   |`   
`+---------+`   
`| Hoffman |`   
`| Clemens |`   
`+---------+`    
```

* The OR operator displays a record if any of the conditions separated by OR is TRUE.

**Find all customers served by salespeople having snum 1001 or 1002.**

```sql
SELECT cname 
FROM customers 
WHERE snum=1001 OR snum=1002;
```

`+---------+`    
`| cname   |`    
`+---------+`    
`| Hoffman |`    
`| Liu     |`   
`| Grass   |`   
`| Clemens |`   
`+---------+`   

The NOT operator displays a record if the condition(s) is NOT TRUE.

**Find all customers not served by salesperson with snum=1001.**
```sql
SELECT cname 
FROM customers 
WHERE NOT snum=1001;
```

`+----------+`    
`| cname    |`    
`+----------+`   
`| Giovanni |`   
`| Liu      |`   
`| Grass    |`   
`| Cisneros |`   
`| Pereira  |`   
`+----------+`   

# IF()-
IF ( expression 1, expression 2, expression 3    
   
Expression 1- It is a value, which is used for validation.   
Expression 2- It returns a value when the condition evaluates to true.   
Expression 3- It returns a value when the condition evaluates to false.   

```sql
SELECT IF(200>350,'YES','NO');  
```

Output:
NO



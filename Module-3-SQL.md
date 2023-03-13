# MYSQL

* most popular database management system software used for managing the relational database.   
* It is open-source database software, which is supported by Oracle Company. It is fast, scalable, and easy to use database management system in comparison with Microsoft SQL Server and Oracle Database.      
* It is written in C and C++ programming language.     
* MySql implements a database as a directory that stores all files in the form of a table. It allows us to create a database mainly in two ways:

    1. MySQL Command Line Client
    2. MySQL Workbench


# Data Types in Mysql   
### Numeric Data Types:

    INT: a whole number from -2147483648 to 2147483647.
    BIGINT: a large whole number from -9223372036854775808 to 9223372036854775807.
    DECIMAL: a fixed-point decimal number, with a maximum of 65 total digits, and up to 30 digits after the decimal point.

### Date and Time Data Types:

    DATE: a date in the format YYYY-MM-DD.
    TIME: a time in the format HH:MM:SS.
    DATETIME: a date and time in the format YYYY-MM-DD HH:MM:SS.

### String Data Types:

    CHAR: a fixed-length string up to 255 characters.
    VARCHAR: a variable-length string up to 65,535 characters.
    TEXT: a long text string up to 4GB.

### Boolean Data Type:

    BOOLEAN or BOOL: a true/false value.

### Binary Data Types:

    BLOB: a binary large object up to 4GB.
    BINARY: a fixed-length binary string up to 255 bytes.
    VARBINARY: a variable-length binary string up to 65,535 bytes.

### Enumerated Data Types:

    ENUM: a list of possible values.

### Set Data Types:

    SET: a list of possible values, where multiple values can be selected.


# MySQL Database
## MySQL Create Database

 ```sql
 mysql> CREATE DATABASE employeesdb;

 mysql> SHOW CREATE DATABASE employeesdb;  (with charset and collation name) 
 ```

## MySQL Select Database

 ```sql
 USE employeesdb;
 ``` 

## MySQL Show Databases

 ```sql
 mysql> SHOW DATABASES;  (list of all databases)
 ```

## MySQL Drop Database- 

 ```sql
 DROP DATABASE [IF EXISTS] database_name;  ([IF EXISTS] prevents an error if the database doesn't exist.)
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
  ```sql
  ALTER TABLE table_name  
  ADD new_column_name column_definition  
  [ FIRST | AFTER column_name ];     (FIRST- add a column at the start of a table, AFTER- add a column after a column)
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

  ```sql
  mysql> SHOW TABLES; (list of tables of a database)  
  ```

## MySQL Rename Table

  ```sql
  mysql> RENAME TABLE old_table TO new_table; 
  ```

## MySQL TRUNCATE Table

 TRUNCATE TABLE table_name; (deletes records of a table not its columns and their definitions)

## MySQL Describe Table

  {DESCRIBE | DESC} table_name;  (columns and their definitions(constraints like not null, primary key etc.))

## MySQL DROP Table

 mysql> DROP TABLE  table_name;  
 OR,  
 mysql> DROP TABLE  schema_name.table_name;  


## MySQL Temporary Table

MySQL has a feature to create a special table called a Temporary Table that allows us to keep temporary data. We can reuse this table several times in a particular session. 
This table is visible and accessible only for the current session. MySQL deletes this table automatically as long as the current session is closed or the user terminates the connection. 

  mysql> CREATE TEMPORARY TABLE table_name (  
     column_1, column_2, ..., table_constraints  
  );  

  CREATE TEMPORARY TABLE temporary_table_name 
  SELECT * FROM original_table_name;

  DROP TEMPORARY TABLE table_name; 


# MySQL Views

A view is a database object that has no values. Its contents are based on the base table. It contains rows and columns similar to the real table. In MySQL, the View is a virtual table created by a query by joining one or more tables. It is operated similarly to the base table but does not contain any data of its own. The View and table have one main difference that the views are definitions built on top of other tables (or views). If any changes occur in the underlying table, the same changes reflected in the View also.

  CREATE [OR REPLACE] VIEW view_name AS    
  SELECT columns    
  FROM tables    
  [WHERE conditions]; 

OR REPLACE: It is optional. It is used when a VIEW already exists. If you do not specify this clause and the VIEW already exists, the CREATE VIEW statement will return an error.

# MySQL Table Locking

A lock is a mechanism associated with a table used to restrict the unauthorized access of the data in a table. MySQL allows a client session to acquire a table lock explicitly to cooperate with other sessions to access the table's data. MySQL also allows table locking to prevent it from unauthorized modification into the same table during a specific period.

A session in MySQL can acquire or release locks on the table only for itself. Therefore, one session cannot acquire or release table locks for other sessions. It is to note that we must have a TABLE LOCK and SELECT privileges for table locking.

Table Locking in MySQL is mainly used to solve concurrency problems. It will be used while running a transaction, i.e., first read a value from a table (database) and then write it into the table (database).

MySQL provides two types of locks onto the table, which are:

    READ LOCK: This lock allows a user to only read the data from a table. If e try to write in a table having READ LOCK then its going to throw       
    this error - "Table 'table_name' was locked with a READ lock and can't be updated".
    Thus, we can see that once the READ lock is acquired on to the table, we cannot write data to the table in the same session.

    WRITE LOCK: This lock allows a user to do both reading and writing into a table. All other sessions cannot access the data of the table until
    WRITE lock is released.

    mysql> LOCK TABLES table_name [READ | WRITE]; 

    mysql> UNLOCK TABLES;  

## MySQL Account Lock

  CREATE USER account_name IDENTIFIED BY 'password' ACCOUNT LOCK;

  ALTER USER account_name IDENTIFIED BY 'password' ACCOUNT LOCK;  

The ACCOUNT LOCK clause specifies the initial locking state for a new user account. If we do not specify this clause with the statement, then a newly created user is stored in an unlocked state by default. If we have enabled the validate_password plugin during user creation, we cannot create an account without a password, even if it is locked.

If we want to release a lock from the existing user account, we need to use the ALTER USER… ACCOUNT UNLOCK statement as follows:

  ALTER USER [IF EXISTS] user_account_name ACCOUNT UNLOCK;  

SHOW CREATE USER statement to validate whether the account is unlocked or locked. If this column value is Y, it means the account is locked. If it contains N, it means the account is unlocked.

## MySQL Unlock Account

    ALTER USER [IF EXISTS] user_account_name ACCOUNT UNLOCK;  


# MySQL Constraints

The constraint in MySQL is used to specify the rule that allows or restricts what values/data will be stored in the table. They provide a suitable method to ensure data accuracy and integrity inside the table. It also helps to limit the type of data that will be inserted inside the table. If any interruption occurs between the constraint and data action, the action is failed.

The following are the most common constraints used in the MySQL:

## NOT NULL- Ensures that a column cannot have a NULL value 
ALTER TABLE Persons
MODIFY COLUMN Age int NOT NULL; 
   
## UNIQUE- Ensures that all values in a column are different    
ALTER TABLE Persons
ADD UNIQUE (ID); 

to name a constraint-
ALTER TABLE Persons
ADD CONSTRAINT UC_Person UNIQUE (ID,LastName); 

drop a constraint-
ALTER TABLE Persons
DROP INDEX UC_Person; 

## PRIMARY KEY- A combination of a NOT NULL and UNIQUE. Uniquely identifies each row in a table    
ALTER TABLE Persons
ADD PRIMARY KEY (ID);

ALTER TABLE Persons
DROP PRIMARY KEY; 

## FOREIGN KEY- Prevents actions that would destroy links between tables   
ALTER TABLE Orders
ADD FOREIGN KEY (PersonID) REFERENCES Persons(PersonID); 

ALTER TABLE Orders
DROP FOREIGN KEY FK_PersonOrder; 

## CHECK- Ensures that the values in a column satisfies a specific condition    
ALTER TABLE Persons
ADD CHECK (Age>=18); 

ALTER TABLE Persons
DROP CHECK CHK_PersonAge; 

## DEFAULT- Sets a default value for a column if no value is specified   
ALTER TABLE Persons
ALTER City SET DEFAULT 'Sandnes'; 

ALTER TABLE Persons
ALTER City DROP DEFAULT; 

## AUTO INCREMENT- a unique number to be generated automatically when a new record is inserted into a table.
ALTER TABLE Persons AUTO_INCREMENT=100; 

# MySQL records commands-
## MySQL INSERT Record

1. Specify both the column names and the values to be inserted:
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value, ...); 

2. If you are adding values for all the columns of the table, you do not need to specify the column names.
INSERT INTO table_name
VALUES (value1, value2, value, ...); 

## MySQL UPDATE Record

UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition; 

## MySQL DELETE Record

DELETE FROM table_name WHERE condition;  

## MySQL SELECT Record

  SELECT * FROM tables [WHERE conditions]  
  [GROUP BY fieldName(s)]  
  [HAVING condition]   
  [ORDER BY fieldName(s)]  
  [LIMIT N];  

## Insert Into Select- 

copies data from one table and inserts it into another table.

INSERT INTO table2 (column1, column2, column3, ...)
SELECT column1, column2, column3, ...
FROM table1
WHERE condition; 

# MySQL Clauses
## MySQL WHERE

MySQL WHERE Clause is used with SELECT, INSERT, UPDATE and DELETE clause to filter the results. It specifies a specific position where you have to do the operation.

  WHERE conditions;  

  SELECT *  
  FROM officers  
  WHERE address = 'Mau';  

## MySQL DISTINCT

MySQL DISTINCT clause is used to remove duplicate records from the table and fetch only the unique records. The DISTINCT clause is only used with the SELECT statement.

  SELECT DISTINCT expressions  
  FROM tables  
  [WHERE conditions];  

## MySQL FROM

The MySQL FROM Clause is used to select some records from a table. It can also be used to retrieve records from multiple tables using JOIN condition.

  FROM table1  
  [ { INNER JOIN | LEFT [OUTER] JOIN| RIGHT [OUTER] JOIN } table2  
  ON table1.column1 = table2.column1 ]  

## MySQL ORDER BY

The MYSQL ORDER BY Clause is used to sort the records in ascending or descending order.

  SELECT expressions  
  FROM tables  
  [WHERE conditions]  
  ORDER BY expression [ ASC | DESC ];  

  SELECT * FROM Customers
  ORDER BY Country, CustomerName;  (it orders by Country, but if some rows have the same Country, it orders them by CustomerName)

## MySQL GROUP BY

The MYSQL GROUP BY Clause is used to collect data from multiple records and group the result by one or more column. It is generally used in a SELECT statement.

You can also use some aggregate functions like COUNT, SUM, MIN, MAX, AVG etc. on the grouped column.

  SELECT expression1, expression2, ... expression_n,   
  aggregate_function (expression)  
  FROM tables  
  [WHERE conditions]  
  GROUP BY expression1, expression2, ... expression_n;  

## MySQL HAVING

MySQL HAVING Clause is used with GROUP BY clause. It always returns the rows where condition is TRUE.

  SELECT expression1, expression2, ... expression_n,   
  aggregate_function (expression)  
  FROM tables  
  [WHERE conditions]  
  GROUP BY expression1, expression2, ... expression_n  
  HAVING condition;  


### Difference between = and IN operators

1. = - gives an error if the subquery returns more than one value.   
   IN - doesn't give any error.     

2. There is no difference between the following: both are functionally equivalent and equally efficient.    

SELECT COUNT (*)
   FROM products
      WHERE t2 IN ('?', 'P?', 'P??')

SELECT COUNT (*)
   FROM products
      WHERE (t2 = '?' OR t2 = 'P?' OR t2 = 'P??')

The former gets rewritten as the latter during processing by the optimiser.   

3.  INs of this form limits to 1000 items, ORs don't have such a limitation.   
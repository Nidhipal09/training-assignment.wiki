# MYSQL

* MySQL is currently the most popular database management system software used for managing the relational database.   
* It is open-source database software, which is supported by Oracle Company. It is fast, scalable, and easy to use database management system in comparison with Microsoft SQL Server and Oracle Database.      
* It is written in C and C++ programming language.     
* MySql implements a database as a directory that stores all files in the form of a table. It allows us to create a database mainly in two ways:

    1. MySQL Command Line Client
    2. MySQL Workbench


# Data Types in Mysql

MySQL supports a wide range of data types to store various types of data. Here are the most commonly used data types in MySQL:      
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

A database is used to store the collection of records in an organized form. It allows us to hold the data into tables, rows, columns, and indexes to find the relevant information frequently. We can access and manage the records through the database very easily.

 mysql> CREATE DATABASE employeesdb;

 mysql> SHOW CREATE DATABASE employeedb;    

 mysql> SHOW DATABASES;   

 mysql> USE emplyeedb;   

## MySQL Select Database

SELECT Database is used in MySQL to select a particular database to work with. This query is used when multiple databases are available with MySQL Server.

 USE database_name;  

 USE customers;

## MySQL Show Databases

When we work with the MySQL server, it is a common task to show or list the databases, displaying the table from a particular database, and information of user accounts and their privileges that reside on the server. In this article, we are going to focus on how to list databases in the MySQL server.

We can list all the databases available on the MySQL server host using the following command, as shown below:

 mysql> SHOW DATABASES;  

## MySQL Drop Database

We can drop an existing database in MySQL by using the DROP DATABASE statement with the below syntax:

    DROP DATABASE [IF EXISTS] database_name;    

In MySQL, we can also use the below syntax for deleting the database. It is because the schema is the synonym for the database, so we can use them interchangeably.

    DROP SCHEMA [IF EXISTS] database_name;    


# Tables
## MySQL CREATE Table

A table is used to organize data in the form of rows and columns and used for both storing and displaying records in the structure format. It is similar to worksheets in the spreadsheet application. A table creation command requires three things:

    Name of the table

    Names of fields

    Definitions for each field

    CREATE TABLE [IF NOT EXISTS] table_name(  
        column_definition1,  
        column_definition2,  
        ........,  
        table_constraints  
    );  


## MySQL ALTER Table

MySQL ALTER statement is used when you want to change the name of your table or any table field. It is also used to add or delete an existing column in a table.

The ALTER statement is always used with "ADD", "DROP" and "MODIFY" commands according to the situation.

  ALTER TABLE table_name  
  ADD new_column_name column_definition  
  [ FIRST | AFTER column_name ]; 

    table_name: It specifies the name of the table that you want to modify.

    new_column_name: It specifies the name of the new column that you want to add to the table.

    column_definition: It specifies the data type and definition of the column (NULL or NOT NULL, etc).

    FIRST | AFTER column_name: It is optional. It tells MySQL where in the table to create the column. If this parameter is not specified, the new column will be added to the end of the table.

## MySQL Show Tables

The show or list table is very important when we have many databases that contain various tables. Sometimes the table names are the same in many databases; in that case, this query is very useful. We can get the number of table information of a database using the following statement:

  mysql> SHOW TABLES; 

## MySQL Rename Table

Sometimes our table name is non-meaningful, so it is required to rename or change the name of the table. MySQL provides a useful syntax that can rename one or more tables in the current database.

  mysql> RENAME old_table TO new_table; 

## MySQL TRUNCATE Table

The TRUNCATE statement in MySQL removes the complete data without removing its structure. It is a part of DDL or data definition language command. Generally, we use this command when we want to delete an entire data from a table without removing the table structure.

 TRUNCATE [TABLE] table_name;

## MySQL Describe Table

DESCRIBE means to show the information in detail. Since we have tables in MySQL, so we will use the DESCRIBE command to show the structure of our table, such as column names, constraints on column names, etc. The DESC command is a short form of the DESCRIBE command. Both DESCRIBE and DESC command are equivalent and case sensitive.

  {DESCRIBE | DESC} table_name;  

## MySQL DROP Table

MYSQL uses a Drop Table statement to delete the existing table. This statement removes the complete data of a table along with the whole structure or definition permanently from the database. So, you must be very careful while removing the table because we cannot recover the lost data after deleting it.

 mysql> DROP TABLE  table_name;  
 OR,  
 mysql> DROP TABLE  schema_name.table_name;  


## MySQL Temporary Table

MySQL has a feature to create a special table called a Temporary Table that allows us to keep temporary data. We can reuse this table several times in a particular session. It is available in MySQL for the user from version 3.23, and above so if we use an older version, this table cannot be used. This table is visible and accessible only for the current session. MySQL deletes this table automatically as long as the current session is closed or the user terminates the connection. We can also use the [DROP TABLE](https://www.javatpoint.com/mysql-drop-table) command for removing this table explicitly when the user is not going to use it.

  mysql> CREATE TEMPORARY TABLE table_name (  
     column_1, column_2, ..., table_constraints  
  );  

## MySQL Add/Delete Column

A column is a series of cells in a table that may contain text, numbers, and images. Every column stores one value for each row in a table. In this section, we are going to discuss how to add or delete columns in an existing table.

  ALTER TABLE table_name   
      ADD COLUMN column_name column_definition [FIRST|AFTER existing_column]; 

Sometimes, we want to remove single or multiple columns from the table. MySQL allows the ALTER TABLE DROP COLUMN statement to delete the column from the table. The following is the syntax to do this:

  ALTER TABLE table_name  DROP COLUMN column_name; 

## MySQL Show Columns

The following is a syntax to display the column information in a specified table:

  SHOW [EXTENDED] [FULL] {COLUMNS | FIELDS}  
      {FROM | IN} table_name  
      [{FROM | IN} db_name]  
      [LIKE 'pattern' | WHERE expr] 

Let's discuss the syntax parameters in detail.

The EXTENDED is an optional keyword to display the information, including hidden columns. MySQL uses hidden columns internally that are not accessible by users.

The FULL is also an optional keyword to display the column information, including collation, comments, and the privileges we have for each column.

The table_name is the name of a table from which we are going to show column information.

The db_name is the name of a database containing a table from which we will show column information.

The LIKE or WHERE clause is used to display only the matched column information in a given table.
MySQL Rename Column

Sometimes our column name is non-meaningful, so it is required to rename or change the column's name. MySQL provides a useful syntax that can rename one or more columns in the table. Few privileges are essential before renaming the column, such as ALTER and DROP statement privileges.

MySQL can rename the column name in two ways:

    Using the CHANGE statement

    ALTER TABLE table_name   
    CHANGE COLUMN old_column_name new_column_name Data Type;  

    Using the RENAME statement

    ALTER TABLE table_name   
    RENAME COLUMN old_column_name TO new_column_name;  

# MySQL Views

A view is a database object that has no values. Its contents are based on the base table. It contains rows and columns similar to the real table. In MySQL, the View is a virtual table created by a query by joining one or more tables. It is operated similarly to the base table but does not contain any data of its own. The View and table have one main difference that the views are definitions built on top of other tables (or views). If any changes occur in the underlying table, the same changes reflected in the View also.

  CREATE [OR REPLACE] VIEW view_name AS    
  SELECT columns    
  FROM tables    
  [WHERE conditions]; 

Parameters: The view syntax contains the following parameters:

OR REPLACE: It is optional. It is used when a VIEW already exists. If you do not specify this clause and the VIEW already exists, the CREATE VIEW statement will return an error.

view_name: It specifies the name of the VIEW that you want to create in MySQL.

WHERE conditions: It is also optional. It specifies the conditions that must be met for the records to be included in the VIEW.

# MySQL Table Locking

A lock is a mechanism associated with a table used to restrict the unauthorized access of the data in a table. MySQL allows a client session to acquire a table lock explicitly to cooperate with other sessions to access the table's data. MySQL also allows table locking to prevent it from unauthorized modification into the same table during a specific period.

A session in MySQL can acquire or release locks on the table only for itself. Therefore, one session cannot acquire or release table locks for other sessions. It is to note that we must have a TABLE LOCK and SELECT privileges for table locking.

Table Locking in MySQL is mainly used to solve concurrency problems. It will be used while running a transaction, i.e., first read a value from a table (database) and then write it into the table (database).

MySQL provides two types of locks onto the table, which are:

    READ LOCK: This lock allows a user to only read the data from a table.

    WRITE LOCK: This lock allows a user to do both reading and writing into a table.

    mysql> LOCK TABLES table_name [READ | WRITE]; 

    mysql> UNLOCK TABLES;  

## MySQL Account Lock

A lock is a mechanism used to prevent unauthorized modifications into our database. It is essential to the security of our database. In this article, we are going to learn how to use the CREATE USER… ACCOUNT LOCK and ALTER TABLE… ACCOUNT LOCK statements for locking the user accounts in the MySQL server.

  CREATE USER account_name IDENTIFIED BY 'password' ACCOUNT LOCK;

  ALTER USER account_name IDENTIFIED BY 'password' ACCOUNT LOCK;  

## MySQL Account Unlock

If we want to release a lock from the existing user account, we need to use the ALTER USER… ACCOUNT UNLOCK statement as follows:

  ALTER USER [IF EXISTS] user_account_name ACCOUNT UNLOCK;  


# MySQL Constraints

The constraint in MySQL is used to specify the rule that allows or restricts what values/data will be stored in the table. They provide a suitable method to ensure data accuracy and integrity inside the table. It also helps to limit the type of data that will be inserted inside the table. If any interruption occurs between the constraint and data action, the action is failed.

The following are the most common constraints used in the MySQL:

*     NOT NULL
*     CHECK
*     DEFAULT
*     PRIMARY KEY
*     AUTO_INCREMENT
*     UNIQUE
*     INDEX
*     ENUM
*     FOREIGN KEY

## MySQL INSERT Record

MySQL INSERT statement is used to store or add data in MySQL table within the database. We can perform insertion of records in two ways using a single query in MySQL:

  INSERT INTO table_name ( field1, field2,...fieldN )    
  VALUES    
  ( value1, value2,...valueN );    

## MySQL UPDATE Record

MySQL UPDATE query is a DML statement used to modify the data of the MySQL table within the database. In a real-life scenario, records are changed over a period of time. So, we need to make changes in the values of the tables also. To do so, it is required to use the UPDATE query.

The UPDATE statement is used with the SET and [WHERE clauses](https://www.javatpoint.com/mysql-where). The SET clause is used to change the values of the specified column. We can update single or multiple columns at a time.

  UPDATE table_name     
  SET column_name1 = new-value1,   
          column_name2=new-value2, ...    
  [WHERE Clause]

## MySQL DELETE Record

MySQL DELETE statement is used to remove records from the MySQL table that is no longer required in the database. This query in MySQL deletes a full row from the table and produces the count of deleted rows. It also allows us to delete more than one record from the table within a single query, which is beneficial while removing large numbers of records from a table. By using the delete statement, we can also remove data based on conditions.

Once we delete the records using this query, we cannot recover it. Therefore before deleting any records from the table, it is recommended to create a backup of your database. The database backups allow us to restore the data whenever we need it in the future.

  DELETE FROM table_name WHERE condition;  

## MySQL SELECT Record

The SELECT statement in MySQL is used to fetch data from one or more tables. We can retrieve records of all fields or specified fields that match specified criteria using this statement.

  SELECT * FROM tables [WHERE conditions]  
  [GROUP BY fieldName(s)]  
  [HAVING condition]   
  [ORDER BY fieldName(s)]  
  [OFFSET M ][LIMIT N];  

## Insert Into Select

Sometimes we want to insert data of one table into the other table in the same or different database. It is not very easy to enter these data using the INSERT query manually. We can optimize this process with the use of MySQL INSERT INTO SELECT query. It allows us to populate the MySQL tables quickly. This section will cover the INSERT INTO SELECT command, syntax, and its use cases.

We must consider the following point before using this statement:

    The data types in source and target tables must be the same.
    The existing records in the target table should be unaffected.

The following is the basic syntax that illustrates the use of the INSERT INTO SELECT command in MySQL. If we want to copy all data from one table into another table, we can use the below statement:

  INSERT INTO table_name2  
  SELECT * FROM table_name1  
  WHERE condition;  umn_list)  
  VALUES (value_list);  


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


# Control Flow Function

MySQL IF()
MySQL IFNULL()
MySQL NULLIF()
MySQL CASE
MySQL IF Statement

# MySQL Conditions

MySQL AND
MySQL OR
MySQL AND OR
MySQL Boolean
MySQL LIKE
MySQL IN
MySQL ANY
MySQL Exists
MySQL NOT
MySQL Not Equal
MySQL IS NULL
MySQL IS NOT NULL
MySQL BETWEEN

# MySQL Join

MySQL JOIN
MySQL Inner Join
MySQL Left Join
MySQL Right Join
MySQL CROSS JOIN
MySQL SELF JOIN
MySQL DELETE JOIN
MySQL Update Join
MySQL EquiJoin
MySQL Natural Join
Left Join vs Right Join
MySQL Union vs Join

# MySQL Key
MySQL Unique Key
MySQL Primary Key
MySQL Foreign Key
MySQL Composite Key

# Aggregate Functions
MySQL Aggregate Functions
MySQL count()
MySQL sum()
MySQL avg()
MySQL min()
MySQL max()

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
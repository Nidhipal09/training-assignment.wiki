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

  ```sqlq
  mysql> SHOW TABLES; (list of tables of a database)  
  ```

## MySQL Rename Table

  ```sql
  mysql> RENAME old_table TO new_table; 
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

    READ LOCK: This lock allows a user to only read the data from a table.

    WRITE LOCK: This lock allows a user to do both reading and writing into a table.

    mysql> LOCK TABLES table_name [READ | WRITE]; 

    mysql> UNLOCK TABLES;  

## MySQL Account Lock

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

# MySQL records commands-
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
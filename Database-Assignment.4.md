### Q1= What is DDL?

A data definition language or data description language (DDL) is a syntax similar to a computer programming language for defining data structures, especially database schema. In Database Management Systems (DBMS), it is used to specify a database scheme as a set of definitions (expressed in DDL). In SQL, the Data Definition Language (DDL) allows you to create, alter, and destroy database objects.

### Q2= What is DML?

A data manipulation language (DML) is a family of syntax elements similar to a computer programming language used for selecting, inserting, deleting and updating data in a database. Performing read-only queries of data is sometimes also considered a component of DML.
A popular data manipulation language is that of Structured Query Language (SQL), which is used to retrieve and manipulate data in a relational database.

### Q3= What is difference between DDL and DML?

**DDL**

Data Definition Language (DDL) statements are used to define the database structure or schema. Some examples:

CREATE - to create objects in the database

ALTER - alters the structure of the database

DROP - delete objects from the database

TRUNCATE - remove all records from a table, including all spaces allocated for the records are removed

COMMENT - add comments to the data dictionary

RENAME - rename an object

**DML**

Data Manipulation Language (DML) statements are used for managing data within schema objects. Some examples:

SELECT - retrieve data from the a database

INSERT - insert data into a table

UPDATE - updates existing data within a table

DELETE - deletes all records from a table, the space for the records remain

MERGE - UPSERT operation (insert or update)

CALL - call a PL/SQL or Java subprogram

EXPLAIN PLAN - explain access path to data

LOCK TABLE - control concurrency

### Q4= Define Datatypes in  SQL?

The following is a list of datatypes available in MySQL, which includes string, numeric, date/time, and large object datatypes.

**STRING DATATYPES**

The following are the String Datatypes in MySQL:

* CHAR
* VARCHAR
* TINYTEXT 
* TEXT
* MEDIUMTEXT
* LONGTEXT
* BINARY
* VARBINARY

**NUMERIC DATATYPES**

The following are the Numeric Datatypes in MySQL:
* BIT
* TINYINT
* SMALLINT
* MEDIUMINT
* INT
* INTEGER
* BIGINT
* DECIMAL
* DEC
* NUMERIC
* FIXED
* FLOAT
* DOUBLE
* DOUBLE PRECISION
* REAL

**DATE/TIME DATATYPES**

The following are the Date/Time Datatypes in MySQL:	

* DATE
* DATETIME
* TIMESTAMP 
* TIME
* YEAR

**LARGE OBJECT (LOB) DATATYPES**

The following are the LOB Datatypes in MySQL:

* TINYBLOB
* BLOB
* MEDIUMBLOB
* LONGTEXT

### Q5=Char VS Varchar :

CHAR Data Type is a Fixed Length Data Type. For example, if you declare a variable/column of CHAR (10) data type, then it will always take 10 bytes irrespective of whether you are storing 1 character or 10 character in this variable or column. And in this example, as we have declared this variable/column as CHAR(10), so we can store max 10 characters in this column.

On the other hand, VARCHAR is a variable length Data Type. For example, if you declare a variable/column of VARCHAR (10) data type, it will take the number of bytes equal to the number of characters stored in this column. So, in this variable/column, if you are storing only one character, then it will take only one byte and if we are storing 10 characters, then it will take 10 bytes. And in this example, as we have declared this variable/column as VARCHAR (10), so we can store max 10 characters in this column.
 


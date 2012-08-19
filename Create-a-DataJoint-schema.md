### What's a schema?
A DataJoint project is organized as a dedicated _schema_: a collection of logically related tables hosted on the database server. The word 'schema' is synonymous with 'database' in this context.

On the MATLAB side, each schema has its own _namespace_ or _package_. Here is the [MathWorks page about packages](http://www.mathworks.com/help/techdoc/matlab_oop/brfynt_-1.html).

A _DataJoint schema_ is the pairing of a MySQL schema and MATLAB package. 

DataJoint easily supports projects that span multiple schemas. For example, it is very convenient to set up a common schema for the acquisition and pre-processing of data while data analysis may be performed in separate schemas.

### Create a DataJoint schema
Ask your database administrator to create schemas for your project and obtain the connection information: 

1. the server host name, including the database server port 
1. user name
1. password
1. schema names for your project

### Specify the connection information
Assign the connection information to the DataJoint environment variables `DJ_HOST`, `DJ_USER`, and `DJ_PASS`. Environment variables are specified differently on different operating systems. For example, on MacOS X, you can add the following lines to `~/.profile`:
```
EXPORT DJ_HOST = "mysqlhost.university.edu:3306"    
EXPORT DJ_USER = "myusername"
EXPORT DJ_PASS = "mypassword"
```
Note that the server port is appended to the host name, separated by a column.

On Windows, the environment variables are set through the **Properties** dialog of the **My computer** icon. See http://support.microsoft.com/kb/310519 (Windows XP) or http://www.itechtalk.com/thread3595.html (Windows 7).

Alternatively, you may set the environment variables directly from MATLAB. For example, you could include the following lines to your **startup.m**.
```
setenv DJ_HOST mysqlhost.university.edu:3306    
setenv DJ_USER myusername
setenv DJ_PASS mypassword
```
From MATLAB, check that your environment variables are set, e.g.
```
>> getenv DJ_HOST
```
To test your connection, type
```
>> dj.conn
```
If you are familiar with SQL, you can execute SQL commands using the connection object returned by **dj.conn**:
```
>> query(dj.conn, 'SHOW SCHEMAS')
```

### Optional: initial command
For special technical reasons, sometimes users may want to execute an SQL query at the start of each connection. Use the optional environment variable `DJ_INIT` to specify the initial command. 

For example, setting the initial command to
```
setenv DJ_INIT 'SET SESSION sql_mode="TRADITIONAL"'
```
will set the subsequent connections to the [traditional SQL mode](http://dev.mysql.com/doc/refman/5.6/en/server-sql-mode.html). The initial command is used to modify session settings when they cannot be modified globally for all users using the server configuration file.
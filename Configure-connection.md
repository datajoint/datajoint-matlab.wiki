### Set your user credentials 
Ask your database administrator to open a database server account for you and grant you all privileges to schemas that begin with your username, followed by an underscore in addition to common schemas shared by multiple users.

If you user name is 'fred', your database administrator will run this command 
```SQL
grant all privileges on `fred_\%`.* to 'fred'@'%';
```

### Specify the connection information
Assign the connection information to the DataJoint environment variables `DJ_HOST`, `DJ_USER`, and `DJ_PASS`. Environment variables are specified differently on different operating systems. For example, on MacOS X, you can add the following lines to `~/.profile`:
```
EXPORT DJ_HOST = "mysqlhost.university.edu:3306"    
EXPORT DJ_USER = "myusername"
EXPORT DJ_PASS = "mypassword"
```
Note that the server port is appended to the host name, separated by a column.

On Windows, the environment variables are set through the **Properties** dialog of the **My computer** icon. See http://support.microsoft.com/kb/310519 (Windows XP) or http://www.itechtalk.com/thread3595.html (Windows 7).

Alternatively, you may set the environment variables directly from MATLAB. For example, you could include the following lines to your `startup.m`.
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

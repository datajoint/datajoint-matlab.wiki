1. How big are the datasets that can be handled with DataJoint? 
------
DataJoint uses MySQL's InnoDB engine as its back end. The data size limits can be found here  http://dev.mysql.com/doc/refman/5.6/en/limits.html. For example, the maximum table space managed by the InnoDB engine (DataJoint's default) is 64 TiB, but the data are typically distributed across multiple tables.

The daily output of our lab may be on the order of hundreds of GB of raw data. The processing chain extracts only the essential data and imports it into the database. Still, even the essential data may exceed tends of  GB per day.

2. Do you store raw data in the database?
-----
Typically not. The acquisition software writes out the raw data into files. The DataJoint processing chain then imports the essential data from the raw files. For example, the class `tp.Align` performs motion correction of two-photon microscopy movies in external raw files but only stores the motion correction coefficients (See https://github.com/atlab/commons). 

However, it's up to the user to decide which data go into the database. 

Since DataJoint uses regular MySQL tables to store data, other software can be written to write data directly into the database bypassing DataJoint altogether.

3. What alternative systems did you consider and why did you end up writing your own system?
-----
For most labs, the default data management scheme is to use use the OS file system with clever naming conventions with additional meta data and notes stored in CSV, XML, .MAT files, for example. This works fine for dead storage, but makes more interesting queries difficult.  Also, data dependencies are difficult to maintain. 

Another alternative is to use a relational database system (e.g. MySQL) using SQL. However, SQL queries are typically cumbersome. SQL requires significant training to be used effectively. More in [[how is DataJoint different?]]
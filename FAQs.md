1. Is DataJoint ready?
----
The MATLAB version of DataJoint is fairly mature. It has no outstanding issues. If any issues arise, you can view or submit them here https://github.com/datajoint/datajoint-matlab/issues. 

DataJoint is currently used to organize the experiment data of at least three systems neuroscience labs.

The [Python version](https://github.com/datajoint/datajoint-python) of DataJoint has only the basic functionality and needs additional work. 

2. How do I get started?
----
DataJoint was initially developed for the internal use in our lab, so we didn't spend a lot of time writing manuals and tutorials. However, it is gaining momentum and we are preparing a technical paper on its use. The documentation will continue to improve.

The documentation comprises this wiki and documentation built into our Matlab files.

To make learning easier, we are making some of our working DataJoint schemas publicly available at https://github.com/atlab/sessions. Since these are working schemas, they may evolve over time.  However, these schemas cannot be used as training examples because they require external data. The best way to learn is to follow our [tutorial](https://github.com/datajoint/example) and start creating your own schemas.

While we have a relatively small user base and the documentation is rudimentary, e-mail your questions to [Dimitri Yatsenko](mailto:yatsenko@cns.bcm.edu).

3. What kind of data can DataJoint accommodate? 
----
DataJoint is a general framework that helps organize data using the relational data model. It can accommodate any data.  In its most common use, data are inserted from MATLAB, so if it can be stored in a MATLAB variable, it can be stored in DataJoint. 

4. How big are the datasets that can be handled with DataJoint? 
------
DataJoint uses MySQL's InnoDB engine as its back end. The data size limits can be found in the [MySQL documentation](http://dev.mysql.com/doc/refman/5.6/en/limits.html). For example, the maximum table space managed by the InnoDB engine (DataJoint's default) is 64 TiB, but the data are typically distributed across multiple tables.

The daily output of our lab may be on the order of hundreds of GB of raw data. The processing chain extracts only the essential data and imports it into the database. Still, even the essential data may exceed tens of GB per day.

5. Do you store raw data in the database?
-----
Typically not. The acquisition software writes out the raw data into files. The DataJoint processing chain then imports the essential data from raw files. For example, the class [`aod.TraceSet`](https://github.com/atlab/sessions/blob/master/schemas/%2Baod/TraceSet.m) extracts the fluorescence traces for a set of cells in an AOD-based two-photon scan. The raw scan data is read from an external file and only the significantly smaller result of the computation is stored in the database (See https://github.com/atlab/sessions). 

However, it's up to the user to decide which data go into the database. 

Since DataJoint uses regular MySQL tables to store data, other software can be written to write data directly into the database bypassing DataJoint altogether.

6. What alternative systems did you consider and why did you end up writing your own system?
-----
In many labs, the default data management scheme comprises the OS file system with clever naming conventions with additional meta data stored in CSV, XML, .MAT files, for example. This works fine for dead storage, but makes more interesting queries difficult.  Also, data dependencies are difficult to maintain. 

Another alternative is to use a relational database system (e.g. MySQL) using SQL. However, SQL queries are typically cumbersome. SQL requires significant training to be used effectively. DataJoint makes using the proper relational data model easier. More on this in [[how is DataJoint different?]]

DataJoint met our need for a flexible, light-weight, yet capable system that is easy to learn and use.
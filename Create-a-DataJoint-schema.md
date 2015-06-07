### What's a schema?
A DataJoint project is organized as a dedicated _schema_: a collection of logically related tables hosted on the database server. The word 'schema' is synonymous with 'database' in this context.

On the MATLAB side, each schema has its own _namespace_ or _package_. Here is the [MathWorks page about packages](http://www.mathworks.com/help/matlab/matlab_oop/scoping-classes-with-packages.html).

A _DataJoint schema_ is the pairing of a MySQL schema and MATLAB package. Therefore, by _schema_ we will often mean such a pairing and not just the database.

DataJoint easily supports projects that span multiple schemas. For example, it is very convenient to set up a common schema for the acquisition and pre-processing of data while data analysis may be performed in separate schemas.

## dj.createSchema ##
Use the command 
```matlab
dj.createSchema
```
and it will interactively walk you through the steps of creating a new schema. This will create the package directory with the file `getSchema.m` defining the connection information. 

You can also create the schema by hand without using `dj.createSchema`:

Now let's set up a MATLAB package to work with your schema.  For example, imagine that we have just created a schema called 'two_photon' and we name its MATLAB package 'tp'.  

1. create the package directory, which must start with a plus sign. For example, `+tp` for our two-photon schema.
2. In the package directory, create the function `getSchema` to return the schema object. Use the following template replacing `two_photon` and `tp` with your database and package, respectively.
```matlab
% +tp/getSchema.m - link package 'tp' to database 'two-photon'
function obj = getSchema
persistent SCHEMA
if isempty(SCHEMA)
    SCHEMA = dj.Schema(dj.conn, 'tp', 'two-photon');
end
obj = SCHEMA;
end
```

If your project spans multiple schemas, you may wish to load the related schemas when this schema is loaded. This is not strictly necessary, but is helpful for proper display of related tables in ERDs and for the complete display of relevant tables in the parent choice dialog for table creation. 

When your project spans multiple schemas, the dependencies between these schemas must form a directed acyclic graph, so that _parent schemas_ and _child schemas_ are distinguished. To avoid infinite recursion, the parent schemas must be registered immediately before the instantiation of the schema object whereas child schemas must be instantiated immediately after.  For example, if our schema `tp` references tables in schemas (or their MATLAB packages to be precise) `common` and `psy`, the `getSchema` function will be:
```matlab
% +tp/getSchema.m - link package 'tp' to database 'two-photon'
function obj = getSchema
persistent SCHEMA
if isempty(SCHEMA)
    common.getSchema;
    psy.getSchema;
    SCHEMA = dj.Schema(dj.conn, 'tp', 'two-photon');
end
obj = SCHEMA;
end
```
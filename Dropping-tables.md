All [[base relvars]] have the constant property **table** of type **dj.Table**, which provides access to the table definition. 

To _drop a table_ means to remove the table and all its dependent tables recursively without removing its MATLAB class definition file. This is often necessary when the table definition needs to be significantly modified or when the table is no longer necessary. Remember that the table will be created again automatically upon the next instantiation of its base relvar class, so if you want to ensure that the table never comes back, delete its class definition file as well.

For example, to drop the table of the class `tp.Segmentation`
```
>> tp.Segmentation.table.drop
```

## See also
```
>> help dj.Table/drop
```
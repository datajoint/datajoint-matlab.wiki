All [[base relvars]] have the constant property **table** of type **dj.Table**, which provides access to the table definition. 

To _drop a table_ means to remove the table and all its dependent tables recursively without removing the MATLAB class of the base relvar. This is often necessary when the table definition needs to be significantly modified or when the table is no longer necessary. Remember that the table will be created again automatically upon the next instantiation of its base relvar class. 

For example, to drop the table of the class `tp.Segmentation`
```
>> tp.Segmentation.table.drop
```

## See also
```
help dj.Table/drop
```
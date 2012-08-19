One can insert tuples into tables from MATLAB scripts using the `insert` command of a [base relvar](base relvars). 

For example, insert information about an animal from the MATLAB command line.
```
>> insert(common.Animal, struct(...
    'animal_id', 4, ...
    'date_of_birth', '2012-07-01', ...
    'animal_notes', 'test dummy'))
```

Another example is the [`Logger` class](https://github.com/dimitri-yatsenko/commons/blob/master/visual-stimuli/%2Bstims/%2Bcore/Logger.m) in the visual stimulus program from in the [commons repository](https://github.com/dimitri-yatsenko/commons/), which inserts visual stimulus data in the course of a visual stimulus session. 

For [imported](table tiers) and [computed](table tiers) tables, one should only insert data from the `makeTuples` callback as part of DataJoint's standard process for [[populating computed data]].

See also
```
>> help dj.BaseRelvar/insert
```
One can insert tuples into tables from MATLAB scripts using the `insert` command of a [base relvar](base relvars). 

For example, insert information about an animal from the MATLAB command line.

```matlab
insert(common.Animal, struct(...
    'animal_id', 13, ...
    'date_of_birth', '2012-07-01', ...
    'animal_notes', 'test dummy'))
```
or insert multiple tuples 

```matlab
insert(common.Animal, cell2struct({
         13        '2012-07-01'      'M'   'test dummy'
         14        '2012-07-02'      'F'   'another test'
         15        '2012-08-01'      'M'   ''
}',  {'animal_id'  'date_of_birth'  'sex'  'animal_notes'})
```

Another example is the [`Logger` class](https://github.com/dimitri-yatsenko/commons/blob/master/visual-stimuli/%2Bstims/%2Bcore/Logger.m) in the visual stimulus program from in the [commons repository](https://github.com/dimitri-yatsenko/commons/), which inserts visual stimulus data in the course of a visual stimulus session. 

For [imported](table tiers) and [computed](table tiers) tables, one should only insert data from the `makeTuples` callback as part of DataJoint's standard process for [[populating computed data]].

See also

```matlab
help('dj.BaseRelvar/insert')
```
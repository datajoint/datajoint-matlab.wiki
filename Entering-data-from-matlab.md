One can insert tuples into tables from MATLAB scripts using the `insert` command of a [base relvar](base relvars). 

See also
```
help dj.BaseRelvar/insert
```

For example, the [`Logger` class](https://github.com/dimitri-yatsenko/commons/blob/master/visual-stimuli/%2Bstims/%2Bcore/Logger.m) in the visual stimulus program from in the [commons repository](https://github.com/dimitri-yatsenko/commons/) inserts visual stimulus data in the course of a visual stimulus session. 

For [imported](table tiers) and [computed](table tiers) tables, one should only insert data from the `makeTuples` callback as part of DataJoint's standard process for [[populating computed data]].
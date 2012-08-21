DataJoint's projection operator `pro` derives a new relvar that has the same number of tuples as the input relvar but with a modified set of attributes (columns).

A single call to `pro` can perform any combination of the following [relational operators](http://en.wikipedia.org/wiki/Relational_algebra):
* [project](http://en.wikipedia.org/wiki/Projection_(relational_algebra%41)
* [rename](http://en.wikipedia.org/wiki/Rename_(relational_algebra%41)
* [extend](http://en.wikipedia.org/wiki/Relational_algebra#The_extend_operation)
* [aggregate](http://en.wikipedia.org/wiki/Relational_algebra#Aggregation)

Let's look at each of these separately.

## project
The project operator selects a subset of attributes from the original relation. The primary key is always included and cannot be projected out. Thus if no fields are specified, then the result will contain the primary key of the input relation.

[TBD] 

## rename 
[TBD]

## extend
[TBD]

## aggregate
[TBD]

## See also
```
>> help dj.GeneralRelvar/pro
```
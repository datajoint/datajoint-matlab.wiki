[Relational restriction](http://en.wikipedia.org/wiki/Selection_(relational_algebra%29 ) selects tuples from the original relation that meet a given condition.

In DataJoint, relational restriction is implemented using MATLAB operators `&` and `-`. 
```
rel = original & cond
```
Here `rel` contains all the tuples from `original` matching the condition `cond`.

```
rel = original - cond
```
Here `rel` contains all the tuples from `original` **not** matching the condition `cond`.

The condition `cond` can another relvar, a structure array, or string containing a condition.

## Restriction by another relvar
TODO

## Restriction by a structure array
TODO

## Restriction by a string condition
TODO
## Restriction by a union of conditions
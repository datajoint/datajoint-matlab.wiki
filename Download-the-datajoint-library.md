1. Download the [mym library](https://github.com/dimitri-yatsenko/mym) and compile the .mex file for your platform.
1. Download the datajoint library from the master branch of [this repository](https://github.com/dimitri-yatsenko/datajoint-matlab).
1. Add both libraries to your [MATLAB path](http://www.mathworks.com/help/techdoc/ref/addpath.html). 

At the MATLAB command prompt, test that DataJoint and mym are on your path:

```
>> which dj.conn
>> which mym
```
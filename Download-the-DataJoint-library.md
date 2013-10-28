1. Download the [latest release of DataJoint](https://github.com/datajoint/datajoint-matlab/releases)
1. Edit [`startup.m`](http://www.mathworks.com/help/matlab/ref/startup.html) to add the datajoint directory to the search path and execute `<datajoint-path>/mym/mySetup.m`.
```
% startup.m
addpath <datajoint path>
run <datajoint-path>/mym/mymSetup
```
At the MATLAB command prompt, test that DataJoint and mym are on your path:
```
>> mym version
mYm version 2.6.8
>> which dj.conn
/<datajoint-path>/+dj/conn.m 
```
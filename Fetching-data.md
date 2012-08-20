As discussed previously, [[base relvars]] and derived relvars only represent the data in the database but do not themselves contain any of it. The **fetch** operators retrieve the data represented by relvars into the MATLAB workspace.

The fetch operators always perform a relational [[projection]] and accept the same arguments as `dj.GeneralRelvar/pro`.

For more details, see 
```
>> doc dj.GeneralRelvar/fetch
>> doc dj.GeneralRelvar/fetch1
>> doc dj.GeneralRelvar/fetchn
```
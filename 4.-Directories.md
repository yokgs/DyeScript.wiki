in DyeScript a directory is a map of keys and values that can be accessed from javascript files via `dye` object and .dye files

## read/write directory

you can choose only one "main" directory to write values in and read values from at the same time.

```dye
open global
set a 5
set b 3
open local
set a 7
>> &a
>> &b
open global 
>> &a
>> &b
```

this script produces
```
>> 7
>> undefined
>> 5
>> 3
```

## read-only directories

it is hard to open every single time a directory to use values specially if the values are already defined e.g. bluedye directory of predefined colors. 

the solution is simple DyeScript offers you the possibility to open more than one directory in read-only mode. 

```dye
open global
set a 5
set b 3
open local global bluedye
set a 7
>> &a
>> &b
>> &yellow
open global 
>> &a
>> &b
```
global and bluedye are opened in read-only mode 

if some global and bluedye values share the same key names, the compiler always uses the value of the directory opened first. 

this script produces
```
>> 7
>> 3
>> "#FFFF00"
>> 5
>> 3
```

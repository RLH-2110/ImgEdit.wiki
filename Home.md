> [!WARNING]
> This documentation is for the C version in the [feature branch](https://github.com/RLH-2110/ImgEdit/tree/feature)!

> [!WARNING]
> This documentation is not complete and the progamm is still in developent, so changes are to be expected.

### Overview

***defines.h*** 
* Holds all the defines that are used, except those that are needed for compatibility

[***compat.h***](https://github.com/RLH-2110/ImgEdit/wiki/compat.h)
* Holds all defines related with compatibility

***setup.c***
* things shared between main.c and test/tests.c

***main.c***
* The entry point of the program

***test/tests.c***
* The entry point of the program if we try to test the code

***[str.c](https://github.com/RLH-2110/ImgEdit/wiki/str.c)***
* string functions that I implemented myself

[***argParse subdirectory***](https://github.com/RLH-2110/ImgEdit/wiki/argParse-subdirectory)
* Contains all files that handle argument parsing

***comp subdirectory***
* Contains further subdirectories for things that might change between operating systems. Like some like system things.

***Makefile, COMPDOS, COMPTEST***
* Used to compile the program
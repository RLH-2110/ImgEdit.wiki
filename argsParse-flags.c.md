# Table of Contents

[Overview](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-flags.c#overview)  
[Defined Global Variables](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-flags.c#Defined-Global-Variables)  
[Code Examples](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-flags.c#code-examples)  
[Header](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-flags.c#header)  

# Overview

This file only contains variables that will contain all the command line arguments.  
It works together with [args.c](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c)

# Defined Global Variables

here are all the variables that are defined :
```C
extern uint32 argumentFlags; /* the flags that are set with the command line! (see flags section in defines.h)*/
extern char** inputFiles; /* list of input filename strings*/
extern int inputFilesC; /* list of how many filenames there are in inputFiles */
extern char* outputFile; /* string for output filename */
extern char* logFile; /* name of the log file (if one was specified) */
```

# Code examples

This is a variable that stores what flags we have set.
```C
extern short argumentFlags; /* the flags that are set with the command line! */
```

This defines a multi argument flag.  
It's a list of strings and a variable for the amount of existing elements.
```C
extern char** inputFiles;
extern int inputFilesC; /* list of how many filenames there are in inputFiles */
```

This is for a single argument parameter, it's just a string.
```C
extern char* outputFile;
```
# Header

The header just defines every variable as extern, so it can be used by other parts of the code.
# Table of Contents

[Overview](https://github.com/RLH-2110/ImgEdit/wiki/argsParse/flags.c#overview)  
[Examples](https://github.com/RLH-2110/ImgEdit/wiki/argsParse/flags.c#code-examples)  
[Header](https://github.com/RLH-2110/ImgEdit/wiki/argsParse/flags.c#header)  

# Overview

This file only contains variables that will contain all the command line arguments.  
It works together with [args.c](https://github.com/RLH-2110/ImgEdit/wiki/argsParse/args.c)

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
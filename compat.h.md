# Table of Contents

[Overview](https://github.com/RLH-2110/ImgEdit/wiki/compat.h#overview)  
[Code](https://github.com/RLH-2110/ImgEdit/wiki/compat.h#code)

# Overview

This file is for setting all the relevant defines for the operating system.  
For example, it gives the OS name and defines if it's POSIX.  

# Code

The code is very simple, it checks the define that's set my the Makefile (or the batch file) and sets additional defines based on that.
```
#ifndef compatibilityH
#define compatibilityH

#ifdef OS_LINUX
#define OS_STRING "LINUX"
#define OS_POSIX
#endif

#ifdef OS_WINDOWS
#define OS_STRING "WINDOWS"
#endif

#ifdef OS_DOS
#define OS_STRING "DOS"
#endif

#ifdef OS_HAIKU
#define OS_STRING "HAIKU"
#define OS_POSIX
#endif

#ifndef OS_STRING
#define OS_STRING "UNKNOWN OS"
#endif

#endif
```

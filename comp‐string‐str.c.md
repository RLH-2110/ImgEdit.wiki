# Table of Contents

[Overview](https://github.com/RLH-2110/ImgEdit/wiki/comp-string-str.c#overview)   
[Code](https://github.com/RLH-2110/ImgEdit/wiki/comp-string-str.c#code)  
[Header](https://github.com/RLH-2110/ImgEdit/wiki/comp-string-str.c#header)   

# Overview

> [!NOTE]
> I used strcat wrong. I fix it later and remove this code.

strcat breaks on DOS, at least with my version of the compiler.  
So I wrote my own version that should work on every OS.

# Code

This code just calculates the new size, reallocates *dest and copies source at the end of *dest, overwriting its null terminator.
```C
#include <string.h>
#include <stdlib.h>
#include <stdio.h>
#include "../../defines.h"

/* strcat does not seem to work with my DOS compiler, so I make my own.*/
/* 
	dest = pointer to destination string
	src = source string 

	*dest will be set to NULL or the new combined string.
*/
void strcat_c(char **dest, const char *src){
	int destLen, srcLen, combinedLen;

	if (!dest || !src){ /* If dest or src are null*/
		fputs("ERROR: strcat_c does not take NULL!",logOut);
		return;
	}


	destLen = strlen(*dest);
	srcLen = strlen(src);
	combinedLen = destLen + srcLen + 1; /* add NULL terminator, since strlen does not include one!*/

	*dest = realloc(*dest,combinedLen); /* make space for both strings */

	if (*dest == NULL) /* error handled elsewere */
		return;


	strcpy(*dest + (destLen),src); /* add src to the end of *dest (and overwerite *dest's null terminator) */
}
```
# Header

The header just declares the existence of the function
```C
/* strcat does not seem to work with my DOS compiler, so I make my own.*/
void strcat_c(char** dest, const char *src);
```
# Table of Contents

[Overview](https://github.com/RLH-2110/ImgEdit/wiki/str.c#Overview)  
[Code](https://github.com/RLH-2110/ImgEdit/wiki/str.c#Code)  
[Header](https://github.com/RLH-2110/ImgEdit/wiki/str.c#header)  

# Overview
Since the default behaviour of some of the standard string functions is not to my liking, I reimplemented some of my own.

# Code

this function concatenates 2 strings like strcat, but it automatically reallocates the memory, so that the concatenated string fits.

*args*:  
* **\*dest** the string we want to append to
* **\*src** the string that we want to append

*returns*:  
* the new concatenated string on success, NULL if **\*dest** is NULL or if there was a memory error, **\*dest** if **\*src** is NULL.
```C
char* strcat_c(char *dest, const char *src){
	size_t destLen, srcLen, combinedLen;

	if (dest == NULL)
		return NULL;
	
	if (src == NULL)
		return dest;
	

	destLen = strlen(dest);
	srcLen = strlen(src);
	combinedLen = destLen + srcLen + 1; /* add NULL terminator, since strlen does not include one!*/

	dest = realloc(dest,combinedLen); /* make space for both strings */

	if (dest == NULL) /* error handled elsewere */
		return NULL;


	strcpy(dest + (destLen),src); /* add src to the end of *dest (and overwerite *dest's null terminator) */
	return dest;
}
```

# Header

the header just exposes the functions:
```C
char* strcat_c(char *dest, const char *src);
```
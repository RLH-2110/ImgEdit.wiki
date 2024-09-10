# Table of Contents

[Overview](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c#Overview)  
[print_help](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c#print_help)  
[fetch_flagArgs](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c#fetch_flagArgs)  
[appendArg](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c#appendArg)  
[getArgs](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c#getArgs)  
[Header](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c#Header)  

# Overview

This file contains functions to handle argument parsing.  
It works together with [flags.c](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-flags.c)

# print_help

This just prints the help screen and takes the program name as argument.
```C
void print_help(char* argv0){
	printf("Usage: %s [-o <output>] [-h] [-i <inputs>...]\n",argv0);
	puts("  -o <output>: <output> specifies the name of the output file");
	puts("  -i <inputs>: <inputs> specifies the input files, can be one or multiple");
	puts("  -h: shows this help screen");
}
```

# fetch_flagArgs

This function counts how man parameters are after a flag.  
Examples:  
* "-i test test2 test3" = 3  
* "-i" = 0  
* "-i test" = 1  

```C
/* counts how many parameters there are after a flag */
int fetch_flagArgsCount(int argc, char*argv[], int firstIndex){
	
	int paramCount = 0;
	int i = firstIndex;

	if (firstIndex >= argc)	
		return 0;

	for (;i < argc && argv[i][0] != '-';i++)
		paramCount++;

	return paramCount;
}
```

# appendArg

This function takes an argument, a pointer to a list of strings, and a pointer to the integer of the length of the list.  
An argument in "-i test" would be 'test',  and '-i' would be the flag.  
  
In this function we either create the list with malloc, if it's null, or we realloc and extend the list by 1.  
We always add args to the list and exit if we can't.
```C
/* arg = pointer to the raw text of the argument, THIS POINER MUST STAY ALIVE FOR THE ENTIRE RUNTIME!
   list = a pointer to a char** like inputFiles
   listC = pointer to the count of how many elements are in the list */
void appendArg(char *arg, char ***list, int *listC){
	int i;

	if (!arg || !list){ /* if one param is NULL */
		puts("ERROR: appendArg does not take NULL!");
		exit(1);
	} 



	if (*list == NULL){

		*list = malloc(sizeof(char*));
		if (*list == NULL){
			puts("ERROR: appendArg is out of memory!");
			exit(1);
		}

		*listC = 1;
		*list[0] = arg; /* set the first element in the list to the argument pointer */	
	}else{
		*listC = *listC + 1;

		*list = realloc(*list,*listC * sizeof(char*)); /* make space for one more pointer */


		if (*list == NULL){
			puts("ERROR: appendArg is out of memory (realloc)!");
			exit(1);
		}


		(*list)[*listC - 1] = arg; /* set the last element to the argument pointer */



	}

}
```

# getArgs

This function iterates over all flags and saves the arguments contained within them.  
It also provides error messages. 

> [!NOTE]
> You will find all the used definitions in [defines.h](https://github.com/RLH-2110/ImgEdit/wiki/defines.h#Flags)  
```C
void getArgs(int argc, char*argv[]){
	
	int argI = 1; /* argument index, starts at first argument, ignores filename */
	int i;
	int result;

	for (;argI + 1 <= argc; argI++){ /* argc is a count, argI is an index thats why we need to increment argI */

		if (argv[argI][0] != '-') /* ignore if its not a flag */
			continue;

		switch (argv[argI][1]){ /*gets the second symbol of the flag. This is safe, because if the string is too small, then the code before catches it.*/


			case 'o':

				argumentFlags += flags_o;

				if (fetch_flagArgsCount(argc,argv,argI+1) != 1){
					puts("Error: flag -o only takes one argument!");
					print_help(argv[0]);
					exit(1);
				}

				outputFile = argv[argI+1];
				break;

			case 'i':

				argumentFlags += flags_i;

				result; result = fetch_flagArgsCount(argc,argv,argI+1);

				if (result < 1){
					puts("Error: flag -i needs at least one argument!");
					print_help(argv[0]);
					exit(1);
				}

				for (i = 1;i <= result; i++){ /* starts at 1, becuase argI + 0 == -i */
					appendArg(argv[argI + i],&inputFiles,&inputFilesC);
				}
				break;

			case 'h':
				argumentFlags += flags_h;

				print_help(argv[0]);
				break;

			default:
				printf("Error: unrecognized parameter: %s\n",argv[argI]);
				print_help(argv[0]);
				exit(1);
				
		}
	}
}
```

# Header

The header just exposes the function [getArgs](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c#getArgs) function:
```C
/* gets all the arguments and sets the argument flags */
void getArgs(int argc, char*argv[]);
```
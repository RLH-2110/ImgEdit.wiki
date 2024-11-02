# Table of Contents

[Overview](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c#Overview)  
[print_help](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c#print_help)  
[fetch_flag_arg_count](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c#fetch_flag_arg_count)  
[append_arg](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c#append_arg)  
[get_args](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c#get_args)  
[Header](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c#Header)  

# Overview

This file contains functions to handle argument parsing.  
It works together with [flags.c](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-flags.c)  
  
If you want to add new tags, put them in the switch case of the [get_args](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c#get_args) function, and then add help text in the [print_help](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c#print_help) function.  
Don't forget to add a define for the flag (defined in [defines.h](https://github.com/RLH-2110/ImgEdit/wiki/defines.h))  
any other variables should be defined in [flags.c](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-flags.c)


# Function list:

Here is a list of all functions within this file, you can scroll down to see more details about them
```C
void print_help(char* argv0); /* prints help screen */
void get_args(int argc, char*argv[]); /* gets all arguments and sets the correct flags and variables */
int fetch_flag_arg_count(int argc, char*argv[], int firstIndex); /* gets the count of elements that belong to a flag*/
void append_arg(char *arg, char ***list, int *listC); /* appends an argument to a list of strings*/
```

# print_help

This just prints the help screen.  

*args*:  
* **argv0**: string of the progamm name
```C
void print_help(char* argv0){
	printf("Usage: %s [-o <output>] [-h] [-i <inputs>...]\n",argv0);
	puts("  -o <output>: <output> specifies the name of the output file");
	puts("  -i <inputs>: <inputs> specifies the input files, can be one or multiple");
	puts("  -h: shows this help screen");
}
```

# fetch_flag_arg_count

This function counts how man parameters are after a flag.  
Examples:  
* "-i test test2 test3" = 3  
* "-i" = 0  
* "-i test" = 1  

*args*:  
* **argc**: integer argument count for how many elements are in **\*argv[]**
* **\*argv[]**: the argument vector from the progam start
* **firstIndex**: the first index of **argv** to search at. (usually the flag you want to find the arguments of + 1)

*returns*: integer with the amount of args behind the flag.
```C
/* counts how many parameters there are after a flag */
int fetch_flag_arg_count(int argc, char*argv[], int firstIndex){
	
	int paramCount = 0;
	int i = firstIndex;

	if (firstIndex >= argc)	
		return 0;

	for (;i < argc && argv[i][0] != '-';i++)
		paramCount++;

	return paramCount;
}
```

# append_arg

This function takes an argument, a pointer to a list of strings, and a pointer to the integer of the length of the list.  
An argument in "-i test" would be 'test',  and '-i' would be the flag.  
  
In this function we either create the list with malloc, if it's null, or we realloc and extend the list by 1.  
We always add args to the list and exit if we can't.

*args*:  
* **\*arg**: pointer to the argument in the argument vector
* **\*\*\*list**: the list of strings we want to appent the argument into
* **\*listC**: the count of how many elelements are in **\*\*\*list**
```C
/* arg = pointer to the raw text of the argument, THIS POINER MUST STAY ALIVE FOR THE ENTIRE RUNTIME!
   list = a pointer to a char** like inputFiles
   listC = pointer to the count of how many elements are in the list */
void append_arg(char *arg, char ***list, int *listC){
	int i;

	if (!arg || !list){ /* if one param is NULL */
		puts("ERROR: append_arg does not take NULL!");
		exit(1);
	} 



	if (*list == NULL){

		*list = malloc(sizeof(char*));
		if (*list == NULL){
			puts("ERROR: append_arg is out of memory!");
			exit(1);
		}

		*listC = 1;
		*list[0] = arg; /* set the first element in the list to the argument pointer */	
	}else{
		*listC = *listC + 1;

		*list = realloc(*list,*listC * sizeof(char*)); /* make space for one more pointer */


		if (*list == NULL){
			puts("ERROR: append_arg is out of memory (realloc)!");
			exit(1);
		}


		(*list)[*listC - 1] = arg; /* set the last element to the argument pointer */



	}

}
```

# get_args

This function iterates over all flags and saves the arguments contained within them.  
It also provides error messages. 

*args:*  
* **argc**: the count of how many elements are in **\*argv**
* **\*argv**: the argument vector from the progam start

> [!NOTE]
> You will find all the used definitions in [defines.h](https://github.com/RLH-2110/ImgEdit/wiki/defines.h#Flags)  
```C
void get_args(int argc, char*argv[]){
	
	int argI = 1; /* argument index, starts at first argument, ignores filename */
	int i;
	int result;

	for (;argI + 1 <= argc; argI++){ /* argc is a count, argI is an index thats why we need to increment argI */

		if (argv[argI][0] != '-') /* ignore if its not a flag */
			continue;

		switch (argv[argI][1]){

			case 'l':

				argumentFlags += flags_l;

				if (fetch_flag_arg_count(argc,argv,argI+1) != 1){
					fputs("Error: flag -l takes one argument!\n",logOut);
					print_help(argv[0]);
					error_exit(1);
				}

				logFile = argv[argI+1];
				break;

			case 'o':

				argumentFlags += flags_o;

				if (fetch_flag_arg_count(argc,argv,argI+1) != 1){
					fputs("Error: flag -o takes one argument!\n",logOut);
					print_help(argv[0]);
					error_exit(1);
				}

				outputFile = argv[argI+1];
				break;

			case 'i':

				argumentFlags += flags_i;

				result = fetch_flag_arg_count(argc,argv,argI+1);

				if (result < 1){
					fputs("Error: flag -i needs at least one argument!\n",logOut);
					print_help(argv[0]);
					error_exit(1);
				}

				for (i = 1;i <= result; i++){ /* starts at 1, becuase argI + 0 == -i */
					append_arg(argv[argI + i],&inputFiles,&inputFilesC);
				}
				break;

			case 'h':
				argumentFlags += flags_h;

				print_help(argv[0]);
				break;

			default:
				printf("Error: unrecognized parameter: %s\n",argv[argI]);
				print_help(argv[0]);
				error_exit(1);
				
		}
	}
}
```

# Header

The header just exposes the function [get_args](https://github.com/RLH-2110/ImgEdit/wiki/argsParse-args.c#get_args) function:
```C
/* gets all the arguments and sets the argument flags */
void get_args(int argc, char*argv[]);
```
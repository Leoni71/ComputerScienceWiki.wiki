# Learn C from Scratch to giving it up(从入门到放弃)

## Menu
### [C Basics](https://github.com/Leoni71/Learning-Path/wiki/C#c-basics)
 - [Start everything with "Hello World"](https://github.com/Leoni71/Learning-Path/wiki/C#start-everything-with-hello-world)
 - [Compiling](https://github.com/Leoni71/Learning-Path/wiki/C#compiling)
 - [Basic types](https://github.com/Leoni71/Learning-Path/wiki/C#basic-types)
 - [Decision-Statement and loop](https://github.com/Leoni71/Learning-Path/wiki/C#decision-statement-and-loop)
 - [About stdio](https://github.com/Leoni71/Learning-Path/wiki/C#about-stdio)
 - [String](https://github.com/Leoni71/Learning-Path/wiki/C#about-string)
 - [Assertions](https://github.com/Leoni71/Learning-Path/wiki/C#assertion)
 - [Function](https://github.com/Leoni71/Learning-Path/wiki/C#function)
### [File I/O](https://github.com/Leoni71/Learning-Path/wiki/C#file-io-1)
### [Libraries](https://github.com/Leoni71/Learning-Path/wiki/C#libraries-1)
 - [math.h](https://github.com/Leoni71/Learning-Path/wiki/C#math)
 - [ctype.h](https://github.com/Leoni71/Learning-Path/wiki/C#ctype)

# C Basics
## Start everything with "Hello World".
[Hello_World.c](https://github.com/Leoni71/Learning-Path/blob/master/Hello_World.c)

The `#include <stdio.h>` in the first line is a preprocessor directive, there are other directives like `#define` which we might use in the future. The `#include` here refers to the similar meaning of `import` in Java or Python. It imports the library we are going to use in our code. I will mention how this `#include <stdio.h>` helps in _Hello_World.c_(All source code of c is in _.c_ format).

`int main(void)`:

 main in this statement is a function, actually, it's the most special one. Because every program has exactly one main function, it's the entrance of the whole program. We could define any function as we need. And every function must have it's return type and parameters. In this case, function main has the return value of `int` which stands for integer. It means it will return an integer value as output of the function. In the parentheses, is where we put parameters for the function. Here, we use `void` because this function doesn't need any parameters and that's what we usually do on main function.

`printf("Hello, World!\n");`:

## Compiling
C is an compiled language instead of an interpreted language. After editing the .c file, we have to compile it into an executable file first, then run it. Normally we use _gcc_ as our compiler, and the default name of the output is **a.out**
```
gcc Hello_World.c
./a.out
```
If we want to change the name of the output file, we can use **-o** flag while using gcc command.
`gcc source_file.c -o preferred_name`

### Inside the "compile step"
1. Preprocessor
 - Bring together all the code that belongs together
 - Process the directives that start with #, such as #include, #define.
2. Compiler
 - Turn human-readable source code into object code
 - Might yiedl warnings & errors if your code has msitakes that are "visible" to compiler
3. Linker
 - Bring together all the relevant object code into a single executable file
 - Might yield warnings & errors if relevant code is missing, there's a naming conflict, etc.

### Command-line arguments
args_eg_1.c:
```
#include <stdio.h>

int main(int argc, char* argv[]){
   printf("argc = # arguments + 1: %d\n", argc);
   for(int i = 0; i < argc; i++){
      printf("argv[%d] = %s\n", i, argv[i]);
   }
   return 0;
}
```
After compiling  and running: `gcc args_eg_1.c`, `./a.out rosebud`, it returns:

```
argc = # arguments + 1: 2
argv[0] = ./a.out
argv[1] = rosebud
```
Obviously, _argc_ is a parameter that equals the number of command-line arguments. The program name(./a.out here) counts as the first.

## Basic Types
### Constant and Variable
variables: `int a;`, `float b=0;`

constant: `const int c=32;`

### Common datatypes
* Integer--_int_, _unsigned_,_long_
* Floating-point--_float_,_double_
* Character--_char_(must be in **single quotes**: `'A'`,`'4'`)
* Boolean--_bool_(require **`#include <stdbool.h>`**)

### Array
An _array_ variable is a collection of elements **in the same declared type** laid out consecutively in memory.

e.g. `int a[12]`

The number in the square brackets ("12") is the number of elements in an array. **Must be declared in array declaration**, however, when initializing with `{...}`, array size can be omitted. 

_Danger:_ Elements are undefined until explicitly initialized.

Just like most programming language, using index to access to individual element. But C doesn't have slice like Python, and also can not print or read an entire array(except char arrays which are actually string).

## Decision-Statement and Loop
### _if_
```
if(){
   ...;
}
else if(){
   ...;
}
else{
   ...;
}
```
### _switch_
```
switch(){
   case '':{
      ...;
      break;
   }
   case '':{
      ...;
      break;
   }
   default:{
      ...;
   }
}
```
### _do while_
```
do{
   ...;
}while()
```
### _while_
```
while(){
   ...;
}
```
### _for_ 
```
for(initialize; boolean expression; update){
   ...;
}
```
e.g.

```
for(int i=0;i<10;i++){
   printf("%d", i);
}
```
## About stdio
### `printf`
`printf("There are %d students in class.", number);`

`printf` allows for **formatted** printing of values, using **placeholders** in the format string.

Some common place holders:
* d - _int_
* ld - _long int_
* u - _unsigned_(lu for _long unsigned_)
* f - _float_(lf for _double_)
* c - _char_
* s - _string_

### `scanf`
This function works similarly to the printf output function for reading formatted input.

`scanf("%d", &i)` **`&` here is used to get the memory location of the variable**

Function _scanf_ returns a value, it's the number of input items assigned. A return value of **EOF**(which is -1) indicates that no input at all was available.

## About String
In C, there is no string type, we use an array of _char_ to store a string. There are mainly two ways:

`char str[] = "Hello";`

`char str[] = {'H','e','l','l','o','\0'}`  Don't forget the "null-character" in this definition. 

**String is _null-terminated_, so the null-character indicates the end of the string(No matter it's at or not at the end of the string.)**

### Make string copy
**Never forget to copy the _null-character_ **

Bad copy
```
const char str[] = "hello";
char str_copy[5];
for(int i=0;i<5;i++){
   str_copy[i] = str[i];
}
```

Good copy
```
const char str[] = "hello";
char str_copy[6];
for(int i=0;i<6;i++){
   str_copy[i] = str[i];
}
```
### String library functions

#### strlen & sizeof
`strlen(str)` function returns number of chars before \0

`sizeof` function returns amount of space occupied by variable or a type

Both functions return **unsigned long** _-%lu_ format string

#### strcmp
`strcmp(s1,s2)` compares two string according to character ASCII values.

*negative: s1 before s2.  e.g. `strcmp("abc","abd")`
*zero: s1 and s2 equal.  e.g. `strcmp("bg","bg")`
*positive: s1 after s2.  e.g. `strcmp("ad","acg")`

#### strcpy
`strcpy(s1,s2)` copy effect is like s1 = s2
**s1 must be declared with a sufficient size**

#### strcat
`strcat(s1,s2)` concatenate effect is like s1 = s1 + s2
Also,**s1 must be declared with a sufficient size**

## Assertion
Require `#include <assert.h>` to use assertion statements `assert(boolean expression)`, it helps catch bugs. 

If the expression is _false_, program immediately exits with an error message indicating the assertion failed.

e.g.
```
int n = 0;
scanf("%d",&n);
in n_sq = n*n;
assert(n_sq >= n);
```
With `echo 2000000000 | ./a.out`, the program returns an **Assertion failed** because of **overflow of int**.

## Function
Start with an example. 
###Function definition:
```
int foo(char c, int i){
   return i;
}
```
In this case, we define our own function named _foo_. Every function has a return type, here is _int_ means integer. (A function returning nothing has return type _void_, and does not need a return statement.) Within the parenthesis, is the parameter list, we declare the parameters and their types required for this function. 

### Call a function:
```
int a = 100;
char b = 'a';
int c = foo(b, a);
```
Here, variable _c_ will have the value of 100. 

Note: **only the values of arguments will be passed into function, not their "addresses"**

### Function declaration
We can "declare" a function before function that calls it, then fully define it later, after calling function's definition.
```
#include <stdio.h>

float func1(int x, float y);

int main(){
...
```
- The declaration like this in the above example, should come before the definition of the main function.
- In the declaration, the name of the parameters can be omitted. But it would be nice to still have them to enhance the "code readability"


# File I/O
`fopen("output.txt","w");` open file output.txt in writing mode("w"), there are several possible modes for this function:

* `r`: reading
* `w`: open file for writing
* `r+`: open for reading & writing
* `w+`: open file for reading & writing

**Note: "w" and "w+" cause the named file to be overwritten if it already exists.**

_fopen_ returns a `FILE*` and it will equal `NULL` if _fopen_ failed

# Libraries
C has many useful libraries we can use directly to solve a problem. We have mentioned _string.h_ in section of string, here we are going to introduce some other helpful ones.
## Math
**#include <math.h>** and compile with `-lm` option
#### sqrt
`sqrt(x)` gets the square root of number x
#### pow
`pow(x,y)` return x^y
#### exp
`exp(x)` return _e_^x
#### log
`log(x)` return natural log
#### log10
`log10(x)` return log base 10
#### ceil/floor
`ceil(x)` and `floor(x)` round up / down to nearest integer respectively
#### sin
`sin(x)` return sine value of x(other trigonometric functions available)


## Ctype
**#include <ctype.h>** contains a bunch of useful functions we can apply to character values, such as:
#### isalpha
`isalpha(x)` check whether x is a letter
#### isdigit
`isdigit(x)` check whether x is from 0-9
#### islower
`islower(x)` check whether x is a lower case letter
#### isspace
`isspace(x)` check whether x is " "
#### tolower
`tolower(x)` transfer x into lower case
#### toupper
`toupper(x)` transfer x into upper case

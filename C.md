# Learn C from Scratch to giving it up(从入门到放弃)

## Menu
### [C Basics](https://github.com/Leoni71/Learning-Path/wiki/C#c-basics)
 - [Start everything with "Hello World"](https://github.com/Leoni71/Learning-Path/wiki/C#start-everything-with-hello-world)
 - [Basic types](https://github.com/Leoni71/Learning-Path/wiki/C#basic-types)
 - [Decision-Statement and loop](https://github.com/Leoni71/Learning-Path/wiki/C#decision-statement-and-loop)
 - [About stdio](https://github.com/Leoni71/Learning-Path/wiki/C#about-stdio)
 - [Array](https://github.com/Leoni71/Learning-Path/wiki/C#array)
 - [String](https://github.com/Leoni71/Learning-Path/wiki/C#about-string)

# C Basics
## Start everything with "Hello World".
[Hello_World.c](https://github.com/Leoni71/Learning-Path/blob/master/Hello_World.c)

The `#include <stdio.h>` in the first line is a preprocessor directive, there are other directives like `#define` which we might use in the future. The `#include` here refers to the similar meaning of `import` in Java or Python. It imports the library we are going to use in our code. I will mention how this `#include <stdio.h>` helps in _Hello_World.c_(All source code of c is in _.c_ format).

`int main(void)`:

 main in this statement is a function, actually, it's the most special one. Because every program has exactly one main function, it's the entrance of the whole program. We could define any function as we need. And every function must have it's return type and parameters. In this case, function main has the return value of `int` which stands for integer. It means it will return an integer value as output of the function. In the parentheses, is where we put parameters for the function. Here, we use `void` because this function doesn't need any parameters and that's what we usually do on main function.

`printf("Hello, World!\n");`:

## Basic Types
### Common datatypes
* Integer--_int_, _unsigned_,_long_
* Floating-point--_float_,_double_
* Character--_char_(must be in **single quotes**: `'A'`,`'4'`)
* Boolean--_bool_(require **`#include <stdbool.h>`**)

### character library
`#include <ctype.h>` contains a bunch of useful functions we can apply to character values, such as:

`isalpha()`, `isdigit()`, `islower()`, `isspace()`, `tolower()`, `toupper()`

### Constant and Variable
variables: `int a;`, `float b=0;`

constant: `const int c=32;`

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

## Array
An _array_ variable is a collection of elements **in the same declared type** laid out consecutively in memory.

e.g. `int a[12]`

The number in the square brackets ("12") is the number of elements in an array. **Must be declared in array declaration**, however, when initializing with `{...}`, array size can be omitted. 

_Danger:_ Elements are undefined until explicitly initialized.

Just like most programming language, using index to access to individual element. But C doesn't have slice like Python, and also can not print or read an entire array(except char arrays which are actually string).

## About String
In C, there is no string type, we use an array of _char_ to store a string. There are mainly two ways:

`char str[] = "Hello";`

`char str[] = {'H','e','l','l','o','\0'}`  Don't forget the "null-character" in this definition. 

**String is _null-terminated_, so the null-character indicates the end of the string(No matter it's at or not at the end of the string.)**

### About string sizes
`strlen` function returns number of chars before \0

`#include <string.h>` is required to use strlen

`sizeof` function returns amount of space occupied by variable

Both functions return **unsigned long** _-%lu_ format string


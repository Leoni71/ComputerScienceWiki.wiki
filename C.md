# Learn C from Scratch to giving it up(从入门到放弃)

## Start everything with "Hello World".
[Hello_World.c](https://github.com/Leoni71/Learning-Path/blob/master/Hello_World.c)

The `#include <stdio.h>` in the first line is a preprocessor directive, there are other directives like `#define` which we might use in the future. The `#include` here refers to the similar meaning of `import` in Java or Python. It imports the library we are going to use in our code. I will mention how this `#include <stdio.h>` helps in _Hello_World.c_(All source code of c is in _.c_ format).

`int main(void)`:

 main in this statement is a function, actually, it's the most special one. Because every program has exactly one main function, it's the entrance of the whole program. We could define any function as we need. And every function must have it's return type and parameters. In this case, function main has the return value of `int` which stands for integer. It means it will return an integer value as output of the function. In the parentheses, is where we put parameters for the function. Here, we use `void` because this function doesn't need any parameters and that's what we usually do on main function.

`printf("Hello, World!\n");`:



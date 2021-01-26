# Menu
[What is Programming](https://github.com/Leoni71/Learning-Path/wiki/Computer-Science-Common-Senses/#what-is-programming)

[Compiling Programs](https://github.com/Leoni71/Learning-Path/wiki/Computer-Science-Common-Senses#compiling-programs)
***
## What is Programming

"A _program_ is **a sequence of instructions** that specifies how to perform a computation on computer hardware. The computation might be something mathematical, like solving a system of equations or finding the roots of a polynomial. It could also be a symbolic computation, like searching and replacing text in a document or (strangely enough) compiling a program.

The details look different in different languages, but a few basic instructions appear in just about every language: **input**, **output**, **math**, **decision**, **repetition**

Believe it or not, that's pretty much all there is to it. Every program you've ever used, no matter how complicated, is made up of small instructions that look much like these. So you can think of programming as the process of breaking down a large, complex task into smaller and smaller subtasks. The process continues until the subtasks are simple enough to be performed with the electronic circuits provided by the hardware."

## Compiling Programs

Programs in **high-level languages** have to be translated into a **low-level language**, also called "machine language". This translation takes some time, which is a small disadvantage of high-level languages. 

Two kinds of programs translate high-level languages into low-level languages: **interpreters** and **compilers**. 

An interpreter reads a high-level program and executes it, meaning that it does what the program says. It processes the program a little at a time, alternately reading lines and performing computations.

![How interpreted languages are executed](https://github.com/Leoni71/Learning-Path/blob/master/img/cscs_1.png)

In contrast, a compiler reads the entire program and translates it completely before the program starts running. The high-level program is called the **source code**. The translated program is called the **object code**, or the **executable**. Once a program is compiled, you can execute it repeatedly without further translation of the source code. As a result,** compiled programs often run faster than interpreted programs.**

#### Python
is an interpreted language. It provides interactive command line window that we can run a line of code immediately without compiling.

#### C++
is a compiled language. It uses GCC(GNU C Compiler) to compile its source files(.c/.cpp) into object files(.o) and link object files into an executable.

#### Java
is both compiled and interpreted language. Instead of translating source code directly into an executable, the Java compiler generates code for a virtual machine. This "imaginary" machine has the functionality common to desktops, laptops, tablets, phones, etc. Its language, called Java **byte code**, looks like object code and is easy and fast to interpret.

As a result, it’s possible to compile a Java program on one machine, transfer the byte code to another machine, and run the byte code on that other machine.

![The process of compiling and running a Java program](https://github.com/Leoni71/Learning-Path/blob/master/img/cscs_2.png)

The Java compiler is a program named javac. It translates .java files into .class files that store the resulting byte code. The Java interpreter is another program, named java, which is short for “Java Virtual Machine” (JVM).

The programmer writes source code in the file _Hello.java_ and uses **javac** to compile it. If there are no errors, the compiler saves the byte code in the file _Hello.class_. To run the program, the programmer uses **java** to interpret the byte code. The result of the program is then displayed on the screen.
***
Reference: [Think Java](https://greenteapress.com/thinkjava7/html/chapter-01.html)
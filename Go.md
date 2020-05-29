# Learning Path of Go

## Introductioin
Go is a general-purpose language designed with systems programming in mind. It was initially developed at Google in the year 2007 by Robert Griesemer, Rob Pike, and Ken Thompson. It is strongly and statically typed, provides inbuilt support for garbage collection, and supports concurrent programming.

The most important features of Go programming are:
* Support for environment adopting patterns similar to dynamic languages. For example, type inference (x := 0 is valid declaration of a variable x of type int)
* Compilation time is fast.
* Inbuilt concurrency support: lightweight processes (via go routines), channels, select statement.
* Go programs are simple, concise, and safe.
* Support for Interfaces and Type embedding.
* Production of statically linked native binaries without external dependencies.

## Environment Setup & Hello World
Firstly, download the latest version of Go installable archive file from [Download](https://golang.org/dl/), then extract it. It will automatically be installed at `/usr/local/go`(on Mac OS). After that, we have to add `/usr/local/go/bin` into PATH environment variable. 

That's it! Let's write a HelloWorld for testing.

Open any text editor and type:
    
    package main

    import "fmt"

    func main(){

        fmt.Println("Hello World!")

    }

Then save it as `hello.go` in a new directory with the same name and enter it.

Run command `go build` and `./hello` or directly run `go run hello.go`

##
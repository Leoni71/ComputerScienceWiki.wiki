# Preface

>On this page, I'm going to write things about how would we use Linux during the development process. It mostly bases on my courses and my practices. So it's pretty direct to the content for solving a problem, it's practical, which means there are **few theoretical** stuffs here. 

>If you want to know the history, the development path of Linux or the inner-core of Linux, it's better to google it or find some resources such as [鸟哥私房菜](http://cn.linux.vbird.org/linux_basic/linux_basic.php)(which is a tutorial in Chinese) and [Unix/Linux Tutorial for Beginners](http://www.ee.surrey.ac.uk/Teaching/Unix/) or you can even take an online course to learn it comprehensively. 

>Hope this page helps!

***

# **Linux Basics**
Most of the time, we use **terminal** to type Linux commands. Terminal is a program where we are able to communicate with computer using commands. It allows us to type input to the computer and see output. Every time we open the terminal, it will prompt a line like this:
![](https://github.com/Leoni71/Study_Log/blob/master/1.PNG)

By `[username@machine CurrentWorkingDirectory] $`, we may understand what information this **command prompt** give us. Here the current working directory is **`~`**, which denotes the **home directory** of this user. We will always be put into this directory when we enter the terminal or log into the system. **`$`** here means the end of the command prompt.

By the way, **Directory** is an important concept in Linux system, it means the same thing as folder, which is common to us in GUI(Graphic User Interface). All the files and directory in the system are organized in a tree-like structure. Precisely speaking, it's root-like. At the top of the structure, is the **root** directory. Everything is placed somewhere under the root(**`/`** stands for the root). As for the home directory(**`~`**), it's a directory for a certain user. On your own PC, their might be only one home directory for yourself. However, if there are several users sharing the same machine, they need separate places(directories) to save there own files. There might be some other users with similar names to mine, such as "ips12000", then they would have their own home directory in the same level with mine. 

**Tab Completion:** 

Type enough letters that uniquely identify the name of a file, directory or program and press tab... Linux will do the rest. If you type "tou" and then press tab, Linux should autocomplete the command to "touch", because no other commands that start with "tou". It's a very powerful mechanism. 

**Wild-card characters:**

Using wild-card characters can save a lot of typing. 

The asterisk `*` means "match anything". So `*.txt` means all the txt files such as "1.txt","one.txt",etc.

The dot `.` means any single character. `o..` will match "one", "opq", etc.

`[]` means a list of options. `[aeiou]t` matches one of "at", "et", "it", "ot", "ut".

**Pipes: |**

One of the most powerful features of Linux is that you can send the output from one command or program to another command (as long as the second command accepts input of some sort)

e.g. `grep was file1.txt | wc `

## **Linux command:**

### **`pwd`** Pring working directory

### **`cd`** Change directory
So how are we gonna move from one directory to another? Just use the simplest command _**cd**_ (change directory). Here we need to mention some fundamental concepts: 

**`.`** denotes the current directory, **`..`** denotes the parent directory(one level up from current). 

So `cd ..` will move us back to the parent directory. Besides, just a `cd` command is equal to `cd ~`, means moving to the our home directory. Similarly, `cd /` move us to the root.

### **`man`** Check the manual(usage) of a command
`man <command>`

###  **`mkdir`** Make directory
`mkdir <name of directory>`

`mkdir -p outerdirectory/innerdirectory`

###  **`mv`** Move(file/directory) ; Rename a file
`mv <directory/file> <path of destination>`

`mv hellooo.c hello.c`

### **`ls`** List directory contents
`ls _-l_`

`ls _-a_`

### **`less`** View text file screenful at a time
`less <filename>`

### **`rm`** Remove a file
`rm <filename>`

**Be careful!!!** with this command, it might delete all the files in the system and can not be retrieved. It's better to use with command-like option `-i` for a confirmation of it.

### **`cp`** Make a copy of file or directory
`cp <source> <destination>`

`cp -r <source> <destination>` (for copy a directory _recursively_)

### **`touch`** Create a new file
`touch <filename>`

### **`echo`**  Echo text back to screen or a file
`echo <text>` (e.g. echo "Hello World")(It works like print() function in python or other programming language)

`echo <text> > <file>` (Write text into the file(Overwrite all the content in the file))

`echo <text> >> <file>` (Write text into the file(Append into it))

### **`cat`** Display the contents of the file
`cat <filename>`

`cat file1.txt > file2.txt` (Copy the contents of file1 into file2)

### **`wc`** Word Count
`wc <filename>`

### **`grep`** Match strings in files
`grep <pattern> <filename>`

`grep -v <pattern> <filename>` (return the lines that don't contain the pattern)

`grep -i <pattern> <filename>` (ignore cases)

`grep -w <pattern> <filename>` (return matching results that are words, not be a part of the word)

### **`head`** Display the top 10(x) lines of a file
`head <filename>`

`head -n <number> <filename>` (set the number of lines you want)

### **`tail`** Display the last 10(x) lines of a file
`tail <filename>`

`tail -n <number> <filename>` (set the number of lines you want)

e.g. `tail -n 20 file.txt | head` View the penultimate 10 lines of a file

***


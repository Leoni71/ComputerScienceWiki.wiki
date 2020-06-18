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

# **Vi/Vim:**

   >UNIX/LINUX has a number of editors that can process the contents of text files. There are line editors, such as _ed_ and _ex_, which display a line of the file on the screen; and there are screen editors, such as _vi_ and _emacs_, which display a part of the file on your terminal screen. And _vi_ is the most useful standard text editor on our system.(_vi_ is short for _visual_ editor and is pronounced "vee-eye".)  
   To many beginners, _vi_ looks unintuitive and cumbersome----instead of using special control keys for word processing functions and just letting you type normally, it uses all of the regular keyboard keys for issuing commands. When the keyboard keys are issuing commands, _vi_ is said to be in **_command mode_**. You must be in a special **_insert mode_** before you can type actual text on the screen. In addition, there seem to be so many commands. Once you start learning, however, you realize that _vi_ is well designed. You need only a few keystrokes to tell _vi_ to do complex tasks.

   >As with any skill, the more editing you do, the easier the basics become, and the more you can accomplish. Once you are used to all the powers you have while editing with _vi_, you may never want to return to any "simpler" editor.
   ***
## Opening and Closing Files
The very first thing one need to know is how to get into vi/vim editor: `$ vi [filename]`

If the file doesn't exist, it will open a new file in the directory with the name we gave it. 

Then, we open a file. And _vi_ copies the file to be edited into a **_buffer_**(an area temporarily set aside in memory), displays the buffer(though you can see only one screenful at a time), and lets you add, delete, and change text. When you save your edits, _vi_ copies the edited buffer back into a permanent file, replacing the old file of the same name. Remember that **you are always working on a _copy_ of your file in the buffer, and that your edits will not affect your original file until you save the buffer.** Saving your edits is also called "writing the buffer", or more commonly, "writing your file".

After finishing editing, we have to back to _command mode_ by pressing the `ESC` key, then, using _vi_ command or **_ex_ command** to quit.

## Command modes
_vi_ 's command mode is the initial or "default" mode.

In general, _vi_ commands are:
 * case sensitive
 * not shown(or "echoed") on the screen when you type them
 * do not require a `RETURN` 

There is also a group of commands that echo on the bottom line of the screen. Bottom-line commands are preceded by different symbols. 

The slash(**/**) and the question mark(**?**) begin **search commands**.

**A colon (:) begins all _ex_ commands. _ex_ commands are those that are used by the _ex_ line editor. The _ex_ editor is available to you when you use _vi_ , because _ex_ is the underlying editor, and _vi_ is really just its "visual" mode.**

## Basic commands
### _vi_  Command

***
#### General Form of _vi_ Commands
**_(number)(command)(text object)_**
Here's how this work. _number_ and _command_ are optional. Without them, you simply have a movement command. If you add a _number_, you have a multiple movement. On the other hand, combine a _command(**c**,**d** or **y**)_ with a _text object_ to get an editing command.
***
`ZZ` Give the write and save command.

`i`  Change into **insert mode**, where we are able to type what we want. (Press `Esc` to exit, which is going back to **command mode**)

`a` append. It works in almost the same way as `i`,except that text is inserted _after_ the cursor rather than _before_ the cursor.

`d(text object)` delete text. Like `c`, `d` also has command like `db`, `d0`, `d$`

`dw` delete a word **beginning where the cursor is positioned.** (always deletes the space before the next word)

`de` delete only to the end of a word. `dE` will delete to the end of a word, including punctuation.

`dd` deletes the entire line that the cursor is on.

`D` deletes from the the cursor position to the end of the line(it's a shortcut for `d$`)

`x` deletes a single character. `X` deletes the character before the cursor.

`p` put

`y` yank

`~` change the case of a letter.

`c(text object)` change words or line. `C` equals to `c$`: change characters from the current cursor position to the end of the line.

`cw` change the word.(_from the cursor to the end of that word_) 

`cc` change the entire current line no matter where the cursor is located on the line.

`r` replaces a single character with another single character. `R` enters overstrike mode which means you can do that operation repeatedly until a `ESC`.

`s` replace text with more than one character into an arbitrary length text you want.

`S` deletes the entire line no matter where the cursor is.(just like `cc`)

`h` Moving the cursor left, one space

`j` Moving the cursor down, one line

`k` Moving the cursor up, one line

`l` Moving the cursor right, one space

`b` Moving the cursor left one block of word at a time.

`B` Moving the cursor left one block of word at a time ignoring counting symbols and punctuation.

`w` Moving the cursor right one block of word at a time.

`W` Moving the cursor right one block of word at a time ignoring counting symbols and punctuation.

`0` Moving the cursor left to the beginning of the line.

`$` Moving the cursor right to the end of the line.

### _ex_  Command
`:w`  save your file but not quit _vi_ 

`:q`  quit if you haven't made any edits 

`:wq` both save your edits and quit (it's equivalent to `ZZ`) 

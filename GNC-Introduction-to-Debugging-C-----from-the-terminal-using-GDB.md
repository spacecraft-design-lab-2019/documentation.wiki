Hello and welcome to a crash course in debugging C++ code from the terminal for AA236A. This is meant to offer a quick introduction to debugging so you can write code that works (yay), and get a peek behind the curtain of your compiled executables. This tutorial assumes you are using a Linux system like Ubuntu (as pretty much everything happens from the terminal). With that being said, let’s get started. This tutorial is largely based on [this one](https://www.geeksforgeeks.org/gdb-step-by-step-introduction/) from Geeks for Geeks, but combined with some insight gained from Googling and StackOverflow.

## Setting up GDB

1) First, open the terminal (Ctrl+Alt+T on PC).

2) Check if you’ve got GDB (GNU debugger) installed on your machine by typing the following command:

``` gdb -help ```

-If the terminal outputs options for GDB, you’re good. Continue to 3.

-If output options did not display, you should update your Advanced Package Tool and install GDB using the following commands

```
$ sudo apt-get update
$ sudo apt-get install gdb
```

3) Congrats! At this point you either have GDB or have some serious googling to do, as your APT is weird (good luck). Typing ```gdb``` at the terminal should give info about the version, license, etc. Type ```quit``` to exit back to terminal after entering the gdb environment.

# Day 4 – Linux Basics and System Investigation

## Overview

Day 4 focused on using the Linux command line to investigate an unfamiliar machine. Through McSkidy's inventory of an old system in the Wareville Data Centre, the room introduced practical ways to identify a machine, navigate its filesystem, inspect files, check system resources, and investigate running services.

The scenario gave each command a purpose: rather than simply memorising syntax, the task was to understand what information a command can reveal during a system investigation.

## What I learned

### Navigating the filesystem

- `pwd` displays the current working directory.
- `ls` lists the contents of a directory.
- `ls -l` displays a detailed listing, including permissions, file sizes, and modification times.
- `ls -a` includes hidden files in the listing.
- `cd` changes the current directory.

### Identifying the system

- `whoami` displays the currently logged-in user.
- `hostname` displays the machine's hostname.
- `uptime -p` gives a readable summary of how long the system has been running.

These commands are useful first checks when entering a machine because they help establish which account is being used, which host is being investigated, and how long it has been running.

### Reading files

- `cat` prints a file's contents directly in the terminal.
- `less` opens content in a scrollable viewer, which is useful for longer files.

### Checking system health

- `lsb_release -a` displays information about the installed Linux distribution.
- `free -h` shows memory usage in human-readable units.
- `df -h` displays filesystem disk usage in human-readable units.

### Investigating services

- `systemctl status` displays the overall system service state.
- `systemctl status apache2` checks the status of the Apache web server service.

### Exploring scripts and web content

The room introduced Bash scripts: files containing commands that can be executed by the shell. While exploring a web server's directory, the investigation moved beyond ordinary web pages to inspect files used by the application.

### Combining commands with pipes

One of the most useful concepts from this room was the pipe operator (`|`). A pipe sends the output of one command to another command as input.

```bash
cat notes.txt | less
```

This sends the contents produced by `cat` into `less`, allowing the output to be viewed and navigated more comfortably. Piping makes it possible to combine small commands into more useful workflows.

## Personal Reflection

Day 4 was one of the most interesting rooms for me because it taught me the purpose behind basic Linux commands that I already knew.

Almost everyone who has used Linux knows commands like `whoami` and `hostname`, but we don't always think about why or when we should use them. The story in this room explained their purpose so well that I finally understood how useful these simple commands are when investigating an unfamiliar machine.

I also learned new commands and variations of commands I already knew. For example, I was familiar with `ls`, but learned about `ls -a` and how it can reveal hidden files. I also explored commands such as `systemctl`, `free`, `cat`, `less`, and `df`, along with checking the status of the Apache web server.

**My biggest takeaway was piping (`|`).** I found this concept genuinely impressive. Being able to take the output of one command and pass it as input to another command opens up so many possibilities. It showed me how Linux commands can work together rather than being used individually.

Overall, Day 4 helped me connect the commands I already knew with their real-world purpose, while introducing me to new tools and concepts. It made learning Linux feel much more practical.

## Key Takeaways

- Basic Linux commands become more useful when you understand the investigative purpose behind them.
- Small checks can reveal important information about a system, its resources, and its services.
- `ls -a` can reveal hidden files that a normal directory listing does not show.
- `systemctl` can be used to inspect the state of services such as Apache.
- Pipes (`|`) let commands pass output to one another, making command-line workflows more powerful.

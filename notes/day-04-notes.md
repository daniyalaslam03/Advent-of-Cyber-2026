# Day 4 – Linux Notes

## Filesystem navigation

| Command | Purpose |
|---|---|
| `pwd` | Print the current working directory |
| `ls` | List directory contents |
| `ls -l` | Show a detailed directory listing |
| `ls -a` | Include hidden files |
| `cd` | Change directory |

## User, host, and uptime

| Command | Purpose |
|---|---|
| `whoami` | Show the current logged-in user |
| `hostname` | Show the machine's hostname |
| `uptime -p` | Show system uptime in a readable format |

## Reading files

| Command | Purpose |
|---|---|
| `cat file.txt` | Print a file's contents |
| `less file.txt` | View file contents in a scrollable interface |

Press `q` to exit `less`.

## System information and resources

| Command | Purpose |
|---|---|
| `lsb_release -a` | Display Linux distribution information |
| `free -h` | Display memory usage in human-readable units |
| `df -h` | Display filesystem disk usage in human-readable units |

The `-h` option means human-readable and displays sizes in familiar units such as MB and GB.

## Services

| Command | Purpose |
|---|---|
| `systemctl status` | Display the overall system state and service information |
| `systemctl status apache2` | Inspect the Apache HTTP Server service |

If the output opens in a pager, press `q` to return to the shell.

## Directories explored in the room

- `/var/www/` – the location used for web content in the room's environment.
- `/var/www/ecto1/` – the application directory explored during the investigation.

## Bash scripts

A Bash script is a file containing shell commands that can be run as a sequence. The `.sh` extension is commonly used for shell scripts.

When investigating an unfamiliar system, inspect scripts to understand what they do before making assumptions about them.

## Pipes (`|`)

A pipe connects commands. It takes the standard output of the command on the left and passes it as input to the command on the right.

Example:

```bash
cat notes.txt | less
```

Here, `cat` outputs the file contents and `less` displays that output in a scrollable viewer.

**Remember:** the pipe operator is useful for building workflows by combining commands.

## Quick practice

Try these commands in a Linux environment you are authorised to use:

```bash
pwd
ls -a
whoami
hostname
uptime -p
free -h
df -h
```

Then practise reading a file with `less` and combining commands with a pipe:

```bash
cat /etc/os-release | less
```

Only run commands on systems you own or have permission to access.

---
tags:
  - linux
  - bash
  - cli
  - cheatsheet
created: 2026-11-25
---

# 🐧 Linux Basics Cheatsheet (CLI)

> [!info] About this note
> A quick reference guide for basic Linux terminal commands: filesystem navigation, file management, text searching, and I/O stream redirection.

## 🧭 1. Filesystem Navigation

| Command | Description | Example |
| :--- | :--- | :--- |
| `pwd` | Print Working Directory (show current path) | `pwd` |
| `ls` | List directory contents | `ls -la` *(all files, including hidden, in list format)* |
| `cd` | Change Directory | `cd /var/log` |
| `cd ~` | Go to the user's home directory | `cd ~` or simply `cd` |
| `cd ..` | Move up one directory level | `cd ..` |
| `cd -` | Switch to the previous working directory | `cd -` |
| `tree` | Display directory structure as a tree | `tree -L 2` *(limit depth to 2 levels)* |

> [!tip] Useful Shortcuts
> - `.` — current directory
> - `..` — parent directory
> - `~` — home directory (`/home/username`)
> - `/` — root directory of the filesystem

## 📁 2. File & Directory Management

### Creating & Deleting
- `mkdir <name>` — create a directory (`mkdir -p a/b/c` — create nested directories).
- `touch <file>` — create an empty file (or update its timestamp).
- `rm <file>` — remove a file.
- `rm -r <dir>` — remove a directory and its contents recursively.
- `rm -rf <dir>` — force remove without confirmation (**use with caution!**).

### Copying & Moving
- `cp <source> <dest>` — copy a file (`cp -r` for directories).
- `mv <source> <dest>` — move or rename a file/directory.

### Viewing File Contents
- `cat <file>` — print the entire file content to the terminal.
- `less <file>` — view file page by page (press `q` to quit, `/word` to search).
- `head -n 10 <file>` — show the first 10 lines.
- `tail -n 10 <file>` — show the last 10 lines (`tail -f` — follow file updates in real time, great for logs).

## 🔀 3. Input/Output (I/O) Streams & Pipes

Every program in Linux has three standard streams:
1. **`stdin` (0)** — Standard Input (keyboard).
2. **`stdout` (1)** — Standard Output (terminal screen).
3. **`stderr` (2)** — Standard Error (terminal screen).

### I/O Redirection
- `>` — redirect `stdout` to a file (**overwrites** the file).
  ```bash
  ls -la > files.txt
  ```
- `>>` — redirect `stdout` to a file (**appends** to the end of the file).
  ```bash
  echo "New line" >> notes.txt
  ```
- `<` — pass file contents as `stdin` to a command.
  ```bash
  sort < unsorted.txt
  ```
- `2>` — redirect only errors (`stderr`) to a file.
  ```bash
  find / -name "secret" 2> errors.log
  ```
- `&>` or `> file 2>&1` — redirect both `stdout` and `stderr` to the same file.
  ```bash
  ./script.sh > output.log 2>&1
  ```

> [!warning] The Linux Black Hole
> To completely silence a command's output or errors, redirect them to `/dev/null`:
> `command 2> /dev/null`

### Pipes `|`
The `|` operator takes the `stdout` of the command on the left and passes it as `stdin` to the command on the right.

```bash
# Find all occurrences of "error" in syslog and show the first 5
cat syslog | grep -i "error" | head -n 5

# Count the number of files in the current directory
ls -1 | wc -l
```

## 🔍 4. Searching & Text Filtering

- `grep "text" <file>` — search for text patterns inside a file.
  - `-i` — case-insensitive search.
  - `-r` — recursive search through all files in a directory.
  - `-v` — invert match (show lines that **do not** match).
- `find <path> -name "<pattern>"` — search for files in the directory hierarchy.
  ```bash
  find /home -name "*.md"
  ```
- `wc -l` — count the number of lines.
- `sort` — sort lines of text.
- `uniq` — remove duplicate adjacent lines (usually paired with `sort`: `sort file.txt | uniq`).

## 🛠 5. System & Utility Commands

- `man <command>` — open the official manual page for a command (press `q` to exit).
- `<command> --help` — display a brief summary of command flags and usage.
- `sudo <command>` — execute a command with superuser (`root`) privileges.
- `chmod +x <file>` — make a file executable.
- `ps aux` — list all currently running processes.
- `htop` (or `top`) — interactive process viewer and system resource monitor.
- `df -h` — show free disk space in a human-readable format (GB/MB).
- `history` — view command history (`Ctrl + R` — reverse interactive search through history).
- `clear` (or `Ctrl + L`) — clear the terminal screen.
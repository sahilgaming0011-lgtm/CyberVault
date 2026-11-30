# Linux Command Notes

Practical notes from my Linux learning journey.

## 1. Navigation Commands

### pwd
Purpose: Displays the current working directory.
Example: `pwd`

### ls
Purpose: Lists files and directories.
Example: `ls`

### ls -la
Purpose: Displays all files, including hidden files, with detailed information.
Example: `ls -la`

### cd
Purpose: Changes the current directory.
Examples:
- `cd Linux`
- `cd ..`
- `cd ~`

## 3. File Management Commands

### cp
Purpose: Copies files.
Example: `cp original.txt copy.txt`

### mv
Purpose: Moves or renames files.
Example: `mv copy.txt backup.txt`

### rm
Purpose: Removes files permanently.
Example: `rm backup.txt`

Warning: Always verify the file path before using rm.

## Practical Exercise Completed

- [x] Created a sample file.
- [x] Copied a file using cp.
- [x] Renamed a file using mv.
- [x] Removed a file using rm.

## 4. Process Management Commands

### ps
Purpose: Displays processes running in the current terminal session.
Example: `ps`

### ps aux
Purpose: Displays processes running across users, including processes without a terminal.
Example: `ps aux`

### ps -u username
Purpose: Displays processes owned by a specified user.
Example: `ps -u sahil`

### top
Purpose: Displays a live view of running processes and system resource usage.
Example: `top`
Exit: Press `q`.

### sleep
Purpose: Creates a process that waits for a specified number of seconds.
Example: `sleep 300 &`

### jobs
Purpose: Displays background jobs managed by the current shell.
Example: `jobs`

### pgrep
Purpose: Searches for processes by name.
Example: `pgrep -a sleep`

### kill
Purpose: Sends a signal to a process using its PID.
Example: `kill 1383`

### Process Signals
- SIGTERM (15): Requests graceful process termination.
- SIGKILL (9): Forces immediate process termination.
- SIGSTOP: Suspends a process.
- SIGCONT: Resumes a suspended process.

Warning: Always try normal termination with `kill PID` before using `kill -9 PID`.

## Practical Exercise Completed

- [x] Viewed processes using ps.
- [x] Viewed all processes using ps aux.
- [x] Monitored processes using top.
- [x] Created a background process using sleep.
- [x] Checked background jobs using jobs.
- [x] Located a process using pgrep.
- [x] Terminated a process using kill.

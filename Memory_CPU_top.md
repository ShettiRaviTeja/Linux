# top command
- The top command is one of the most important Linux commands for system administrators.
- It helps monitor:
1. CPU utilization.
2. Memory utilization.
3. Running processes.
4. Process IDs (PID).
5. Which users are running processes.
6. System load average.

## What is top?
- top displays the running processes and system resource utilization in real time.
- It continuously refreshes the information.
- Some shortcuts to use:
  - P : Sort based on CPU usage.
  - M : Sort based on Memory usage.
  - N : Sort by PID.
  - c : Toggle full command line.
  - u : Filter processes by user.
  - h : Display help.
  - q : Quit

# ps command
- ps stands for Process Status.
- It displays information about processes currently running on your Linux system.
- ps is the snapshot of the processes whereas top is the real-time monitoring.
## Important ps commands
1. Display all processes : ps -e
2. Display detailed information about all processes : ps -ef
3. Display processes in BSD format : ps aux
4. Display processes belonging to a particular user : ps -u ravi
5. Display info about a particular PID : ps -p 1234
6. Display parent-child process relationships : ps -ef --forest

# free command
- The free command displays the amount of:
  - Total physical memory (RAM).
  - Used memory.
  - Free memory.
  - Shared memory.
  - Buffers and cache.
  - Available memory.
  - Swap memory.
## Important flags
- -h : Human readable format
- -g : Display memory in GB
- -m : Display memory in MB
- -s : Continuously monitor memory

# iostat and iotop
- These commands help investigate disk performance and I/O activity.
- iostat : Displays CPU and disk I/O statistics.
- iotop : Identifies processes performing disk I/O.
## iostat
- iostat stands for Input/Output Statistics.
- It is used to monitor:
  - CPU utilization statistics.
  - Disk read operations.
  - Disk write operations.
  - Data transfer rates.
  - Average I/O request time.
  - Disk utilization.

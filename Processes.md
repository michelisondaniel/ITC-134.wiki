# Processes

This is the Interface between the OS and CPU and Kernal.

It ties all the knots together between hardware and user interface

Including; 
   * Memory Address
   * CPU Cycles (also known as cpu time)
   * CPU priority ER NI - Nice value -> to assign a different cpu priority:
```
   example to lower the priority of a process:
   renice 16 [-p PID]
   where <PID> is the process ID
```

   * identity: PID (Process ID)
```
   in terminal: ps aux | grep term
       dan        2113  0.3  0.3 412028 27616 ?        Sl   13:12   0:01 /usr/lib/gnome-terminal/gnome-terminal-server
        |          |                                                     |
        |          |                                                     |
        |          |                                                     |
        |          |                                                     |-----Full path of command starting the process
        |          |-----This is the Process ID (PID)
        |--------- This is user id of the owner processs

```

   * The < | > command takes an output and pipes it to a different command. In this case to the terminal grep

Processes are started from other Processes

   * [pstree]  for a visualization of process inheritence/which processes started which processes. 
   *  Process Permissions to the filesystem are locked down by the user and group  permissions, meaning a process only has permissions to the area of the filesystem that the user running it has permissions too. 



   
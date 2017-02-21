# Processes

This is the Interface between the OS and CPU and Kernal.

It ties all the knots together between hardware and user interface

Including; 
   * Memory Address
   * CPU Cycles (also known as cpu time)
   * CPU priority ER NI - Nice value -> to assign a different cpu priority: example to lower the priority of a process:
   * renice 16 [-p PID]
   * where <PID> is the process ID

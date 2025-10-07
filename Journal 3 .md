* Based on the number of applications you typically run and the amount of physical RAM on your system, do you think your personal computer should use a larger or smaller page file?  
  * Smaller because my computer is running 64GB of RAM and I’m not typically running RAM heavy applications or workloads.  
* Have you ever had issues with a program using excessive amounts of memory or disk space and slowing down your computer? If so, how did you identify and solve the problem?  
  * I would typically open task manager and force kill the process.

Topics Covered for Memory Management:

* partitioning  
  * This is the process of dividing memory into different sections (partitions) to allow for multiprogramming and multitasking.   
* fixed partitioning  
  * This is the same thing but with physical memory instead of virtual memory.   
* Virtual Memory  
  * This is a software technique that allows running programs to think that they are the only running programs on the system by mapping memory from the application to various locations within physical memory. 

Topics Covered for Process Management.

* Process States: Executing: “the process is currently running and has control of a CPU”   
* Waiting: “the process is currently able to run, but must wait until a CPU becomes available”   
* Blocked: “the process is currently waiting on I/O, either for input to arrive or output to be sent.”   
* Suspended: “the process is currently able to run, but for some reason the OS has not placed the process on the ready queue”  
* Ready: “the process is in memory, and will execute given CPU time.”

Threads: Threads are independently scheduled parts of a single process. Threads are useful for a programmer to organize tasks to run asynchronously instead of iteratively. 


## Operating Systems Terms

### 1. Operating System Basics

- **Kernel**: A kernel is a computer program at the core of a computer operating system that generally has complete control over everything in the system. The kernel is also responsible for preventing and mitigating conflicts between different processes. It is the portion of the operating system code that is always resident in memory and facilitates interactions between hardware and software components.

- **System Calls**: A system call is a mechanism used by programs to request services from the operating system (OS). In simpler terms, it is a way for a program to interact with the underlying system, such as accessing hardware resources or performing privileged operations.

- **User Mode vs. Kernel Mode**: 
User mode
Applications and tasks run in user mode with limited access to hardware and system resources. User mode processes require explicit permissions to interact with hardware or memory outside of their allocated range. 
Kernel mode
The operating system's core functions run in kernel mode with unrestricted access to hardware and system resources. Kernel mode performs low-level operations that are vital for the operating system to function, such as managing memory allocation and deallocation, handling interrupts, and executing system calls made by user mode processes. 
The processor switches between user mode and kernel mode depending on the type of code it's executing. 

- **Bootstrapping/Boot Process**: Bootstrapping in operating systems refers to the process of loading and initializing the operating system on a computer. During bootstrapping, the computer's hardware is powered on and the basic components of the operating system are loaded into memory. This initial bootstrapping process is essential because it prepares the system for more complex operations and allows the user to interact with the computer. Bootstrapping is crucial as it ensures that the system is in a functional state and ready to execute programs and handle user requests effectively.

- **Operating System Types**: 
                              - **Batch Systems**:
                              - **Time-Sharing Systems**:
                              - **Real-Time Operating Systems**:
                              - **Distributed Operating Systems**:
                              - **Embedded Systems**:

### 2. Process Management

- Process: In process management, a "process" refers to a series of defined steps or activities that are performed in a specific order to achieve a 
           particular outcome, essentially a structured journey from start to finish with inputs transformed into outputs through various actions, all 
           aimed at reaching a desired result within an organization; it's about understanding, managing, and optimizing these sequences of tasks to 
           improve efficiency and effectiveness.
- Threads: A thread is a single sequence stream within a process. Threads are also called lightweight processes as they possess some of the properties 
           of processes. Each thread belongs to exactly one process. In an operating system that supports multithreading, the process can consist of 
           many threads. But threads can be effective only if the CPU is more than 1 otherwise two threads have to context switch for that single CPU.
- Process States (New, Ready, Running, Waiting, Terminated):
1. New: This state represents a newly created process that hasn’t started running yet. It has not been loaded into the main memory, but its process 
        control block (PCB) has been created, which holds important information about the process.
2.Ready: A process in this state is ready to run as soon as the CPU becomes available. It is waiting for the operating system to give it a chance to 
         execute.
3.Running: This state means the process is currently being executed by the CPU. Since we’re assuming there is only one CPU, at any time, only one 
           process can be in this state.
4.Blocked/Waiting: This state means the process cannot continue executing right now. It is waiting for some event to happen, like the completion of 
                   an input/output operation (for example, reading data from a disk).
5.Exit/Terminate: A process in this state has finished its execution or has been stopped by the user for some reason. At this point, it is released 
                  by the operating system and removed from memory.

- **Process Control Block (PCB)**: While creating a process, the operating system performs several operations. To identify the processes, it assigns a process identification number (PID) to each process. As the operating system supports multi-programming, it needs to keep track of all the processes. For this task, the process control block (PCB) is used to track the process’s execution status. Each block of memory contains information about the process state, program counter, stack pointer, status of opened files, scheduling algorithms, etc.
All this information is required and must be saved when the process is switched from one state to another. When the process makes a transition from one state to another, the operating system must update information in the process’s PCB. A Process Control Block (PCB) contains information about the process, i.e. registers, quantum, priority, etc. The Process Table is an array of PCBs, which logically contains a PCB for all of the current processes in the system.

- **Context Switch**: In computing, a context switch is the process of storing the state of a process or thread, so that it can be restored and resume execution at a later point, and then restoring a different, previously saved, state. This allows multiple processes to share a single central processing unit, and is an essential feature of a multiprogramming or multitasking operating system. In a traditional CPU, each process - a program in execution - utilizes the various CPU registers to store data and hold the current state of the running process. However, in a multitasking operating system, the operating system switches between processes or threads to allow the execution of multiple processes simultaneously. For every switch, the operating system must save the state of the currently running process, followed by loading the next process state, which will run on the CPU. This sequence of operations that stores the state of the running process and loads the following running process is called a context switch.
 
- **Multitasking**: Multitasking term used in a modern computer system. It is a logical extension of a multiprogramming system that enables the execution of multiple programs simultaneously. In an operating system, multitasking allows a user to perform more than one computer task simultaneously. Multiple tasks are also known as processes that share similar processing resources like a CPU. The operating system keeps track of where you are in each of these jobs and allows you to transition between them without losing data.

- **Multiprocessing**: A multiprocessing operating system is defined as a type of operating system that makes use of more than one CPU to improve performance. Multiple processors work parallelly in multi-processing operating systems to perform the given task. All the available processors are connected to peripheral devices, computer buses, physical memory, and clocks. The main aim of the multi-processing operating system is to increase the speed of execution of the system. The use of a multiprocessing operating system improves the overall performance of the system.

- **Multithreading**: A multiprocessing operating system is defined as a type of operating system that makes use of more than one CPU to improve performance. Multiple processors work parallelly in multi-processing operating systems to perform the given task. All the available processors are connected to peripheral devices, computer buses, physical memory, and clocks. The main aim of the multi-processing operating system is to increase the speed of execution of the system. The use of a multiprocessing operating system improves the overall performance of the system.A multiprocessing operating system is defined as a type of operating system that makes use of more than one CPU to improve performance. Multiple processors work parallelly in multi-processing operating systems to perform the given task. All the available processors are connected to peripheral devices, computer buses, physical memory, and clocks. The main aim of the multi-processing operating system is to increase the speed of execution of the system. The use of a multiprocessing operating system improves the overall performance of the system.

- **Process Synchronization**: Process Synchronization is the coordination of execution of multiple processes in a multi-process system to ensure that they access shared resources in a controlled and predictable manner. It aims to resolve the problem of race conditions and other synchronization issues in a concurrent system.

- **Inter-Process Communication (IPC)**: Processes can coordinate and interact with one another using a method called inter-process communication (IPC). Through facilitating process collaboration, it significantly contributes to improving the effectiveness, modularity, and ease of software systems.
  - Pipes
  - Message Queues
  - Shared Memory
  - Sockets

### 3. Process Scheduling

**- CPU Scheduling**: CPU scheduling is a process used by the operating system to decide which task or program gets to use the CPU at a particular time. Since many programs can run at the same time, the OS needs to manage the CPU’s time so that every program gets a proper chance to run. The purpose of CPU Scheduling is to make the system more efficient and faster.
 CPU scheduling is a key part of how an operating system works. It decides which task (or process) the CPU should work on at any given time. This is important because a CPU can only handle one task at a time, but there are usually many tasks that need to be processed. In this article, we are going to discuss CPU scheduling in detail.

**- Preemptive vs. Non-Preemptive Scheduling**: In preemptive scheduling, the CPU is allocated to the processes for a limited time whereas, in Non-preemptive scheduling, the CPU is allocated to the process till it terminates or switches to the waiting state.
The executing process in preemptive scheduling is interrupted in the middle of execution when a higher priority one comes whereas, the executing process in non-preemptive scheduling is not interrupted in the middle of execution and waits till its execution.
In Preemptive Scheduling, there is the overhead of switching the process from the ready state to the running state, vise-verse, and maintaining the ready queue. Whereas in the case of non-preemptive scheduling has no overhead of switching the process from running state to ready state.
In preemptive scheduling, if a high-priority process arrives in the ready queue then the process with low priority has to wait for a long time, and it may have to starve. In non-preemptive scheduling, if CPU is allocated to the process having a larger burst time then the processes with a small burst time may have to starve.

**- Scheduling Algorithms:**:
  **- First-Come, First-Served (FCFS)**: FCFS stands for First Come First Serve. In the FCFS scheduling algorithm, the job that arrived first in the ready queue is allocated to the CPU and then the job that came second, and so on. We can say that the ready queue acts as a FIFO (First In First Out) queue thus the arriving jobs/processes are placed at the end of the queue. FCFS is a non-preemptive scheduling algorithm as a process holds the CPU until it either terminates or performs I/O. Thus, if a longer job has been assigned to the CPU then many shorter jobs after it will have to wait. This algorithm is used in most batch operating systems. 
  **- Shortest Job Next (SJN)**: In Shortest Job Next (SJN), when choosing the next job to run, look at all the processes in the ready state and dispatch the one with the smallest service time. In this case, we need to know the service times at any given point in time. It is a non-preemptive algorithm. A new job will not be given a chance at the CPU until the current job finishes even if the new job is shorter.
  **- Priority Scheduling**: In Priority scheduling, there is a priority number assigned to each process. In some systems, the lower the number, the higher the priority. While, in the others, the higher the number, the higher will be the priority. The Process with the higher priority among the available processes is given the CPU. There are two types of priority scheduling algorithm exists. One is Preemptive priority scheduling while the other is Non Preemptive Priority scheduling. The priority number assigned to each of the process may or may not vary. If the priority number doesn't change itself throughout the process, it is called static priority, while if it keeps changing itself at the regular intervals, it is called dynamic priority.
  **- Round Robin (RR)**: To schedule processes fairly, a round-robin scheduler generally employs time-sharing, giving each job a time slot or quantum, and interrupting the job if it is not completed by then. The job is resumed next time a time slot is assigned to that process. If the process terminates or changes its state to waiting during its attributed time quantum, the scheduler selects the first process in the ready queue to execute. In the absence of time-sharing, or if the quanta were large relative to the sizes of the jobs, a process that produced large jobs would be favored over other processes.
Round-robin algorithm is a pre-emptive algorithm as the scheduler forces the process out of the CPU once the time quota expires
  **- Shortest Remaining Time (SRT)**: Shortest remaining time, also known as shortest remaining time first (SRTF), is a scheduling method that is a preemptive version of shortest job next scheduling. In this scheduling algorithm, the process with the smallest amount of time remaining until completion is selected to execute. Since the currently executing process is the one with the shortest amount of time remaining by definition, and since that time should only reduce as execution progresses, the process will either run until it completes or get pre-empted if a new process is added that requires a smaller amount of time.
Shortest remaining time is advantageous because short processes are handled very quickly. The system also requires very little overhead since it only makes a decision when a process completes or a new process is added, and when a new process is added the algorithm only needs to compare the currently executing process with the new process, ignoring all other processes currently waiting to execute.
  **- Multi-Level Queue Scheduling**: Multilevel Queue Scheduling is a CPU scheduling mechanism where the process is divided into several hierarchy queues and each queue possesses a different priority, and process type. The scheduling algorithm can be different for each Queue and these processes are mapped in a permanent manner to a particular Queue following some criteria, for example in relation to priority or resources.
  **- Multi-Level Feedback Queue Scheduling**: The steps involved in MLFQ scheduling when a process enters the system.
When a process enters the system, it is initially assigned to the highest priority queue.
The process can execute for a specific time quantum in its current queue.
If the process completes within the time quantum, it is removed from the system.
If the process does not complete within the time quantum, it is demoted to a lower priority queue and given a shorter time quantum.
This promotion and demotion process continues based on the behavior of the processes.
The high-priority queues take precedence over low-priority queues, allowing the latter processes to run only when high-priority queues are empty.
The feedback mechanism allows processes to move between queues based on their execution behavior.
The process continues until all processes are executed or terminated.
  **- Completely Fair Scheduler (CFS)**: The Completely Fair Scheduler (CFS) is the default process scheduler in the Linux kernel, designed to efficiently manage how CPU time is allocated among processes. CFS operates on the principle of “fairness,” where each process gets a fair share of the CPU based on its weight, which is derived from its priority. Unlike traditional schedulers that rely on fixed time slices, CFS uses a virtual runtime system to ensure that every process gets a proportional amount of CPU time. Processes with lower virtual runtimes are prioritized, meaning the scheduler will choose the process that has been executed the least relative to others. CFS maintains a red-black tree data structure to organize the processes, enabling efficient insertion, deletion, and selection of tasks with logarithmic complexity.
The central goal of CFS is to ensure that no process starves for CPU time, and it achieves this by trying to approximate an ideal, “fair” multitasking system where all runnable processes get an equal share of CPU resources over time. Processes that use more CPU are given lower priority, while processes that use less CPU are given higher priority in subsequent scheduling decisions. This dynamic behavior helps balance system responsiveness and throughput, making CFS well-suited for modern multitasking systems where a mix of interactive and batch processes needs to be handled smoothly.



 ### 4. Synchronization and Concurrency

- Critical Section
- Mutual Exclusion
- Race Conditions
- Semaphores
- Mutexes
- Monitors
- Deadlock
- Starvation
- Busy Waiting
- Condition Variables
- Spinlocks
- Atomic Operations
- Synchronization Problems:
  - Producer-Consumer Problem
  - Readers-Writers Problem
  - Dining Philosophers Problem
  - Sleeping Barber Problem

### 5. Deadlock

- Deadlock Detection
- Deadlock Prevention
- Deadlock Avoidance
- Banker’s Algorithm
- Resource Allocation Graphs
- Circular Wait
- Hold and Wait

### 6. Memory Management

- Logical Address vs. Physical Address
- Memory Allocation Techniques:
  - Contiguous Allocation
  - Non-Contiguous Allocation
- Paging
- Segmentation
- Page Tables
  - Multi-Level Page Tables
  - Inverted Page Tables
- Virtual Memory
- Page Fault
- Demand Paging
- Page Replacement Algorithms:
  - First-In-First-Out (FIFO)
  - Least Recently Used (LRU)
  - Optimal Page Replacement
  - Clock (Second-Chance) Algorithm
- Thrashing
- Fragmentation:
  - Internal Fragmentation
  - External Fragmentation

### 7. File Systems

- File Structure
- File Attributes
- File Operations
- File System Implementation
- Directory Structures:
  - Single-Level Directory
  - Two-Level Directory
  - Tree-Structured Directory
- File Allocation Methods:
  - Contiguous Allocation
  - Linked Allocation
  - Indexed Allocation
- Disk Scheduling Algorithms:
  - First-Come, First-Served (FCFS)
  - Shortest Seek Time First (SSTF)
  - SCAN/Elevator
  - Circular SCAN (C-SCAN)
  - LOOK and C-LOOK
- Journaling
- RAID Levels
- Access Control Lists (ACL)

### 8. Input/Output Management

- Device Drivers
- Device Controllers
- Interrupts
- DMA (Direct Memory Access)
- Polling
- Spooling
- Disk Structure
- Disk Scheduling Algorithms (see File Systems)

### 9. ~Security and Protection~

- Authentication: In security and protection, "authentication" refers to the process of verifying the identity of a user, device, or system to ensure that only authorized entities can access sensitive information or resources, typically by requiring them to provide credentials like a username and password, or biometric data like a fingerprint, to prove their identity before granting access.
- Authorization: Authorization is a process by which a server determines if the client has permission to use a resource or access a file. Authorization is usually coupled with authentication so that the server has some concept of who the client is that is requesting access.
- Encryption: In security and protection, encryption is a process that converts readable data into a scrambled, unreadable format, called ciphertext, which can only be accessed by authorized parties with the correct decryption key, effectively protecting sensitive information from unauthorized access by scrambling it so only those with the key can decipher it and view the original data; it's a crucial method for safeguarding data privacy and integrity across various digital systems. 
- Access Control Mechanisms: Access Control Mechanisms refer to the techniques and processes used to control and manage access to resources within a system. They play a crucial role in ensuring the security and integrity of sensitive data and information.Access Control Mechanisms determine who can access what resources, under what conditions, and with what level of privileges. They are designed to prevent unauthorized access, protect against data breaches, and enforce security policies.
- Discretionary Access Control (DAC): In computer security, discretionary access control (DAC) is a type of access control defined by the Trusted Computer System Evaluation Criteria (TCSEC) as a means of restricting access to objects based on the identity of subjects and/or groups to which they belong. The controls are discretionary in the sense that a subject with a certain access permission is capable of passing that permission (perhaps indirectly) on to any other subject (unless restrained by mandatory access control).
- Mandatory Access Control (MAC): Mandatory Access Control (MAC) is a security model where access to system resources is strictly controlled by a central authority, meaning users cannot decide who can access their data, and access is determined based on predefined security labels assigned to both the user and the data, ensuring that only authorized individuals with the appropriate clearance level can access sensitive information; it's often used in highly regulated environments like government agencies where data confidentiality is critical.
- Role-Based Access Control (RBAC): Role-based access control (RBAC), also known as role-based security, is a mechanism that restricts system access. It involves setting permissions and privileges to enable access to authorized users. Most large organizations use role-based access control to provide their employees with varying levels of access based on their roles and responsibilities. This protects sensitive data and ensures employees can only access information and perform actions they need to do their jobs. 
- Privilege Levels: In security and protection, "privilege levels" refer to a system of tiered access control, where different users or applications are assigned specific levels of permission to access system resources, with higher levels granting greater control and access to sensitive information, while lower levels provide limited functionality, essentially defining who can do what on a system based on their assigned privilege level; often used to implement the "least privilege" principle where users only get the minimum access required for their job function.
- Security Threats:
  - Malware (Virus, Worm, Trojan): Malware refers to any malicious software designed to harm a computer system, and "virus," "worm," and "Trojan" are all types of malware, with key differences in how they spread and operate.
  - Ransomware: Ransomware is a type of malware that prevents or limits users from accessing their system, either by locking the system's screen or by locking the users' files until a ransom is paid. More modern ransomware families, collectively categorized as cryptoransomware, encrypt certain file types on infected systems and force users to pay the ransom through certain online payment methods to get a decryption key.
  - Rootkits: A rootkit is software used by cybercriminals to gain control over a target computer or network. Rootkits can sometimes appear as a single piece of software but are often made up of a collection of tools that allow hackers administrator-level control over the target device.
  - Phishing
- System Threats:
  - Buffer Overflow
  - Denial-of-Service (DoS)
- Protection Mechanisms:
  - Firewalls
  - Intrusion Detection Systems (IDS)

### 10. Advanced Topics and Algorithms (optional)

- Virtualization
- Hypervisors
- Containerization
- Distributed Systems
- Distributed File Systems
- Remote Procedure Call (RPC)
- Distributed Synchronization
- Cloud Computing
- Real-Time Systems
- Hard vs. Soft Real-Time Systems
- Algorithms:
  - Peterson’s Algorithm
  - Lamport’s Bakery Algorithm
  - Readers-Writers Variations
  - Ricart–Agrawala Algorithm (Distributed Mutual Exclusion)
  - Bully Election Algorithm
  - Ring Election Algorithm

### 11. Networking Concepts (optional)

- Network Protocols (TCP/IP)
- Socket Programming
- Network File System (NFS)
- Remote Memory Access
- Packet Scheduling
- Fair Queuing
- Weighted Fair Queuing

### 12. Miscellaneous

- System Performance
  - Benchmarking
  - Throughput
  - Latency
- System Calls (e.g., fork, exec, wait, read, write)
- Kernel Types:
  - Monolithic Kernel
  - Microkernel
  - Hybrid Kernel
  - Exokernel
- Virtual Machines (VMs)
- Resource Allocation
- Debugging Tools (strace, gdb)
- Synchronization Hardware (Test-and-Set, Compare-and-Swap)

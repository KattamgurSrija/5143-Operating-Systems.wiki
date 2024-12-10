## Operating Systems Terms

### 1. Operating System Basics

- **Kernel**: A kernel is a computer program at the core of a computer operating system that generally has complete control over everything in the system. The kernel is also responsible for preventing and mitigating conflicts between different processes. It is the portion of the operating system code that is always resident in memory and facilitates interactions between hardware and software components.![](https://www.google.com/imgres?q=kernel%20in%20operating%20system&imgurl=https%3A%2F%2Fmedia.geeksforgeeks.org%2Fwp-content%2Fuploads%2F20240913102402%2FScreenshot-2024-09-13-102323.png&imgrefurl=https%3A%2F%2Fwww.geeksforgeeks.org%2Fdifference-between-operating-system-and-kernel%2F&docid=Jjip8BBzBtuYYM&tbnid=-FO2RA5gcSAwVM&vet=12ahUKEwjYwc_rhpyKAxWB3MkDHZcCC8UQM3oECGQQAA..i&w=680&h=457&hcb=2&ved=2ahUKEwjYwc_rhpyKAxWB3MkDHZcCC8UQM3oECGQQAA)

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


- Process Control Block (PCB):![](data:image/png;base64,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)
- Context Switch
- **Multitasking**
- **Multiprocessing**
- **Multithreading**
- Process Synchronization
- Inter-Process Communication (IPC)
  - Pipes
  - Message Queues
  - Shared Memory
  - Sockets

### 3. Process Scheduling

- CPU Scheduling
- Preemptive vs. Non-Preemptive Scheduling
- Scheduling Algorithms:
- First-Come, First-Served (FCFS)
  - Shortest Job Next (SJN)
  - Priority Scheduling
  - Round Robin (RR)
  - Shortest Remaining Time (SRT)
  - Multi-Level Queue Scheduling
  - Multi-Level Feedback Queue Scheduling
  - Completely Fair Scheduler (CFS)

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

- Authentication
- Authorization
- Encryption
- Access Control Mechanisms
- Discretionary Access Control (DAC)
- Mandatory Access Control (MAC)
- Role-Based Access Control (RBAC)
- Privilege Levels
- Security Threats:
  - Malware (Virus, Worm, Trojan)
  - Ransomware
  - Rootkits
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

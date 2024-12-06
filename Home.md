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


- Process Control Block (PCB):![](https://www.google.com/imgres?q=what%20is%20Process%20States%20(New%2C%20Ready%2C%20Running%2C%20Waiting%2C%20Terminated)&imgurl=https%3A%2F%2Fscaler.com%2Ftopics%2Fimages%2Fterminate-process-state.webp&imgrefurl=https%3A%2F%2Fwww.scaler.com%2Ftopics%2Foperating-system%2Fprocess-state-in-os%2F&docid=ZxYLzQX7SWMhQM&tbnid=r1RI0Cno36gQxM&vet=12ahUKEwjklN3vopKKAxXMGtAFHXvlLJkQM3oECHIQAA..i&w=1701&h=1003&hcb=2&ved=2ahUKEwjklN3vopKKAxXMGtAFHXvlLJkQM3oECHIQAA)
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

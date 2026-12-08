# BCS303 - Dec 2023/Jan 2024 Exam (Set B)
## Module 2: Process Management, Threads, CPU Scheduling

> Theory questions answered here. The FCFS and SJF numerical Q.5 c is in
> `../part_B/Scheduling-Numericals.md`.

---

## Q.3 a) Define process, explain states of a process with diagram. [8]

### Definition
A process is a program in execution, with its own program counter, registers, stack and Process Control Block. It passes through several states between creation and completion.

### Points
1. A program on disk is passive, while a process is active because the CPU is executing its instructions.
2. The OS creates a PCB for every process and records its present state there.
3. **New**: the process is being created.
4. **Ready**: the process is in main memory and can run, waiting only for the CPU.
5. **Running**: the instructions are being executed on the CPU.
6. **Waiting**: the process is blocked on an event such as I/O completion or a signal.
7. **Terminated**: the process has finished and its resources are being released.
8. The transitions are admitted, dispatch, interrupt, I/O or event wait, I/O or event completion and exit.
9. Waiting to running is not possible, and ready to waiting is not possible either.
10. When a process is swapped out of memory, two more states appear, ready suspended and blocked suspended.

### Diagram
```
 ┌─────┐ admitted ┌───────┐ dispatch ┌─────────┐  exit  ┌────────────┐
 │ new │─────────>│ ready │─────────>│ running │───────>│ terminated │
 └─────┘          └───────┘          └─────────┘        └────────────┘
                    ^   ^                │   │
        I/O complete│   └── interrupt ───┘   │ I/O wait
                    │                        v
                    └────────────────────  ┌─────────┐
                                           │ waiting │
                                           └─────────┘
```

*In short:* new, ready, running, waiting and terminated, joined by six legal transitions.

---

## Q.3 b) Describe shared memory and message passing system of IPC. [7]

### Definition
Inter-process communication allows cooperating processes to exchange data. It is done either through a shared memory region or through messages passed by the kernel.

### Points
1. Cooperating processes need both data exchange and synchronization.
2. In **shared memory**, the OS creates a region and maps it into both address spaces.
3. After the mapping, the processes use ordinary load and store instructions, so the transfer runs at memory speed.
4. The kernel is involved only at setup, so shared memory is the fastest IPC method.
5. The programmer must add semaphores or locks, because both processes can write the region at the same time.
6. In **message passing**, processes use `send(message)` and `receive(message)` and the kernel carries the data.
7. The kernel copies each message, so it is slower than shared memory.
8. No shared address space is needed, so message passing works between processes on different machines.
9. A message passing link can be direct (naming the process) or indirect (through a mailbox).
10. Message passing also removes the need for manual locking, because the kernel controls the queue.

### Diagram
```
   SHARED MEMORY                     MESSAGE PASSING
 ┌──────┐    ┌──────┐             ┌──────┐  send   ┌────────┐
 │  P1  │    │  P2  │             │  P1  │────────>│ kernel │
 └──┬───┘    └──┬───┘             └──────┘         │ queue  │
    └─────┬─────┘                                 └───┬────┘
   ┌──────┴────────┐                        receive <─┘
   │ shared region │                                 ┌──────┐
   └───────────────┘                                 │  P2  │
                                                     └──────┘
```

*In short:* shared memory is a common region that is fast but needs locking, message passing is kernel carried data that is slower but safer and works across machines.

---

## Q.4 a) Discuss benefits of Thread, single and multithread process. [8]

### Definition
A thread is a single flow of control inside a process. A single threaded process has one such flow, while a multithreaded process has several that share the same code, data and open files.

### Points
1. A thread is the smallest unit the scheduler runs, and it is called a lightweight process.
2. Each thread has its own program counter, registers and stack, but shares the heap and global data.
3. **Responsiveness**: in a multithreaded program one thread can keep the interface alive while another does a long job.
4. **Resource sharing**: threads share memory by default, so they exchange data without shared memory setup or messages.
5. **Economy**: creating a thread is far cheaper than creating a process, and switching between threads is faster.
6. **Scalability**: on a multiprocessor machine, threads of one process can run in parallel on different CPUs.
7. In a **single threaded process**, if the only thread blocks on I/O, the whole process is idle.
8. In a **multithreaded process**, a blocking thread does not stop the others, so the process keeps making progress.
9. A multithreaded process uses less memory than several processes doing the same work, because the code and data are shared once.
10. The cost of multithreading is that shared data must be protected, so one careless thread can corrupt data used by another.

### Diagram
```
 SINGLE THREADED                 MULTI THREADED
 ┌───────────────┐               ┌───────────────────────────┐
 │ code data     │               │ code data files (shared)  │
 │ files         │               │ PC1 stack1  PC2 stack2    │
 │ PC  stack     │               │ PC3 stack3                │
 └───────────────┘               └───────────────────────────┘
```

*In short:* threads give responsiveness, sharing, economy and scalability, and a multithreaded process keeps working when one thread blocks.

---

## Q.4 b) Analyze Thread Models and Thread Libraries. [7]

### Definition
A thread model decides how user threads map to kernel threads. A thread library is the set of functions a programmer uses to create and control threads.

### Points
1. **Many-to-one** maps many user threads to one kernel thread, which is fast because everything happens in user space.
2. Many-to-one cannot use multiple CPUs, and one blocking call stops all threads.
3. **One-to-one** maps each user thread to one kernel thread, giving real parallelism and independent blocking.
4. One-to-one is costly because every user thread needs a kernel thread.
5. **Many-to-many** multiplexes many user threads onto fewer kernel threads, which is flexible but complex to build.
6. A **thread library** provides create, exit, join, yield and attribute calls.
7. The two main libraries are POSIX Pthreads and Java threads.
8. **Pthreads** is a specification, not an implementation, so the same calls work on Unix and Windows with different libraries behind them.
9. **Java threads** are created by extending `Thread` or implementing `Runnable`, and the JVM maps them to OS threads.
10. **Win32 threads** are kernel level threads provided by Windows, and they are used through the Windows API.

### Diagram
```
   MANY-TO-ONE        ONE-TO-ONE         MANY-TO-MANY
   T1 T2 T3           T1  T2  T3         T1 T2 T3 T4 T5
      │  │  │          │   │   │          \  |  |  /  /
      └──┴──┘          │   │   │           \ |  | /  /
         │             │   │   │            K1  K2  K3
        K1            K1  K2  K3
```

### Comparison
| Library | Type | Note |
|---|---|---|
| Pthreads | Specification | Portable, used on Unix and Windows |
| Java threads | Language level | JVM maps them to OS threads |
| Win32 threads | Kernel level | Windows only |

*In short:* the model decides parallelism, and the library decides which calls the programmer writes.

---

## Q.4 c) Write short notes on Threading issues. [5]

### Definition
Threading issues are the problems that appear because several threads share one process, so ordinary process level assumptions no longer hold.

### Points
1. **fork() and exec()**: a `fork()` may duplicate only the calling thread or all threads, and the program must know which. `exec()` replaces the whole process, so all other threads disappear.
2. **Signal handling**: a signal may be delivered to any thread, so the program must decide whether one thread, all threads or a specific thread handles it.
3. **Thread cancellation**: asynchronous cancellation stops a thread immediately and may leave shared data inconsistent, while deferred cancellation stops it only at a safe point.
4. **Thread local storage**: each thread sometimes needs its own copy of a variable even though the data segment is shared.
5. **Scheduler activations**: in many-to-many systems the kernel tells the library how many threads it may run, so the library can adjust without blocking the process.
6. **Data sharing bugs**: because the heap is shared, a missing lock causes races that are hard to reproduce and hard to debug.

### Diagram
```
 ┌────────────────────────────────────┐
 │ shared: code, data, files          │
 │ ┌──────┐ ┌──────┐ ┌──────┐         │
 │ │ T1   │ │ T2   │ │ T3   │ each    │
 │ │stack │ │stack │ │stack │ own     │
 │ └──────┘ └──────┘ └──────┘ stack   │
 └────────────────────────────────────┘
   fork, exec, signals, cancel, TLS
```

*In short:* the issues all come from sharing one address space among many flows of control.

---

## Q.5 a) What are scheduling criteria, explain CPU/I/O burst cycle. [8]

### Definition
Scheduling criteria are the measures used to judge a CPU scheduling algorithm. The CPU/I/O burst cycle is the pattern in which a process alternates between using the CPU and waiting for I/O.

### Points
1. **CPU utilization**: keep the CPU as busy as possible, ideally close to 100 percent.
2. **Throughput**: the number of processes completed per unit time, which should be high.
3. **Turnaround time**: the total time from submission to completion, which should be low.
4. **Waiting time**: the total time spent waiting in the ready queue, which should be low.
5. **Response time**: the time from submission to the first response, which matters most in interactive systems.
6. These criteria often conflict, so an algorithm optimizes one at the cost of another, and the choice depends on the system.
7. A process does not use the CPU continuously. It executes for a while (a **CPU burst**) and then waits for I/O (an **I/O burst**).
8. The pattern repeats until the process finishes, and the shape of the cycle differs from program to program.
9. **CPU bound** processes have long CPU bursts and few I/O waits, for example a calculation program.
10. **I/O bound** processes have many short CPU bursts and frequent I/O waits, for example a program reading a file.
11. A good scheduler keeps a mix of both, so the CPU is busy while I/O devices are also busy.

### Diagram (CPU/I/O burst cycle)
```
 load   ┌──────┐  wait  ┌──────┐  wait  ┌──────┐  wait  ┌──────┐
 store  │ CPU  │───────>│ I/O  │───────>│ CPU  │───────>│ I/O  │──> end
        │burst │        │burst │        │burst │        │burst │
        └──────┘        └──────┘        └──────┘        └──────┘
```

### Comparison
| Type | CPU bursts | I/O waits | Example |
|---|---|---|---|
| CPU bound | Long | Few | Matrix multiplication |
| I/O bound | Short | Many | File copy, keyboard input |

*In short:* the criteria measure how well the CPU is used and how long processes wait, and the burst cycle explains why a mix of CPU bound and I/O bound jobs is needed.

---

## Q.5 b) Discuss with example, the FCFS and RR scheduling algorithm. [7]

### Definition
FCFS runs processes in arrival order and never preempts. Round Robin runs processes in arrival order but gives each one a fixed time slice, then moves it to the back of the queue.

### Points
1. **FCFS** is the simplest algorithm: the process that arrives first gets the CPU first, and it runs to completion.
2. FCFS is non-preemptive, so a long process makes every later process wait.
3. This is the **convoy effect**: short processes queue behind one long process.
4. FCFS is easy to implement with a simple FIFO queue, and it has no starvation because every process eventually runs.
5. **Round Robin** is designed for time sharing. Each process gets a quantum q, and when the quantum expires the process is preempted and put at the tail.
6. If a process finishes before the quantum ends, it releases the CPU early.
7. Choosing q matters: a very large q makes RR behave like FCFS, and a very small q causes too many context switches.
8. **Example for FCFS**: three processes arrive at time 0 with bursts 24, 3 and 3. The waiting times are 0, 24 and 27, so the average is 17 ms, which shows the convoy effect.
9. **Example for RR with q = 4**: the same three processes run as P1 (0 to 4), P2 (4 to 7), P3 (7 to 10), then P1 continues from 10 to 30. The waiting times are 6, 4 and 7, so the average is 5.67 ms.
10. RR gives better response time than FCFS, but it has more context switches and slightly more overhead.

### Diagram (FCFS example)
```
| P1 (24) | P2 (3) | P3 (3) |
0         24       27       30
```

### Diagram (RR q = 4, same processes)
```
| P1 | P2 | P3 | P1        |
0    4    7    10          30
```

*In short:* FCFS is simple but suffers from the convoy effect, while RR adds a time quantum to give every process a fair share.

---

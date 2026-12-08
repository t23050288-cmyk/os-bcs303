# BCS303 - June/July 2024 Supplementary Exam
## Module 2: Process Management, Threads, CPU Scheduling

> This file contains only the Module 2 questions of this paper that belong to topic groups 2.1 to 2.7 (Part A). The scheduling numericals of this paper are answered in the part_B file.

---

## Q.3 a) Explain the process states with a neat figure. [6]

### Definition
A process is a program in execution. As it runs it passes through five states: new, ready, running, waiting and terminated. The state tells what the process is doing at that moment.

### Points
1. **New**: the process is being created. The OS builds its PCB and gives it an entry in the process table.
2. **Ready**: the process is in main memory and can run, but it is waiting only for the CPU.
3. **Running**: the instructions of the process are being executed on the CPU. On a single CPU only one process can be in this state at a time.
4. **Waiting**: the process is waiting for an event such as I/O completion or a signal. It cannot use the CPU even if the CPU is free.
5. **Terminated**: the process has finished and the OS is releasing its memory, files and PCB.
6. The allowed moves are: new to ready (admitted), ready to running (dispatch), running to ready (interrupt), running to waiting (I/O wait), waiting to ready (I/O completion), running to terminated (exit).
7. A process can never move directly from waiting to running, and never from ready to waiting. It must go through ready.
8. Real life analogy: a patient in a hospital. New = admitted at the desk, ready = waiting in the queue, running = inside the doctor room, waiting = sent for a blood test, terminated = discharged.

### Diagram (process state transition diagram)
```
   ┌─────┐  admitted  ┌───────┐   dispatch   ┌─────────┐    exit    ┌────────────┐
   │ new │───────────>│ ready │─────────────>│ running │───────────>│ terminated │
   └─────┘            └───────┘              └─────────┘            └────────────┘
                         ^  ^                    │  │
                         │  │                    │  │ interrupt (time quantum over)
                         │  │                    │  └──────────────┐
                         │  │                    │ I/O or event wait
                         │  │                    v                 │
                         │  │              ┌─────────┐             │
                         │  │              │ waiting │             │
                         │  │              └─────────┘             │
                         │  └────────────────────┘                 │
                         │     I/O or event completion            │
                         └────────────────────────────────────────┘
```

### Table (state changes)
| From | To | Cause |
|---|---|---|
| new | ready | admitted by the long term scheduler |
| ready | running | dispatch by the short term scheduler |
| running | ready | interrupt, time quantum over |
| running | waiting | I/O request or wait for an event |
| waiting | ready | I/O completed, event happened |
| running | terminated | process calls exit |

*In short:* Five states and six fixed transitions, with only one process running on a single CPU at a time.

---

## Q.3 b) Differentiate between the different types of multithreading models. [6]

### Definition
A multithreading model decides how user level threads are mapped onto kernel level threads. The four models are many to one, one to one, many to many and two level.

### Points
1. **Many to one** maps many user threads to one kernel thread. It is fast, but one blocking call blocks the whole process and there is no parallelism.
2. **One to one** maps each user thread to one kernel thread. It gives true parallelism, but each thread costs a kernel thread, so the number of threads is limited.
3. **Many to many** maps m user threads to n kernel threads (n less than or equal to m). It gives parallelism with many threads, but it is complex because the library and kernel must cooperate.
4. **Two level** is many to many plus the option of binding a user thread to a kernel thread, so important threads get their own kernel thread.
5. Parallelism on a multicore CPU is available in one to one, many to many and two level, but not in many to one.
6. Blocking system calls stop the whole process only in many to one. In the other three models only one thread is affected.
7. Examples: many to one in green threads and GNU Pth, one to one in Linux and Windows, many to many in Solaris before version 9, two level in IRIX, HP-UX and Solaris 8.

### Diagram (the four models)
```
  MANY TO ONE                    ONE TO ONE
  user   T1  T2  T3              user   T1  T2  T3
          \  |  /                       |   |   |
           \ | /                        v   v   v
  kernel     K1                  kernel K1  K2  K3

  MANY TO MANY                   TWO LEVEL
  user   T1 T2 T3 T4 T5          user   T1 T2 T3 T4 T5
          \ | | | /                     \ | |  |  |
           \| | |/                       \| |  |  |  (T5 bound)
  kernel  K1  K2  K3             kernel  K1 K2  K3 K4
```

### Comparison table
| Point | Many to one | One to one | Many to many | Two level |
|---|---|---|---|---|
| Mapping | m to 1 | 1 to 1 | m to n | m to n plus bound threads |
| Parallel on multicore | No | Yes | Yes | Yes |
| Blocking call | Blocks whole process | Blocks one thread | Blocks one kernel thread | Blocks one kernel thread |
| Creation cost | Very low | High | Low for user threads | Low for user threads |
| Complexity | Simple | Simple | Complex | Most complex |
| Example | Green threads | Linux, Windows | Solaris before 9 | IRIX, Solaris 8 |

*In short:* Many to one is fast but not parallel, one to one is parallel but costly, many to many and two level balance both.

---

## Q.4 a) Define thread. List and explain the benefits of multithreaded programming. [6]

### Definition
A thread is the basic unit of CPU utilization inside a process. It has its own thread ID, program counter, register set and stack, and it shares the code section, data section and OS resources with the other threads of the same process.

### Points (benefits)
1. **Responsiveness**: the program stays active even when one thread is blocked. In a browser one thread downloads a file while another still answers clicks and scrolls. A single threaded program would freeze.
2. **Resource sharing**: threads share the memory and files of their process by default, so no shared memory setup or message passing is needed. They work on the same data directly.
3. **Economy**: creating a thread and switching between threads is much cheaper than doing the same with processes, because no new address space, page tables or file tables are needed. On Solaris process creation is about 30 times slower than thread creation and process switching about 5 times slower.
4. **Scalability**: on a multicore or multiprocessor machine, threads of one process run in parallel on different cores, so the program uses the extra hardware automatically.
5. **Simpler design**: one thread per activity is easier to write and read than one large loop with event handling. A server can use one simple blocking thread per client.
6. **CPU and I/O overlap**: while one thread waits for I/O, another thread of the same process uses the CPU, so the process never sits idle.
7. **Cheap communication**: threads talk through shared variables, so the kernel is not in the path of every exchange.
8. Real life analogy: one kitchen with several cooks. They share the stove and ingredients, each cook has his own hands and recipe step, and dinner is ready much faster than with one cook.

### Diagram (multithreaded process)
```
  ┌─────────────────────────────────────────────────┐
  │                  PROCESS                        │
  │  ┌──────────┐ ┌──────────┐ ┌──────────┐         │
  │  │ thread 1 │ │ thread 2 │ │ thread 3 │         │
  │  │ PC, regs │ │ PC, regs │ │ PC, regs │         │
  │  │ stack    │ │ stack    │ │ stack    │         │
  │  └────┬─────┘ └────┬─────┘ └────┬─────┘         │
  │       └────────────┼────────────┘               │
  │                    v                            │
  │   shared: code, data, heap, open files          │
  └─────────────────────────────────────────────────┘
```

### Example
A word processor runs three threads: one reads the keyboard, one runs spell check, one saves the file every few minutes. Typing never stops while spell check runs. In a single threaded version the user feels a pause at every autosave.

*In short:* The four benefits are responsiveness, resource sharing, economy and scalability, with simpler design and cheap communication as extras.

---

## Q.4 b) Differentiate between shared memory and message passing methods for interprocess communication. [6]

### Definition
Shared memory gives two or more processes a common region of memory that they read and write directly. Message passing lets processes exchange messages through the kernel using `send()` and `receive()`.

### Points
1. In shared memory the OS creates a segment (`shmget`, `shmat`, or `mmap`) and attaches it to both processes. After that all exchange is plain memory access, with no system calls.
2. Because there are no system calls and no copying through the kernel, shared memory is the **fastest** method for large data.
3. The kernel is involved only at setup and removal, so the CPU overhead is small.
4. The processes must synchronize themselves with semaphores or mutexes, otherwise a race condition can corrupt the data.
5. Shared memory works only between processes on the **same machine**, because it is physical memory.
6. In message passing the kernel keeps a queue or mailbox. The sender copies the message in and the receiver copies it out, so every message is copied twice, which costs time.
7. The kernel keeps the messages in order, so the programmer does not have to synchronize the data. Buffering decides how many messages may be in transit (zero, bounded or unbounded capacity).
8. Message passing works across a **network**, so it is used in client server systems, sockets and microkernels.

### Diagram
```
  SHARED MEMORY                        MESSAGE PASSING
  ┌────┐        ┌────┐                 ┌────┐        ┌────┐
  │ P1 │        │ P2 │                 │ P1 │        │ P2 │
  └─┬──┘        └─┬──┘                 └─┬──┘        └─┬──┘
    v             v                      │ send(m)      ^ receive(m)
  ┌────────────────────┐                 v              │
  │ shared memory area │            ┌───────────────────────┐
  └────────────────────┘            │ kernel mailbox [m1][m2]│
                                    └───────────────────────┘
```

### Comparison table
| Point | Shared memory | Message passing |
|---|---|---|
| Data path | Direct memory access by both processes | Copied through the kernel |
| Speed | Fast | Slower |
| System calls | Only at setup | On every send and receive |
| Synchronization | Programmer must do it | Kernel keeps the order |
| Data size | Large | Small to medium |
| Machines | Same machine only | Same or different machines |
| Ease of use | Harder, races possible | Easier, clean API |
| Example | Producer consumer buffer | Client server request, sockets |

*In short:* Shared memory is fast but needs manual locking and is local, message passing is slower but safe and works over a network.

---

> Q.4 c) of this paper is a scheduling numerical (FCFS, Priority, RR q=1). It is answered in the part_B file, with the standard textbook table because the scanned table was partly unreadable.

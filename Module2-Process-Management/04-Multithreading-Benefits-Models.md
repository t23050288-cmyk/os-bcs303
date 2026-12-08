# 04. Multithreading: Thread Concept, Benefits, Single vs Multi Threaded, Models

Covers syllabus groups 2.5 (thread concept, single and multi threaded process, benefits, process vs thread, user level vs kernel level threads) and 2.6 (multithreading models: many to one, one to one, many to many, two level).

---

## 2.5.1 Thread Concept

### Definition
A thread is the basic unit of CPU utilization inside a process. It consists of a thread ID, a program counter, a register set and a stack. All threads of one process share the code section, the data section and the OS resources of that process.

### Points
1. A traditional (heavyweight) process has one thread of control. A modern process can have many threads, and each thread executes its own sequence of instructions.
2. Every thread has its **own** thread ID, program counter, register set and stack, because each thread may be at a different place in the code with different local variables.
3. All threads of a process **share** the code section, the data section (global variables), the heap, open files, signals and other resources of the process.
4. Because the address space is shared, threads can communicate directly through global variables, so no IPC is needed between them.
5. A thread is also called a **lightweight process** (LWP), because creating and switching a thread is much cheaper than creating and switching a process.
6. On a multiprocessor or multicore machine, several threads of the same process can run **truly in parallel**, each on its own CPU core.
7. Threads are used in web servers (one thread per request), in word processors (one thread for typing, one for spell check, one for autosave), and in games (one thread for graphics, one for physics).
8. Real life analogy: a process is a house and threads are the people living in it. They share the kitchen and the TV (code and data) but each person has his own room and his own daily routine (stack and program counter).

### Diagram (single threaded and multithreaded process)
```
   SINGLE THREADED PROCESS                MULTITHREADED PROCESS
   ┌───────────────────────┐              ┌───────────────────────────────────┐
   │ code    data   files  │              │ code    data    files             │
   ├───────────────────────┤              ├───────┬───────┬───────┬───────────┤
   │ registers             │              │regs   │regs   │regs   │regs       │
   │ stack                 │              │stack  │stack  │stack  │stack      │
   │                       │              │ T1    │ T2    │ T3    │ T4        │
   │      one thread       │              └───────┴───────┴───────┴───────────┘
   └───────────────────────┘                 four threads share code, data, files
```

### Diagram (threads inside a process)
```
  ┌─────────────────────────────────────────────────┐
  │                  PROCESS                        │
  │  ┌──────────┐ ┌──────────┐ ┌──────────┐         │
  │  │ thread 1 │ │ thread 2 │ │ thread 3 │  ...    │
  │  │ PC, regs │ │ PC, regs │ │ PC, regs │         │
  │  │ stack    │ │ stack    │ │ stack    │         │
  │  └────┬─────┘ └────┬─────┘ └────┬─────┘         │
  │       └────────────┼────────────┘               │
  │                    v                            │
  │   shared: code section, data section, heap,     │
  │           open files, signals, resources        │
  └─────────────────────────────────────────────────┘
```

*In short:* A thread is a lightweight unit of execution with its own PC, registers and stack, sharing code and data with other threads of the same process.

---

## 2.5.2 Benefits of Multithreaded Programming

### Definition
Multithreading is the ability of a process to have more than one thread of execution at the same time. It gives four main benefits: responsiveness, resource sharing, economy and scalability.

### Points
1. **Responsiveness**: the program stays interactive even when part of it is blocked. In a web browser, one thread downloads a file while another thread still scrolls the page and responds to clicks. A single threaded program would freeze during the download.
2. **Resource sharing**: threads share the memory and resources of their process by default, so no shared memory segments or message passing are needed. Several threads of the same task can work on the same data directly.
3. **Economy**: creating a thread and switching between threads is much cheaper than creating a process and switching between processes, because no new address space, page tables or file tables are needed. On Solaris, process creation is about 30 times slower than thread creation, and process switching is about 5 times slower than thread switching.
4. **Scalability**: on a multiprocessor or multicore system, threads of one process can run in parallel on different cores, so the program uses the extra hardware automatically. A single threaded process uses only one core.
5. **Simpler program structure**: one thread per activity is easier to write than one big loop with event handling. A server can write a simple blocking thread per client instead of a complex state machine.
6. **Better CPU and I/O overlap**: while one thread waits for I/O, another thread of the same process can use the CPU, so the process as a whole never sits idle.
7. **Cheaper communication**: threads exchange data through shared variables, so the kernel is not involved in every exchange.
8. Real life analogy: one kitchen with several cooks. They share the stove and the ingredients (resources), each cook has his own hands and recipe step (stack and PC), and work gets done faster than one cook doing everything one after another.

### Example
A word processor has three threads: one reads the keyboard and shows typed characters, one runs spell checking in the background, and one saves the file automatically every few minutes. Because of multithreading the typing never stops while the spell check runs. In a single threaded version the user would feel a pause at every autosave.

*In short:* Responsiveness, resource sharing, economy and scalability are the four standard benefits of multithreading.

---

## 2.5.3 Process vs Thread

### Definition
A process is a program in execution with its own address space. A thread is a single flow of control inside a process, sharing that address space with other threads of the same process.

### Points
1. A process has its own address space (code, data, heap, stack). Threads of one process share code, data and heap, and each thread keeps its own stack.
2. Processes are heavyweight: creation involves a new PCB, new page tables and new file tables. Threads are lightweight: only a thread ID, PC, registers and stack are created.
3. Process to process communication needs IPC (shared memory or message passing). Thread to thread communication is direct through shared global variables.
4. A context switch between processes is expensive because the memory map and TLB must change. A context switch between threads of the same process is cheap because the address space stays the same.
5. Processes are protected from each other, so a crash in one process does not kill another. Threads of one process are not protected from each other, so a bad write in one thread can corrupt the whole process.
6. Process creation and switching take more time than thread creation and switching.
7. On a multicore CPU, threads of one process can run in parallel just like separate processes, but they cooperate more easily.

### Diagram (process and threads compared)
```
  PROCESS A                    PROCESS B
  ┌────────────────────┐       ┌────────────────────┐
  │ code, data, files  │       │ code, data, files  │   <- separate address spaces
  │ ┌──────┐ ┌──────┐  │       │ ┌──────┐           │
  │ │ T1   │ │ T2   │  │       │ │ T1   │           │
  │ └──────┘ └──────┘  │       │ └──────┘           │
  └────────────────────┘       └────────────────────┘
        IPC needed between processes (shared memory or messages)
        threads inside one process share memory directly
```

### Comparison table (process vs thread)
| Point | Process | Thread |
|---|---|---|
| Definition | Program in execution | Flow of control inside a process |
| Address space | Own and separate | Shared with other threads of the process |
| Weight | Heavyweight | Lightweight |
| Creation time | More (new PCB, page tables, files) | Less (only PC, registers, stack) |
| Context switch | Expensive (change memory map) | Cheap (same address space) |
| Communication | Needs IPC | Direct through shared variables |
| Protection | Strong, isolated | None between threads of one process |
| Crash effect | Other processes survive | Whole process may die |
| Resources held | Own files, memory, devices | Shares process resources |
| Parallelism | Yes on multicore | Yes on multicore |

*In short:* A process owns its memory, a thread shares it, so threads are cheaper but less protected.

---

## 2.5.4 User Level Threads vs Kernel Level Threads

### Definition
User level threads are managed entirely by a thread library in user space, and the kernel does not know about them. Kernel level threads are created and managed by the operating system kernel, and the kernel schedules them directly.

### Points
1. In **user level threads**, the library (such as a pure user space pthreads implementation) does creation, scheduling and switching with ordinary function calls. The kernel sees only one process with one thread.
2. Because no system call or mode switch is needed, user level thread creation and switching are very fast.
3. A big drawback: if one user level thread makes a **blocking system call**, the kernel blocks the whole process, so all threads of that process stop.
4. A second drawback: the kernel cannot run two user level threads of one process on two CPUs at the same time, because it schedules only the process.
5. In **kernel level threads**, the kernel has a separate thread object for every thread, so it can schedule them individually on different CPUs.
6. If one kernel thread blocks, the kernel can run another thread of the same process, so blocking is handled well.
7. Kernel thread operations need system calls, so creation and switching cost more than user level threads.
8. Real life analogy: user level threads are like students in one group who manage their own turns to use one lab computer (fast, but if the group is called away, everybody leaves). Kernel level threads are like each student having his own token from the lab in charge (slower, but the in charge can send each student to a different computer).
9. Modern systems mix both: user level threads are mapped onto some kernel threads by a multithreading model, which is the topic of section 2.6.

### Diagram (user level and kernel level threads)
```
  USER LEVEL THREADS                 KERNEL LEVEL THREADS
  ┌───────────────────────┐          ┌───────────────────────┐
  │  user space           │          │  user space           │
  │  ┌────┐ ┌────┐ ┌────┐ │          │  ┌────┐ ┌────┐ ┌────┐ │
  │  │ T1 │ │ T2 │ │ T3 │ │          │  │ T1 │ │ T2 │ │ T3 │ │
  │  └─┬──┘ └─┬──┘ └─┬──┘ │          │  └─┬──┘ └─┬──┘ └─┬──┘ │
  │    └──────┼──────┘    │          └────┼──────┼──────┼────┘
  │      thread library   │               │      │      │  system calls
  ├───────────────────────┤          ┌────▼──────▼──────▼────┐
  │  kernel sees ONE      │          │  kernel threads       │
  │  thread (the process) │          │  KT1     KT2    KT3   │
  └───────────────────────┘          └───────────────────────┘
                                     kernel schedules each thread
```

### Comparison table (user level vs kernel level threads)
| Point | User level threads | Kernel level threads |
|---|---|---|
| Managed by | Thread library in user space | Operating system kernel |
| Kernel awareness | Kernel does not know them | Kernel knows and schedules each |
| Creation and switch | Very fast, no system call | Slower, needs system call |
| Blocking call | Blocks the whole process | Only that thread blocks |
| Multiprocessor use | Cannot run in parallel | Can run on different CPUs |
| Scheduling | Done by the library | Done by the kernel scheduler |
| Portability | Portable across OSes | Depends on the OS |
| Example | Green threads, early Java threads | Windows threads, Linux clone threads |

*In short:* User level threads are fast but invisible to the kernel, kernel level threads are visible and parallel but costlier.

---

## 2.6.1 Multithreading Models

### Definition
A multithreading model defines how user level threads are mapped onto kernel level threads. The four models are many to one, one to one, many to many and two level.

### Points (many to one)
1. Many user level threads are mapped to **one** kernel thread. The thread library does all the management in user space.
2. Advantage: very fast, because switching between threads needs no system call, and the kernel overhead is small.
3. Disadvantage: if one thread makes a blocking system call, the whole process blocks, so there is no real concurrency.
4. Disadvantage: multiple threads cannot run in parallel on multiple cores, because the kernel sees only one thread.
5. Used by early Java (green threads) on Solaris and by the GNU Portable Threads library. Rare today.

### Points (one to one)
1. Each user level thread is mapped to **one** kernel thread. The kernel creates a kernel thread for every user thread.
2. Advantage: true parallelism, because different threads can run on different CPUs, and a blocking call blocks only that thread.
3. Disadvantage: creating a user thread costs a kernel thread, which is expensive, so the number of threads must be limited.
4. Used by Linux and Windows, and by the common pthreads implementations on those systems.

### Points (many to many)
1. **m** user level threads are multiplexed onto **n** kernel threads, where n is less than or equal to m. The library schedules user threads on the available kernel threads.
2. Advantage: the programmer can create as many user threads as needed, and the corresponding kernel threads run in parallel on multiple CPUs.
3. Advantage: a blocking call blocks only the kernel thread it is running on, not the whole process.
4. Disadvantage: complex to implement, because the library and the kernel must cooperate (scheduler activations).
5. Used in Solaris before Solaris 9, and in some research systems.

### Points (two level)
1. It is many to many **plus** the ability to bind a specific user thread to a specific kernel thread (this is called a bound thread).
2. Advantage: flexible. Most threads are multiplexed, and a few important threads (for example a real time thread) get their own kernel thread.
3. Used by IRIX, HP-UX and Solaris 8.

### Diagram (the four multithreading models)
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

### Diagram (many to one, detailed)
```
  ┌────┐ ┌────┐ ┌────┐
  │ T1 │ │ T2 │ │ T3 │   user level threads
  └─┬──┘ └─┬──┘ └─┬──┘
    └──────┼──────┘
           v
      ┌─────────┐
      │   K1    │        one kernel thread
      └─────────┘
```

### Comparison table (multithreading models)
| Point | Many to one | One to one | Many to many | Two level |
|---|---|---|---|---|
| Mapping | m user threads to 1 kernel thread | 1 user thread to 1 kernel thread | m user threads to n kernel threads | many to many plus bound threads |
| Parallelism on multicore | No | Yes | Yes | Yes |
| Blocking call effect | Blocks whole process | Blocks only that thread | Blocks only that kernel thread | Blocks only that kernel thread |
| Thread creation cost | Very low | High | Low for user threads | Low for user threads |
| Number of threads | Many, but no parallel gain | Limited by kernel cost | Many, and parallel | Many, and parallel |
| Complexity | Simple | Simple | Complex (scheduler activations) | Most complex |
| Example | Green threads, GNU Pth | Linux, Windows | Solaris before 9 | IRIX, HP-UX, Solaris 8 |

*In short:* Many to one has no parallelism, one to one has parallelism but high cost, many to many balances both, and two level adds bound threads on top.

---

## 2.6.2 Extra Points Often Asked With This Topic

### Points
1. **Concurrency vs parallelism**: concurrency means several threads make progress in overlapping time (possible even on one CPU by switching). Parallelism means several threads really execute at the same instant (needs more than one CPU core).
2. **Amdahl's law**: the speedup from adding cores is limited by the part of the program that must run serially. If 10 percent of the work is serial, the maximum speedup is about 10 times no matter how many cores are added.
3. **Thread scheduling**: in many to many and two level models the thread library schedules user threads onto LWPs (lightweight processes). This is called process contention scope, while kernel scheduling of kernel threads is called system contention scope.
4. **Scheduler activation**: the kernel informs the library when the number of available LWPs changes (upcall), so the library can adjust how many user threads run. This keeps the many to many model efficient.
5. **Thread pools**: instead of creating a new thread for every request, the server keeps a pool of worker threads and gives each request to a free thread. This limits the number of threads and avoids creation cost.
6. **Web server example**: a single threaded server handles one request at a time. A thread per request server handles many at once, but the number of threads may explode. A thread pool server handles many requests with a fixed number of threads.

*In short:* Concurrency is about overlap, parallelism is about simultaneous execution, and the model decides which one you actually get.

# 01. Process Concept, Process States and Process Control Block (PCB)

Covers syllabus group 2.1: "Define process, explain states of a process with state diagram", "Explain the process states with a neat figure", "Explain process state diagram and process control block with a neat diagram".

---

## 2.1.1 Process Concept

### Definition
A process is a program in execution. A program is a passive entity (an executable file kept on disk), while a process is an active entity (the same file loaded into memory with a program counter, registers and a stack).

### Points
1. A program by itself is not a process. It becomes a process only when its instructions are loaded into memory and the CPU starts executing them.
2. One program can create many processes. Example: opening the same browser icon three times gives three separate processes, all running the same code.
3. A process needs resources to do its work: CPU time, memory, files and I/O devices.
4. The CPU executes one instruction of a process at a time. The program counter (PC) tells which instruction comes next.
5. During execution a process changes state many times: it may wait for I/O, get the CPU, get interrupted and so on.
6. In memory a process is laid out in four parts: text (the code), data (global variables), heap (memory taken at run time with malloc/new) and stack (function calls, local variables, return addresses).
7. The heap grows upward and the stack grows downward, so they move towards each other in the empty space between them.
8. Real life analogy: a recipe book is a program, and actually cooking the dish is a process. Two cooks can cook the same recipe at the same time (two processes, one program).
9. A process is represented inside the OS by its Process Control Block (PCB), which stores all the information about it.

### Diagram (process in memory)
```
 high address
   ┌─────────────────────────┐
   │          stack          │  <- local variables, return addresses
   │            |            │     (grows downward)
   │            v            │
   │                         │
   │        (free space)     │
   │                         │
   │            ^            │
   │            |            │
   │          heap           │  <- memory allocated at run time
   ├─────────────────────────┤
   │          data           │  <- global variables
   ├─────────────────────────┤
   │          text           │  <- program code
   └─────────────────────────┘
 low address
```

### Comparison table (program vs process)
| Point | Program | Process |
|---|---|---|
| Nature | Passive entity | Active entity |
| Where it lives | Stored on disk as an executable file | Loaded in main memory and running |
| Lifetime | Permanent until deleted | Temporary, created and destroyed |
| Resources | Needs no resources of its own | Needs CPU, memory, files, I/O |
| Count | One program | Can be many processes of one program |
| Extra data | Only instructions | Instructions + PC, registers, stack, PCB |

*In short:* A program is a passive file on disk, a process is that program in execution with its own PC, registers and stack.

---

## 2.1.2 Process States and State Transition Diagram

### Definition
A process state is the current condition of a process with respect to its execution. The five basic states are new, ready, running, waiting and terminated.

### Points
1. **New**: the process is being created. The OS is building its PCB and giving it an entry in the process table.
2. **Ready**: the process is in main memory and is ready to run, but it is waiting only for the CPU because another process is using it.
3. **Running**: the instructions of the process are being executed on the CPU. On a single CPU only one process can be in this state at a time.
4. **Waiting (blocked)**: the process cannot run because it is waiting for some event, such as I/O completion, a signal, or a message from another process. Even if the CPU becomes free, this process cannot use it.
5. **Terminated**: the process has finished execution and the OS is releasing its memory, files and PCB.
6. Transitions happen only in fixed ways. New to ready (admitted), ready to running (scheduler dispatch), running to ready (interrupt or time quantum over), running to waiting (I/O or event wait), waiting to ready (I/O or event completion), running to terminated (exit).
7. A process can never go directly from waiting to running, and never from ready to waiting. It must pass through ready first.
8. When a process is moved out of memory to disk by the medium term scheduler, two more states appear: ready suspended and blocked (waiting) suspended. This makes the seven state model.
9. Real life analogy: a student in a college. New = joined the college, ready = standing in the queue for the lab, running = using the lab computer, waiting = gone to get a printout, terminated = completed the course.

### Diagram (five state process state transition diagram)
```
   ┌─────┐  admitted  ┌───────┐   dispatch   ┌─────────┐    exit    ┌────────────┐
   │ new │───────────>│ ready │─────────────>│ running │───────────>│ terminated │
   └─────┘            └───────┘              └─────────┘            └────────────┘
                         ^  ^                    │  │
                         │  │                    │  │ interrupt (time quantum over)
                         │  │                    │  └────────────────────┐
                         │  │                    │                       │
                         │  │                    │ I/O or event wait     │
                         │  │                    v                       │
                         │  │              ┌─────────┐                   │
                         │  │              │ waiting │                   │
                         │  │              └─────────┘                   │
                         │  │                    │                       │
                         │  └────────────────────┘                       │
                         │     I/O or event completion                  │
                         └──────────────────────────────────────────────┘
```

### Diagram (seven state model, with swapping)
```
   new ──admit──> ready ──dispatch──> running ──exit──> terminated
                    ^  |                 |
       interrupt    |  | I/O wait        |
                    |  v                 |
                 ready <──swap in──  ready suspended
                    |                       ^
                 swap out                   |
                    |                       |
                 blocked suspended ─────────┘
                 (waiting suspended)
```

### Table (states and transitions)
| From | To | Event that causes it |
|---|---|---|
| new | ready | admitted (long term scheduler picks it) |
| ready | running | scheduler dispatch (CPU given) |
| running | ready | interrupt, time quantum expired |
| running | waiting | I/O request or wait for an event |
| waiting | ready | I/O completed or event happened |
| running | terminated | process calls exit and finishes |

*In short:* Five states (new, ready, running, waiting, terminated) with six fixed transitions, and only one process runs on a single CPU at a time.

---

## 2.1.3 Process Control Block (PCB)

### Definition
The PCB (also called a task control block) is a data structure maintained by the operating system for every process. It stores all the information the OS needs to manage and restart that process.

### Points
1. The OS keeps one PCB for every process. The PCB is the identity card plus the memory of the process inside the kernel.
2. **Process state**: new, ready, running, waiting or terminated.
3. **Program counter**: the address of the next instruction to be executed for this process.
4. **CPU registers**: accumulator, index registers, stack pointer, general purpose registers and condition code flags. All of these must be saved when the process is switched out, so that it can continue exactly from where it stopped.
5. **CPU scheduling information**: priority of the process, pointers to scheduling queues, and other scheduling parameters.
6. **Memory management information**: base and limit registers, page tables or segment tables, depending on the memory scheme used.
7. **Accounting information**: amount of CPU time used, real time elapsed, time limits, account numbers, job or process numbers.
8. **I/O status information**: list of I/O devices allocated to the process, list of open files, and pending I/O requests.
9. In Linux the PCB is the `task_struct` structure; in older UNIX it was split into `proc` and `u` structures.
10. The PCB is created when the process is created (fork) and freed when the process terminates. During a context switch the OS saves the running process registers into its PCB and loads the new process registers from its PCB.

### Diagram (contents of a PCB)
```
        ┌──────────────────────────────────────┐
        │        PROCESS CONTROL BLOCK         │
        ├──────────────────────────────────────┤
        │ 1. Process state                     │  e.g. running
        ├──────────────────────────────────────┤
        │ 2. Program counter (next instruction) │
        ├──────────────────────────────────────┤
        │ 3. CPU registers                     │
        │    (accumulator, index, stack ptr,   │
        │     general purpose, condition code) │
        ├──────────────────────────────────────┤
        │ 4. CPU scheduling information        │
        │    (priority, queue pointers)        │
        ├──────────────────────────────────────┤
        │ 5. Memory management information     │
        │    (base, limit, page/segment table) │
        ├──────────────────────────────────────┤
        │ 6. Accounting information            │
        │    (CPU used, time limits, job no.)  │
        ├──────────────────────────────────────┤
        │ 7. I/O status information            │
        │    (devices, open files, I/O reqs)   │
        └──────────────────────────────────────┘
```

### Diagram (PCB in the process table and context switch)
```
   process table / ready queue
   ┌────────┐    ┌────────┐    ┌────────┐
   │ PCB P1 │───>│ PCB P2 │───>│ PCB P3 │
   └────────┘    └────────┘    └────────┘
        |             |             |
     process 1     process 2     process 3
```

### Comparison table (PCB vs program)
| Point | Program | PCB |
|---|---|---|
| Belongs to | User, kept on disk | OS, kept in kernel memory |
| Contains | Instructions and data | State, PC, registers, scheduling, memory and I/O info |
| Purpose | To be executed | To manage, schedule and restart the process |
| Lifetime | Until file is deleted | From process creation to termination |

*In short:* PCB is the OS record of a process holding state, program counter, registers, scheduling, memory, accounting and I/O information.

---

## 2.1.4 Combined Answer: Process States with Transition Diagram and PCB

Use this section when the question asks both things together (for example "explain process state diagram and process control block with a neat diagram").

### Definition
A process is a program in execution. Its state tells what it is doing right now, and its PCB is the kernel data structure that records everything about it.

### Points
1. A process moves through five states: new, ready, running, waiting, terminated.
2. **new**: the process is being created, the OS builds its PCB.
3. **ready**: it is in memory, waiting only for the CPU.
4. **running**: its instructions are on the CPU. Only one process runs per CPU at a time.
5. **waiting**: it is waiting for I/O or an event, so it cannot use the CPU even if free.
6. **terminated**: it has finished and its resources are released.
7. The transitions are: admitted, dispatch, interrupt, I/O or event wait, I/O or event completion, exit. No direct jump from waiting to running.
8. The PCB stores the process state, program counter, CPU registers, scheduling information, memory management information, accounting information and I/O status information.
9. The PCB is the node of the process in the OS queues (job queue, ready queue, device queue), so the OS can find and schedule it.
10. On a context switch the OS saves the CPU registers of the running process into its PCB and loads the registers of the next process from its PCB.

### Diagram
```
                     ┌───────────────────────────┐
                     │        PCB of process     │
                     │  state, PC, registers,    │
                     │  scheduling, memory,      │
                     │  accounting, I/O info     │
                     └─────────────┬─────────────┘
                                   │ describes
                                   v
   ┌─────┐ admitted ┌───────┐ dispatch ┌─────────┐  exit  ┌────────────┐
   │ new │─────────>│ ready │─────────>│ running │───────>│ terminated │
   └─────┘          └───────┘          └─────────┘        └────────────┘
                       ^  │                │  │
        I/O complete   │  │                │  │ interrupt
                       │  │                │  └──────────> back to ready
                       │  │ I/O wait       │
                       │  v                │
                     ┌─────────┐<──────────┘
                     │ waiting │
                     └─────────┘
```

### Example
When you run a C program, the shell calls `fork()` and `exec()`. The OS creates a PCB, marks the process **new**, then **ready**. The short term scheduler dispatches it, so it becomes **running**. It calls `scanf()`, which needs keyboard input, so it becomes **waiting**. When you press Enter the device interrupt moves it back to **ready**, and later it becomes **running** again. When `main` returns, it becomes **terminated** and the PCB is deleted.

*In short:* States say what the process is doing, the PCB says everything the OS must remember about it.

---

## 2.1.5 Extra Points Often Asked With This Topic

### Points
1. **Degree of multiprogramming**: the number of processes currently in main memory. The long term scheduler controls it.
2. **Process creation**: a parent process creates a child process using `fork()`. The child gets a copy of the parent address space. `exec()` replaces the child image with a new program, and `wait()` makes the parent wait for the child.
3. **Process termination**: a process ends by calling `exit()`. The parent collects the status using `wait()`. A child whose parent has died becomes an orphan; a child that has finished but whose status is not collected is a zombie.
4. **Process vs thread**: a process has its own address space, a thread shares the address space of its process.
5. **Suspended states**: when the medium term scheduler swaps a process out to disk, it becomes ready suspended or blocked suspended, and swapping in brings it back.

*In short:* Multiprogramming degree, fork, exec, wait, exit, orphan and zombie are the small extra terms examiners like to add here.

# BCS303 - June/July 2024 Exam
## Module 2: Process Management, Threads, CPU Scheduling

> Theory questions answered here. The scheduling numerical Q.4 a is in
> `../part_B/Scheduling-Numericals.md`.

---

## Q.3 a) What is process? Explain different states of the process with state transition diagram and process control block. [8]

### Definition
A process is a program in execution, an active entity with a program counter, registers, stack and its own Process Control Block. It moves through a fixed set of states during its life.

### Points
1. A program is a passive file on disk, while a process is active because its instructions are being executed.
2. One program can create many processes, and each one has a separate memory image and PCB.
3. **New**: the process is being created and the PCB is being filled in.
4. **Ready**: the process is in main memory and can run, waiting only for the CPU.
5. **Running**: instructions are being executed. On a single CPU only one process runs at a time.
6. **Waiting**: the process is blocked on an event such as I/O completion or a signal.
7. **Terminated**: execution is finished and resources are being released.
8. The transitions are admitted, dispatch, interrupt, I/O or event wait, I/O or event completion and exit.
9. The PCB stores the process state, program counter, CPU registers, scheduling information, memory limits and open files.
10. A context switch saves the current PCB and loads the next one, which is the only reason switching costs time.

### Diagram (state transition)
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

### Diagram (PCB)
```
┌──────────────────────────────┐
│ Process state                │
│ Program counter              │
│ CPU registers                │
│ Scheduling information       │
│ Memory management information│
│ Accounting information       │
│ I/O status information       │
└──────────────────────────────┘
```

*In short:* a process is a running program, and its states plus PCB are what let the OS stop and restart it safely.

---

## Q.3 b) What is Interprocess communication? Explain. [6]

### Definition
Inter-process communication is the mechanism that lets cooperating processes exchange data and synchronize their actions. The two models are shared memory and message passing.

### Points
1. Processes often must cooperate, for example a producer filling a buffer that a consumer empties.
2. Cooperation needs both data exchange and synchronization, or one process may read half written data.
3. In **shared memory**, the OS creates a region and attaches it to the address space of both processes.
4. After attaching, both use ordinary memory instructions, so the transfer runs at memory speed and the kernel is not involved.
5. The programmer must add semaphores or locks, because nothing prevents both from writing at once.
6. In **message passing**, processes call `send(message)` and `receive(message)` and the kernel carries the data.
7. The kernel copies each message, so it is slower, but no shared address space is needed and it works across machines.
8. A link can be direct (naming the process) or indirect (through a mailbox), and blocking or non-blocking.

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

*In short:* IPC is either a shared region that is fast but needs locking, or kernel carried messages that are slower but portable.

---

## Q.3 c) What is thread? How is it different from process? Discuss various multithreading models with suitable illustration. [6]

### Definition
A thread is a single flow of control inside a process, sharing its code and data but keeping its own program counter, registers and stack. A process is a complete program in execution with its own address space.

### Points
1. A process owns its own address space, files and resources, so two processes cannot see each other's variables.
2. Threads of one process share the address space, so they see the same variables and open files.
3. Creating a process is expensive because memory and page tables must be set up, while creating a thread is cheap.
4. Context switching between processes is slower because the memory map changes, while switching threads of one process is faster.
5. Communication between processes needs IPC, while threads communicate directly through shared variables.
6. A crash in one process does not affect others, but a bad thread can corrupt data shared with its sibling threads.
7. **Many-to-one** maps many user threads onto one kernel thread. It is fast but one blocking call stops all threads and it cannot use multiple CPUs.
8. **One-to-one** gives each user thread its own kernel thread. It is truly parallel but expensive.
9. **Many-to-many** multiplexes many user threads onto fewer kernel threads, balancing both, but it is complex.
10. Most modern systems use one-to-one, for example Linux and Windows.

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
| Basis | Process | Thread |
|---|---|---|
| Address space | Own | Shared with siblings |
| Creation cost | High | Low |
| Switch cost | High | Low |
| Communication | Needs IPC | Shared variables |
| Isolation | Strong | Weak |

*In short:* a process is a protected container and a thread is a cheap path inside it, and the three models decide how those paths reach the CPU.

---

## Q.4 b) Discuss the benefits of multithreaded programming. Explain the threading issues in detail. [8]

### Definition
Multithreaded programming lets one process run several flows of control at once. The benefits come from sharing, and the issues come from that same sharing.

### Points
1. **Responsiveness**: one thread can keep the interface active while another performs a long operation, so the program never appears frozen.
2. **Resource sharing**: threads share memory and files by default, so they exchange data without IPC.
3. **Economy**: creating a thread and switching between threads is much cheaper than doing the same with processes.
4. **Scalability**: on a multiprocessor machine, threads of one process can execute simultaneously on different CPUs.
5. **fork() and exec()**: a `fork()` may copy only the calling thread or all threads, and `exec()` destroys all other threads, so the program must choose carefully.
6. **Signal handling**: a signal can be delivered to any thread, so the program must decide which thread handles it.
7. **Thread cancellation**: asynchronous cancellation stops a thread at once and may leave data inconsistent, while deferred cancellation stops it at a safe point.
8. **Thread local storage**: each thread sometimes needs a private copy of a variable even though the data segment is shared.
9. **Scheduler activations**: in many-to-many systems the kernel informs the library how many threads may run, so the library adjusts without blocking.
10. **Race conditions**: because the heap is shared, a missing lock causes bugs that are hard to reproduce and debug.

### Diagram
```
 ┌────────────────────────────────────┐
 │ shared: code, data, files          │
 │ ┌──────┐ ┌──────┐ ┌──────┐         │
 │ │ T1   │ │ T2   │ │ T3   │ each    │
 │ │stack │ │stack │ │stack │ own     │
 │ └──────┘ └──────┘ └──────┘ stack   │
 └────────────────────────────────────┘
```

*In short:* multithreading gives responsiveness, sharing, economy and scalability, while the issues are all about safely sharing one address space.

---

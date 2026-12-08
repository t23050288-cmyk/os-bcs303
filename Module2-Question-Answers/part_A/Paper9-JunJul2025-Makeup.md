# BCS303 - June/July 2025 Makeup Exam
## Module 2: Process Management, Threads, CPU Scheduling

> Theory questions answered here. The FCFS numerical Q.4 b is in
> `../part_B/Scheduling-Numericals.md`.

---

## Q.3 a) Explain process state with diagram. [5]

### Definition
A process changes state many times between creation and completion. The OS keeps a record of the present state in the PCB so it knows what the process is waiting for.

### Points
1. **New**: the process is being created and its PCB is being prepared.
2. **Ready**: it is in memory and able to run, waiting only for the CPU.
3. **Running**: its instructions are executing on the CPU.
4. **Waiting**: it is blocked on an event such as I/O or a signal, and cannot use the CPU even if free.
5. **Terminated**: it has finished and its resources are being released.
6. The allowed moves are admitted, dispatch, interrupt, I/O wait, I/O completion and exit.
7. Waiting to running is not allowed, and neither is ready to waiting. A process must always pass through ready.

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

*In short:* new, ready, running, waiting and terminated, with ready always in the middle of the path.

---

## Q.3 b) What do you mean by interprocess communication? Explain two models of interprocess communication. [9]

### Definition
Inter-process communication is the set of mechanisms that lets cooperating processes share data and coordinate their actions. The two models are shared memory and message passing.

### Points
1. Cooperating processes must exchange data, for example a producer filling a buffer that a consumer reads.
2. They must also synchronize, otherwise one may read data while another is still writing it.
3. **Shared memory model**: the OS creates a memory region and attaches it to the address space of both processes.
4. After the region is attached, the processes use ordinary memory instructions, so data moves at memory speed.
5. The kernel is used only when the region is created, so shared memory is the fastest IPC method.
6. The cost is that the programmer must add semaphores or locks, because nothing stops both processes writing at once.
7. **Message passing model**: processes exchange messages through the kernel using `send(message)` and `receive(message)`.
8. Each message is copied by the kernel, which is slower, but no shared address space is needed, so it works between machines.
9. A message passing link can be direct (naming the process) or indirect (using a mailbox), and blocking or non-blocking.
10. A shared memory region is limited to processes on the same machine, while message passing can cross a network.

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

### Comparison
| Basis | Shared memory | Message passing |
|---|---|---|
| Speed | Fastest | Slower |
| Kernel work | Only at setup | Every message |
| Synchronization | Programmer's job | Provided by primitives |
| Across machines | No | Yes |

*In short:* shared memory is fast but needs locking, message passing is slower but simpler and works over a network.

---

## Q.3 c) What are three types of multithreading models? Explain. [6]

### Definition
A multithreading model defines how user level threads are mapped to kernel level threads. The three types are many-to-one, one-to-one and many-to-many.

### Points
1. User threads live in the process and are managed by a library. Kernel threads are scheduled by the OS.
2. **Many-to-one** puts many user threads on one kernel thread.
3. It is very fast, because thread creation and switching happen completely in user space with no system call.
4. But if one thread makes a blocking call, the whole process blocks, and the program cannot use more than one CPU.
5. **One-to-one** gives every user thread its own kernel thread.
6. It allows true parallelism on multiple CPUs, and one blocking thread does not stop the others.
7. Its cost is overhead, because every user thread needs a kernel thread, so creating many is expensive.
8. **Many-to-many** maps many user threads onto a smaller or equal number of kernel threads.
9. It lets the programmer create as many user threads as needed while the kernel runs only a limited number, so it avoids both problems.
10. It is the most flexible model but the hardest to build, which is why most systems use one-to-one.

### Diagram
```
  MANY-TO-ONE         ONE-TO-ONE          MANY-TO-MANY
  T1 T2 T3            T1  T2  T3          T1 T2 T3 T4 T5
     │  │  │           │   │   │           \  |  |  /  /
     └──┴──┘           │   │   │            \ |  | /  /
        │              │   │   │             K1  K2  K3
       K1             K1  K2  K3
```

*In short:* many-to-one is fast but blocks together, one-to-one is parallel but costly, many-to-many balances the two.

---

## Q.4 a) What do you mean by thread libraries? Discuss threading issues. [5]

### Definition
A thread library is the set of functions a programmer calls to create, run and synchronize threads. Threading issues are the problems that appear only because several threads share one process.

### Points
1. A thread library gives calls such as create, exit, join and yield, and it may be built fully in user space or backed by kernel calls.
2. **fork() and exec()**: when one thread calls `fork()`, the child may duplicate only that thread or all threads, and the choice matters.
3. If a thread calls `exec()`, the whole process is replaced, including all other threads, so they must be handled carefully.
4. **Signal handling** is tricky because a signal may be delivered to any thread, so the program must decide which thread should handle it.
5. **Thread cancellation** means stopping a thread before it finishes. Asynchronous cancellation stops it at once and can leave data inconsistent, while deferred cancellation lets it stop at a safe point.
6. **Thread local storage** is needed because each thread sometimes wants its own copy of a variable even though the data segment is shared.
7. **Scheduler activations** are used in many-to-many systems so the kernel can tell the library how many threads it may run.

### Diagram
```
 process
 ┌────────────────────────────────────┐
 │ shared: code, data, open files     │
 │ ┌──────┐ ┌──────┐ ┌──────┐         │
 │ │ T1   │ │ T2   │ │ T3   │  each   │
 │ │stack │ │stack │ │stack │  own    │
 │ └──────┘ └──────┘ └──────┘  stack  │
 └────────────────────────────────────┘
```

*In short:* the library provides the thread calls, and the issues come from sharing one process among many flows of control.

---

## Q.4 c) With diagram explain SMT architecture. [5]

### Definition
Simultaneous multithreading (SMT) is a processor technique in which one physical core keeps the state of several threads and issues instructions from more than one thread in the same clock cycle.

### Points
1. A normal superscalar processor already issues several instructions per cycle, but from a single thread, so it stalls when that thread waits.
2. SMT keeps the register sets of several threads in the same core, so switching between them costs nothing.
3. The scheduler picks instructions from any ready thread each cycle, which fills the idle slots.
4. This improves utilisation of the execution units without adding another core.
5. SMT needs more registers and a larger reorder buffer, and the threads compete for cache.
6. Intel calls its version hyper threading, where one physical core appears as two logical processors.

### Diagram
```
        ┌───────────── one physical core ─────────────┐
        │  T1 state (registers)   T2 state (registers) │
        │        │                      │              │
        │        └──────┬───────────────┘              │
        │          issue slots per cycle               │
        │        ┌──────┴───────┐                      │
        │        │ ALU1   ALU2  │  both busy from      │
        │        └──────────────┘  different threads   │
        └──────────────────────────────────────────────┘
```

*In short:* SMT hides stalls by filling one core's idle issue slots with instructions from another thread.

---

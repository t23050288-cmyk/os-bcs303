# BCS303 - Dec 2025/Jan 2026 Exam
## Module 2: Process Management, Threads, CPU Scheduling

> Theory questions of this paper are answered here. The scheduling numericals Q.3 c and
> Q.4 c are solved in `../part_B/Scheduling-Numericals.md`.

---

## Q.3 a) Explain Inter Process Communication. [6]

### Definition
Inter-process communication (IPC) is the set of mechanisms that allows cooperating processes to exchange data and coordinate their actions. A process that produces data and another that uses it must have a common channel.

### Points
1. Processes are usually independent, but many tasks need cooperation, such as a producer filling a buffer that a consumer empties.
2. A cooperating process needs both a way to **share data** and a way to **synchronize**, so that one does not read while the other is still writing.
3. The **shared memory** model creates a memory region that is attached to the address space of both processes.
4. Once attached, the processes use ordinary loads and stores, so the data moves at memory speed with no kernel involvement.
5. The cost of shared memory is that the programmer must add locks or semaphores, because the OS does not police the region.
6. The **message passing** model sends data through the kernel with `send(message)` and `receive(message)` operations.
7. Message passing needs no shared address space, so it works between processes on two different machines.
8. The kernel copies each message, which makes it slower than shared memory, but it is simpler and safer to program.
9. A message passing link may be **direct**, where each process names the other, or **indirect**, where both use a mailbox or port.
10. Message passing can be **blocking** (synchronous), where the sender waits until the message is received, or **non-blocking** (asynchronous), where the sender continues immediately.

### Diagram
```
        SHARED MEMORY                    MESSAGE PASSING
   ┌────────┐   ┌────────┐          ┌────────┐   send   ┌────────┐
   │  P1    │   │  P2    │          │  P1    │─────────>│ kernel │
   └───┬────┘   └───┬────┘          └────────┘  queue   │  msg   │
       └────────────┘                                  └───┬────┘
        shared region                          receive <───┘
```

### Comparison
| Basis | Shared memory | Message passing |
|---|---|---|
| Speed | Fast | Slower |
| Kernel involvement | Only at setup | Every message |
| Synchronization | Programmer's job | Built into the primitives |
| Works across machines | No | Yes |

*In short:* IPC is either a shared memory region that is fast but needs locking, or kernel message passing that is slower but safe and works across machines.

---

## Q.4 a) Compare User Level Threads and Kernel Level threads. [4]

### Definition
A user level thread is managed entirely by a thread library inside the process, and the kernel does not know it exists. A kernel level thread is created and scheduled by the OS itself.

### Points
1. User level threads are created by library calls such as `pthread_create` in user space, so the kernel sees only one process.
2. Kernel level threads are created by system calls, so the OS keeps a separate scheduling record for each one.
3. Switching between two user level threads needs no system call, so it is very fast.
4. Switching between kernel threads needs a system call and a kernel mode switch, so it is slower.
5. If one user level thread makes a blocking system call, the whole process blocks, because the kernel does not know other threads exist.
6. If one kernel thread blocks, the OS can schedule another thread of the same process, so the process keeps running.
7. User level threads cannot run in parallel on two CPUs, because the kernel schedules only one entity.
8. Kernel threads can run on several CPUs at the same time, which gives true parallelism.

### Comparison
| Basis | User level threads | Kernel level threads |
|---|---|---|
| Managed by | Thread library | Operating system |
| Creation speed | Fast | Slower |
| Context switch | Fast, no system call | Slower, system call |
| Blocking call | Blocks whole process | Only that thread blocks |
| Multi CPU use | Not possible | Possible |
| Example | Green threads | Windows threads, Linux tasks |

*In short:* user threads are fast but invisible to the kernel, kernel threads are slower but give real parallelism and independent blocking.

---

## Q.4 b) Illustrate with a neat sketch, Process States and Process Control Block (PCB). [8]

### Definition
A process passes through the states new, ready, running, waiting and terminated during its life. The PCB is the kernel data structure that stores everything needed to stop the process and start it again later.

### Points
1. **New**: the process is being created and its PCB is being filled in.
2. **Ready**: the process is in memory and ready to run, waiting for the CPU.
3. **Running**: the CPU is executing the process instructions. Only one process per CPU can be in this state.
4. **Waiting**: the process is blocked on an event such as disk I/O or a signal.
5. **Terminated**: execution is over and the OS is reclaiming resources.
6. The six legal transitions are admitted, dispatch, interrupt, I/O wait, I/O completion and exit.
7. The PCB holds the **process state**, so the OS knows whether the process is ready or waiting.
8. It holds the **program counter** and **CPU registers**, so execution can resume exactly where it stopped.
9. It holds **scheduling information** (priority, queue pointers), **memory management information** (base and limit registers, page tables) and **I/O status** (open files, allocated devices).
10. A context switch means saving the current registers into its PCB and loading the registers of the next process from its PCB.

### Diagram (state transition)
```
 ┌─────┐ admitted ┌───────┐ dispatch ┌─────────┐  exit  ┌────────────┐
 │ new │─────────>│ ready │─────────>│ running │───────>│ terminated │
 └─────┘          └───────┘          └─────────┘        └────────────┘
                    ^   ^                │   │
        I/O complete│   └── interrupt ───┘   │ I/O wait
                    │                        v
                    └─────────────────── ┌─────────┐
                                         │ waiting │
                                         └─────────┘
```

### Diagram (PCB)
```
┌───────────────────────────────┐
│ Pointer to next PCB           │
│ Process state                 │
│ Process number (PID)          │
│ Program counter               │
│ CPU registers                 │
│ Priority and scheduling info  │
│ Memory limits and page tables │
│ List of open files            │
│ Accounting information        │
└───────────────────────────────┘
```

*In short:* the state diagram shows where a process can be, and the PCB is the record that lets the OS move it from one state to another without losing anything.

---

## Q.3 b) Discuss Multilevel Queue Scheduling Algorithm. [6]

### Definition
Multilevel queue scheduling divides the ready queue into several separate queues, each with its own priority and its own scheduling policy, and a process is permanently placed in one queue based on its type.

### Points
1. Processes are classified when they enter the system, for example system processes, interactive processes, interactive editing processes and batch processes.
2. Each class gets its own queue, and each queue can use a different algorithm, for example RR for interactive jobs and FCFS for batch jobs.
3. The queues themselves have a fixed priority, so a lower priority queue runs only when the higher priority queues are empty.
4. This is **fixed preemption**: a batch process is preempted the moment an interactive process becomes ready.
5. Between queues there are two common policies: fixed priority preemptive and time slicing.
6. In **fixed priority**, a process in a lower queue may starve if higher queues stay busy.
7. In **time slicing**, each queue gets a share of CPU time, for example 80 percent to foreground and 20 percent to background, which prevents starvation.
8. The advantage is that different classes of work get different treatment, which matches how real systems behave.
9. The disadvantage is that a process cannot move to another queue, so a batch job that becomes interactive still stays in the batch queue.
10. Multilevel feedback queue scheduling fixes that by allowing a process to move between queues, at the cost of much more complexity.

### Diagram
```
 ┌──────────────────────────┐  highest priority
 │ Q1: system processes     │  (RR, q = 8)
 ├──────────────────────────┤
 │ Q2: interactive processes│  (RR, q = 16)
 ├──────────────────────────┤
 │ Q3: interactive editing  │  (RR, q = 24)
 ├──────────────────────────┤
 │ Q4: batch processes      │  (FCFS)   lowest priority
 └──────────────────────────┘
   CPU serves Q1, then Q2, then Q3, then Q4
```

### Comparison
| Basis | Multilevel queue | Multilevel feedback queue |
|---|---|---|
| Queue change | Not allowed | Allowed |
| Complexity | Simple | Complex |
| Starvation | Possible | Prevented by aging |

*In short:* multilevel queue keeps separate queues for separate kinds of process with fixed priorities, which is simple but can starve low priority work.

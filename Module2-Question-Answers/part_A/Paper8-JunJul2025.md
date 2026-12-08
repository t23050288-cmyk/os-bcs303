# BCS303 - June/July 2025 Exam
## Module 2: Process Management, Threads, CPU Scheduling

> Theory questions answered here. The scheduling numerical Q.4 a is in
> `../part_B/Scheduling-Numericals.md`.

---

## Q.3 a) Define process. Explain with a neat diagram of process state. [8]

### Definition
A process is a program in execution. It is an active entity that owns a program counter, registers, a stack, a data section and a Process Control Block.

### Points
1. A program stored on disk is passive. It becomes a process when it is loaded into memory and the CPU starts running it.
2. A single program can produce many processes, and each one has its own memory and its own PCB.
3. A process needs resources: CPU time, memory, files and I/O devices.
4. **New**: the process is being created and the PCB is being filled in.
5. **Ready**: it is in memory and able to run, waiting only for the CPU.
6. **Running**: its instructions are being executed. On a single CPU only one process is running at a time.
7. **Waiting**: it is blocked on an event such as I/O completion or a signal.
8. **Terminated**: execution has finished and the OS is reclaiming memory, files and the PCB.
9. The legal transitions are admitted, dispatch, interrupt, I/O or event wait, I/O or event completion and exit.
10. Waiting to running is impossible, and so is ready to waiting. Every process must pass through ready before it runs.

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

*In short:* a process is a running program, and the five states with their six legal transitions describe its whole life.

---

## Q.3 b) Describe the difference among short term, medium term and long term scheduling. [6]

### Definition
The OS has three schedulers. The long term scheduler admits jobs into the system, the medium term scheduler swaps processes in and out of memory, and the short term scheduler picks the next process for the CPU.

### Points
1. **Long term scheduler** (job scheduler) decides which programs waiting on disk are admitted into the ready queue.
2. It runs rarely, and it controls the **degree of multiprogramming**, that is how many processes are in memory at once.
3. It should pick a good mix of CPU bound and I/O bound jobs, so the CPU and the devices stay busy together.
4. **Medium term scheduler** removes a process from memory and puts it on disk, which is called swapping, and brings it back later.
5. It exists to reduce the degree of multiprogramming when memory is tight, and to let a blocked process make way for others.
6. **Short term scheduler** (CPU scheduler) picks one process from the ready queue and gives it the CPU.
7. It runs very frequently, on every interrupt and every time slice, so it must be extremely fast.
8. A slow short term scheduler wastes CPU time, which is why context switching is kept as cheap as possible.

### Comparison
| Basis | Long term | Medium term | Short term |
|---|---|---|---|
| Picks | Job from disk to ready queue | Process to swap out or in | Process from ready queue to CPU |
| Frequency | Rare | Occasional | Very frequent |
| Speed needed | Can be slow | Moderate | Must be very fast |
| Controls | Degree of multiprogramming | Memory pressure | CPU allocation |

*In short:* long term admits jobs, medium term swaps them to disk and back, and short term picks who runs next.

---

## Q.3 c) Differentiate the advantages and disadvantages of synchronous and asynchronous communication. [6]

### Definition
Synchronous (blocking) communication makes the sender or receiver wait until the other side is ready. Asynchronous (non-blocking) communication lets the process continue immediately after the call.

### Points
1. In **blocking send**, the sender waits until the message is received or buffered.
2. In **blocking receive**, the receiver waits until a message actually arrives.
3. In **non-blocking send**, the sender hands over the message and continues at once.
4. In **non-blocking receive**, the receiver either gets a valid message or gets null and moves on.
5. **Advantage of synchronous**: the program is simple and the order of events is guaranteed, so there are no races on the message buffer.
6. **Advantage of synchronous**: it makes producer and consumer naturally coordinate, which is why it suits simple pipelines.
7. **Disadvantage of synchronous**: a slow or dead partner can block the process forever, and throughput drops because processes wait.
8. **Advantage of asynchronous**: the process never waits, so it stays responsive and can do other work while the message travels.
9. **Advantage of asynchronous**: it suits real time and interactive systems where waiting is not acceptable.
10. **Disadvantage of asynchronous**: the program becomes complex, because it must poll or use callbacks and must handle out of order arrival.
11. **Disadvantage of asynchronous**: buffers can grow without limit if the receiver is slower than the sender, so messages may be lost or delayed.

### Comparison
| Basis | Synchronous | Asynchronous |
|---|---|---|
| Sender waits | Yes | No |
| Simplicity | Simple | Complex |
| Throughput | Lower, processes wait | Higher, no waiting |
| Risk | Deadlock, long waits | Buffer overflow, ordering |
| Used in | Simple pipelines | Real time, UI, servers |

*In short:* synchronous communication is simple but can stall, asynchronous never stalls but shifts the complexity onto the programmer.

---

## Q.4 b) Explain with example of single threaded and multi threaded process. [6]

### Definition
A single threaded process has one flow of control, so it does one thing at a time. A multithreaded process has several flows of control inside the same address space, so it can do several things at once.

### Points
1. In a single threaded process the OS keeps one program counter and one stack, and execution follows a single path.
2. If that thread blocks on I/O, the whole process is idle, because there is no other flow to run.
3. A multithreaded process keeps one program counter and one stack **per thread**, but shares the code, data and open files.
4. Because the data is shared, threads exchange information without any IPC mechanism, which is fast.
5. If one thread blocks on I/O, the OS can run another thread of the same process, so the process stays useful.
6. On a multiprocessor machine, threads of one process can execute at the same time on different CPUs.
7. **Single threaded example**: a text editor that saves a large file. While saving, the window freezes and the user cannot type.
8. **Multithreaded example**: the same editor with one thread for typing, one for spell checking and one for autosave. Typing stays smooth even while the file is being written.

### Diagram
```
 SINGLE THREADED                 MULTI THREADED
 ┌───────────────┐               ┌───────────────────────────┐
 │ code          │               │ code                      │
 │ data          │               │ data (shared)             │
 │ files         │               │ files (shared)            │
 │ PC  stack     │               │ PC1 stack1  PC2 stack2    │
 └───────────────┘               └───────────────────────────┘
   one path                        several paths, one process
```

*In short:* one thread means one path and easy blocking, many threads mean shared data, better responsiveness and true parallelism.

---

## Q.4 c) Explain with neat diagrams of multithreading models. [6]

### Definition
A multithreading model shows how user threads are mapped to kernel threads. The three standard models are many-to-one, one-to-one and many-to-many.

### Points
1. User threads are created by a library and are unknown to the kernel, while kernel threads are scheduled by the OS.
2. **Many-to-one**: many user threads share a single kernel thread.
3. It is very fast because all thread operations happen in user space with no system call.
4. Its weakness is that one blocking call stops the whole process, and it cannot run on two CPUs at once.
5. **One-to-one**: each user thread is attached to its own kernel thread.
6. It gives true parallelism and lets one thread block without affecting the others.
7. Its weakness is overhead, because every user thread consumes a kernel thread.
8. **Many-to-many**: many user threads are multiplexed over a smaller number of kernel threads.
9. It gives the programmer unlimited user threads while the kernel runs only what it can handle, so it avoids both earlier problems.
10. It is the most complex to implement, and most current systems (Linux, Windows) use one-to-one.

### Diagram
```
   MANY-TO-ONE        ONE-TO-ONE         MANY-TO-MANY
   T1 T2 T3           T1  T2  T3         T1 T2 T3 T4 T5
      │  │  │          │   │   │          \  |  |  /  /
      └──┴──┘          │   │   │           \ |  | /  /
         │             │   │   │            K1  K2  K3
        K1            K1  K2  K3
```

*In short:* many-to-one saves overhead but blocks together, one-to-one is truly parallel but costly, many-to-many balances both.

---

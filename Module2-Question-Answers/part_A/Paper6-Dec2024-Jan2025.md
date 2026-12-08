# BCS303 - Dec 2024/Jan 2025 Exam
## Module 2: Process Management, Threads, CPU Scheduling

> Theory questions of this paper are answered here. The scheduling numerical Q.4 b is
> solved in `../part_B/Scheduling-Numericals.md`.

---

## Q.3 a) What is process? Explain process state diagram and process control block with a neat diagram. [10]

### Definition
A process is a program in execution, together with the resources it currently holds. The OS represents it by a Process Control Block and moves it through a fixed set of states.

### Points
1. A program is a passive file on disk. When it is loaded into memory and starts running, it becomes a process, which is an active entity.
2. One program can create many processes, for example opening the same editor five times gives five processes.
3. A process needs CPU time, memory, files and I/O devices, and the OS allocates these as it runs.
4. **New**: the process is being created and the PCB is being set up.
5. **Ready**: the process is in main memory and can run, waiting only for the CPU.
6. **Running**: instructions are being executed. On one CPU only one process is running at any instant.
7. **Waiting**: the process is waiting for an event such as I/O completion or a signal.
8. **Terminated**: the process has finished and its resources are being released.
9. The transitions are admitted, dispatch, interrupt, I/O or event wait, I/O or event completion and exit.
10. The PCB stores the process state, program counter, CPU registers, scheduling information, memory management information and I/O status.
11. A context switch saves the current PCB and loads the next one, which is why switching costs time even though no useful work is done.
12. When a process is swapped out of memory, two more states appear: ready suspended and blocked suspended.

### Diagram (process states)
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
┌────────────────────────────────┐
│ Process state                  │
│ Program counter                │
│ CPU registers                  │
│ Scheduling information         │
│ Memory management information  │
│ Accounting information         │
│ I/O status information         │
└────────────────────────────────┘
```

*In short:* the process is a running program, the state diagram shows its five states and legal moves, and the PCB is the record that makes those moves possible.

---

## Q.3 b) What is interprocess communication? Explain direct and indirect communication with respect to message passing system. [10]

### Definition
Inter-process communication is the mechanism by which cooperating processes exchange data. In the message passing model they do it by sending messages through the kernel, and the addressing can be direct or indirect.

### Points
1. Cooperating processes need both data exchange and synchronization, otherwise one may read a value while another is still changing it.
2. The two IPC models are shared memory, where processes read the same region, and message passing, where the kernel carries messages.
3. Every message passing system provides at least `send(destination, message)` and `receive(source, message)`.
4. In **direct communication**, the sender names the receiver explicitly, for example `send(P2, msg)`, and the receiver names the sender, for example `receive(P1, msg)`.
5. A direct link is established automatically between exactly one pair of processes, and each pair needs its own link.
6. Direct links are simple, but they make the program rigid, because the process names are hard coded.
7. In **indirect communication**, messages go to a mailbox or port, for example `send(A, msg)` and `receive(A, msg)`, where A is the mailbox.
8. A mailbox can be shared by several processes, so one message may be read by any of them, and a link exists only while the mailbox exists.
9. Ownership of the mailbox decides who may receive: it can belong to one process, or to the OS, which then allows it to be passed on.
10. Message passing can also be blocking or non-blocking. In blocking send the sender waits until the message is accepted, in non-blocking send it continues at once.
11. Direct communication suits a fixed producer and consumer pair, while indirect suits many-to-one or one-to-many patterns such as a print queue.

### Diagram
```
DIRECT                              INDIRECT
 P1 ───── send(P2,m) ─────> P2        P1 ──┐
 P2 ───── receive(P1)                P3 ──┼──> [ mailbox A ] ──> P4
                                          └──  send(A,m)      receive(A,m)
```

### Comparison
| Basis | Direct | Indirect |
|---|---|---|
| Names used | Process IDs | Mailbox or port |
| Link between | Exactly one pair | Many processes may share |
| Link lifetime | While both exist | While mailbox exists |
| Flexibility | Rigid | Flexible |

*In short:* direct message passing names the partner process, indirect message passing posts to a mailbox that several processes can share.

---

## Q.4 a) List and explain the different types of multithreading models. [6]

### Definition
A multithreading model describes how user level threads are mapped onto kernel level threads. There are three standard models: many-to-one, one-to-one and many-to-many.

### Points
1. User threads are created by a library and are invisible to the kernel. Kernel threads are the ones the OS scheduler actually runs.
2. The mapping between the two decides how much parallelism a program can get.
3. **Many-to-one** maps many user threads onto a single kernel thread.
4. In many-to-one, thread management is done fully in user space, so creation and switching are very fast.
5. Its drawback is that one blocking system call blocks the entire process, and it cannot use more than one CPU.
6. **One-to-one** maps each user thread to one kernel thread.
7. One-to-one gives true parallelism on multiple CPUs and lets one thread block without stopping the others.
8. Its drawback is cost, because every user thread needs a kernel thread, and creating too many hurts performance.
9. **Many-to-many** multiplexes many user threads onto a smaller or equal number of kernel threads.
10. Many-to-many avoids both problems: the programmer can create as many user threads as needed, and the kernel runs as many as it can handle.
11. Many-to-many is the most flexible but also the hardest to implement, and most real systems use one-to-one in practice.

### Diagram
```
MANY-TO-ONE          ONE-TO-ONE           MANY-TO-MANY
T1 T2 T3             T1  T2  T3           T1 T2 T3 T4 T5
   │  │  │            │   │   │            \  |  |  /  /
   └──┴──┘            │   │   │             \ |  | /  /
      │               │   │   │              K1   K2  K3
     K1              K1  K2  K3
```

*In short:* many-to-one is fast but blocks together, one-to-one is parallel but costly, and many-to-many balances both at the price of complexity.

---

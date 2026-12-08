# BCS303 - Dec 2023/Jan 2024 Exam (Set A)
## Module 2: Process Management, Threads, CPU Scheduling

> This file contains only the Module 2 questions of this paper that belong to topic groups 2.1 to 2.7 (Part A). The scheduling numerical of this paper (Q.4 b) is answered in the part_B file.

---

## Q.3 a) Define process. Explain different states of a process with state diagram. [8]

### Definition
A process is a program in execution. A program is a passive entity kept on disk, while a process is an active entity with a program counter, registers, a stack and a Process Control Block.

### Points
1. A program becomes a process only when its instructions are loaded into memory and the CPU starts executing them. One program can create many processes.
2. A process needs resources: CPU time, memory, files and I/O devices.
3. During execution the process changes state many times, because it competes with other processes for the CPU and waits for I/O.
4. **New**: the process is being created. The OS builds its PCB and enters it in the process table.
5. **Ready**: the process is in main memory and able to run, waiting only for the CPU.
6. **Running**: the instructions are being executed on the CPU. On a single CPU only one process is in this state at any moment.
7. **Waiting**: the process is waiting for an event such as I/O completion, a signal or a message. It cannot run even if the CPU is free.
8. **Terminated**: the process has finished execution and the OS is releasing its memory, open files and PCB.
9. The six transitions are: admitted (new to ready), scheduler dispatch (ready to running), interrupt (running to ready), I/O or event wait (running to waiting), I/O or event completion (waiting to ready), exit (running to terminated).
10. Waiting to running is impossible, and ready to waiting is impossible. Every process must pass through ready before it gets the CPU.
11. Real life analogy: a student in a college. New = admission done, ready = standing in the lab queue, running = using the computer, waiting = gone to collect a printout, terminated = course completed.

### Diagram (process state diagram)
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

### Table (states and transitions)
| From | To | Event |
|---|---|---|
| new | ready | admitted |
| ready | running | scheduler dispatch |
| running | ready | interrupt, time quantum over |
| running | waiting | I/O or event wait |
| waiting | ready | I/O or event completion |
| running | terminated | exit |

### Extra point
When the medium term scheduler swaps a process out of memory, two more states appear: ready suspended and blocked suspended. This gives the seven state model.

*In short:* A process is a program in execution, and it moves through new, ready, running, waiting and terminated in fixed allowed ways.

---

## Q.3 b) What is IPC? Explain direct and indirect communication with respect to message passing. [8]

### Definition
Inter process communication (IPC) is the mechanism that lets cooperating processes exchange data and synchronize their actions. In the message passing model the processes do this with two operations, `send(message)` and `receive(message)`, through the kernel.

### Points
1. Processes may be independent (cannot affect each other) or cooperating (can affect each other). Cooperating processes are needed for information sharing, computation speedup, modularity and convenience.
2. The two basic IPC models are shared memory (a common memory region) and message passing (messages through the kernel).
3. In message passing, the kernel keeps a mailbox or message queue. The sender copies the message into it and the receiver copies it out.
4. Message size may be fixed (simpler for the OS) or variable (simpler for the programmer). Every message needs a system call, so it is slower than shared memory.
5. **Direct communication**: the sender names the receiver, `send(P, message)`, and the receiver names the sender, `receive(Q, message)`. A link is set up automatically for each pair, and there is exactly one link per pair.
6. Direct communication is **symmetric** when both processes name each other. It is **asymmetric** when only the sender names the receiver, as in `send(P, message)` and `receive(id, message)`, where the kernel fills `id` with the sender identity.
7. **Indirect communication**: messages go to a mailbox (port), `send(A, message)` and `receive(A, message)`. A link exists only if both processes share the mailbox A.
8. An indirect link may be one to one, one to many, many to one or many to many. The mailbox may be owned by a process or by the OS, and it must be created and destroyed.
9. Direct communication is simple and fast but each process must know the other identifier. Indirect communication is flexible, so a server can serve many clients through one mailbox.
10. Real life analogy: direct communication is calling a friend on his personal number. Indirect communication is posting a letter to a post box number that many people read.

### Diagram
```
  DIRECT                                INDIRECT
  ┌────┐  send(P,m)   ┌────┐            ┌────┐  send(A,m)  ┌─────┐  receive(A,m) ┌────┐
  │ Q  │─────────────>│ P  │            │ Q  │────────────>│  A  │──────────────>│ P  │
  └────┘               └────┘            └────┘             │mail │               └────┘
   link per pair                                           │ box │
   processes must know each other                          └─────┘
                                                    shared by many processes
```

### Comparison table (direct vs indirect)
| Point | Direct | Indirect |
|---|---|---|
| Names used | Process identifiers | Mailbox or port identifier |
| Link | Automatic, one per pair | Only if the mailbox is shared |
| Flexibility | Low | High |
| Setup | None | Mailbox creation and ownership |
| Use | Two cooperating processes | Client server with many clients |

### Extra points
Messages can be sent with blocking (synchronous) or non blocking (asynchronous) calls. Buffer capacity may be zero (rendezvous), bounded or unbounded.

*In short:* IPC lets processes exchange data, and message passing uses either direct naming of processes or indirect naming of a shared mailbox.

---

## Q.3 c) Explain context-switching. [4]

### Definition
A context switch is the act of saving the state of the running process into its PCB and loading the saved state of the next process from its PCB, so that the CPU can continue with that process.

### Points
1. The context of a process is its program counter, CPU registers, process state and memory management information, that is, everything needed to resume it later.
2. The kernel saves the registers of the old process into its PCB, then loads the registers of the new process from its PCB and starts it.
3. It happens when the time quantum expires, when the running process blocks for I/O, when a higher priority process arrives in a preemptive system, or when a process terminates.
4. Context switch time is **pure overhead**, because no useful user work is done during the switch. It is typically 1 to 1000 microseconds.
5. The cost depends on hardware support. If the CPU has several register sets, the switch is only a change of the register set pointer. If not, all registers must be copied to memory.
6. The cost also depends on memory management work, such as reloading page tables and flushing the TLB.
7. A context switch is not the same as a mode switch. A system call changes the mode but may return to the same process without any context switch.
8. Real life analogy: one doctor treating many patients. Before moving on, the doctor writes the current patient notes and reads the next patient file. That writing time is wasted treatment time.

### Diagram
```
   process P1                    kernel                    process P2
   running
      |  interrupt or system call
      v
                        save P1 state into PCB1
                                  |
                        scheduler selects P2
                                  |
                        load P2 state from PCB2
                                  |
                                  v
                                                          running
   time ──────────────────────────────────────────────────────────>
                    <---- context switch time (overhead) ---->
```

*In short:* A context switch saves the old process state into its PCB and loads the new one, and the time spent is pure overhead.

---

## Q.4 a) What is multi-threaded process? Explain the four benefits of multithreaded programming. [6]

### Definition
A multithreaded process is a process that has more than one thread of control. Each thread has its own thread ID, program counter, register set and stack, while all threads share the code section, data section and OS resources of the process.

### Points
1. A traditional process has one thread. A multithreaded process can do several activities at the same time inside one address space.
2. Threads of one process communicate through shared global variables, so no IPC is needed between them.
3. A thread is called a lightweight process because creating and switching it is much cheaper than for a process.
4. **Benefit 1, responsiveness**: the program stays interactive when one thread blocks. In a browser one thread downloads a file while another still answers clicks and scrolling.
5. **Benefit 2, resource sharing**: threads share memory, code and open files by default, so several activities work on the same data without shared memory setup or message passing.
6. **Benefit 3, economy**: thread creation and thread switching are much cheaper than process creation and switching, because no new address space, page tables or file tables are needed. On Solaris process creation is about 30 times slower than thread creation and process switching about 5 times slower.
7. **Benefit 4, scalability**: on a multicore or multiprocessor machine, threads of one process run in parallel on different cores, so the program uses the extra hardware automatically.
8. Extra benefits are a simpler program structure (one thread per activity) and better overlap of CPU work with I/O waits.
9. Real life analogy: a kitchen with several cooks. They share the stove and ingredients (resources), each cook has his own hands (stack and PC), and food is ready much faster.

### Diagram (single threaded vs multithreaded process)
```
   SINGLE THREADED                       MULTITHREADED
   ┌───────────────────────┐             ┌───────────────────────────────────┐
   │ code    data   files  │             │ code    data    files             │
   ├───────────────────────┤             ├───────┬───────┬───────┬───────────┤
   │ registers             │             │regs   │regs   │regs   │regs       │
   │ stack                 │             │stack  │stack  │stack  │stack      │
   │      one thread       │             │ T1    │ T2    │ T3    │ T4        │
   └───────────────────────┘             └───────┴───────┴───────┴───────────┘
```

### Example
A web server uses one thread per client request. While one thread waits for a slow disk read, other threads keep serving other clients, so the server does not stop.

*In short:* A multithreaded process has several threads sharing one address space, giving responsiveness, resource sharing, economy and scalability.

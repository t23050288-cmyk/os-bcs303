# BCS303 - Model Question Paper I (2023-24)
## Module 2: Process Management, Threads, CPU Scheduling

> Only the Module 2 theory questions of this paper are answered here (Part A). The two
> scheduling numericals of this paper, Q.3 c and Q.4 c, are solved in
> `../part_B/Scheduling-Numericals.md`.

---

## Q.3 a) With a neat diagram, explain the states of a process with a transition diagram and process control block. [6]

### Definition
A process is a program in execution. While it runs, the process moves through a fixed set of states, and the OS tracks everything about it in a data structure called the Process Control Block (PCB).

### Points
1. A program on disk is passive. It becomes a process only when it is loaded into memory and the CPU begins executing its instructions.
2. **New**: the process is being created. The OS allocates a PCB and puts the process in the process table.
3. **Ready**: the process is in main memory and can run. It is only waiting for the CPU.
4. **Running**: instructions are being executed. On a single CPU only one process can be in this state at a time.
5. **Waiting**: the process is waiting for an event, such as an I/O completion or a signal. It cannot use the CPU even if the CPU is free.
6. **Terminated**: execution is finished. The OS frees memory, closes files and removes the PCB.
7. The transitions are: admitted (new to ready), dispatch (ready to running), interrupt (running to ready), I/O wait (running to waiting), I/O completion (waiting to ready) and exit (running to terminated).
8. Two transitions are impossible: waiting to running, and ready to waiting. A process must always pass through ready before it runs.
9. The **PCB** stores the process state, program counter, CPU registers, scheduling information, memory limits, open file list and accounting information.
10. The PCB is created when the process is created and deleted when it terminates, and the OS switches from one process to another by saving one PCB and loading another.

### Diagram (process state diagram)
```
   ┌─────┐  admitted  ┌───────┐  dispatch  ┌─────────┐   exit   ┌────────────┐
   │ new │───────────>│ ready │───────────>│ running │─────────>│ terminated │
   └─────┘            └───────┘            └─────────┘          └────────────┘
                         ^                     │  │
                         │      interrupt      │  │  I/O or event wait
                         └─────────────────────┘  │
                                                  v
                                            ┌─────────┐
                                            │ waiting │
                                            └─────────┘
                                                  │
                              I/O or event completion
                                                  v
                                               (ready)
```

### Diagram (process control block)
```
┌──────────────────────────────┐
│ Process state                │
│ Program counter              │
│ CPU registers                │
│ CPU scheduling information   │
│ Memory management information│
│ Accounting information       │
│ I/O status information       │
└──────────────────────────────┘
```

*In short:* the five states are new, ready, running, waiting and terminated, and the PCB is the OS record that makes switching between them possible.

---

## Q.3 b) What is inter-process communication? Discuss message passing and the shared memory concept of IPC. [6]

### Definition
Inter-process communication (IPC) is the mechanism that lets cooperating processes exchange data and synchronize their actions. The two main models are shared memory and message passing.

### Points
1. Processes often must cooperate, for example a producer and a consumer, or a compiler reading a file written by an editor. They need a way to talk.
2. In the **shared memory** model, a region of memory is created and mapped into the address space of both processes.
3. After that mapping, both processes simply read and write ordinary memory locations, so the transfer is very fast.
4. The OS is involved only when the shared region is set up. It is not involved in every exchange, which is why shared memory is the fastest IPC method.
5. The catch is synchronization: both processes can touch the same bytes at the same time, so they must use semaphores or locks to avoid corrupting the data.
6. In the **message passing** model, processes exchange messages through the kernel, using `send(message)` and `receive(message)`.
7. Every message is copied by the kernel, so it is slower than shared memory, but no manual synchronization is needed for the transfer itself.
8. Message passing works across machines, while shared memory only works on the same machine.
9. A message passing link can be **direct**, where the sender names the receiver, or **indirect**, where both use a shared mailbox.
10. Choosing between them is a trade off: shared memory for speed on one machine, message passing for safety and for distributed systems.

### Diagram (both models)
```
SHARED MEMORY                      MESSAGE PASSING
┌───────────┐  ┌───────────┐       ┌───────────┐        ┌───────────┐
│ Process A │  │ Process B │       │ Process A │        │ Process B │
└─────┬─────┘  └─────┬─────┘       └─────┬─────┘        └─────┬─────┘
      │              │                   │  send()            ^  receive()
      v              v                   v                    │
  ┌───────────────────────┐          ┌──────────────────────────────┐
  │   shared memory area  │          │   kernel message queue       │
  └───────────────────────┘          └──────────────────────────────┘
```

### Comparison
| Basis | Shared memory | Message passing |
|---|---|---|
| Speed | Very fast | Slower, kernel copies |
| Synchronization | Needed, done by programmer | Handled by the kernel |
| Across machines | No | Yes |
| Ease of use | Harder | Easier |

*In short:* shared memory is fast but needs locking, message passing is slower but safer and works across machines.

---

## Q.4 a) Discuss in detail the multithreading model, its advantages and disadvantages with suitable illustration. [7]

### Definition
Multithreading is the ability of a process to contain more than one flow of control. Each flow is a thread, and all threads of a process share its code, data and open files, but each has its own program counter, registers and stack.

### Points
1. A **thread** is the smallest unit of execution that the scheduler can run. It is often called a lightweight process.
2. Threads of one process share the heap, global variables and open files, so they can communicate without any IPC mechanism.
3. Each thread keeps its own stack and program counter, so each one remembers where it is in its own code.
4. **Responsiveness**: in an interactive program, one thread can keep the user interface alive while another thread does a long calculation.
5. **Resource sharing**: threads share memory by default, so they need no shared memory setup or message passing to exchange data.
6. **Economy**: creating a thread is much cheaper than creating a process, and context switching between threads of one process is faster because the address space does not change.
7. **Scalability**: on a multiprocessor machine, threads of one process can run truly in parallel on different CPUs.
8. The three **multithreading models** decide how user threads map to kernel threads: many-to-one, one-to-one and many-to-many.
9. **Many-to-one** is efficient but one blocking call blocks all threads, and it cannot use multiple CPUs.
10. **One-to-one** gives true parallelism and no blocking problem, but creating a kernel thread for every user thread is expensive.
11. **Many-to-many** multiplexes many user threads onto a smaller number of kernel threads, which balances both, but it is the hardest to implement.
12. **Disadvantages**: threads share memory, so a bug in one thread can corrupt data used by another, and debugging a multithreaded program is much harder than debugging a single threaded one.

### Diagram (many-to-many model)
```
USER THREADS      T1   T2   T3   T4   T5
                   \    |    |    /    /
                    \   |    |   /    /
KERNEL THREADS        K1     K2      K3
```

### Comparison
| Model | Mapping | Parallel on multi CPU | Main problem |
|---|---|---|---|
| Many-to-one | Many user to one kernel | No | One block stops all |
| One-to-one | One user to one kernel | Yes | Thread creation cost |
| Many-to-many | Many user to many kernel | Yes | Complex to implement |

*In short:* multithreading gives responsiveness, sharing, economy and scalability, and the three models differ only in how user threads are tied to kernel threads.

---

## Q.4 b) Explain five different scheduling criteria used in the computing scheduling mechanism. [5]

### Definition
Scheduling criteria are the measures used to compare CPU scheduling algorithms. No single algorithm wins on all of them, so the OS picks the one that suits its purpose.

### Points
1. **CPU utilization**: the fraction of time the CPU is doing useful work. It should be as close to 100 percent as possible.
2. **Throughput**: the number of processes completed per unit time. Higher throughput means more work finished.
3. **Turnaround time**: the total time from the moment a process is submitted to the moment it finishes, including waiting, running and I/O.
4. **Waiting time**: only the time spent waiting in the ready queue. A scheduler cannot change the burst time, so it tries to reduce this.
5. **Response time**: the time from submission to the first response, which matters most in interactive systems.
6. These criteria conflict. Making response time small usually means more context switches, which lowers throughput.
7. Throughput and utilization favour keeping the CPU busy, while turnaround and waiting time favour the individual process.
8. Real systems therefore optimize an average, for example minimum average waiting time, rather than every process separately.
9. Interactive systems care about response time, while batch systems care about throughput and turnaround.
10. A fair algorithm also avoids starvation, so no process waits forever.

### Comparison
| Criterion | Meaning | Goal |
|---|---|---|
| CPU utilization | CPU busy fraction | Maximize |
| Throughput | Processes finished per unit time | Maximize |
| Turnaround time | Submit to finish | Minimize |
| Waiting time | Time in ready queue | Minimize |
| Response time | Submit to first reply | Minimize |

*In short:* the five criteria are utilization, throughput, turnaround, waiting and response time, and a scheduler trades one against another.

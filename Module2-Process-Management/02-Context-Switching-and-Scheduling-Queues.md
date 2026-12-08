# 02. Context Switching and Process Scheduling Queues (Long, Medium, Short Term)

Covers syllabus group 2.2 (context switching) and group 2.3 (process scheduling: long term, medium term and short term schedulers). Also gives the scheduling queues that the 2.3 answer needs.

---

## 2.2.1 Context Switching

### Definition
A context switch is the act of saving the state (context) of the currently running process into its PCB and loading the saved state of the next process from its PCB, so that the CPU can start or resume that process.

### Points
1. The **context** of a process means its program counter, CPU registers, process state and memory management information, that is, everything needed to continue it later.
2. When the CPU switches from process P1 to process P2, the kernel saves the registers of P1 in PCB1, then reloads the registers of P2 from PCB2. This is the whole idea of a context switch.
3. A context switch happens when the running process is preempted by the timer interrupt, when it makes a system call and blocks for I/O, when a higher priority process arrives (preemptive scheduling), or when it terminates.
4. Context switch time is **pure overhead**, because during the switch the system does no useful user work. Typical times are from 1 microsecond to 1000 microseconds (1 millisecond).
5. The cost depends heavily on hardware support. If the CPU has multiple sets of registers, the switch is just a change of the register set pointer, which is very fast. If there is only one set, all registers must be copied to memory, which is slow.
6. The cost also depends on the operating system and on how much memory management state (page tables, TLB contents) must be reloaded. Flushing the TLB makes the next process slower for a while.
7. A context switch does not change the process state by itself. The scheduler decides which process runs next, and the context switch only performs the mechanical save and load.
8. A **mode switch** (user mode to kernel mode) is not the same as a context switch. A system call does a mode switch but may return to the same process without any context switch.
9. Real life analogy: a single doctor (CPU) treating many patients (processes). Before moving to the next patient, the doctor writes the current patient notes (save context) and reads the next patient file (load context). The writing and reading time is wasted treatment time (overhead).
10. Designers reduce context switch cost by using faster hardware, by keeping the working set of registers small, and by avoiding unnecessary switches, for example with larger time quanta or with thread level switching instead of process level switching.

### Diagram (context switch between two processes)
```
   process P1                    kernel                    process P2
   ──────────                    ──────                    ──────────
   running
      |
      | interrupt or system call (P1 must stop)
      v
                        save state of P1 into PCB1
                        (PC, registers, state = ready)
                                  |
                        scheduler selects P2
                                  |
                        load state of P2 from PCB2
                        (PC, registers, state = running)
                                  |
                                  v
                                                          running
   time ──────────────────────────────────────────────────────────>
                    <---- context switch time (overhead) ---->
```

### Diagram (PCB save and load)
```
   PCB1                        CPU registers                 PCB2
   ┌──────────┐                 ┌─────────┐                ┌──────────┐
   │ PC = 102 │<── save ────────│  P1     │                │ PC = 250 │
   │ regs     │                 │  state  │                │ regs     │
   │ state=R  │                 └─────────┘                │ state=R  │
   └──────────┘                      ^                     └──────────┘
                                     │ load
                                     └──────────────────── P2
```

### Table (what is saved and what happens)
| Step | Action | Where |
|---|---|---|
| 1 | Interrupt or system call stops the running process | hardware |
| 2 | Save PC and all CPU registers of the old process | into old PCB |
| 3 | Change old process state to ready or waiting | in old PCB |
| 4 | Scheduler picks the next process from the ready queue | kernel |
| 5 | Load PC and registers of the new process | from new PCB |
| 6 | New process state becomes running and execution starts | CPU |

### Comparison table (context switch vs mode switch)
| Point | Context switch | Mode switch |
|---|---|---|
| Meaning | Change of the process that is running | Change of CPU privilege level |
| Saves registers | Yes, full CPU state | Only the mode bit changes |
| Process changes | Yes, P1 to P2 | No, same process continues |
| Cost | High (microseconds) | Very low (a few instructions) |
| Caused by | Preemption, I/O block, termination | System call, interrupt, trap |

*In short:* A context switch saves the old process registers into its PCB and loads the new process registers, and this time is pure overhead.

---

## 2.3.1 Scheduling Queues

### Definition
Scheduling queues are the lists in which the OS keeps the PCBs of processes: the job queue holds all processes in the system, the ready queue holds processes in memory that are ready to run, and device queues hold processes waiting for a particular device.

### Points
1. **Job queue**: the set of all processes in the system, including those still on disk waiting to be brought into memory.
2. **Ready queue**: the set of processes that are in main memory, ready and waiting for the CPU. It is usually kept as a linked list, and its header has pointers to the first and last PCB.
3. **Device queue**: the set of processes waiting for a particular I/O device, for example the disk queue or the printer queue. Every device has its own queue.
4. A new process first goes into the ready queue. It runs for a while, then it may be interrupted and go back to the ready queue, or it may ask for I/O and go to a device queue, or it may create a child and wait for it.
5. When an I/O request is completed, the process moves from the device queue back to the ready queue. This cycle repeats until the process terminates.
6. Processes migrate among these queues all the time, and the OS must select a process from a queue whenever a decision point comes.
7. Real life analogy: a bank. The job queue is all customers inside and outside the bank, the ready queue is the line at the counter, and the device queue is the line at the ATM.

### Diagram (queuing diagram of process scheduling)
```
              ┌──────────────┐
   new ──────>│  ready queue │───────────> CPU ───────────> exit
              └──────────────┘               │
                     ^                       │
                     │                       │ I/O request
       I/O completion│                       v
                     │              ┌──────────────────┐
                     └──────────────│   device queue   │
                                    │ (disk, printer)  │
                                    └──────────────────┘
```

*In short:* Job queue holds all processes, ready queue holds the ones waiting for CPU, and device queues hold the ones waiting for I/O.

---

## 2.3.2 Long Term, Medium Term and Short Term Scheduling

### Definition
Scheduling is the activity of choosing which process should be admitted into memory or given the CPU. The long term scheduler admits jobs from disk into memory, the medium term scheduler swaps processes between memory and disk, and the short term scheduler selects a ready process and gives it the CPU.

### Points
1. **Long term scheduler (job scheduler)** picks processes from the job pool (jobs on disk) and loads them into main memory, where they become ready. It runs rarely, so it can afford to be slow and careful.
2. The long term scheduler controls the **degree of multiprogramming**, that is, how many processes are in memory at one time. If it admits too many, memory is crowded; if it admits too few, the CPU sits idle.
3. The long term scheduler should pick a **good mix of I/O bound and CPU bound processes**. If all admitted processes are I/O bound, the CPU stays idle; if all are CPU bound, the I/O devices stay idle. In time sharing systems like UNIX there is often no long term scheduler at all, and every new process is put into memory directly.
4. **Short term scheduler (CPU scheduler)** picks one process from the ready queue and gives it the CPU. It runs on every timer tick and on every I/O completion, so it must be very fast, of the order of milliseconds.
5. **Medium term scheduler** does **swapping**. When memory becomes over crowded or the system is thrashing, it removes a process from memory and puts it on disk (swap out), and later brings it back (swap in). The process is then in the suspended state.
6. The medium term scheduler is a solution to the problem of too high a degree of multiprogramming. It reduces the number of processes in memory and improves the mix of CPU and I/O activity.
7. The long term scheduler decides **which program to run next**, the medium term decides **which process to remove for a while**, and the short term decides **which ready process to run right now**.
8. Real life analogy: a college canteen. The long term scheduler is the gatekeeper who decides how many students may enter, the medium term scheduler is the person who asks some students to wait outside when it gets crowded, and the short term scheduler is the counter person who calls the next student in the queue.
9. All three schedulers work on the same PCB queues, but at different speeds and with different goals: throughput and mix for the long term, memory load for the medium term, and response time for the short term.

### Diagram (three schedulers in the queuing diagram)
```
  job pool (disk)
  ┌────────────┐
  │ P4  P5  P6 │
  └─────┬──────┘
        │  LONG TERM SCHEDULER (admit, controls degree of multiprogramming)
        v
  ┌──────────────┐   SHORT TERM SCHEDULER    ┌─────┐
  │  ready queue │──────────────────────────>│ CPU │
  └──────────────┘<──────────────────────────└─────┘
        ^  │        interrupt / time over        │
        │  └─────────────────────────────────────┘
        │
        │  MEDIUM TERM SCHEDULER (swap out / swap in)
        v
  ┌──────────────────┐
  │ swap space (disk)│   suspended processes
  └──────────────────┘
```

### Comparison table (long term vs medium term vs short term)
| Point | Long term scheduler | Medium term scheduler | Short term scheduler |
|---|---|---|---|
| Other name | Job scheduler | Swapper | CPU scheduler |
| Selects | Job from job pool on disk | Process from memory to swap out or in | Process from ready queue |
| Main job | Admits process into memory | Swaps process between memory and disk | Gives the CPU to a ready process |
| Speed | Slowest (seconds to minutes) | Medium | Fastest (milliseconds) |
| Frequency | Rarely | When memory is over crowded | Very often (every interrupt, every tick) |
| Controls | Degree of multiprogramming | Reduces the degree of multiprogramming | Which process runs now |
| Effect on state | new to ready | ready to ready suspended, and back | ready to running |
| Present in | Batch systems | Systems with swapping | All systems |
| Goal | Good mix of I/O bound and CPU bound | Free memory and improve the mix | Good response time and CPU utilization |

### Example
A batch system receives 10 jobs. The long term scheduler admits 4 of them into memory (degree of multiprogramming = 4). One of them becomes very memory hungry, so the medium term scheduler swaps it out to disk and later swaps it back in. Among the remaining ready processes the short term scheduler gives the CPU to one process for one time slice, then to another, and so on.

*In short:* Long term admits jobs to memory, medium term swaps them out and in, short term picks the next one for the CPU.

---

## 2.3.3 Extra Points Often Asked With This Topic

### Points
1. **Dispatcher**: the module that actually gives the CPU to the process chosen by the short term scheduler. It does the context switch, switches to user mode and jumps to the right place in the program.
2. **Dispatch latency**: the time taken by the dispatcher to stop one process and start another. It should be as small as possible.
3. **Preemptive vs non preemptive scheduling**: in preemptive scheduling the OS can take the CPU away from a running process; in non preemptive scheduling the process keeps the CPU until it blocks or finishes.
4. **Time quantum**: the fixed time for which a process is allowed to run in round robin scheduling. When it expires, the process is preempted and goes back to the ready queue.
5. **CPU utilization and throughput**: the goals the schedulers try to improve. The short term scheduler affects response time most, the long term scheduler affects throughput and the mix most.

*In short:* Dispatcher performs the switch, dispatch latency is its cost, and preemption plus time quantum is how the short term scheduler regains the CPU.

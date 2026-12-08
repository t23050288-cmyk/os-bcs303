# 6. Scheduling Basics: Scheduling Criteria and the CPU/I-O Burst Cycle

Covers: "Explain five different scheduling criteria used in the computing scheduling mechanism" (MODEL Q4b),
"What are scheduling criteria, explain CPU/I-O burst cycle" (D23B Q5a), plus the base ideas that every
scheduling numerical answer needs: ready queue, short term scheduler, dispatcher, dispatch latency,
preemptive and non preemptive scheduling.

---

## 6.1 Why CPU Scheduling Is Needed

### Definition
CPU scheduling is the activity of the operating system that decides **which process in the ready queue
gets the CPU next**, and for how long.

### Points
1. The CPU is one of the costliest resources, so it must not sit idle while some process could run.
2. A process does not use the CPU continuously. It does some CPU work, then waits for I/O, then does more
   CPU work. So at any moment many processes are only waiting for I/O and are not using the CPU.
3. Multiprogramming keeps several processes in memory, so when the running process waits for I/O the OS can
   give the CPU to another ready process. This raises CPU utilization.
4. The OS keeps all ready processes in a **ready queue**. A new process joins this queue when it arrives,
   and re-joins it after its I/O is done.
5. The **short term scheduler** (CPU scheduler) picks one process from the ready queue and gives it the CPU.
   It runs very often, so it must be very fast.
6. When the running process must wait (for I/O, or for a child, or because it was preempted), the scheduler
   is called again and the CPU is handed to another process.
7. This whole study is called **CPU scheduling** or **processor scheduling**, and the rule the scheduler uses
   is called the **scheduling algorithm** or **scheduling policy**.
8. Real life analogy: a single ticket counter (CPU) and a line of customers (ready queue). The person at the
   counter serves one customer at a time, and the rule used to pick the next customer is the algorithm.

### Diagram
```
              +-------------+
 new process  |   ready     |  <---- process returns after I/O
 ------------>|   queue     |<---------------+
              +-------------+                |
                     |                       |
                     | short term scheduler  |
                     v                       |
              +-------------+          +-----+------+
              |     CPU     |          |  I/O queue |
              +-------------+          +------------+
                     |                       ^
                     +--- I/O request -------+
```
Diagram is called the **queuing diagram** of process scheduling.

*In short:* CPU scheduling = picking the next process from the ready queue so the CPU is never idle.

---

## 6.2 Q.4 b) Explain five different scheduling criteria used in the computing scheduling mechanism. [5]

### Definition
Scheduling criteria are the **measurable goals** (numbers) that the OS uses to judge and compare one CPU
scheduling algorithm with another. The common criteria are CPU utilization, throughput, turnaround time,
waiting time and response time.

### Points
1. **CPU utilization:** the percentage of time the CPU is doing useful work. We want it as **high** as
   possible (ideally 100 percent, in practice 40 to 90 percent). Idle CPU means wasted money.
2. **Throughput:** the number of processes **completed per unit time**. We want it as **high** as possible.
   If 10 processes finish in 1 second, throughput is 10 processes per second.
3. **Turnaround time:** the total time from the **arrival** of a process to its **completion**. It includes
   waiting in the ready queue, waiting for I/O, and actually running. We want it as **low** as possible.
4. **Waiting time:** the total time a process spends **waiting in the ready queue** only. It does not include
   running time or I/O time. We want it as **low** as possible. This is the number almost every VTU
   numerical asks for.
5. **Response time:** in an interactive system, the time from when a request was submitted to when the
   **first response** is produced (not the full answer). We want it as **low** as possible, because a user
   hates to stare at a frozen screen.
6. **Two useful formulas:** turnaround time = completion time minus arrival time, and waiting time =
   turnaround time minus burst time. These two lines are used in every numerical.
7. **Optimization direction matters:** we maximize CPU utilization and throughput, and we minimize turnaround
   time, waiting time and response time. In most cases minimizing the average waiting time is taken as the
   main aim.
8. **Trade off:** these goals fight with each other. A very small time quantum in Round Robin gives a very
   good response time, but it adds many context switches, so throughput falls. That is why no single
   algorithm is best for every system.
9. **Which criterion suits which system:** batch systems care about throughput and turnaround time,
   interactive systems care about response time, and real time systems care about meeting deadlines.
10. **Real life analogy:** a hospital. CPU utilization = how busy the doctor is, throughput = patients
    treated per hour, turnaround = total time a patient spends in the hospital, waiting time = time spent in
    the waiting hall only, response time = how quickly the nurse first speaks to the patient.

### Diagram (where each time is measured)
```
arrival            first run on CPU            completion
   |                     |                         |
   |<-- ready queue ---->|                         |
   |<-------- waiting time (ready queue only) --->|
   |                     |<----- burst time ------>|
   |<--------------- turnaround time ------------->|
   |<-- response time -->|
```

### Comparison table
| Criterion | What it measures | Formula | We want it |
|---|---|---|---|
| CPU utilization | How busy the CPU is | (busy time / total time) x 100 | High |
| Throughput | Work finished per unit time | processes completed / time | High |
| Turnaround time | Arrival to completion | completion - arrival | Low |
| Waiting time | Time in ready queue only | turnaround - burst | Low |
| Response time | Request to first response | first response - arrival | Low |

*In short:* Five criteria: utilization and throughput up, turnaround, waiting and response time down.

---

## 6.3 Q.5 a) What are scheduling criteria, explain the CPU/I-O burst cycle. [8]

### Definition
The **CPU/I-O burst cycle** is the repeated pattern of a process: it executes on the CPU for some time
(a CPU burst), then waits for I/O (an I/O burst), then again executes on the CPU, and so on until it
terminates. Scheduling criteria are the measurable goals used to compare scheduling algorithms.

### Points
1. A process **never uses the CPU in one stretch**. Its life is a series of CPU bursts separated by I/O
   bursts. The last burst always ends with a system call that terminates the process.
2. A **CPU burst** is the time the process spends executing instructions on the CPU. An **I/O burst** is the
   time it spends waiting for a device (disk read, keyboard input, network packet).
3. The pattern looks like: CPU burst, then I/O burst, then CPU burst, then I/O burst, and so on. The first
   and last bursts are CPU bursts.
4. **CPU bound process:** very few, very long CPU bursts, and little I/O. Example: a program doing a long
   mathematical calculation or image rendering.
5. **I/O bound process:** many short CPU bursts and a lot of I/O waiting. Example: a text editor, a browser
   or a process copying a file.
6. The **burst duration histogram** (frequency curve) of a real system shows that most CPU bursts are very
   short and only a few are long. This is the famous exponential or hyper-exponential curve.
7. Because short bursts are the majority, a scheduling algorithm that **favours short jobs** (SJF, SRTF)
   reduces the average waiting time a lot. That is exactly why SJF is called optimal.
8. Because processes keep leaving the CPU for I/O, the OS gets a chance to run another process. This is the
   base of multiprogramming and of CPU scheduling.
9. When a burst ends, the OS must decide again. If the process only used part of its time slice, it goes
   back to the ready queue; if it asked for I/O, it goes to the I/O queue.
10. **Real life analogy:** a student studying (CPU burst) and then waiting for a book from the library (I/O
    burst), then studying again. The study periods are the CPU bursts and the library waits are the I/O
    bursts.

### Diagram (the burst cycle)
```
 load   wait for  run    wait for  run    wait for  run    end
 store  I/O       CPU    I/O       CPU    I/O       CPU
  |       |        |       |        |       |        |      |
  v       v        v       v        v       v        v      v
+------+------+---------+------+---------+------+---------+------+
| load | I/O  |  CPU    | I/O  |  CPU    | I/O  |  CPU    | exit |
|      | burst|  burst  | burst|  burst  | burst|  burst  |      |
+------+------+---------+------+---------+------+---------+------+
   <-------- one CPU/I-O burst cycle repeats -------------------->
```

### Diagram (burst duration frequency curve)
```
number
of
bursts |*
       |**
       |****
       |  *******
       |        ***********
       |                  ****************
       +--------------------------------------> burst duration
        short bursts are many, long bursts are few
```

### Comparison table
| Point | CPU bound process | I/O bound process |
|---|---|---|
| CPU bursts | Few and long | Many and short |
| I/O bursts | Few | Many |
| CPU utilization | High while running | Low while running |
| Example | Long calculation, video encoding | Editor, browser, file copy |
| Effect on scheduler | Needs long slices | Needs fast response |

*In short:* A process alternates CPU bursts and I/O bursts, most bursts are short, so favour short jobs.

---

## 6.4 Preemptive and Non Preemptive Scheduling (supporting idea)

### Definition
**Non preemptive** scheduling lets the running process keep the CPU until it finishes or blocks for I/O.
**Preemptive** scheduling can take the CPU away from a running process (on arrival of a higher priority
process or when its time quantum expires) and give it to another process.

### Points
1. Non preemptive is simple and has no cost of forced switching, but one long process can block everybody.
2. Preemptive is used in almost all modern systems (Windows, Linux) because it gives good response time.
3. Preemption happens at four events: a process moves from running to waiting (I/O request), from running to
   ready (interrupt or quantum expiry), from waiting to ready (I/O completion), or when a process terminates.
4. In non preemptive scheduling, the scheduler runs only at event 1 and event 4 (the process gives up the
   CPU by itself).
5. Preemption costs context switching overhead, and it needs care with shared data (this leads to the
   critical section problem in Module 3).
6. FCFS, SJF and non preemptive priority are non preemptive. SRTF, RR and preemptive priority are preemptive.

### Comparison table
| Point | Non preemptive | Preemptive |
|---|---|---|
| CPU taken back | No | Yes |
| Response time | Poor for long jobs | Good |
| Overhead | Low | Higher (context switches) |
| Race conditions | Rare | Possible |
| Examples | FCFS, SJF, priority (non preemptive) | SRTF, RR, priority (preemptive) |

*In short:* Non preemptive waits for the process to give up the CPU, preemptive can snatch the CPU back.

---

## 6.5 Scheduler, Dispatcher and Dispatch Latency (supporting idea)

### Definition
The **scheduler** chooses the next process. The **dispatcher** is the module that actually hands over the
CPU to that process. **Dispatch latency** is the time the dispatcher takes to stop one process and start
another.

### Points
1. Dispatcher work = context switch (save old registers, load new registers), switch to user mode, jump to
   the proper place in the new program.
2. Dispatch latency must be small, because it is pure overhead: no useful work is done during it.
3. A context switch costs typically a few microseconds, but in a RR system with a tiny quantum this cost
   becomes significant.
4. Long term scheduler picks jobs from the job pool (disk) into memory. Medium term scheduler does swapping.
   Short term scheduler picks from ready queue (this is the CPU scheduler).
5. Because the short term scheduler runs at every switch, it must be very fast; the long term scheduler runs
   rarely, so it can be slow and clever.

*In short:* Scheduler decides, dispatcher does, dispatch latency is the cost of the handover.

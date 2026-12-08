# 7. CPU Scheduling Algorithms: Theory (FCFS, SJF, SRTF, Priority, RR, Multilevel Queue)

Covers: "Discuss with example, the FCFS and RR scheduling algorithm" (D23B Q5b),
"Discuss Multilevel Queue Scheduling Algorithm" (D25 Q3b), and the theory of every algorithm that appears in
the numerical questions: FCFS, SJF (non preemptive), SRTF (preemptive SJF), Priority, Round Robin,
Multilevel Queue and Multilevel Feedback Queue.

Every number in the examples below is copied from the verified calculation sheet (sections A, C, E, F, K).

---

## 7.1 The Algorithms at a Glance

### Definition
A CPU scheduling algorithm is the rule that the short term scheduler follows to choose the next process from
the ready queue.

### Points
1. **FCFS:** first come first served, the process that arrived first runs first. Non preemptive.
2. **SJF:** shortest job first, the process with the smallest next CPU burst runs next. Non preemptive.
3. **SRTF:** shortest remaining time first, preemptive SJF. A new arrival with a shorter remaining time takes
   the CPU immediately.
4. **Priority:** the process with the highest priority runs next. Can be preemptive or non preemptive.
5. **Round Robin:** each process gets the CPU for one fixed time slice (time quantum), then goes to the back
   of the ready queue. Preemptive by design.
6. **Multilevel Queue:** the ready queue is split into several permanent queues (system, interactive, batch)
   with different priorities and different algorithms inside each queue.
7. **Multilevel Feedback Queue:** like multilevel queue, but a process can move between queues depending on
   its behaviour.
8. Two things decide the nature of an algorithm: **selection function** (which process to pick) and
   **decision mode** (preemptive or non preemptive).

### Comparison table
| Algorithm | Picks the process with | Preemptive | Main problem |
|---|---|---|---|
| FCFS | Earliest arrival | No | Convoy effect |
| SJF | Smallest burst | No | Starvation of long jobs, burst not known |
| SRTF | Smallest remaining time | Yes | More context switches |
| Priority | Highest priority | Both | Starvation, needs aging |
| RR | Next in queue, quantum limited | Yes | Quantum choice |
| Multilevel Queue | Highest priority queue first | No (usually) | Rigid, no movement |
| MLFQ | Highest queue, feedback | Yes | Complex to tune |

*In short:* Each algorithm is just a different rule for picking the next process.

---

## 7.2 Q.5 b) Discuss with example, the FCFS and RR scheduling algorithm. [7]

### Definition
**FCFS (First Come First Served)** gives the CPU to the process that requested it first, in arrival order,
and never takes the CPU back until the process finishes or blocks.
**RR (Round Robin)** is FCFS plus preemption: every process gets the CPU for at most one time quantum, and
then it is put at the tail of the ready queue.

### Points on FCFS
1. It is the simplest algorithm: a single FIFO queue. When the CPU becomes free, the process at the head of
   the queue gets it.
2. It is **non preemptive**. Once a process starts, it keeps the CPU until it terminates or asks for I/O.
3. Waiting time can be very large. If one big process arrives first, every small process behind it waits for
   the whole big burst. This is the **convoy effect**: short processes wait behind one long process, like
   small cars stuck behind a slow truck on a single road.
4. It is easy to implement with a queue, and it has no starvation because every process is served in turn.
5. Average waiting time is usually not minimum, and it depends heavily on arrival order.

### Points on Round Robin
6. RR is designed for **time sharing** systems. A small time unit, the **time quantum** or time slice, is
   fixed (for example 2 ms or 4 ms).
7. The ready queue is treated as a **circular queue**. The scheduler takes the first process, gives it the
   CPU for one quantum, and if it is not finished it is preempted and put at the tail.
8. If a process finishes inside its quantum, it leaves the system, and if it asks for I/O it leaves the queue.
9. If the quantum is **very large**, RR behaves like FCFS. If the quantum is **very small**, every switch is
   overhead, so throughput falls. A good quantum is large compared to context switch time but small enough
   for good response (a rule of thumb is 80 percent of bursts should finish inside one quantum).
10. RR gives the best **response time** among these simple algorithms and it has no starvation, but average
    turnaround time is usually worse than SJF.

### Example 1: FCFS on this table
### Given
{{GIVEN:A}}

Convention used in every answer: turnaround time = completion minus arrival, waiting time = turnaround minus
burst.

### Gantt chart (FCFS)
```
{{GANTT:A:FCFS}}
```

### Table (FCFS)
{{TABLE:A:FCFS}}

### Result (FCFS)
{{RESULT:A:FCFS}}

### Example 2: Round Robin with q = 2 on the same table
### Step-by-step (RR q = 2)
1. At time 0 only P1 is in the queue, so P1 runs 0 to 2 and is sent back (7 left).
2. P2 runs 2 to 4 (2 left), P3 runs 4 to 6 (7 left), then P1 6 to 8 (5 left), P4 8 to 10 (3 left).
3. P2 finishes at 12, P3 gets 12 to 14, P1 14 to 16, P4 16 to 18, P3 18 to 20, P1 20 to 22.
4. P4 finishes at 23, P3 runs 23 to 25, P1 25 to 26, and P3 finishes the last unit at 27.

### Gantt chart (RR q = 2)
```
{{GANTT:A:RR q=2}}
```

### Table (RR q = 2)
{{TABLE:A:RR q=2}}

### Result (RR q = 2)
{{RESULT:A:RR q=2}}

### Comparison table
| Point | FCFS | Round Robin |
|---|---|---|
| Preemption | No | Yes (after each quantum) |
| Queue type | Simple FIFO | Circular queue |
| Response time | Poor (can be very long) | Good and bounded |
| Waiting time | Depends on arrival order | Fairly shared |
| Overhead | Very low | Context switch per quantum |
| Starvation | No | No |
| Best for | Batch systems | Time sharing and interactive systems |

*In short:* FCFS is a plain queue with no preemption, RR is the same queue with a time quantum and preemption.

---

## 7.3 FCFS (First Come First Served) in Detail

### Definition
FCFS is the simplest non preemptive scheduling algorithm. The process that arrives first is served first,
exactly like a queue at a ticket counter.

### Points
1. Implemented with a FIFO queue. New arrivals are added at the tail, the CPU is given to the head.
2. Non preemptive, so it is safe from race conditions caused by preemption and needs no timer.
3. **Convoy effect:** one CPU bound process with a long burst makes all short and I/O bound processes wait.
   Because I/O bound processes are short, they suffer the most, and I/O devices then sit idle.
4. Average waiting time is often high and is sensitive to arrival order. Putting the longest job first gives
   the worst result.
5. No starvation: every process is eventually served in arrival order.
6. Suitable for batch systems where user interaction does not matter.
7. Waiting time for a process = sum of burst times of all processes before it (when all arrive at 0).
8. Example below shows the effect: P1 (9 units) runs first, so P2, P3, P4 wait 8, 11 and 19 units.

### Example
### Given
{{GIVEN:A}}

### Step-by-step
1. Arrival order is P1, P2, P3, P4, so the order of service is the same.
2. P1 runs 0 to 9, then P2 9 to 13, then P3 13 to 22, then P4 22 to 27.
3. P2 waits from 1 to 9 (8 units), P3 waits 2 to 13 (11 units), P4 waits 3 to 22 (19 units).
4. P1 waits 0 because it arrived first and got the CPU at once.

### Gantt chart
```
{{GANTT:A:FCFS}}
```

### Table
{{TABLE:A:FCFS}}

### Result
{{RESULT:A:FCFS}}

The long first burst of P1 is the reason P4 waited 19 units. This is the convoy effect.

*In short:* FCFS serves in arrival order, is non preemptive, and suffers from the convoy effect.

---

## 7.4 SJF (Shortest Job First, Non Preemptive)

### Definition
SJF picks the ready process whose **next CPU burst is the shortest**. Once chosen, the process runs to
completion (non preemptive).

### Points
1. SJF gives the **minimum average waiting time** for a given set of processes, so it is called the optimal
   algorithm.
2. The catch: the length of the next CPU burst **cannot be known in advance**. It is only predicted, usually
   as an exponential average of the previous bursts.
3. Ties are broken by FCFS (arrival order).
4. A long job can starve if short jobs keep arriving. In an interactive system this is dangerous, because the
   long job may never run.
5. It is used in long term (batch) scheduling where the job time limit is declared by the user, so the burst
   is roughly known.
6. Because it is non preemptive, a running job is never interrupted, so the number of context switches stays
   low.
7. Formula for prediction: next burst = alpha x (last actual burst) + (1 minus alpha) x (previous prediction).
8. Compare with FCFS on the same data below: the average waiting time falls sharply.

### Example (all four processes arrive at time 0)
### Given
{{GIVEN:K}}

### Step-by-step
1. All processes arrive at 0, so SJF simply orders them by burst: P3 (3), P4 (5), P2 (6), P1 (18).
2. P3 runs 0 to 3, P4 3 to 8, P2 8 to 14, P1 14 to 32.
3. Waiting time of a process here = start time, because arrival is 0 for all.

### Gantt chart (SJF)
```
{{GANTT:K:SJF}}
```

### Table (SJF)
{{TABLE:K:SJF}}

### Result (SJF)
{{RESULT:K:SJF}}

### Compare with FCFS on the same table
### Gantt chart (FCFS, for comparison)
```
{{GANTT:K:FCFS}}
```

### Table (FCFS, for comparison)
{{TABLE:K:FCFS}}

### Result (FCFS, for comparison)
{{RESULT:K:FCFS}}

SJF gives a much smaller average waiting time than FCFS on exactly the same data.

*In short:* SJF runs the shortest burst first, gives minimum average waiting time, but the burst must be
predicted and long jobs may starve.

---

## 7.5 SRTF (Shortest Remaining Time First, Preemptive SJF)

### Definition
SRTF is SJF with preemption. Whenever a new process arrives, the scheduler compares its burst with the
**remaining time** of the running process. If the new one is shorter, the running process is preempted.

### Points
1. It is the preemptive version of SJF, so it also aims at minimum average waiting time and usually beats
   non preemptive SJF when arrivals are spread out in time.
2. The scheduler must run at every arrival, so the overhead is higher.
3. A newly arrived short job gets the CPU immediately, which is very good for short interactive jobs.
4. Remaining time = burst time minus time already used. The comparison is always on remaining time, not on
   the original burst.
5. Long jobs suffer more than in SJF, because every short arrival can push them back. Starvation is possible.
6. If all processes arrive at the same time, SRTF gives exactly the same schedule as SJF.
7. In the example below, P1 is preempted at time 1 by P2 (4 units are shorter than the 8 left of P1), and P1
   resumes at 5 when P2 is over.

### Example
### Given
{{GIVEN:F}}

### Step-by-step
1. At 0 only P1 is present, so P1 starts. At 1, P2 arrives with burst 4 and P1 has 8 left, so P2 preempts P1.
2. At 2, P3 arrives with burst 9, which is longer than the 3 left of P2, so P2 continues and ends at 5.
3. At 5 the ready processes are P1 (8 left) and P3 (9 left), so P1 resumes and runs 5 to 13.
4. Then P3 runs 13 to 22.

### Gantt chart
```
{{GANTT:F:SRTF}}
```

### Table
{{TABLE:F:SRTF}}

### Result
{{RESULT:F:SRTF}}

*In short:* SRTF is preemptive SJF: compare remaining times at every arrival and preempt if the newcomer is
shorter.

---

## 7.6 Priority Scheduling

### Definition
In priority scheduling every process has a priority number, and the CPU is given to the ready process with
the highest priority. It may be preemptive or non preemptive.

### Points
1. Convention in VTU problems: a **smaller number means higher priority** unless the question says otherwise
   (for example D24 Q4b says higher number = higher priority). Always write the convention you use.
2. Non preemptive priority: the highest priority process simply runs to completion.
3. Preemptive priority: if a higher priority process arrives, the running process is preempted at once.
4. **Starvation (indefinite blocking):** a low priority process may wait forever if higher priority processes
   keep arriving. This is the main drawback.
5. **Aging** is the cure: increase the priority of a waiting process slowly with time, so it eventually gets
   the CPU.
6. Priorities can be defined internally (time limits, memory needs, ratio of CPU to I/O burst) or externally
   (importance of the user or the department).
7. Priority scheduling is used in real time systems, where the most urgent task must run first.
8. In the example below P1 has priority 3, P2 has 2, P3 has 1 (highest) and P4 has 4 (lowest), so the order
   is P1 first (it is the only one at time 0), then P3, P2, P4.

### Example (non preemptive, smaller number = higher priority)
### Given
{{GIVEN:C}}

### Step-by-step
1. At time 0 only P1 has arrived, so P1 runs 0 to 8.
2. At 8 the ready processes are P2 (priority 2), P3 (priority 1) and P4 (priority 4). P3 has the smallest
   number, so P3 runs 8 to 17.
3. Next P2 runs 17 to 21, and last P4 runs 21 to 26.

### Gantt chart
```
{{GANTT:C:Priority (non-preemptive, smaller=higher)}}
```

### Table
{{TABLE:C:Priority (non-preemptive, smaller=higher)}}

### Result
{{RESULT:C:Priority (non-preemptive, smaller=higher)}}

P4 has the lowest priority and therefore the longest waiting time, which is exactly the starvation risk.

*In short:* Priority runs the highest priority process first, and aging is used to stop starvation.

---

## 7.7 Round Robin (RR) in Detail

### Definition
Round Robin is a preemptive scheduling algorithm designed for time sharing. Each process gets the CPU for one
fixed **time quantum** and then goes to the tail of the circular ready queue.

### Points
1. The ready queue is a **circular queue**. The scheduler takes the head, sets a timer for one quantum and
   dispatches it.
2. If the process finishes before the quantum expires, it releases the CPU. If the quantum expires first, a
   timer interrupt occurs and the process is preempted and put at the tail.
3. Performance depends completely on the **size of the quantum**.
4. Quantum too large: RR degenerates into FCFS and response time becomes poor.
5. Quantum too small: too many context switches, so the CPU spends its time switching instead of working.
6. Typical quantum is 10 to 100 ms, and it should be large compared to the context switch time.
7. RR is fair, has no starvation and gives good response time, so it is the base of most time sharing systems.
8. Average turnaround time is usually worse than SJF, because every process is interrupted repeatedly.
9. In the example below with q = 2, every process gets the CPU in turn and the last unit of P3 finishes at
   time 27.

### Example (q = 2)
### Given
{{GIVEN:A}}

### Step-by-step
1. Queue at start: P1, P2, P3, P4 (arrivals at 0, 1, 2, 3).
2. P1 runs 0 to 2 (7 left) and joins the tail, P2 runs 2 to 4 (2 left), P3 runs 4 to 6 (7 left), P1 runs 6
   to 8 (5 left), P4 runs 8 to 10 (3 left).
3. P2 finishes at 12, then the rotation continues: P3, P1, P4, P3, P1, P4, P3, P1, P3, P1, P3.
4. P1 finishes at 26 and P3 finishes the last unit at 27.

### Gantt chart
```
{{GANTT:A:RR q=2}}
```

### Table
{{TABLE:A:RR q=2}}

### Result
{{RESULT:A:RR q=2}}

### Effect of the quantum (same data, q = 4, all arriving at 0)
### Given
{{GIVEN:E}}

### Gantt chart (RR q = 4)
```
{{GANTT:E:RR q=4}}
```

### Table (RR q = 4)
{{TABLE:E:RR q=4}}

### Result (RR q = 4)
{{RESULT:E:RR q=4}}

A bigger quantum lowers the number of switches, a smaller quantum improves the response time. That is the
central trade off of Round Robin.

*In short:* RR gives every process one quantum in turn, and the quantum size decides the balance between
overhead and response time.

---

## 7.8 Q.3 b) Discuss Multilevel Queue Scheduling Algorithm. [6]

### Definition
In multilevel queue scheduling the ready queue is **divided into several separate queues**, each with its own
priority and its own scheduling algorithm. A process is permanently placed in one queue (for example by its
type) and never moves to another queue.

### Points
1. A common split is five queues in priority order: system processes, interactive (foreground) processes,
   interactive editing processes, batch (background) processes, student processes.
2. Each queue has a **fixed priority**. A process in a higher priority queue always runs before any process in
   a lower priority queue. In the list above, system processes have the highest priority and student processes
   the lowest.
3. The algorithm **inside** a queue can be different for each queue. Foreground (interactive) queues usually
   use **Round Robin** so that response is quick, and background (batch) queues use **FCFS** because
   turnaround matters more than response there.
4. **Scheduling between queues** must also be defined. Two common methods:
   (a) **Fixed priority preemptive:** the CPU goes to the highest priority non empty queue, and a process of a
   lower queue is preempted if a higher queue becomes non empty. This can starve lower queues.
   (b) **Time slicing between queues:** each queue gets a fixed share of CPU time (for example 80 percent to
   the foreground RR queue and 20 percent to the background FCFS queue), which stops starvation.
5. Advantage: it matches the real nature of the workload. Different kinds of processes get different
   treatment, so both interactive users and batch jobs are handled well.
6. Advantage: it is simple to implement and low in overhead, because the queues are fixed and no process
   changes queue.
7. Disadvantage: it is **rigid**. A process cannot change its queue, so a batch process that becomes
   interactive, or a CPU bound process inside the interactive queue, cannot be moved.
8. Disadvantage: with fixed priority between queues, low priority queues can starve. Time slicing between
   queues reduces this but wastes CPU time when a queue is empty.
9. It is the base of the multilevel **feedback** queue, which removes the rigidity by allowing processes to
   move between queues.

### Diagram
```
        highest priority
   +---------------------------+
   | Queue 1: system processes |  RR (small quantum)
   +---------------------------+
   | Queue 2: interactive      |  RR
   +---------------------------+
   | Queue 3: interactive edit |  RR
   +---------------------------+
   | Queue 4: batch            |  FCFS
   +---------------------------+
   | Queue 5: student jobs     |  FCFS
   +---------------------------+
        lowest priority
        (a process never moves between queues)
```

### Comparison table
| Point | Multilevel Queue | Multilevel Feedback Queue |
|---|---|---|
| Movement between queues | Not allowed | Allowed |
| Design | Rigid, simple | Flexible, complex |
| Starvation | Possible in low queues | Reduced by feedback |
| Overhead | Low | Higher |

*In short:* Multilevel queue = separate fixed queues with different priorities and different algorithms, no
movement between queues.

---

## 7.9 Multilevel Feedback Queue (related idea, for completeness)

### Definition
Multilevel feedback queue scheduling is multilevel queue scheduling **with movement**: a process can be moved
to a lower priority queue if it uses too much CPU, and can be moved up if it waits too long.

### Points
1. A new process enters the highest priority queue. If it uses its full quantum there, it is demoted to the
   next lower queue.
2. If a process waits too long in a low queue, aging moves it up, which prevents starvation.
3. Short interactive jobs finish in the top queue and never go down, so response is excellent.
4. Long CPU bound jobs drift down to the lower queues, where they get bigger quanta and run with less
   interruption.
5. It is the most general algorithm, because it can be tuned to behave like SJF, like priority, or like RR.
6. It is defined by five parameters: number of queues, algorithm for each queue, method to decide when to
   promote, method to decide when to demote, and the method to choose which queue gets the CPU next.
7. It is the most complex to implement and tune, which is its only real drawback.

*In short:* Multilevel feedback queue allows processes to move up and down between queues, so it adapts to the
process behaviour.

---

## 7.10 Final Comparison of All Algorithms

### Comparison table
| Point | FCFS | SJF | SRTF | Priority | RR | Multilevel Queue |
|---|---|---|---|---|---|---|
| Selection | Arrival order | Shortest burst | Shortest remaining | Highest priority | Next in queue | Highest queue first |
| Preemptive | No | No | Yes | Both | Yes | Usually no |
| Starvation | No | Yes (long jobs) | Yes | Yes | No | Yes (low queues) |
| Average waiting time | High | Minimum | Minimum | Depends on priority | Moderate | Depends |
| Response time | Poor | Poor for long jobs | Good | Good | Very good | Good for high queues |
| Overhead | Lowest | Low | Medium | Medium | High (per quantum) | Medium |
| Main use | Batch | Batch | Batch, theory | Real time | Time sharing | Mixed workloads |

*In short:* No algorithm is best for everything: FCFS is simple, SJF is optimal on paper, RR is fair, priority
is urgent, multilevel queue handles a mixed workload.

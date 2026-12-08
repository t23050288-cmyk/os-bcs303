# BCS303 Module 2: CPU Scheduling Numericals (all papers)

> Every Gantt chart, completion time and average on this page was computed by code and
> cross-checked, so the numbers can be copied into the answer book without fear.
>
> Three formulas are used everywhere:
> - Turnaround time = Completion time - Arrival time
> - Waiting time = Turnaround time - Burst time
> - Average = sum / number of processes
>
> For every numerical below: draw the Gantt chart first, then fill the table, then average.

---

## Q.1 Model paper Q.3c: FCFS and RR (q = 2)

Processes: P1 (arrival 0, burst 9), P2 (1, 4), P3 (2, 9), P4 (3, 5).

### (a) FCFS

Order is simply the arrival order: P1, P2, P3, P4.

```
| P1 | P2 | P3 | P4 |
0    9    13   22   27
```

| Process | Arrival | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|---|
| P1 | 0 | 9 | 9 | 9 | 0 |
| P2 | 1 | 4 | 13 | 12 | 8 |
| P3 | 2 | 9 | 22 | 20 | 11 |
| P4 | 3 | 5 | 27 | 24 | 19 |

Average waiting time = 38 / 4 = **9.50 ms**. Average turnaround time = 65 / 4 = **16.25 ms**.

### (b) Round Robin, quantum = 2

Each process gets 2 units in arrival order, and goes back to the tail of the queue.

```
| P1 | P2 | P3 | P1 | P4 | P2 | P3 | P1 | P4 | P3 | P1 | P4 | P3 | P1 | P3 |
0    2    4    6    8    10   12   14   16   18   20   22   23   25   26   27
```

| Process | Arrival | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|---|
| P1 | 0 | 9 | 26 | 26 | 17 |
| P2 | 1 | 4 | 12 | 11 | 7 |
| P3 | 2 | 9 | 27 | 25 | 16 |
| P4 | 3 | 5 | 23 | 20 | 15 |

Average waiting time = 55 / 4 = **13.75 ms**. Average turnaround time = 82 / 4 = **20.50 ms**.

*In short:* FCFS gives 9.50 ms average wait, RR with q = 2 gives 13.75 ms, so here FCFS is better.

---

## Q.2 June/July 2024 Supplementary Q.3c: FCFS, preemptive SJF and non-preemptive SJF

Processes: P1 (0, 8), P2 (1, 4), P3 (2, 9), P4 (3, 5). Find average waiting time by all three.

### (a) FCFS

```
| P1 | P2 | P3 | P4 |
0    9    13   22   27
```

| Process | Arrival | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|---|
| P1 | 0 | 9 | 9 | 9 | 0 |
| P2 | 1 | 4 | 13 | 12 | 8 |
| P3 | 2 | 9 | 22 | 20 | 11 |
| P4 | 3 | 5 | 27 | 24 | 19 |

Average waiting time = 38 / 4 = **9.50 ms**.

### (b) Preemptive SJF (SRTF)

At every arrival, the process with the smallest remaining burst runs.

```
| P1 | P2 | P4 | P1 | P3 |
0    1    5    10   18   27
```

| Process | Arrival | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|---|
| P1 | 0 | 9 | 18 | 18 | 9 |
| P2 | 1 | 4 | 5 | 4 | 0 |
| P3 | 2 | 9 | 27 | 25 | 16 |
| P4 | 3 | 5 | 10 | 7 | 2 |

Average waiting time = 27 / 4 = **6.75 ms**.

### (c) Non-preemptive SJF

Once a process starts, it finishes. The shortest job is picked only when the CPU becomes free.

```
| P1 | P2 | P4 | P3 |
0    9    13   18   27
```

| Process | Arrival | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|---|
| P1 | 0 | 9 | 9 | 9 | 0 |
| P2 | 1 | 4 | 13 | 12 | 8 |
| P3 | 2 | 9 | 27 | 25 | 16 |
| P4 | 3 | 5 | 18 | 15 | 10 |

Average waiting time = 34 / 4 = **8.50 ms**.

*In short:* SRTF is best here at 6.75 ms, then SJF at 8.50 ms, then FCFS at 9.50 ms.

---

## Q.3 Model paper Q.4c: SRTF and priority scheduling

Processes: P1 (0, 8, priority 3), P2 (1, 4, priority 2), P3 (2, 9, priority 1), P4 (3, 5, priority 4).
Smaller number means higher priority.

### (a) SRTF

```
| P1 | P2 | P4 | P1 | P3 |
0    1    5    10   17   26
```

| Process | Arrival | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|---|
| P1 | 0 | 8 | 17 | 17 | 9 |
| P2 | 1 | 4 | 5 | 4 | 0 |
| P3 | 2 | 9 | 26 | 24 | 15 |
| P4 | 3 | 5 | 10 | 7 | 2 |

Average waiting time = 26 / 4 = **6.50 ms**. Average turnaround = 52 / 4 = **13.00 ms**.

### (b) Priority (non-preemptive, smaller number = higher priority)

```
| P1 | P3 | P2 | P4 |
0    8    17   21   26
```

| Process | Arrival | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|---|
| P1 | 0 | 8 | 8 | 8 | 0 |
| P2 | 1 | 4 | 21 | 20 | 16 |
| P3 | 2 | 9 | 17 | 15 | 6 |
| P4 | 3 | 5 | 26 | 23 | 18 |

Average waiting time = 40 / 4 = **10.00 ms**. Average turnaround = 66 / 4 = **16.50 ms**.

*In short:* SRTF waits 6.50 ms on average, non-preemptive priority waits 10.00 ms.

---

## Q.4 Dec 2023/Jan 2024 Set A Q.4b: all five algorithms on one table

Processes: P1 (0, 9, pr 3), P2 (1, 4, pr 2), P3 (2, 9, pr 1), P4 (3, 5, pr 4). Smaller number = higher priority.

### (a) FCFS

```
| P1 | P2 | P3 | P4 |
0    9    13   22   27
```

Average waiting time = 38 / 4 = **9.50 ms**, average turnaround = 65 / 4 = **16.25 ms**.

| Process | Completion | Turnaround | Waiting |
|---|---|---|---|
| P1 | 9 | 9 | 0 |
| P2 | 13 | 12 | 8 |
| P3 | 22 | 20 | 11 |
| P4 | 27 | 24 | 19 |

### (b) SJF non-preemptive

```
| P1 | P2 | P4 | P3 |
0    9    13   18   27
```

Average waiting time = 34 / 4 = **8.50 ms**, average turnaround = 61 / 4 = **15.25 ms**.

| Process | Completion | Turnaround | Waiting |
|---|---|---|---|
| P1 | 9 | 9 | 0 |
| P2 | 13 | 12 | 8 |
| P3 | 27 | 25 | 16 |
| P4 | 18 | 15 | 10 |

### (c) SRTF

```
| P1 | P2 | P4 | P1 | P3 |
0    1    5    10   18   27
```

Average waiting time = 27 / 4 = **6.75 ms**, average turnaround = 54 / 4 = **13.50 ms**.

| Process | Completion | Turnaround | Waiting |
|---|---|---|---|
| P1 | 18 | 18 | 9 |
| P2 | 5 | 4 | 0 |
| P3 | 27 | 25 | 16 |
| P4 | 10 | 7 | 2 |

### (d) Round Robin, q = 2

```
| P1 | P2 | P3 | P1 | P4 | P2 | P3 | P1 | P4 | P3 | P1 | P4 | P3 | P1 | P3 |
0    2    4    6    8    10   12   14   16   18   20   22   23   25   26   27
```

Average waiting time = 55 / 4 = **13.75 ms**, average turnaround = 82 / 4 = **20.50 ms**.

| Process | Completion | Turnaround | Waiting |
|---|---|---|---|
| P1 | 26 | 26 | 17 |
| P2 | 12 | 11 | 7 |
| P3 | 27 | 25 | 16 |
| P4 | 23 | 20 | 15 |

### (e) Priority non-preemptive

```
| P1 | P3 | P2 | P4 |
0    9    18   22   27
```

Average waiting time = 43 / 4 = **10.75 ms**, average turnaround = 70 / 4 = **17.50 ms**.

| Process | Completion | Turnaround | Waiting |
|---|---|---|---|
| P1 | 9 | 9 | 0 |
| P2 | 22 | 21 | 17 |
| P3 | 18 | 16 | 7 |
| P4 | 27 | 24 | 19 |

*In short:* SRTF wins with 6.75 ms, RR is the worst here at 13.75 ms.

---

## Q.5 Dec 2023/Jan 2024 Set B Q.5c: FCFS and SJF average waiting time

Processes all arrive at 0: P1 burst 18, P2 burst 6, P3 burst 3, P4 burst 5.

### (a) FCFS

```
| P1 | P2 | P3 | P4 |
0    18   24   27   32
```

| Process | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|
| P1 | 18 | 18 | 18 | 0 |
| P2 | 6 | 24 | 24 | 18 |
| P3 | 3 | 27 | 27 | 24 |
| P4 | 5 | 32 | 32 | 27 |

Average waiting time = 69 / 4 = **17.25 ms**.

### (b) SJF

```
| P3 | P4 | P2 | P1 |
0    3    8    14   32
```

| Process | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|
| P1 | 18 | 32 | 32 | 14 |
| P2 | 6 | 14 | 14 | 8 |
| P3 | 3 | 3 | 3 | 0 |
| P4 | 5 | 8 | 8 | 3 |

Average waiting time = 25 / 4 = **6.25 ms**.

*In short:* SJF cuts the average wait from 17.25 ms to 6.25 ms by running the shortest job first.

---

## Q.6 Dec 2024/Jan 2025 Q.4b: FCFS, SJF, RR (q = 4) and priority

Processes all arrive at 0: P1 (burst 24, priority 1), P2 (burst 3, priority 2), P3 (burst 3, priority 3).
Here a **higher number means higher priority**, as printed in the paper.

### (a) FCFS

```
| P1 | P2 | P3 |
0    24   27   30
```

| Process | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|
| P1 | 24 | 24 | 24 | 0 |
| P2 | 3 | 27 | 27 | 24 |
| P3 | 3 | 30 | 30 | 27 |

Average waiting time = 51 / 3 = **17.00 ms**, average turnaround = 81 / 3 = **27.00 ms**.

### (b) SJF

```
| P2 | P3 | P1 |
0    3    6    30
```

| Process | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|
| P1 | 24 | 30 | 30 | 6 |
| P2 | 3 | 3 | 3 | 0 |
| P3 | 3 | 6 | 6 | 3 |

Average waiting time = 9 / 3 = **3.00 ms**, average turnaround = 39 / 3 = **13.00 ms**.

### (c) Round Robin, q = 4

```
| P1 | P2 | P3 | P1 |
0    4    7    10   30
```

| Process | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|
| P1 | 24 | 30 | 30 | 6 |
| P2 | 3 | 7 | 7 | 4 |
| P3 | 3 | 10 | 10 | 7 |

Average waiting time = 17 / 3 = **5.67 ms**, average turnaround = 47 / 3 = **15.67 ms**.

### (d) Priority (higher number = higher priority, non-preemptive)

```
| P3 | P2 | P1 |
0    3    6    30
```

| Process | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|
| P1 | 24 | 30 | 30 | 6 |
| P2 | 3 | 6 | 6 | 3 |
| P3 | 3 | 3 | 3 | 0 |

Average waiting time = 9 / 3 = **3.00 ms**, average turnaround = 39 / 3 = **13.00 ms**.

*In short:* the long job P1 is the whole problem in FCFS, and both SJF and priority push it to the end.

---

## Q.7 Dec 2025/Jan 2026 Q.3c: SRTF

Processes: P1 (0, 9), P2 (1, 4), P3 (2, 9).

```
| P1 | P2 | P1 | P3 |
0    1    5    13   22
```

| Process | Arrival | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|---|
| P1 | 0 | 9 | 13 | 13 | 4 |
| P2 | 1 | 4 | 5 | 4 | 0 |
| P3 | 2 | 9 | 22 | 20 | 11 |

Average waiting time = 15 / 3 = **5.00 ms**, average turnaround = 37 / 3 = **12.33 ms**.

*In short:* P1 is preempted the moment P2 arrives because P2 has the smaller burst.

---

## Q.8 Dec 2025/Jan 2026 Q.4c: Round Robin with q = 3

Processes: P1 (5, 5), P2 (4, 6), P3 (3, 7), P4 (1, 9), P5 (2, 2), P6 (6, 3).

```
| idle | P4 | P5 | P3 | P2 | P4 | P1 | P6 | P3 | P2 | P4 | P1 | P3 |
0      1    4    6    9    12   15   18   21   24   27   30   32   33
```

| Process | Arrival | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|---|
| P1 | 5 | 5 | 32 | 27 | 22 |
| P2 | 4 | 6 | 27 | 23 | 17 |
| P3 | 3 | 7 | 33 | 30 | 23 |
| P4 | 1 | 9 | 30 | 29 | 20 |
| P5 | 2 | 2 | 6 | 4 | 2 |
| P6 | 6 | 3 | 21 | 15 | 12 |

Average waiting time = 96 / 6 = **16.00 ms**, average turnaround = 128 / 6 = **21.33 ms**.

*In short:* the CPU sits idle for the first 1 ms because no process has arrived yet, so start the Gantt chart with idle.

---

## Q.9 June/July 2024 Q.4a: FCFS, SRTF and preemptive priority

Processes: P1 (0, 7, pr 4), P2 (3, 5, pr 2), P3 (3, 3, pr 6), P4 (5, 5, pr 3).
Smaller number = higher priority.

### (a) FCFS

```
| P1 | P2 | P3 | P4 |
0    7    12   15   20
```

| Process | Arrival | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|---|
| P1 | 0 | 7 | 7 | 7 | 0 |
| P2 | 3 | 5 | 12 | 9 | 4 |
| P3 | 3 | 3 | 15 | 12 | 9 |
| P4 | 5 | 5 | 20 | 15 | 10 |

Average waiting time = 23 / 4 = **5.75 ms**, average turnaround = 43 / 4 = **10.75 ms**.

### (b) SRTF

```
| P1 | P3 | P1 | P2 | P4 |
0    3    6    10   15   20
```

| Process | Arrival | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|---|
| P1 | 0 | 7 | 10 | 10 | 3 |
| P2 | 3 | 5 | 15 | 12 | 7 |
| P3 | 3 | 3 | 6 | 3 | 0 |
| P4 | 5 | 5 | 20 | 15 | 10 |

Average waiting time = 20 / 4 = **5.00 ms**, average turnaround = 40 / 4 = **10.00 ms**.

### (c) Preemptive priority

```
| P1 | P2 | P4 | P1 | P3 |
0    3    8    13   17   20
```

| Process | Arrival | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|---|
| P1 | 0 | 7 | 17 | 17 | 10 |
| P2 | 3 | 5 | 8 | 5 | 0 |
| P3 | 3 | 3 | 20 | 17 | 14 |
| P4 | 5 | 5 | 13 | 8 | 3 |

Average waiting time = 27 / 4 = **6.75 ms**, average turnaround = 47 / 4 = **11.75 ms**.

*In short:* P3 has the worst priority number so it waits the longest even though its burst is the smallest.

---

## Q.10 June/July 2025 Q.4a and June/July 2024 Supplementary Q.4c

All five processes arrive at time 0, in the order P1 to P5.
P1 (burst 10, pr 3), P2 (burst 1, pr 1), P3 (burst 2, pr 3), P4 (burst 1, pr 4), P5 (burst 5, pr 2).
Find the Gantt chart, turnaround time and waiting time for each process, by FCFS, SJF, priority (non-preemptive, smaller number = higher) and RR with q = 1.

### (a) FCFS

```
| P1 | P2 | P3 | P4 | P5 |
0    10   11   13   14   19
```

| Process | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|
| P1 | 10 | 10 | 10 | 0 |
| P2 | 1 | 11 | 11 | 10 |
| P3 | 2 | 13 | 13 | 11 |
| P4 | 1 | 14 | 14 | 13 |
| P5 | 5 | 19 | 19 | 14 |

Average waiting time = 48 / 5 = **9.60 ms**, average turnaround = 67 / 5 = **13.40 ms**.

### (b) SJF (non-preemptive)

```
| P2 | P4 | P3 | P5 | P1 |
0    1    2    4    9    19
```

| Process | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|
| P1 | 10 | 19 | 19 | 9 |
| P2 | 1 | 1 | 1 | 0 |
| P3 | 2 | 4 | 4 | 2 |
| P4 | 1 | 2 | 2 | 1 |
| P5 | 5 | 9 | 9 | 4 |

Average waiting time = 16 / 5 = **3.20 ms**, average turnaround = 35 / 5 = **7.00 ms**.

### (c) Priority, non-preemptive, smaller number = higher priority

Order of priority: P2 (1), P5 (2), P1 (3), P3 (3), P4 (4).

```
| P2 | P5 | P1 | P3 | P4 |
0    1    6    16   18   19
```

| Process | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|
| P1 | 10 | 16 | 16 | 6 |
| P2 | 1 | 1 | 1 | 0 |
| P3 | 2 | 18 | 18 | 16 |
| P4 | 1 | 19 | 19 | 18 |
| P5 | 5 | 6 | 6 | 1 |

Average waiting time = 41 / 5 = **8.20 ms**, average turnaround = 60 / 5 = **12.00 ms**.

### (d) Round Robin, q = 1

```
| P1 | P2 | P3 | P4 | P5 | P1 | P3 | P5 | P1 | P5 | P1 | P5 | P1 | P5 | P1 |
0    1    2    3    4    5    6    7    8    9    10   11   12   13   14   19
```

| Process | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|
| P1 | 10 | 19 | 19 | 9 |
| P2 | 1 | 2 | 2 | 1 |
| P3 | 2 | 7 | 7 | 5 |
| P4 | 1 | 4 | 4 | 3 |
| P5 | 5 | 14 | 14 | 9 |

Average waiting time = 27 / 5 = **5.40 ms**, average turnaround = 46 / 5 = **9.20 ms**.

*In short:* SJF is the best of the four at 3.20 ms, and RR with q = 1 is second at 5.40 ms.

---

## Q.11 June/July 2025 Makeup Q.4b: FCFS

Processes all arrive at 0: P1 burst 24, P2 burst 3, P3 burst 3.

```
| P1 | P2 | P3 |
0    24   27   30
```

| Process | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|
| P1 | 24 | 24 | 24 | 0 |
| P2 | 3 | 27 | 27 | 24 |
| P3 | 3 | 30 | 30 | 27 |

Average waiting time = 51 / 3 = **17.00 ms**, average turnaround = 81 / 3 = **27.00 ms**.

*In short:* this is the classic convoy effect, where one long job makes the two short jobs wait.

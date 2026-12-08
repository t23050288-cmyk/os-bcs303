# Module 3: Process Synchronization and Deadlocks (BCS303)

> Arranged by syllabus topic, not by paper. Every PYQ of all 9 papers is placed under the topic it belongs to.

## 3.1 Critical Section Problem

**PYQs:** D23A Q5a, D23B Q6a, J24 Q5a, J24 Q5b, J24S Q5a, D24 Q5a, MODEL Q5b, J25M Q5a, D25 Q5a

### Definition
A critical section is the part of a process that accesses shared data. The critical section problem is to design a protocol so that when one process is inside its critical section, no other process is allowed inside its own. It arises whenever several processes share data and the final result depends on which one runs first.

### Points
1. Every process that shares data has four parts: entry section, critical section, exit section and remainder section.
```
do {
    entry section
    critical section
    exit section
    remainder section
} while (true);
```
2. The shared data must be touched by only one process at a time, otherwise a race condition corrupts it.
3. A race condition means two processes read and write the same data and the answer changes with timing.
4. Requirement 1, **Mutual exclusion**: if one process is in its critical section, no other process can be in its critical section at the same time.
5. Requirement 2, **Progress**: if no process is inside the critical section and some want to enter, only those wanting to enter can take part in the decision, and the choice cannot be postponed forever.
6. Requirement 3, **Bounded waiting**: there is a limit on how many times other processes can enter before a waiting process gets its turn. No process waits forever.
7. Peterson's solution solves the problem for two processes using two shared variables, `int turn` and `boolean flag[2]`.
8. `flag[i] = true` says process i wants to enter. `turn` says whose turn it is when both want to enter.
9. A process waits only while the other wants in and it is the other's turn, so both can never be inside together.
10. Hardware solutions use `TestAndSet()` and `compare_and_swap()` atomic instructions, or disable interrupts for a very short time.
11. Producer consumer problem: producer puts items in a bounded buffer, consumer takes them out, so the buffer index is a critical section and needs a semaphore or monitor.

### Peterson's Solution (two processes)
```
flag[i] = true;  turn = j;
while (flag[j] && turn == j) ;   // wait
critical section
flag[i] = false;                 // exit
```
### Diagram (three requirements)
```
        mutual exclusion   progress   bounded waiting
enter --| only one inside | no deadlock | no starvation |--> exit
```

### Syntax
```
while (flag[j] && turn == j) { /* busy wait */ }
```

### Answer line
Mutual exclusion, progress and bounded waiting are the three requirements; Peterson's solution meets all three for two processes using `flag[]` and `turn`.

---

## 3.2 Semaphores

**PYQs:** J25 Q5a, J24S Q5b, D23B Q6b, MODEL Q6c (first part), J24 Q5b (second part), D24 Q5c (first part)

### Definition
A semaphore is an integer variable that is accessed only through two atomic operations, `wait()` and `signal()` (also called `P` and `V`). It is used to control access to shared resources and to synchronise processes.

### Points
1. A semaphore S is an integer plus a queue of waiting processes. `wait(S)` decrements it, `signal(S)` increments it.
2. **Counting semaphore** can take any value and is used when a resource has many copies, such as 5 printers.
3. **Binary semaphore** takes only 0 or 1 and behaves like a lock, also called a mutex.
4. `wait(S)` means: if S > 0, reduce S by 1 and enter. If S = 0, the process blocks and joins the queue.
```
wait(S) { while (S <= 0) ; S--; }
```
5. `signal(S)` means: add 1 to S, and if processes are waiting, wake one up.
```
signal(S) { S++; }
```
6. Mutual exclusion: one binary semaphore `mutex` initialised to 1. A process does `wait(mutex)` before the critical section and `signal(mutex)` after it.
7. Only one process can hold `mutex` at a time because the first `wait` makes it 0 and others block.
8. Busy waiting (spinlock) wastes CPU. A blocked semaphore removes the process from the CPU, which is better.
9. Semaphore operations must be atomic. Disabling interrupts or using hardware atomic instructions makes them atomic.
10. Semaphores can also order events, for example `signal(S1)` in P1 and `wait(S1)` in P2 forces P2 to run after P1.
11. Misuse causes errors: forgetting `signal` deadlocks everyone, and using `signal` before `wait` breaks mutual exclusion.

### Diagram (mutual exclusion with a binary semaphore)
```
P1: wait(mutex) [CS] signal(mutex)      P2: wait(mutex) ... blocked until P1 signals
mutex = 1  ->  P1 enters, mutex = 0  ->  P2 blocks  ->  P1 signals, mutex = 1  ->  P2 enters
```

### Syntax
```
wait(S);   // P(S), acquire
signal(S); // V(S), release
```

### Answer line
A semaphore is an integer guarded by atomic `wait` and `signal`, and a binary semaphore set to 1 gives mutual exclusion.

---

## 3.3 Classical Problems of Synchronization

**PYQs:** J24 Q5c, D23A Q5b, D24 Q5b, J25M Q5b, J25M Q5c, D24 Q5c, D23B Q6c, J24S Q6b, D25 Q6a, J25 Q5b, MODEL Q6c

### 3.3.1 Bounded Buffer Problem (producer and consumer)

**Definition**
A producer puts items into a buffer of N slots and a consumer removes them. The producer must wait when the buffer is full and the consumer must wait when it is empty, so the shared buffer needs synchronisation.

**Points**
1. The buffer holds at most N items. `in` is the producer's slot, `out` is the consumer's slot.
2. Three semaphores are needed: `mutex = 1` for the buffer, `empty = N` counting free slots, `full = 0` counting filled slots.
3. Producer waits on `empty`, so it blocks when there is no free slot.
4. Producer waits on `mutex` around the buffer update so two producers cannot write the same slot.
5. After inserting, the producer signals `mutex` and then signals `full`, announcing one more item.
6. Consumer waits on `full`, so it blocks when the buffer is empty.
7. Consumer takes the item under `mutex`, then signals `mutex` and `empty`.
8. Order matters: signal `mutex` before signalling `full` or `empty`, otherwise a deadlock can occur.
9. Producer and consumer can work at the same time when the buffer is partly full, which is the whole benefit.

```
Producer:  wait(empty); wait(mutex); add item; signal(mutex); signal(full);
Consumer:  wait(full);  wait(mutex); take item; signal(mutex); signal(empty);
```

### 3.3.2 Readers and Writers Problem

**Definition**
Several readers may read a shared file at the same time, but a writer needs exclusive access. The problem is to allow many readers together while allowing only one writer, and no reader while writing.

**Points**
1. Reading does not change the data, so any number of readers can read at once.
2. Writing changes the data, so a writer must be alone, with no other writer and no reader.
3. Shared data: `readcount` counts active readers, `mutex = 1` protects `readcount`, `wrt = 1` protects the file.
4. A reader waits on `mutex`, increases `readcount`, and if it is the first reader it also waits on `wrt` to lock out writers.
5. The reader then releases `mutex` and reads. The last reader to leave waits on `mutex`, decreases `readcount`, and signals `wrt`.
6. A writer simply does `wait(wrt)`, writes, then `signal(wrt)`.
7. The first reader locks the file and the last reader unlocks it, so readers only block writers when at least one reader is active.
8. This is the readers preference version. Writers can starve if readers keep arriving.
9. A writer preference version blocks new readers once a writer is waiting, which avoids writer starvation.
10. Without `mutex`, two readers could update `readcount` at the same time and the count would be wrong.

```
Reader: wait(mutex); readcount++; if (readcount == 1) wait(wrt); signal(mutex);
        read; wait(mutex); readcount--; if (readcount == 0) signal(wrt); signal(mutex);
Writer: wait(wrt); write; signal(wrt);
```

### 3.3.3 Dining Philosophers Problem

**Definition**
Five philosophers sit around a round table with five chopsticks, one between each pair. A philosopher alternates between thinking and eating, and to eat needs both the left and the right chopstick. The problem is to give each chopstick to one philosopher at a time without deadlock or starvation.

**Points**
1. Each chopstick is a shared resource, so each one is a semaphore initialised to 1.
2. A philosopher picks the left chopstick, then the right, eats, and puts both down.
3. A naive solution fails: if all five pick up their left chopstick at the same moment, each holds one and waits for the other, so deadlock happens.
4. Deadlock is the main danger here, starvation is the second.
5. Solution 1: allow at most four philosophers at the table at once, so at least one can always get both chopsticks.
6. Solution 2: a philosopher picks up chopsticks only if both are free, done inside a critical section using `mutex`.
7. Solution 3: asymmetric order, an odd numbered philosopher picks the right chopstick first, an even numbered one picks the left first. This breaks the circular wait.
8. Solution 4: a monitor with a state array of thinking, hungry and eating, and `test(i)` that lets a philosopher eat only when both neighbours are not eating.
9. The monitor solution also uses `self[i]` semaphores so a hungry philosopher sleeps until `test` succeeds.
10. The structure of a philosopher is simply: think, get chopsticks, eat, release chopsticks, repeat.

```
Philosopher i:
  think();
  wait(chopstick[i]);            // left
  wait(chopstick[(i+1) % 5]);    // right
  eat();
  signal(chopstick[i]);
  signal(chopstick[(i+1) % 5]);
```
### Diagram
```
           P0
      C4        C0
   P4              P1
      C3        C1
           P2   C2
  five philosophers, five chopsticks, one between each pair
```

### Answer line
The dining philosophers problem shows that naively grabbing the left chopstick first deadlocks all five, and limiting the table to four, using asymmetric order, or a monitor with `test()` removes the deadlock.

---

## 3.4 Deadlock and its Necessary Conditions

**PYQs:** MODEL Q5a, D23A Q6a, D24 Q6a, J24S Q6a, J25M Q6a, J25 Q6a (first part)

### Definition
A deadlock is a situation where a set of processes are blocked forever because each one is holding a resource and waiting for another resource held by another process in the same set. No process can proceed and none will release what it holds.

### Points
1. Deadlock needs a cycle of waiting. Process A holds R1 and wants R2, while process B holds R2 and wants R1.
2. **Mutual exclusion**: at least one resource must be held in a non sharable mode, so only one process can use it at a time.
3. **Hold and wait**: a process is holding at least one resource and at the same time waiting for more resources held by other processes.
4. **No preemption**: a resource can be released only by the process holding it, voluntarily, after it finishes. The OS cannot snatch it away.
5. **Circular wait**: a set of processes P0, P1, ..., Pn exists where P0 waits for a resource held by P1, P1 waits for P2, and Pn waits for P0.
6. All four conditions must hold together. If even one is broken, deadlock cannot happen.
7. Deadlock is different from starvation. A starving process is runnable but never scheduled, a deadlocked one can never run.
8. A cycle in the resource allocation graph is necessary but is a sufficient proof only when every resource has a single instance.

### Diagram (circular wait)
```
   P0 --holds--> R1 --wanted by--> P1
   P1 --holds--> R2 --wanted by--> P0
   cycle P0 -> R1 -> P1 -> R2 -> P0  =  deadlock
```

---

## 3.5 Deadlock Handling, Prevention, Avoidance and Recovery

**PYQs:** J25 Q6a (second part), D23B Q7a, J24 Q6a, MODEL Q6a

### Definition
Deadlock handling means the methods an OS uses so that deadlocks do not stop the system. There are four approaches: prevention, avoidance, detection with recovery, and ignoring the problem.

### Points
1. **Prevention** removes one of the four necessary conditions before it can happen, so deadlock becomes impossible.
2. Break mutual exclusion by making resources sharable, which works only for read only files, not for printers.
3. Break hold and wait by asking a process to request all resources at the start, or to release everything before asking for more.
4. Break no preemption by taking resources away from a waiting process and giving them back later, which suits CPU and memory but not printers.
5. Break circular wait by numbering resources and forcing every process to request them in increasing order.
6. **Avoidance** lets the four conditions exist but refuses an allocation that could lead to deadlock, using advance information about maximum needs.
7. The Banker's algorithm is the standard avoidance method. It grants a request only if the system stays in a safe state.
8. A safe state means there is at least one sequence in which all processes can finish. An unsafe state may still avoid deadlock, but it is not guaranteed.
9. **Detection** lets deadlock happen, then finds it using a wait for graph or the safety style algorithm. A cycle in the wait for graph means deadlock.
10. **Recovery by process termination** means aborting all deadlocked processes, or aborting one at a time until the cycle breaks, choosing the cheapest victim.
11. **Recovery by resource preemption** means taking resources from a victim, rolling it back to a safe point, and restarting it, while avoiding starvation of the same victim.
12. Most real systems such as Windows and Linux use the fourth approach, ignore the problem, because deadlocks are rare and detection is costly.

### Diagram (the four approaches)
```
Deadlock handling
  |-- prevention  (break one of the 4 conditions)
  |-- avoidance   (Banker's, stay in a safe state)
  |-- detection + recovery (wait-for graph, abort or preempt)
  |-- ignore      (used by Windows and Linux)
```

### Answer line
Prevention breaks a necessary condition, avoidance uses Banker's algorithm to stay safe, detection plus recovery finds cycles and aborts or preempts, and most real systems simply ignore deadlock.

---

## 3.6 Resource Allocation Graph

**PYQs:** MODEL Q6b, J25M Q6b, D25 Q6b

### Definition
A resource allocation graph is a directed graph that shows which process holds which resource and which process is waiting for which resource. Circles are processes, rectangles are resources, and dots inside a rectangle are the instances of that resource.

### Points
1. A request edge goes from a process to a resource, meaning that process is waiting for it.
2. An assignment edge goes from a resource instance to a process, meaning that process holds it.
3. A process that has only request edges is waiting. A process that has only assignment edges is running or ready.
4. If the graph has no cycle, no process is deadlocked.
5. If the graph has a cycle and every resource has a single instance, deadlock is certain.
6. If a cycle exists and some resources have many instances, deadlock may or may not happen, so the graph alone cannot decide.
7. A knot is a cycle from which no process can leave, and it always means deadlock.
8. The graph is useful because it shows the circular waiting visually, which is the deadly embrace.
9. Detection can be done on a wait for graph, which is the resource graph with resources removed, so an edge goes straight from a waiting process to the holder.
10. A cycle in the wait for graph means deadlock.

### Diagram (deadly embrace)
```
        (P1) --requests--> [R1] --held by--> (P2)
        (P2) --requests--> [R2] --held by--> (P1)
  cycle: P1 -> R1 -> P2 -> R2 -> P1
```

### Answer line
A resource allocation graph uses request and assignment edges to show waiting, and a cycle means deadlock when every resource has only one instance.

---

## 3.7 Banker's Algorithm (all numericals)

**PYQs:** MODEL Q5c, J25 Q6b, D25 Q6c, D23A Q6b, J24 Q6b, D24 Q6b, J25M Q6c, D25 Q5b, J24S Q5c

### Method (same for every sum)
1. Need = Max - Allocation, process by process.
2. Work = Available. Find a process whose Need is less than or equal to Work.
3. Run it, Work = Work + Allocation of that process, and record it in the safe sequence.
4. Repeat until all processes are in the sequence (safe) or none can run (unsafe).
5. For a request: check Request <= Need, then Request <= Available, then pretend to allocate and test safety again.

### 3.7.1 Table 1 (MODEL Q5c, J25 Q6b, D25 Q6c)

Given, 4 resource types A B C D, Available = 1 5 2 0.

| Process | Allocation | Max | Need |
|---|---|---|---|
| P0 | 0 0 1 2 | 0 0 1 2 | 0 0 0 0 |
| P1 | 1 0 0 0 | 1 7 5 0 | 0 7 5 0 |
| P2 | 1 3 5 4 | 2 3 5 6 | 1 0 0 2 |
| P3 | 0 6 3 2 | 0 6 5 2 | 0 0 2 0 |
| P4 | 0 0 1 4 | 0 6 5 6 | 0 6 4 2 |

Safety run, Work = 1 5 2 0:

| Step | Process | Need | Work before | Work after |
|---|---|---|---|---|
| 1 | P0 | 0 0 0 0 | 1 5 2 0 | 1 5 3 2 |
| 2 | P2 | 1 0 0 2 | 1 5 3 2 | 2 8 8 6 |
| 3 | P3 | 0 0 2 0 | 2 8 8 6 | 2 14 11 8 |
| 4 | P4 | 0 6 4 2 | 2 14 11 8 | 2 14 12 12 |
| 5 | P1 | 0 7 5 0 | 2 14 12 12 | 3 14 12 12 |

**(i)** Need matrix is the table above. **(ii)** The system is safe, safe sequence **<P0, P2, P3, P4, P1>**.
**(iii)** Request from P1 = 0 4 2 0. It is less than Need 0 7 5 0 and less than Available 1 5 2 0, so pretend to allocate: Available becomes 1 1 0 0 and P1 allocation becomes 1 4 2 0. The safety check still gives the sequence <P0, P2, P3, P4, P1>, so the request **can be granted**.

### 3.7.2 Table 2 (D23A Q6b)

Available = 3 3 2 1.

| Process | Allocation | Max | Need |
|---|---|---|---|
| P0 | 2 0 0 1 | 4 2 1 2 | 2 2 1 1 |
| P1 | 3 1 2 1 | 5 2 5 2 | 2 1 3 1 |
| P2 | 2 1 0 3 | 2 3 1 6 | 0 2 1 3 |
| P3 | 1 3 1 2 | 1 4 2 4 | 0 1 1 2 |
| P4 | 1 4 3 2 | 3 6 6 5 | 2 2 3 3 |

| Step | Process | Work before | Work after |
|---|---|---|---|
| 1 | P0 | 3 3 2 1 | 5 3 2 2 |
| 2 | P3 | 5 3 2 2 | 6 6 3 4 |
| 3 | P4 | 6 6 3 4 | 7 10 6 6 |
| 4 | P1 | 7 10 6 6 | 10 11 8 7 |
| 5 | P2 | 10 11 8 7 | 12 12 8 10 |

**(i)** System is safe, safe sequence **<P0, P3, P4, P1, P2>**.
**(ii)** P2 requests 0 1 1 3. It is within Need 0 2 1 3, but the request 0 1 1 3 is **greater than Available 3 3 2 1** in the fourth resource (3 > 1), so P2 **must wait**. The request cannot be granted now.

### 3.7.3 Table 3 (J24 Q6b)

Available = 1 3 1 0.

| Process | Allocation | Max | Need |
|---|---|---|---|
| P0 | 0 1 1 0 | 0 2 1 0 | 0 1 0 0 |
| P1 | 1 4 4 1 | 1 6 5 2 | 0 2 1 1 |
| P2 | 1 3 6 5 | 2 3 6 6 | 1 0 0 1 |
| P3 | 0 6 3 2 | 0 6 5 2 | 0 0 2 0 |
| P4 | 0 0 1 4 | 0 6 5 6 | 0 6 4 2 |

| Step | Process | Work before | Work after |
|---|---|---|---|
| 1 | P0 | 1 3 1 0 | 1 4 2 0 |
| 2 | P3 | 1 4 2 0 | 1 10 5 2 |
| 3 | P4 | 1 10 5 2 | 1 10 6 6 |
| 4 | P1 | 1 10 6 6 | 2 14 10 7 |
| 5 | P2 | 2 14 10 7 | 3 17 16 12 |

**(i)** Need matrix is the table above. **(ii)** System is safe, safe sequence **<P0, P3, P4, P1, P2>**.
**(iii)** P1 requests 2 1 1 0. Compare with P1's Need 0 2 1 1. The first resource asks for 2 but Need is only 0, so the request **exceeds the maximum claim and cannot be granted**. It is an error by the process.

### 3.7.4 Table 4 (D24 Q6b, J25M Q6c, D25 Q5b, J24S Q5c)

Max instances A = 10, B = 5, C = 7, Available = 3 3 2.

| Process | Allocation | Max | Need |
|---|---|---|---|
| P0 | 0 1 0 | 7 5 3 | 7 4 3 |
| P1 | 2 0 0 | 3 2 2 | 1 2 2 |
| P2 | 3 0 2 | 9 0 2 | 6 0 0 |
| P3 | 2 1 1 | 2 2 2 | 0 1 1 |
| P4 | 0 0 2 | 4 3 3 | 4 3 1 |

Check: total allocated is 7 2 5, plus Available 3 3 2 gives 10 5 7, which matches the total instances.

| Step | Process | Work before | Work after |
|---|---|---|---|
| 1 | P1 | 3 3 2 | 5 3 2 |
| 2 | P3 | 5 3 2 | 7 4 3 |
| 3 | P4 | 7 4 3 | 7 4 5 |
| 4 | P0 | 7 4 5 | 7 5 5 |
| 5 | P2 | 7 5 5 | 10 5 7 |

**(i)** Need matrix is the table above. **(ii)** System is safe, safe sequence **<P1, P3, P4, P0, P2>**.
**(iii)** P1 requests 1 0 2. It is within Need 1 2 2 and within Available 3 3 2, so pretend to allocate: Available becomes 2 3 0 and P1 allocation becomes 3 0 2. The safety check still gives <P1, P3, P4, P0, P2>, so the request **can be granted immediately**.

### Answer line
Every table above is safe, the safe sequences are <P0,P2,P3,P4,P1>, <P0,P3,P4,P1,P2>, <P0,P3,P4,P1,P2> and <P1,P3,P4,P0,P2>, and the request rules give: grant, wait, reject and grant.

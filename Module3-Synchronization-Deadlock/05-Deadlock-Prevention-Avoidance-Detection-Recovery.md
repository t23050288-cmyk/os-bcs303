# 5. Deadlock Handling: Prevention, Avoidance, Detection, Recovery

Covers: "Explain necessary conditions of deadlock and what are methods used for
handling deadlocks", "Analyze Deadlock prevention and Deadlock Avoidance",
"Explain different methods to recover from deadlocks", "How to recover from
deadlocks" (second part of J24 Q6a), plus the syllabus topic 3.7 (deadlock
detection, wait for graph, recovery).

---

## 5.1 The four methods of handling deadlocks

### Definition
An operating system handles deadlocks in one of four ways: **prevention** (make
sure at least one necessary condition can never hold), **avoidance** (use advance
information to never enter an unsafe state), **detection and recovery** (let
deadlock happen, find it, then break it), or **ignore the problem** (the ostrich
approach, used by most general purpose OS such as Linux and Windows).

### Points
1. **Prevention:** design the system so that at least one of the four necessary
   conditions cannot hold. It is done at design time and is a static, conservative
   method. It may reduce resource utilisation.
2. **Avoidance:** the OS knows in advance the maximum resources each process may
   need, and before every allocation it checks that the system will still be in a
   **safe state**. Banker's algorithm is the standard method. It is dynamic but
   needs future knowledge.
3. **Detection:** the OS does not restrict anything. It periodically runs a
   detection algorithm (resource allocation graph reduction, or a wait for graph)
   to see whether a deadlock exists.
4. **Recovery:** after detection, the OS breaks the deadlock by killing processes
   or by preempting resources.
5. **Ignore (ostrich approach):** deadlocks are rare, and the cost of prevention
   or detection is high, so the OS ignores them and the user reboots if it
   happens. UNIX, Linux and Windows mostly do this.
6. Prevention and avoidance are done before the deadlock. Detection and recovery
   are done after the deadlock. Ignoring is done never.
7. Memory trick for the exam: **P A D R** = Prevent, Avoid, Detect, Recover.

### Diagram (where each method acts)
```
   time ──────────────────────────────────────────────────────>

   PREVENTION   : rules fixed at design time, so deadlock cannot form
   AVOIDANCE    : check before every allocation (safe state, Banker's)
   DETECTION    : allow allocation, then look for a cycle / run detection algo
   RECOVERY     : kill a process or preempt a resource to break the deadlock
```

---

## 5.2 Deadlock prevention

### Definition
Deadlock prevention is a set of rules that make at least one of the four necessary
conditions impossible, so a deadlock can never occur.

### Points
1. **Break mutual exclusion:** make resources sharable. Read only files can be
   shared. This is not possible for printers, tape drives and other non sharable
   devices, so this method has limited use.
2. **Break hold and wait:** two ways. (a) A process must request all its resources
   before it starts and gets none until all are free. (b) A process must release
   all resources it holds before asking for more. Both are inefficient: resources
   are held for a long time and processes may starve.
3. **Break no preemption:** if a process holding resources asks for another
   resource that is not available, the OS takes away (preempts) the resources it
   already holds and gives them to other processes. The process must be able to
   restart later. This works for resources whose state can be saved (CPU
   registers, memory), not for printers.
4. **Break circular wait:** give every resource a unique number and force every
   process to request resources in strictly increasing order of number. Then a
   circle cannot form, because a process holding a high numbered resource can
   never ask for a low numbered one.
5. Prevention is simple and safe, but it lowers resource utilisation and may cause
   starvation, because processes must wait for all their resources at once.
6. Ordering rule example: if R1 = 1, R2 = 2, R3 = 3, a process may ask for R1 then
   R2, or R2 then R3, but never R2 then R1. So P1 cannot hold R2 and wait for R1
   while P2 holds R1 and waits for R2.
7. Prevention is a **static** method: the rules are fixed before execution and do
   not depend on the current state.

### Diagram (resource ordering breaks the circle)
```
   Rule: request in increasing order  R1(1) < R2(2) < R3(3)

   Allowed:   R1 -> R2 -> R3
   Forbidden: R2 -> R1     (this is the edge that used to close the circle)

   P1 holds R2, may ask only for R3 (number 3 > 2). It can never ask for R1,
   so the cycle P1 -> R1 -> P2 -> R2 -> P1 cannot be formed.
```

---

## 5.3 Deadlock avoidance and the safe state

### Definition
Deadlock avoidance means the OS uses advance information about the maximum
resources each process may need, and grants a request only if the system will
remain in a **safe state**, that is, there is at least one sequence in which all
processes can finish.

### Points
1. A state is **safe** if there exists a safe sequence <P1, P2, ..., Pn> such that
   each Pi's remaining need can be met by the currently available resources plus
   the resources held by all Pj with j < i.
2. If no such sequence exists, the state is **unsafe**. An unsafe state may lead
   to deadlock, but it does not always lead to deadlock. A safe state can never
   deadlock.
3. Avoidance needs the **maximum claim** of every process in advance. In real
   systems this number is hard to know, which is the main drawback.
4. Two avoidance methods: (a) **resource allocation graph algorithm** for single
   instance resources, using claim edges (dashed edges); (b) **Banker's algorithm**
   for multiple instances of each resource.
5. In the RAG method, a request is granted only if converting the claim edge into
   an assignment edge does not create a cycle. If it creates a cycle, the process
   must wait.
6. In Banker's algorithm, a request is granted only if the safety algorithm still
   finds a safe sequence after the pretend allocation.
7. Avoidance is a **dynamic** method: the decision is taken for every request at
   run time. It gives better utilisation than prevention but needs more
   information.
8. Real life analogy: a bank does not give a loan if that would leave it unable to
   satisfy all its customers' maximum possible withdrawals. That is why the
   algorithm is called Banker's.

### Diagram (safe, unsafe, deadlock)
```
   ┌──────────────────────────────────────────────┐
   │  all possible states                         │
   │   ┌──────────────────────────────┐           │
   │   │        SAFE states           │           │
   │   │  ┌────────────────────────┐  │           │
   │   │  │   UNSAFE states        │  │           │
   │   │  │   ┌───────────────┐    │  │           │
   │   │  │   │  DEADLOCK     │    │  │           │
   │   │  │   │  states       │    │  │           │
   │   │  │   └───────────────┘    │  │           │
   │   │  └────────────────────────┘  │           │
   │   └──────────────────────────────┘           │
   └──────────────────────────────────────────────┘
   safe: a safe sequence exists.   unsafe: no safe sequence, may deadlock.
   deadlock is always inside the unsafe region.
```

---

## 5.4 Comparison: prevention vs avoidance

### Comparison table
| Point | Deadlock prevention | Deadlock avoidance |
|---|---|---|
| Idea | Break one of the four necessary conditions | Grant a request only if the state stays safe |
| Information needed | None about future needs | Maximum claim of every process |
| When it acts | At design time, static rules | At every request, dynamic check |
| Effect on utilisation | Low, resources held long | Better, but still conservative |
| Methods | Break mutual exclusion, hold and wait, no preemption, circular wait | Resource allocation graph with claim edges, Banker's algorithm |
| Can deadlock still occur | No | No, if every request is checked |
| Main problem | Starvation, poor utilisation | Needs advance knowledge, costly check |

---

## 5.5 Deadlock detection

### Definition
Deadlock detection means the OS allows requests freely and then runs an algorithm
that finds whether a set of processes is deadlocked, using the resource allocation
graph or the wait for graph.

### Points
1. **Single instance of each resource:** use a **wait for graph**. Remove the
   resource nodes and draw an edge Pi -> Pj if Pi is waiting for a resource that
   Pj holds. A cycle in the wait for graph means deadlock.
2. **Multiple instances of each resource:** use the detection algorithm which is
   like Banker's safety algorithm but with `Available` and `Finish`, and it uses
   the **current** request matrix `Request` instead of the maximum claim.
3. Detection algorithm steps: (a) Work = Available, Finish[i] = false for all i
   with Allocation[i] = 0. (b) Find an i with Finish[i] = false and
   Request_i <= Work. (c) Work = Work + Allocation_i, Finish[i] = true, repeat.
   (d) Any process with Finish[i] = false is deadlocked.
4. Unlike the safety algorithm, the detection algorithm may run many times and
   may report the same deadlock again. So it must be careful about repeated
   detection.
5. **When to run detection:** every time a request cannot be granted (early, but
   costly), or periodically (for example every hour, or when CPU utilisation drops
   below 40 percent). The choice depends on how often deadlocks happen and how
   many processes are affected.
6. Detection does not break the deadlock. It only tells you which processes are
   stuck. Recovery is a separate step.
7. If detection is run only when the CPU is idle, the cost is hidden, but some
   deadlocks may stay undetected for a long time.

### Diagram (wait for graph)
```
   Resource allocation graph          Wait for graph
   P1 --> R1 --> P2                   P1 ──> P2
   P2 --> R2 --> P3                   P2 ──> P3
   P3 --> R3 --> P1                   P3 ──> P1

   Cycle P1 -> P2 -> P3 -> P1  =>  DEADLOCK (single instance resources)
```

### Detection algorithm (multiple instances)
```
Work   = Available
Finish = { false, false, ..., false }
for each i: if Allocation[i] == 0 then Finish[i] = true

repeat
    find i such that Finish[i] == false and Request_i <= Work
    if no such i then exit
    Work   = Work + Allocation_i
    Finish[i] = true
until no more changes

/* after the loop */
if Finish[i] == false for some i
    then the system is deadlocked and process i is in the deadlock
```

---

## 5.6 Recovery from deadlock

### Definition
Recovery from deadlock means breaking the deadlock after it has been detected,
either by **terminating** one or more processes or by **preempting** resources from
some processes.

### Points
1. **Process termination, abort all:** kill every deadlocked process and restart
   them. Simple, but very costly, because all the work done so far is lost.
2. **Process termination, abort one at a time:** kill one process, run detection
   again, repeat until the cycle is gone. Less work is lost, but detection is run
   many times.
3. **Which process to kill (victim selection):** choose by priority, by how much
   CPU time it has used, by how many resources it holds, by how much more it needs
   to finish, by whether it is interactive or batch, and by how many processes
   will have to be killed with it.
4. **Resource preemption, selecting a victim:** take resources from some
   processes and give them to others. Choose the victim with the minimum cost
   (least work lost, fewest resources, lowest priority).
5. **Rollback:** a preempted process cannot simply continue, because it may be in
   the middle of a computation. It must be rolled back to a safe checkpoint
   (saved state) and restarted from there.
6. **Starvation during recovery:** the same process may always be chosen as the
   victim and never finish. Solution: include the number of rollbacks in the cost
   factor, so a process that has been rolled back often becomes expensive and is
   not chosen again.
7. Real life analogy: two cars stuck on a bridge. Recovery is either towing one
   car away (termination) or asking one driver to reverse to the last wide spot
   (preemption with rollback).
8. Recovery must be careful with resources whose state cannot be saved, such as a
   printer that is half way through a job.

### Diagram (recovery choices)
```
   Deadlock detected
          |
   ┌──────┴─────────────────────────────┐
   |                                    |
   PROCESS TERMINATION            RESOURCE PREEMPTION
   |                                    |
   ├─ abort all deadlocked processes     ├─ select a victim (min cost)
   ├─ abort one at a time, re-detect     ├─ roll back the victim to a checkpoint
   └─ victim chosen by cost/priority     └─ restart the victim, avoid starvation
```

---

## 5.7 The ostrich approach

### Definition
The ostrich approach is to ignore deadlocks completely, because they are rare and
the cost of handling them is higher than the loss they cause, and to let the user
reboot if one occurs.

### Points
1. Used by UNIX, Linux and Windows for most resources.
2. Reason: deadlocks are rare (maybe once a year on a normal machine), and
   prevention reduces utilisation every day, while a reboot is cheap.
3. Some subsystems still handle deadlocks, for example database systems, which use
   timeouts and detection on lock tables.
4. The name comes from the false belief that ostriches bury their head in the sand
   to avoid danger.
5. In the exam, list all four methods plus the ostrich approach for full marks.

### Comparison table (all handling methods)
| Method | When | Cost | Deadlock possible |
|---|---|---|---|
| Prevention | Design time, static rules | Low utilisation | No |
| Avoidance | Every request, dynamic check | Needs max claim, CPU cost | No, if always checked |
| Detection + recovery | After the fact | Detection cost, lost work | Yes, then repaired |
| Ignore (ostrich) | Never | None | Yes |

---

*In short:* Prevent by breaking one of the four conditions, avoid by staying in a
safe state (Banker's), detect with a wait for graph or the detection algorithm,
and recover by killing a process or preempting a resource.

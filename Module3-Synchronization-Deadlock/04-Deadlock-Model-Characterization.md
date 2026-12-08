# 4. Deadlocks: System Model, Definition, Necessary Conditions

Covers: "Define deadlock. What are the necessary conditions for deadlock to
occur?", "What is deadlock? What are the necessary conditions for the deadlock to
occur?", "What is a Deadlock? What are the necessary conditions?", "What are the
four necessary condition for deadlock occurrence?", "What is dead lock? What are
the necessary conditions?" (first part of J24 Q6a and J25 Q6a).

---

## 4.1 System model of resources

### Definition
A **resource** is anything that a process needs to finish its work (CPU cycles,
memory, files, printers, tape drives, locks, semaphores). A process uses a
resource in three steps: **request**, **use**, and **release**.

### Points
1. A resource type Ri has some number of identical instances Wi (for example 3
   tape drives, 2 printers, 1 file).
2. A process must **request** an instance before using it. If the instance is not
   free, the process must wait.
3. After using, the process **releases** the instance. The release must happen,
   otherwise the resource is lost.
4. In the normal case the operating system gives the resource at once. The problem
   starts when several processes hold some resources and each waits for a resource
   that another one holds.
5. A set of processes is **in a deadlock state** when every process in the set is
   waiting for an event (release of a resource) that can be caused only by another
   process in the same set. Nobody can move, so the set is stuck forever.
6. Resources may be **preemptable** (can be taken away, like memory pages) or
   **non preemptable** (cannot be taken away safely, like a printer in the middle
   of a print job). Deadlock is mainly about non preemptable resources.
7. A **deadlock** is not the same as **starvation**. In deadlock the processes wait
   for each other, so nobody can ever proceed. In starvation a process waits while
   other processes keep getting the resource, so progress happens but this process
   is ignored.

### Diagram (request, use, release)
```
   ┌──────────┐  request  ┌──────────┐   use    ┌──────────┐  release  ┌──────────┐
   │  process │ ────────> │ allocated│ ───────> │ resource │ ────────> │  free    │
   │  running │           │ instance │          │ in use   │           │ instance │
   └──────────┘           └──────────┘          └──────────┘           └──────────┘
        ^                                                                     |
        |_____________________________________________________________________|
                              resource becomes free again
```

---

## 4.2 Definition of deadlock (with a simple example)

### Definition
A **deadlock** is a situation in which two or more processes are waiting
indefinitely for each other to release resources, so none of them can ever
continue, and the operating system has to break the wait.

### Points
1. The classical example: process P1 holds resource R1 and asks for R2, while
   process P2 holds R2 and asks for R1. Both wait forever.
2. Deadlock is also called a **deadly embrace**, because the two processes are
   locked around each other and cannot let go.
3. In real systems deadlock happens with printers, tape drives, file locks,
   database row locks, mutexes and semaphores.
4. Real life analogy: two cars on a narrow one lane bridge, one from each side.
   Neither can move forward and neither will reverse, so both are stuck.
5. Another analogy: two students need one pen and one notebook. Student A takes
   the pen, student B takes the notebook, then A waits for the notebook and B
   waits for the pen. Both wait forever.
6. Deadlock needs at least two processes (or two threads). One process alone
   cannot deadlock with itself unless it asks for a lock it already holds.
7. Deadlocks can be prevented, avoided, detected and recovered from, or simply
   ignored. These are the four ways of handling deadlocks.

### Diagram (the classic two process deadlock)
```
   P1  ──holds──>  [ R1 ]  <──wants──  P2
   P1  ──wants──>  [ R2 ]  <──holds──  P2

   R1: allocated to P1, requested by P2
   R2: allocated to P2, requested by P1
   Nobody can move  ->  DEADLOCK
```

---

## 4.3 The four necessary conditions for deadlock

### Definition
Four conditions must **all** hold at the same time for a deadlock to occur:
**mutual exclusion**, **hold and wait**, **no preemption**, and **circular wait**.
They are called necessary conditions, not sufficient conditions.

### Points
1. **Mutual exclusion:** at least one resource must be held in a non sharable
   mode. Only one process can use it at a time. If another process asks for it,
   it must wait. Example: a printer can print only one job at a time.
2. **Hold and wait:** a process must be holding at least one resource and at the
   same time waiting to get additional resources that are held by other
   processes. Example: P1 holds R1 and waits for R2.
3. **No preemption:** a resource can be released only by the process that holds
   it, voluntarily, after it has finished. The OS cannot snatch the resource away.
   Example: you cannot take a printer away in the middle of a job without spoiling
   the paper.
4. **Circular wait:** there must exist a set of waiting processes P0, P1, ..., Pn
   such that P0 waits for a resource held by P1, P1 waits for a resource held by
   P2, ..., Pn waits for a resource held by P0. This closes the circle.
5. All four must hold at the same time. If any one is broken, deadlock cannot
   occur. This is why deadlock prevention attacks these four conditions one by
   one.
6. The conditions are necessary but not sufficient. In the resource allocation
   graph, a cycle is necessary and sufficient for deadlock only when every
   resource has a single instance. With multiple instances a cycle is only a
   warning, not a proof.
7. Memory trick: **M H N C** = Mutual exclusion, Hold and wait, No preemption,
   Circular wait.
8. Real life analogy for all four: one narrow bridge (mutual exclusion), each car
   already on the bridge and refusing to reverse (hold and wait, no preemption),
   and the cars waiting in a ring (circular wait).

### Diagram (circular wait with four processes)
```
     P0  ──wants R1 (held by P1)
      ^                          |
      |                          v
   R3 held by P0            P1 wants R2 (held by P2)
      ^                          |
      |                          v
     P3  <──wants R3         P2 wants R3 (held by P3)

   P0 -> P1 -> P2 -> P3 -> P0   a closed circle  ->  circular wait
```

### Comparison table (the four conditions and how to break each)
| Condition | Meaning | How prevention breaks it |
|---|---|---|
| Mutual exclusion | Resource used by one process only | Make resource sharable (not possible for printers) |
| Hold and wait | Hold one resource, wait for another | Ask for all resources at once, or release all before asking |
| No preemption | Resource released only voluntarily | Preempt (take away) the resources of a waiting process |
| Circular wait | Closed ring of waits | Number the resources and ask in increasing order |

---

## 4.4 Deadlock, starvation and livelock

### Definition
Deadlock means no process in the set can proceed. Starvation means one process is
ignored forever while others proceed. Livelock means processes keep changing state
in response to each other but still do no useful work.

### Points
1. Deadlock: the wait is circular and permanent, so the system state never
   changes.
2. Starvation (indefinite blocking): the system is working, but one process never
   gets the resource because others always win (for example a low priority process
   in a priority scheduler, or a LIFO semaphore queue).
3. Livelock: the processes are not blocked, they keep retrying, but they keep
   colliding (like two people stepping aside in the same direction again and
   again).
4. Deadlock can be removed by prevention, avoidance, detection and recovery.
   Starvation is removed by ageing (increase the priority of a waiting process
   with time) or by FIFO queues.
5. A deadlock free system can still starve a process, and a starvation free
   system can still deadlock. They are different problems.
6. In an exam answer, always add this line: "deadlock implies starvation for the
   processes involved, but starvation does not imply deadlock".

### Comparison table
| Point | Deadlock | Starvation |
|---|---|---|
| Progress in system | None, for the stuck set | Yes, other processes proceed |
| Cause | Circular wait, all four conditions | Unfair policy, no ageing |
| Duration | Permanent unless OS acts | May end by chance or by ageing |
| Fix | Prevention, avoidance, detection, recovery | Ageing, FIFO queue, fair share |

---

*In short:* Deadlock is a permanent circular wait for resources, and it needs all
four conditions, mutual exclusion, hold and wait, no preemption and circular wait.

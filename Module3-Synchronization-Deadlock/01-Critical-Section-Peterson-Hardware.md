# 1. The Critical Section Problem: Requirements, Peterson's Solution, Hardware Support

Covers: "What is critical section? What are the requirements for the solution to
critical section problem? Explain Peterson's solution", "Explain critical section
problem and Peterson's solution", "What is critical section problem and solutions
to the problem? How to solve using semaphores?", "What is critical section
problem? Discuss the three requirements that a solution must satisfy", "What is
critical section? Give the Peterson's solution to 2 processes", "Illustrate
Peterson's solution for the critical section problem", "What is critical section
problem? Explain Peterson's solution and synchronization hardware solution",
"Discuss in detail the critical section problem and write the algorithm for
producer consumer problem".

---

## 1.1 Background: Why synchronization is needed (race condition)

### Definition
A **race condition** is a situation where two or more processes access and change
the same shared data at the same time, so the final value of the data depends on
who finishes last (the order of execution).

### Points
1. In a multiprogramming system many processes run at the same time and they
   often share data (a counter, a file, a buffer, a printer queue).
2. One high level statement in C is not one machine instruction. `counter++` is
   really three steps: load counter into a register, add 1 to the register, store
   the register back into counter.
3. If process A and process B both run `counter++` at the same time, both may
   load the same old value (say 5), both add 1, and both store 6. Two increments
   but the counter became 6 instead of 7. This lost update is a race condition.
4. Real life analogy: two clerks updating the same bank passbook. Both read the
   balance 1000, both add 500, both write 1500. The bank lost 500 rupees.
5. The part of the program that touches the shared data must therefore run by
   only one process at a time. That part is called the **critical section**.
6. Synchronization tools (Peterson's solution, hardware instructions, semaphores,
   monitors) exist only to guarantee this "one at a time" rule.

### Diagram
```
   Process A                         Process B
   ---------                         ---------
   load  counter (5)                 load  counter (5)
   add   1        (6)                add   1        (6)
   store counter (6)                 store counter (6)
                 \                   /
                  \                 /
              final counter = 6  (should be 7)  <- lost update
```

---

## 1.2 The critical section problem

### Definition
The **critical section problem** is the problem of designing a protocol that the
processes can use to cooperate, so that when one process is executing in its
critical section no other process is allowed to execute in its critical section
at the same time.

### Points
1. Each process has a code segment, the **critical section**, in which it may
   change common variables, update a table, write a file, or use a shared device.
2. Every process must ask permission before entering (entry section), then run
   the critical section, then announce that it has finished (exit section), then
   run the rest of its code (remainder section).
3. The protocol must use only simple machine instructions (load, store, test) and
   must not assume anything about the speed of the processes or the number of
   CPUs.
4. The solution must work even if the processes are preempted in the middle of
   their entry section. This is the hard part.
5. The problem was first studied for 2 processes (Peterson, Dekker) and later
   generalised to n processes (bakery algorithm, semaphores, monitors).
6. A correct solution makes the shared data behave as if the operations happened
   one after another, which is called **atomic** (all or nothing) execution.

### Diagram
```
        ┌──────────────────────────────┐
        │  entry section               │  ask for permission
        ├──────────────────────────────┤
        │  CRITICAL SECTION            │  shared data, only ONE process
        ├──────────────────────────────┤
        │  exit section                │  give back permission
        ├──────────────────────────────┤
        │  remainder section           │  private work
        └──────────────────────────────┘
                  repeat forever
```

General structure of a process:
```
do {
    entry section          /* request permission */
        critical section   /* shared data */
    exit section           /* release permission */
        remainder section  /* local work */
} while (true);
```

---

## 1.3 The three requirements of a solution

### Definition
Any correct solution to the critical section problem must satisfy three
conditions: **mutual exclusion**, **progress**, and **bounded waiting**.

### Points
1. **Mutual exclusion:** if process Pi is executing in its critical section, then
   no other process Pj can be executing in its critical section at the same time.
   This is the main safety rule.
2. **Progress:** if no process is inside the critical section and some processes
   want to enter, then only those processes that are not in their remainder
   section can take part in the decision, and the decision cannot be postponed
   forever. In simple words, the free critical section must not stay idle when
   somebody wants it.
3. **Bounded waiting:** there must be a limit on how many times other processes
   are allowed to enter their critical sections after a process has made a
   request and before that request is granted. So a process cannot be made to
   wait forever (no starvation).
4. Mutual exclusion stops wrong results. Progress stops unnecessary waiting.
   Bounded waiting stops one unlucky process from being ignored.
5. Real life analogy: one toilet with a queue. Only one person inside (mutual
   exclusion), if it is free somebody must be allowed in (progress), and a person
   in the queue cannot be pushed back forever (bounded waiting).
6. Note: the requirements say nothing about speed or about which process goes
   first. They only forbid wrong answers and endless waiting.
7. A solution that satisfies all three is called a **correct solution**. Peterson's
   solution and semaphores satisfy all three.

### Comparison table (the three requirements)
| Requirement | One line meaning | What it prevents |
|---|---|---|
| Mutual exclusion | Only one process inside the critical section at a time | Wrong shared data (race condition) |
| Progress | If the section is free, a waiting process must get in | Idle critical section, needless delay |
| Bounded waiting | A waiting process gets in after a limited number of turns | Starvation of one process |

---

## 1.4 Peterson's solution (2 processes)

### Definition
Peterson's solution is a software solution to the critical section problem for
two processes P0 and P1, which uses two shared variables, `int turn` and
`boolean flag[2]`, and satisfies mutual exclusion, progress and bounded waiting.

### Points
1. Two processes only, P0 and P1. They share `int turn` and `boolean flag[2]`
   (flag[i] = true means Pi wants to enter).
2. `turn` decides whose turn it is when both want to enter. It is set to the
   **other** process, so the process that writes `turn` last is the polite one and
   it waits.
3. Pi sets `flag[i] = true` (I want to enter), then sets `turn = j` (you may go
   first), then waits only while `flag[j]` is true AND `turn == j`.
4. If both set their flags, `turn` holds only one value, so exactly one of the two
   `while` conditions becomes false and only that process enters. Mutual
   exclusion holds.
5. If Pj is in its remainder section, `flag[j]` is false, so Pi enters at once.
   Progress holds.
6. After Pi sets `turn = j`, Pj can enter at most one time before Pi enters,
   because Pj on exit sets `turn = i` and `flag[i]` is still true. So Pi waits at
   most for one entry of Pj. Bounded waiting holds.
7. The busy waiting loop `while (flag[j] && turn == j);` keeps the CPU spinning.
   This wastes CPU time, but it is simple and needs no special hardware.
8. Limitation: it works only for 2 processes. It also assumes that load and store
   of a variable are atomic and are not reordered by the CPU or the compiler. On
   modern out of order CPUs the stores `flag[i] = true` and `turn = j` may be
   reordered, so Peterson's solution is not guaranteed on real hardware without
   memory barriers.
9. In the exam always write the code, then say which requirement is satisfied and
   why, in one line each. That is what the examiner looks for.

### Diagram (flow of Pi)
```
        Pi starts
            |
   flag[i] = true          "I want to enter"
            |
   turn = j                "you go first"
            |
   while (flag[j] && turn == j) ? --yes--> spin here (busy wait)
            |
            no
            |
   CRITICAL SECTION
            |
   flag[i] = false         "I am out"
            |
   remainder section
```

### Code
```
/* shared variables, initialised once */
int  turn;            /* whose turn it is */
boolean flag[2];      /* flag[i] true means Pi wants to enter */

/* code of process Pi, the other process is Pj */
do {
    flag[i] = true;              /* entry section: I want to enter   */
    turn = j;                    /* but you may go first             */
    while (flag[j] && turn == j) /* wait if Pj wants in and it is
                                    Pj's turn                        */
        ;                        /* busy waiting (spin)              */

        /* CRITICAL SECTION */

    flag[i] = false;             /* exit section: I am out           */

        /* REMAINDER SECTION */
} while (true);
```

### Why it is correct (three lines to memorise)
1. Mutual exclusion: if both are in the entry section, `turn` is either i or j,
   never both, so only one passes the `while`.
2. Progress: a process in the remainder section has `flag = false`, so it cannot
   block the other one.
3. Bounded waiting: after Pi sets `turn = j`, Pj can enter only once before Pi,
   because Pj sets `turn = i` on its next entry.

---

## 1.5 Synchronization hardware support

### Definition
Synchronization hardware means special machine instructions provided by the CPU
(memory barriers, test and set, compare and swap, atomic variables) that can read
and modify a memory word in one uninterruptible step, so they can be used to
build locks.

### Points
1. Software solutions like Peterson are hard to write for n processes and break on
   modern CPUs that reorder memory operations. So hardware help is used.
2. **Memory barriers (memory fences):** instructions like `memory_barrier()`,
   `read_barrier()`, `write_barrier()` force all loads and stores before the
   fence to finish before any load or store after it. They stop the CPU and the
   compiler from reordering memory accesses. They are used on multiprocessors
   where each CPU has its own cache.
3. **test_and_set:** one atomic instruction that returns the old value of a
   boolean and sets it to true. Nothing can come in between the read and the
   write.
4. **compare_and_swap (CAS):** one atomic instruction that compares a value with
   an expected value and, if they are equal, replaces it with a new value. It
   returns the old value so the caller knows whether the swap happened.
5. **Atomic variables:** integers or booleans with operations such as
   `increment()` and `decrement()` that are done atomically. They are used for
   counters shared between threads.
6. **Disabling interrupts:** on a single CPU, the kernel can simply turn off
   interrupts while it changes a shared variable. This is easy but bad for
   multiprocessors (other CPUs still run) and bad for real time systems (long
   interrupt free sections delay urgent work).
7. **Mutex lock / spinlock:** a lock built from these instructions. `acquire()`
   loops on `test_and_set` until it gets the lock, `release()` sets it to false.
   A spinlock keeps the CPU busy while waiting, which is fine for very short
   critical sections on multiprocessors.
8. test_and_set gives mutual exclusion but not bounded waiting by itself. A
   process can lose the race again and again. The bounded waiting version below
   adds a `waiting[]` array so each process is served in turn.

### Diagram (test_and_set lock)
```
   acquire():                        release():
   while (test_and_set(&lock))       lock = false;
        ;  /* spin */
   /* critical section */
```

### Bounded waiting mutual exclusion using test_and_set (n processes)
```
boolean waiting[n];        /* all false */
boolean lock;              /* false */

do {
    waiting[i] = true;             /* I want to enter */
    key = true;
    while (waiting[i] && key)
        key = test_and_set(&lock); /* spin until I get the lock */
    waiting[i] = false;            /* I am inside now */

        /* CRITICAL SECTION */

    j = (i + 1) % n;               /* find the next waiting process */
    while ((j != i) && !waiting[j])
        j = (j + 1) % n;
    if (j == i)                    /* nobody else is waiting */
        lock = false;              /* free the lock */
    else
        waiting[j] = false;        /* pass the lock to the next one */
} while (true);
```
This version hands the lock to the next waiting process in circular order, so
every process gets a turn and bounded waiting is satisfied.

### Comparison table (software vs hardware solution)
| Point | Peterson's solution | Hardware (test_and_set, CAS) |
|---|---|---|
| Number of processes | Only 2 | Any number |
| Needs special hardware | No, pure software | Yes, atomic instruction |
| Works on modern reordering CPUs | Not without barriers | Yes, with barriers |
| Busy waiting | Yes | Yes (spinlock) |
| Bounded waiting | Yes | Only with the extra waiting[] array |
| Ease of use | Simple code, tricky proof | Simple to use, simple to prove |

---

## 1.6 Solutions to the critical section problem, in one place

### Points
1. **Software solutions:** Peterson's solution (2 processes), Dekker's algorithm,
   Lamport's bakery algorithm (n processes, first come first served).
2. **Hardware solutions:** disable interrupts, memory barriers, test_and_set,
   compare_and_swap, atomic variables.
3. **Semaphores:** a semaphore is an integer with two atomic operations, `wait()`
   and `signal()`. A binary semaphore (mutex) with value 1 gives mutual
   exclusion. Semaphores also allow waiting without busy spinning.
4. **Mutex locks:** the simplest OS tool, `acquire()` and `release()` around the
   critical section.
5. **Monitors:** a high level construct where the compiler adds the locking, so
   the programmer cannot forget to unlock.
6. For a producer consumer problem the same tools are used with two more
   semaphores, `empty` and `full`, to make the producer wait when the buffer is
   full and the consumer wait when it is empty.

### Comparison table (choose the tool)
| Tool | Processes | Busy wait | Best used when |
|---|---|---|---|
| Peterson | 2 | Yes | Theory question, small example |
| test_and_set / CAS | Any | Yes | Very short critical section, kernel locks |
| Semaphore | Any | No (blocking) | General OS use, classical problems |
| Monitor | Any | No | High level languages, Java |

---

*In short:* A critical section is the shared code part; a correct solution gives
mutual exclusion, progress and bounded waiting, and Peterson does it for two
processes with `flag[]` and `turn`.

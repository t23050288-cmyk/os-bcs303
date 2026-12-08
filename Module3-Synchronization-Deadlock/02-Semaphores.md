# 2. Semaphores: Definition, Usage, Implementation, Mutual Exclusion

Covers: "Define semaphores. Explain mutual exclusion implementation with
semaphores", "Define semaphore. Explain how mutual exclusion can be implemented
using semaphores", "What is Semaphore, explain its usage and implementation",
"What is a semaphore?" (first part of MODEL Q6c).

---

## 2.1 Semaphore: definition and types

### Definition
A **semaphore** S is a synchronization variable that is an integer value which can
be changed only by two atomic operations, `wait(S)` (also called P, down, acquire)
and `signal(S)` (also called V, up, release). It is used to control access to
shared resources.

### Points
1. A semaphore is a protected integer plus a queue of waiting processes. The two
   operations on it are atomic, no other process can see a half finished
   operation.
2. **Counting semaphore:** value can be any integer, from 0 up to the number of
   free resources. It is used to count free instances of a resource (for example
   5 printers, 3 empty buffer slots).
3. **Binary semaphore (mutex):** value is only 0 or 1. It is used like a lock,
   for mutual exclusion.
4. `wait(S)` means "I need the resource, take one". `signal(S)` means "I finished
   with the resource, give one back".
5. If the value is positive, `wait` simply decreases it and the process continues.
   If the value is 0, the process must wait, and `signal` later wakes one waiting
   process.
6. Real life analogy: a car park with N free slots. The display board shows N.
   A car entering (wait) reduces the number by 1. A car leaving (signal) adds 1.
   When the display shows 0, new cars wait at the gate.
7. A semaphore is not the same as a normal integer, because a normal integer has
   no queue and no atomic guarantee. Using a normal integer for locking leads to
   race conditions.

### Diagram (semaphore as a counter plus a queue)
```
                 ┌───────────────────────────┐
   wait(S) --->  │   S = 3   (value)         │  <--- signal(S)
                 │   queue: [P4][P5]         │
                 └───────────────────────────┘
   S > 0 : S = S - 1, process continues
   S = 0 : process is added to the queue and blocks
   signal: S = S + 1 if queue empty, else wake one process from the queue
```

---

## 2.2 The two operations (definitions and code)

### Definition
`wait(S)` decreases the semaphore value, and blocks the caller if the value is
not positive. `signal(S)` increases the value, and wakes up one blocked process if
any process is waiting.

### Points
1. Busy waiting version (spin): `wait` loops until S > 0. This wastes CPU time
   but is simple and is what is drawn in most short answers.
2. Blocking version: `wait` adds the process to the semaphore's waiting queue and
   calls `block()`. `signal` removes one process from the queue and calls
   `wakeup()`. The CPU is not wasted.
3. Both versions must be atomic. In the blocking version, interrupts are disabled
   around the queue operations (on a uniprocessor) so that two processes cannot
   change the value or the queue at the same time.
4. The value of a counting semaphore can never go negative in the blocking
   version, because the count of blocked processes is kept separately (as the
   negative magnitude in the classical Silberschatz definition).
5. Signal on a semaphore whose value is 0 with a non empty queue does not increase
   the value, it just moves one process to the ready queue.

### Code (busy waiting version)
```
wait(S) {
    while (S <= 0)
        ;        /* busy wait */
    S--;
}

signal(S) {
    S++;
}
```

### Code (blocking version, as in Silberschatz)
```
typedef struct {
    int value;
    struct process *list;   /* queue of waiting processes */
} semaphore;

wait(semaphore *S) {
    S->value--;
    if (S->value < 0) {
        add this process to S->list;
        block();                 /* sleep */
    }
}

signal(semaphore *S) {
    S->value++;
    if (S->value <= 0) {
        remove a process P from S->list;
        wakeup(P);               /* move P to ready queue */
    }
}
```
Here a negative value means "this many processes are waiting". If S is 0, the
next `wait` makes it -1 and that process blocks.

---

## 2.3 Usage 1: mutual exclusion with a binary semaphore

### Definition
Mutual exclusion is implemented by giving one binary semaphore, called `mutex`
and initialised to 1, to all the processes that share the critical section. Each
process calls `wait(mutex)` before the critical section and `signal(mutex)` after
it.

### Points
1. Initialise `mutex = 1`, which means "the critical section is free".
2. The first process to call `wait(mutex)` finds value 1, decreases it to 0 and
   enters. It is now the owner.
3. Any other process that calls `wait(mutex)` finds 0 and blocks (or spins), so it
   cannot enter. Mutual exclusion is guaranteed.
4. When the owner calls `signal(mutex)`, the value becomes 1 and one blocked
   process is woken. It now enters the critical section.
5. Because every process follows the same order (wait first, signal last), only
   one process can be inside at a time. This is exactly the "one toilet, one key"
   idea: whoever holds the key can enter, others wait for the key.
6. If a programmer forgets `signal`, the value stays 0 and every other process
   waits forever. This is a **deadlock** caused by a programming mistake.
7. If a programmer calls `signal` before `wait` (wrong order), more than one
   process can enter, so mutual exclusion is lost.
8. Bounded waiting is not automatic with semaphores. It depends on how the queue
   is served. A FIFO queue gives bounded waiting. A LIFO queue can starve a
   process.

### Diagram (two processes, one mutex)
```
   mutex = 1

   P0: wait(mutex)   -> mutex = 0, P0 enters
   P1: wait(mutex)   -> mutex = 0, P1 blocks (added to queue)
       ... P0 works in critical section ...
   P0: signal(mutex) -> mutex = 1, wake P1
   P1: (resumes)     -> mutex = 0, P1 enters
   P1: signal(mutex) -> mutex = 1
```

### Code
```
semaphore mutex = 1;          /* shared, initialised once */

do {
    wait(mutex);              /* entry section  */

        /* CRITICAL SECTION */

    signal(mutex);            /* exit section   */

        /* REMAINDER SECTION */
} while (true);
```

---

## 2.4 Usage 2: process ordering (synchronization)

### Definition
A semaphore can also force one process to run before another by initialising it
to 0, so the second process must wait until the first one signals.

### Points
1. Take `semaphore synch = 0`.
2. Statement S1 in process P1, then `signal(synch)`.
3. Process P2 runs `wait(synch)` and then statement S2.
4. Because `synch` starts at 0, P2 blocks at `wait` until P1 has executed S1 and
   signalled. So S1 always happens before S2.
5. This is the "green signal" idea. The semaphore value 0 means red light, and
   `signal` turns it green.
6. This ordering use is the base of the producer consumer solution, where the
   producer signals `full` and the consumer signals `empty`.

### Diagram
```
   P1:  S1 ; signal(synch)          synch = 0 -> 1
   P2:  wait(synch) ; S2            P2 waits until the signal arrives
   Order guaranteed: S1 before S2
```

---

## 2.5 Implementation issues, deadlock and starvation

### Definition
Semaphore misuse (wrong order, missing signal, two semaphores taken in different
orders) leads to deadlock (processes wait for each other forever) or starvation
(a process waits forever while others go ahead).

### Points
1. **Deadlock:** P0 does `wait(S)` then `wait(Q)`, P1 does `wait(Q)` then
   `wait(S)`. If both get their first semaphore, each waits for the other's
   semaphore forever. Rule to avoid it: all processes must take the semaphores in
   the same order.
2. **Starvation (indefinite blocking):** a process is blocked on a semaphore and
   the queue is not FIFO, so other processes keep overtaking it. The process may
   wait forever even though the system is making progress.
3. **Priority inversion:** a low priority process holds a mutex needed by a high
   priority process, and a medium priority process keeps the CPU. The high
   priority process is delayed by a lower one. Solution: priority inheritance
   (the low priority holder temporarily gets the high priority).
4. **Spinning vs blocking:** spinlocks waste CPU but avoid the cost of a context
   switch, so they are good for very short critical sections on multiprocessors.
   Blocking semaphores are better for long critical sections.
5. Semaphores are low level. The programmer must remember every wait and signal
   pair. Monitors and mutexes with automatic release reduce these bugs.
6. A semaphore with value greater than 1 controls a pool of identical resources,
   for example 3 tape drives: `wait` takes one, `signal` returns one.

### Comparison table (semaphore types and uses)
| Type | Initial value | Operation | Typical use |
|---|---|---|---|
| Binary semaphore (mutex) | 1 | wait takes the only permit | Mutual exclusion for one critical section |
| Counting semaphore | N (number of resources) | wait takes one unit, signal returns one | Pool of N identical resources, empty/full counts |
| Ordering semaphore | 0 | signal first, then wait | Force S1 before S2 |

### Comparison table (semaphore vs mutex lock vs monitor)
| Point | Semaphore | Mutex lock | Monitor |
|---|---|---|---|
| Value | Integer, can be > 1 | Only locked or unlocked | Hidden lock + condition variables |
| Who releases | Any process can signal | Only the owner unlocks | Compiler inserts unlock |
| Ordering use | Yes (value 0) | No | Yes, with condition variables |
| Risk of programmer error | High | Medium | Low |

---

*In short:* A semaphore is an integer with atomic wait and signal; a binary
semaphore initialised to 1 wrapped around a critical section gives mutual
exclusion.

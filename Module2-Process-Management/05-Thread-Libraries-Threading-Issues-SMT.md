# 05. Thread Libraries, Threading Issues and Simultaneous Multithreading (SMT)

Covers syllabus group 2.7: "What do you mean by thread libraries, discuss threading issues", "short notes on threading issues", "with diagram explain SMT architecture".

---

## 2.7.1 Thread Libraries

### Definition
A thread library is a set of API functions given to the programmer for creating and managing threads, such as `pthread_create()`, `pthread_join()` and `pthread_exit()`. The library provides the interface, while the actual threads may be implemented in user space or by the kernel.

### Points
1. A thread library gives the programmer functions to **create** a thread, **wait** for it to finish, **terminate** it, and pass data to it and get results back.
2. There are two ways to implement a thread library. In the **user space** way, the library keeps all thread data structures in user memory and the functions are ordinary local calls with no kernel support. In the **kernel space** way, the library calls system calls and the kernel creates and schedules the threads.
3. The user space way is fast but suffers from the blocking call problem. The kernel way is slower but gives true parallelism and safe blocking.
4. The three main thread libraries are **POSIX Pthreads**, **Windows threads** and **Java threads**.
5. **POSIX Pthreads** is a standard (IEEE 1003.1c) API, not an implementation. It can be provided as a user level library or as a kernel level library. It is available on Linux, macOS and UNIX. Functions: `pthread_create`, `pthread_join`, `pthread_exit`, `pthread_attr_init`.
6. **Windows threads** is a kernel level library available on Windows systems. The main call is `CreateThread()`, along with `WaitForSingleObject()`.
7. **Java threads** are managed by the JVM. The programmer uses the `Thread` class or the `Runnable` interface, with `start()` and `join()`. On most JVMs the Java threads are mapped to kernel threads of the host OS, so the mapping depends on the host multithreading model.
8. **Implicit threading** is an alternative to writing threads by hand: the programmer writes tasks and the library or compiler creates the threads. Examples are thread pools, fork join, OpenMP and Grand Central Dispatch.
9. Real life analogy: the thread library is the remote control of a TV. The remote gives you buttons (API). Whether the TV has one tuner or many (user or kernel implementation) is hidden from you.

### Example (Pthreads program)
```c
#include <pthread.h>
#include <stdio.h>

int sum = 0;

void *runner(void *param) {
    int n = *(int *)param;
    for (int i = 1; i <= n; i++)
        sum += i;
    pthread_exit(0);
}

int main() {
    pthread_t tid;
    pthread_attr_t attr;
    int n = 5;
    pthread_attr_init(&attr);              /* default attributes      */
    pthread_create(&tid, &attr, runner, &n); /* create the thread     */
    pthread_join(tid, NULL);               /* wait for the thread     */
    printf("sum = %d\n", sum);             /* prints sum = 15         */
    return 0;
}
```
Compile with `gcc program.c -pthread -o program`. Here `pthread_create` makes the thread, `pthread_join` makes the parent wait, and `pthread_exit` ends the thread.

*In short:* A thread library is the API for creating and joining threads, and the three standard ones are Pthreads, Windows threads and Java threads.

---

## 2.7.2 Threading Issues

### Definition
Threading issues are the design problems that appear when a program has many threads in one process: the meaning of fork and exec, signal handling, thread cancellation, thread local storage, scheduler activations and thread pools.

### Points (fork and exec)
1. The `fork()` system call creates a new process. In a multithreaded program it is not clear whether the new process should have **only the calling thread** or **all threads** of the parent.
2. UNIX provides both: `fork()` duplicates only the calling thread, and the `fork1()` or POSIX version with all threads duplicates all of them. Most systems copy only the calling thread, because a full copy is expensive.
3. The `exec()` call replaces the whole process image with a new program. If `exec()` is called right after `fork()`, copying all threads is wasted work, so copying only the calling thread is correct.
4. Rule to remember: if the child calls `exec()` immediately, duplicate only the calling thread; if the child continues to run as a separate program, duplicate all threads.

### Points (signal handling)
5. A **signal** is an asynchronous notification sent to a process, for example `SIGINT` from Ctrl+C or `SIGSEGV` for a bad memory access. Signals can be delivered to a process or to a specific thread.
6. In a multithreaded program the signal may be delivered to the thread to which it applies, to every thread, to some threads, or to one specific thread chosen by the program.
7. The signal handler can run on any thread that does not block the signal, so the handler must be written carefully (usually by masking signals in the other threads).

### Points (thread cancellation)
8. **Thread cancellation** means terminating a thread before it finishes. Example: a browser stops a page loading thread when the user presses Stop.
9. **Asynchronous cancellation** kills the target thread immediately. It is fast, but the thread may be holding a lock or updating shared data, so resources may leak or data may be corrupted.
10. **Deferred cancellation** sets a flag and the thread checks it at **cancellation points** and then exits cleanly. It is safe, but the thread may never reach a cancellation point. Pthreads uses deferred cancellation by default.

### Points (thread local storage and other issues)
11. **Thread local storage (TLS)** gives each thread its own copy of certain data, such as `errno` or a transaction ID, without using a stack variable. It is like static data but private to each thread.
12. **Scheduler activations** are the kernel to library upcalls used in the many to many model, so the library knows how many LWPs are available and can adjust the number of running user threads.
13. **Thread pools** keep a fixed set of worker threads. A request is handed to a free thread, which avoids the cost of creating a thread for every request and limits the total number of threads.
14. **Data sharing problem**: threads share global variables, so the programmer must use mutexes and semaphores to avoid race conditions. This is the biggest practical issue in multithreaded programs.

### Diagram (thread cancellation: asynchronous vs deferred)
```
  ASYNCHRONOUS                        DEFERRED
  request ──> thread killed at once   request ──> flag set
              (may hold locks)                    |
                                        thread reaches cancellation point
                                                  |
                                        checks flag, cleans up, exits
```

### Diagram (thread pool)
```
   requests                 thread pool (fixed size)
   ┌───┐  ┌───┐             ┌──────┐ ┌──────┐ ┌──────┐
   │ R1│  │ R2│  ─────────> │ W1   │ │ W2   │ │ W3   │
   └───┘  └───┘             └──────┘ └──────┘ └──────┘
   ┌───┐                       ^         ^        ^
   │ R3│  ─────────────────────┘         │        │
   └───┘        queue of waiting requests┘        │
                                                  │
   each free worker takes one request, finishes it, takes the next
```

### Comparison table (asynchronous vs deferred cancellation)
| Point | Asynchronous cancellation | Deferred cancellation |
|---|---|---|
| When it stops | Immediately | At the next cancellation point |
| Speed | Fast | Slower |
| Safety | Unsafe, locks and data may be left inconsistent | Safe, cleanup code runs |
| Default in Pthreads | No | Yes |
| Use | Urgent cases | Normal programs |

*In short:* The six threading issues are fork and exec meaning, signal handling, cancellation, thread local storage, scheduler activations and thread pools.

---

## 2.7.3 Simultaneous Multithreading (SMT)

### Definition
Simultaneous multithreading (SMT) is a hardware technique in which one physical processor core keeps the state of several threads at the same time and issues instructions from more than one thread in the same clock cycle, so the execution units stay busy even when one thread stalls.

### Points
1. SMT is a hardware level form of multithreading. It is also known by Intel's name **Hyper Threading**.
2. In a normal superscalar CPU, one thread supplies instructions. If that thread stalls (for example on a cache miss), the execution units sit idle for many cycles.
3. In SMT, the core has **several sets of registers and program counters** (one per hardware thread) but **shares the execution units** (ALU, floating point unit, load store unit) and the caches.
4. The CPU can therefore pick instructions from two or more threads in the **same cycle**, filling the empty slots. The operating system sees one core as **two logical processors**.
5. SMT needs no software change: the OS just schedules threads to the logical processors as if they were separate CPUs.
6. Advantage: better utilization of the existing execution units, so more throughput at low extra cost (about 15 to 30 percent in practice, not double).
7. Disadvantage: threads compete for the same caches and execution units, so a single thread runs no faster, and security problems such as side channel attacks exist because the threads share the cache.
8. **Chip multithreading (CMT)** is a related idea used by Sun UltraSPARC T1, which has 8 cores with 4 hardware threads each, giving 32 logical processors. CMT uses simpler cores and SMT uses complex cores with extra thread state.
9. Real life analogy: one teacher (execution units) handling two students (threads). While student A is thinking, the teacher answers student B. The teacher is always busy, but each student is not taught twice as fast.

### Diagram (SMT architecture)
```
                        ┌────────────────────────────────────────────┐
                        │            PHYSICAL CORE                   │
                        │                                            │
   thread 0 state ─────>│  ┌──────────┐                              │
   (PC, registers)      │  │ thread 0 │──┐                           │
                        │  │ fetch    │  │                           │
                        │  └──────────┘  │   ┌──────────────────────┐ │
                        │                ├──>│  instruction issue   │ │
                        │  ┌──────────┐  │   │  and scheduling unit │ │
   thread 1 state ─────>│  │ thread 1 │──┘   └──────────┬───────────┘ │
   (PC, registers)      │  │ fetch    │                │             │
                        │  └──────────┘                v             │
                        │              ┌───────┬────────┬─────────┐  │
                        │              │ ALU 0 │ ALU 1  │  FPU    │  │
                        │              └───────┴────────┴─────────┘  │
                        │              shared execution units        │
                        │              ┌──────────────────────────┐  │
                        │              │ shared L1 / L2 cache     │  │
                        │              └──────────────────────────┘  │
                        └────────────────────────────────────────────┘
                                        |
                                        v
                        OS sees TWO logical processors (LP0, LP1)
```

### Diagram (thread issue slots in one cycle)
```
  cycle:        1      2      3      4
  no SMT:      T0     T0     --     --      (T0 stalled, units idle)
  with SMT:    T0     T1     T1     T0      (units kept busy)
```

### Comparison table (SMT vs CMT)
| Point | SMT (Hyper Threading) | CMT (chip multithreading) |
|---|---|---|
| Threads per core | Several hardware threads in one complex core | Several simple cores, each with a few threads |
| Shares | Execution units and caches | Nothing inside a core, only the chip resources |
| Cost | Small extra register state | More cores, more area |
| Example | Intel Pentium 4 and later, modern x86 | Sun UltraSPARC T1 (8 cores x 4 threads) |
| Gain | 15 to 30 percent throughput | Near linear with the number of cores |

*In short:* SMT keeps one core busy by issuing instructions from two or more thread states in the same cycle, and the OS sees two logical CPUs.

---

## 2.7.4 Extra Points Often Asked With This Topic

### Points
1. **Thread scheduling scope**: process contention scope (PCS) means the library schedules user threads onto LWPs inside one process, and system contention scope (SCS) means the kernel schedules kernel threads on the CPUs.
2. **Pthreads scheduling calls**: `pthread_setschedparam()` and `pthread_getschedparam()` set and get the scheduling policy and priority of a thread.
3. **Thread safe code**: library functions such as `strtok()` keep state in global variables, so they are not safe with threads. Reentrant versions like `strtok_r()` must be used.
4. **Advantages of user level threads for libraries**: the library can be used on an OS that has no thread support, and the calls are fast. The cost is no parallelism and blocking on one call.
5. **SMT and the OS**: Linux treats each hardware thread as a separate logical CPU in the scheduler, which is why the `nproc` command shows more CPUs than physical cores.

*In short:* Threads need careful library choices, thread safe functions and awareness of contention scope and SMT hardware.

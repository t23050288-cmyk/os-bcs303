# 3. Classical Problems of Synchronization: Bounded Buffer, Readers and Writers, Dining Philosophers

Covers: "Explain the classical bounded buffer problem of synchronization. Give the
solution", "Explain Reader's-Writer's problem using semaphores", "Explain Reader's
and Writer's problem in detail", "Write a code for readers-writers process", "What
is a semaphore? State the Dining Philosopher problem and give a solution using
semaphore", "Discuss the solution to the classical dining philosopher problem",
"Discuss Dining philosopher's problem with example", "Illustrate how dining
philosophers' problem can be solved using semaphores", "Outline the solutions of
Dining-Philosopher problem", "Discuss the structure of philosopher", "What is a
deadlock? Explain the situation of the dining philosophers problem", and the
D25 producer consumer algorithm request.

Program files: `/app/conversations/6ae8c1b8fa207d38534120df/os_work/prod_cons.c`
(also copied at `os_work/cprog/prod_cons.c`), output at
`os_work/cprog/pc_out.txt`.

---

## 3.1 The bounded buffer problem (producer consumer)

### Definition
The **bounded buffer problem** (producer consumer problem) is a classical
synchronization problem in which a producer process puts items into a buffer of
fixed size n and a consumer process removes items from it, and the two must be
synchronized so that the producer waits when the buffer is full and the consumer
waits when the buffer is empty.

### Points
1. The buffer holds at most n items. `in` is the index where the producer writes,
   `out` is the index from where the consumer reads. Both wrap around modulo n.
2. If the producer is faster, it may try to write into a full buffer and overwrite
   data that the consumer has not read yet. So the producer must wait while
   `count == n`.
3. If the consumer is faster, it may try to read from an empty buffer and read
   garbage. So the consumer must wait while `count == 0`.
4. The buffer itself is shared data, so the producer and consumer must not change
   `in`, `out` and `count` at the same time. That needs mutual exclusion.
5. So we need three semaphores: `mutex = 1` for mutual exclusion, `empty = n` to
   count free slots, `full = 0` to count filled slots.
6. The producer does `wait(empty)`, `wait(mutex)`, insert, `signal(mutex)`,
   `signal(full)`. The consumer does `wait(full)`, `wait(mutex)`, remove,
   `signal(mutex)`, `signal(empty)`.
7. The order of the two waits in the producer is very important. `wait(empty)` must
   come before `wait(mutex)`. If you write `wait(mutex)` first and then wait for
   `empty` on a full buffer, the producer sleeps holding the mutex, the consumer
   can never enter to free a slot, and the system deadlocks.
8. Real life analogy: a small kitchen counter. The cook (producer) can put only n
   plates on the counter. The waiter (consumer) takes plates away. If the counter
   is full the cook stops; if it is empty the waiter waits.
9. Counting semaphores `empty` and `full` give the ordering (producer before
   consumer for each item), and `mutex` gives mutual exclusion. So the solution
   shows both uses of semaphores together.

### Diagram
```
   Producer                                  Consumer
   --------                                  --------
   wait(empty)   /* free slot?  */           wait(full)   /* item? */
   wait(mutex)   /* enter CS   */            wait(mutex)
      buf[in] = item                            item = buf[out]
      in = (in+1) % n                           out = (out+1) % n
      count++                                   count--
   signal(mutex)                             signal(mutex)
   signal(full)  /* one more item */         signal(empty) /* one more slot */

   buffer (n = 3):   [ 7 ][ 8 ][   ]     in -> next free slot
                       ^                    out -> next item to take
                       out
```

### Code (semaphore solution)
```
#define N 3                     /* buffer size */
int buffer[N];
int in = 0, out = 0;

semaphore mutex = 1;            /* mutual exclusion on the buffer */
semaphore empty = N;            /* number of free slots         */
semaphore full  = 0;            /* number of filled slots       */

/* producer process */
do {
    produce an item in nextp;
    wait(empty);                /* wait for a free slot   */
    wait(mutex);                /* enter critical section */
        buffer[in] = nextp;
        in = (in + 1) % N;
    signal(mutex);              /* leave critical section */
    signal(full);               /* one more item is ready */
} while (true);

/* consumer process */
do {
    wait(full);                 /* wait for an item       */
    wait(mutex);                /* enter critical section */
        nextc = buffer[out];
        out = (out + 1) % N;
    signal(mutex);              /* leave critical section */
    signal(empty);              /* one more slot is free  */
    consume the item in nextc;
} while (true);
```

---

## 3.2 Producer consumer C program (compiled and run)

The program below is a complete working C program with POSIX threads and POSIX
semaphores. It is the exact source of
`os_work/prod_cons.c` (same file at `os_work/cprog/prod_cons.c`).

Compile and run:
```
gcc prod_cons.c -pthread -o prod_cons
./prod_cons
```

### Program source (`os_work/prod_cons.c`)
```c
#include <stdio.h>
#include <pthread.h>
#include <semaphore.h>

#define N 3          /* buffer size */
#define ITEMS 6      /* items to produce */

int buf[N], in = 0, out = 0;
sem_t empty, full, mutex;

void *producer(void *a) {
    for (int i = 1; i <= ITEMS; i++) {
        sem_wait(&empty);              /* wait for a free slot */
        sem_wait(&mutex);              /* enter critical section */
        buf[in] = i; in = (in + 1) % N;
        printf("Produced %d\n", i);
        sem_post(&mutex);              /* leave critical section */
        sem_post(&full);               /* one more full slot */
    }
    return NULL;
}
void *consumer(void *a) {
    for (int i = 1; i <= ITEMS; i++) {
        sem_wait(&full);               /* wait for an item */
        sem_wait(&mutex);
        int x = buf[out]; out = (out + 1) % N;
        printf("Consumed %d\n", x);
        sem_post(&mutex);
        sem_post(&empty);              /* one more empty slot */
    }
    return NULL;
}
int main(void) {
    pthread_t p, c;
    sem_init(&empty, 0, N); sem_init(&full, 0, 0); sem_init(&mutex, 0, 1);
    pthread_create(&p, NULL, producer, NULL);
    pthread_create(&c, NULL, consumer, NULL);
    pthread_join(p, NULL); pthread_join(c, NULL);
    return 0;
}
```

### Output (real run, from `os_work/cprog/pc_out.txt`)
```
Produced 1
Produced 2
Produced 3
Consumed 1
Consumed 2
Consumed 3
Produced 4
Produced 5
Produced 6
Consumed 4
Consumed 5
Consumed 6
```

### How to read the output
1. `N = 3`, so the producer can fill only three slots. It prints Produced 1, 2, 3
   and then blocks on `sem_wait(&empty)`.
2. The consumer now runs three times, printing Consumed 1, 2, 3, and each
   `sem_post(&empty)` wakes the producer for one more item.
3. The same pattern repeats for items 4, 5, 6.
4. So the output itself shows the bounded buffer working: the producer never gets
   more than 3 items ahead of the consumer.
5. `sem_init(&mutex, 0, 1)` gives the mutual exclusion, `empty` starts at N and
   `full` starts at 0, exactly like the algorithm in section 3.1.

---

## 3.3 The readers and writers problem

### Definition
The **readers and writers problem** is a classical synchronization problem in
which several reader processes may read a shared database at the same time, but a
writer process must have exclusive access: no other reader and no other writer may
be active while a writer is writing.

### Points
1. Readers only read the data, so any number of readers can read together without
   any problem. Two readers never disturb each other.
2. Writers change the data. If a writer and a reader run together the reader may
   read half updated data. If two writers run together the data may be corrupted.
3. So a writer needs **exclusive** access, while readers need **shared** access.
   This is a more general problem than the critical section problem, which allows
   only one process.
4. **First readers and writers problem (readers preference):** no reader is kept
   waiting unless a writer already has permission to use the database. If readers
   keep arriving, a writer may wait forever. This is called writer starvation.
5. **Second readers and writers problem (writers preference):** once a writer is
   waiting, no new reader is allowed to start, so the writer is not starved. But
   then readers can starve if writers keep arriving.
6. Shared variables: `semaphore rw_mutex = 1` (for writers and for the first and
   last reader), `semaphore mutex = 1` (protects `read_count`), `int read_count = 0`.
7. `read_count` counts how many readers are inside. The first reader locks
   `rw_mutex` so that no writer can enter. The last reader unlocks `rw_mutex` so
   that a writer can now enter.
8. Real life analogy: a library reading room. Any number of people can read the
   same book copies quietly (readers), but a person repairing the shelf (writer)
   needs the room empty.
9. Real use: file systems, databases, caches. Many processes read a file, but a
   write must not overlap with a read.

### Diagram
```
   Reader                                 Writer
   ------                                 ------
   wait(mutex)                            wait(rw_mutex)
   read_count++                             /* write, exclusive */
   if (read_count == 1)                     signal(rw_mutex)
       wait(rw_mutex)   /* first reader locks out writers */
   signal(mutex)

      /* read, shared: many readers at once */

   wait(mutex)
   read_count--
   if (read_count == 0)
       signal(rw_mutex) /* last reader lets writers in */
   signal(mutex)

   Allowed states:
     R R R  (ok, shared)      W  (ok, exclusive)      R W  (not allowed)
```

### Code (first readers and writers problem, readers preference)
```
semaphore rw_mutex = 1;      /* shared by readers and writers */
semaphore mutex    = 1;      /* protects read_count          */
int read_count = 0;          /* how many readers are inside  */

/* writer process */
do {
    wait(rw_mutex);
        /* WRITE the database */
    signal(rw_mutex);
} while (true);

/* reader process */
do {
    wait(mutex);                     /* protect read_count */
        read_count++;
        if (read_count == 1)         /* first reader in */
            wait(rw_mutex);          /* lock out writers */
    signal(mutex);

        /* READ the database, many readers can do this together */

    wait(mutex);
        read_count--;
        if (read_count == 0)         /* last reader out */
            signal(rw_mutex);        /* let a writer in  */
    signal(mutex);
} while (true);
```

### Second version, writers preference (one extra semaphore)
```
semaphore rw_mutex = 1, mutex = 1, wsem = 1;
int read_count = 0;

/* writer */
wait(wsem);            /* one writer at a time, and blocks new readers */
    wait(rw_mutex);
        /* write */
    signal(rw_mutex);
signal(wsem);

/* reader */
wait(wsem);            /* if a writer is waiting, readers wait here */
    wait(mutex);
        read_count++;
        if (read_count == 1) wait(rw_mutex);
    signal(mutex);
signal(wsem);
    /* read */
wait(mutex);
    read_count--;
    if (read_count == 0) signal(rw_mutex);
signal(mutex);
```

### Comparison table (readers preference vs writers preference)
| Point | First problem (readers preference) | Second problem (writers preference) |
|---|---|---|
| New readers when a writer waits | Allowed | Blocked |
| Who can starve | Writer | Reader |
| Extra semaphore | Not needed | One more (`wsem`) |
| Used when | Reads are frequent and short | Writes are urgent, e.g. logging |

---

## 3.4 The dining philosophers problem

### Definition
The **dining philosophers problem** is a classical synchronization problem with
five philosophers sitting around a round table, with one chopstick (fork) between
each pair, and each philosopher needs both the left and the right chopstick to
eat, so the sharing of the five chopsticks must be synchronized without deadlock
and without starvation.

### Points
1. Five philosophers sit around a circular table. There are five chopsticks, one
   between each pair of neighbours.
2. A philosopher thinks for some time, then becomes hungry and tries to pick up
   the left chopstick and then the right chopstick, eats, and puts both down.
3. A chopstick can be held by only one philosopher at a time, so each chopstick is
   a shared resource that needs mutual exclusion (one semaphore per chopstick).
4. The naive solution is: `wait(chopstick[i])`, `wait(chopstick[(i+1)%5])`, eat,
   `signal` both. This can **deadlock**: if all five pick up their left chopstick
   at the same time, each holds one and waits for the right one forever.
5. It is the standard example of a deadlock (deadly embrace) and also of a resource
   allocation problem. The circular wait is visible: each philosopher waits for the
   neighbour's chopstick.
6. The problem is also a model of real systems: processes needing two resources
   (two locks, two files, two tape drives) in a circular arrangement.

### Diagram
```
                    P0
              c0  /    \ c1
                 /      \
             P4 /        \ P1
                \        /
             c4  \      / c2
                  \    /
                    P2
                     |
                    c3

   P0 needs c0 and c1
   P1 needs c1 and c2
   P2 needs c2 and c3
   P3 needs c3 and c4
   P4 needs c4 and c0      <- circular wait if everyone takes the left one first
```

### Structure of a philosopher
```
   philosopher i  (i = 0 .. 4)

   do {
       think();                        /* thinking state            */
       wait(chopstick[i]);             /* pick up LEFT  chopstick   */
       wait(chopstick[(i+1) % 5]);     /* pick up RIGHT chopstick   */
       eat();                          /* eating state              */
       signal(chopstick[i]);           /* put down LEFT             */
       signal(chopstick[(i+1) % 5]);   /* put down RIGHT            */
   } while (true);
```
The structure has three states (thinking, hungry, eating), two resources (left and
right chopstick) and the two waits must both succeed before eating.

### Code (naive semaphore solution, shows the deadlock)
```
semaphore chopstick[5] = {1, 1, 1, 1, 1};   /* one per chopstick */

/* philosopher i */
do {
    wait(chopstick[i]);              /* left  */
    wait(chopstick[(i + 1) % 5]);    /* right */
        /* EAT */
    signal(chopstick[i]);
    signal(chopstick[(i + 1) % 5]);
        /* THINK */
} while (true);
```
If all five execute the first `wait` at the same time, all five chopsticks become
0 and every philosopher blocks on the second `wait`. Deadlock.

---

## 3.5 Solutions to the dining philosophers problem

### Definition
The dining philosophers deadlock is removed by breaking the circular wait or by
limiting the number of philosophers who may try to eat at the same time, so all
five can eat eventually.

### Points
1. **Allow at most four philosophers at the table:** use one counting semaphore
   `room = 4`. A philosopher does `wait(room)` before picking up chopsticks and
   `signal(room)` after putting them down. With at most four, at least one
   philosopher can always get both chopsticks. Deadlock is impossible.
2. **Pick up both chopsticks inside a critical section (all or nothing):** a
   philosopher takes the two chopsticks only if both are free. Use a mutex around
   the pair of waits. Nobody can hold one and wait for the other.
3. **Asymmetric solution (odd and even):** an odd numbered philosopher picks up
   the left chopstick first, an even numbered philosopher picks up the right
   chopstick first. This breaks the circular wait, so deadlock cannot happen.
4. **One chopstick as a mutex plus a count:** take the pair only when both are
   free, using a `state[5]` array and condition variables (the monitor solution).
   This also allows a philosopher to eat only when both neighbours are not eating.
5. **Chandy Misra (waiter) solution:** a philosopher who cannot get both
   chopsticks gives up the one he holds, so the neighbour can proceed. No circular
   wait can form.
6. **Monitor solution (Silberschatz):** `state[5]` is THINKING, HUNGRY or EATING.
   `pickup(i)` sets state[i] = HUNGRY and calls `test(i)`, which lets i eat only
   if both neighbours are not eating. `putdown(i)` sets THINKING and tests both
   neighbours. Condition variables `self[i]` make the philosopher wait. This
   solution is deadlock free and also gives bounded waiting in practice.
7. All solutions must also avoid **starvation**: a hungry philosopher must not be
   skipped forever. The monitor solution with `test` on both neighbours and the
   "at most four" solution both avoid starvation.
8. The exam answer should show the naive code, state that it deadlocks because of
   circular wait, and then give two or three of the above fixes with one line
   each.

### Code (solution 1: at most four philosophers, counting semaphore)
```
semaphore chopstick[5] = {1, 1, 1, 1, 1};
semaphore room = 4;                 /* only four may try at once */

/* philosopher i */
do {
    wait(room);                     /* enter the room (max 4)     */
        wait(chopstick[i]);         /* left  */
        wait(chopstick[(i + 1) % 5]);/* right */
            /* EAT */
        signal(chopstick[i]);
        signal(chopstick[(i + 1) % 5]);
    signal(room);                   /* leave the room            */
        /* THINK */
} while (true);
```

### Code (solution 3: asymmetric order, breaks circular wait)
```
/* odd philosopher: left then right;  even philosopher: right then left */
if (i % 2 == 1) {
    wait(chopstick[i]);
    wait(chopstick[(i + 1) % 5]);
} else {
    wait(chopstick[(i + 1) % 5]);
    wait(chopstick[i]);
}
    /* EAT */
signal(chopstick[i]);
signal(chopstick[(i + 1) % 5]);
```

### Code (monitor solution, deadlock free)
```
monitor DiningPhilosophers {
    enum { THINKING, HUNGRY, EATING } state[5];
    condition self[5];

    void pickup(int i) {
        state[i] = HUNGRY;
        test(i);
        if (state[i] != EATING)
            self[i].wait();          /* sleep until my turn */
    }
    void putdown(int i) {
        state[i] = THINKING;
        test((i + 4) % 5);           /* left neighbour  */
        test((i + 1) % 5);           /* right neighbour */
    }
    void test(int i) {
        if ((state[(i + 4) % 5] != EATING) &&
            (state[i] == HUNGRY) &&
            (state[(i + 1) % 5] != EATING)) {
            state[i] = EATING;
            self[i].signal();
        }
    }
    initialisation_code() {
        for (int i = 0; i < 5; i++) state[i] = THINKING;
    }
}

/* philosopher i */
DiningPhilosophers.pickup(i);
    /* EAT */
DiningPhilosophers.putdown(i);
```

### Comparison table (solutions)
| Solution | Idea | Deadlock free | Starvation free |
|---|---|---|---|
| Naive (left then right) | Each takes left first | No | No |
| At most four at table | `room = 4` semaphore | Yes | Yes |
| Both chopsticks in one critical section | All or nothing | Yes | Yes |
| Asymmetric (odd left, even right) | Breaks circular wait | Yes | Yes |
| Monitor with state[] and self[] | Eat only if both neighbours not eating | Yes | Yes |

---

*In short:* Bounded buffer needs `mutex`, `empty` and `full`; readers and writers
need `rw_mutex` and `read_count`; dining philosophers need both chopsticks, and
the circular wait is broken by allowing only four at the table or by taking the
chopsticks in different orders.

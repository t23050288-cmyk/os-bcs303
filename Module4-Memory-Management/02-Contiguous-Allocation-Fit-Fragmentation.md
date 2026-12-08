# 2. Contiguous Memory Allocation, Fit Strategies and Fragmentation

Covers: contiguous allocation with diagram (D25 Q7b), strategies to select a free hole, first fit,
best fit, worst fit (D23A Q7b, D24 Q7b, J25 Q7a, J25M Q7a), fragmentation (D23A Q7c, D24 Q7c,
J24S Q8b), and the fit numerical (J24 Q7c, J24S Q6c).

---

## 2.1 Contiguous Memory Allocation

### Definition
Contiguous memory allocation gives each process one single continuous block of memory, so that the
whole process sits together in one place in main memory.

### Points
1. Main memory is divided into two parts: the resident operating system (usually at low memory) and
   the user processes (the rest).
2. Each process is placed in one single continuous block of memory. The block size must be at least
   as large as the process.
3. The OS keeps two registers for every process: the base register (start address of the block) and
   the limit register (size of the block).
4. Before every memory access the CPU checks that the address is inside the limit. If not, it raises
   a trap. This protects one process from another.
5. Memory is divided into partitions. In fixed partitioning the partitions are made once and never
   change. In variable partitioning (dynamic partitioning) partitions are made when a process
   arrives and destroyed when it leaves.
6. The free blocks of memory are called holes. A hole of various sizes is created as processes come
   and go.
7. When a process arrives, the OS must pick a hole that is big enough. The set of holes is searched
   to choose the best one. This decision is done by the placement algorithms (first fit, best fit,
   worst fit).
8. If no hole is big enough, the OS can wait until a big enough hole appears, or it can skip this
   process and take the next one from the queue.
9. Real life analogy: a parking lot where each car needs one continuous row of parking spaces, not
   scattered single spaces.

### Diagram (contiguous allocation of memory)
```
 0 +--------------------------+
   |   Operating System       |   <- resident OS, fixed
   +--------------------------+
   |   process P1 (base,limit)|   <- one continuous block
   +--------------------------+
   |   process P2             |
   +--------------------------+
   |   hole (free, 200K)      |   <- free block created when a process left
   +--------------------------+
   |   process P3             |
   +--------------------------+
   |   hole (free, 600K)      |
   +--------------------------+  max
```

### Diagram (base and limit registers)
```
   CPU --- logical address
              |
              v
        +-------------+        +----------------+
        | limit       |  --->  [ address < limit? ] -- no --> trap
        | register    |                | yes
        +-------------+                v
                                +----------------+
                                | base register  | ---> physical address ---> Memory
                                +----------------+
```

### Fixed partition and variable partition comparison

| Point | Fixed (static) partitioning | Variable (dynamic) partitioning |
|---|---|---|
| Partition size | Fixed at system start | Made at run time, size equals process size |
| Number of partitions | Fixed | Changes as processes arrive and leave |
| Wastage | Internal fragmentation inside partitions | External fragmentation between partitions |
| Flexibility | Poor, a small process wastes a big partition | Better, block size matches process size |
| OS work | Simple, easy to manage | Needs a free list and placement algorithm |

*In short:* In contiguous allocation each process gets one continuous block, protected by base and
limit registers, and the OS must pick a hole for every new process.

---

## 2.2 Strategies to Select a Free Hole: First Fit, Best Fit, Worst Fit

### Definition
First fit, best fit and worst fit are the three common placement algorithms used to decide which
free hole of memory should be given to a new process.

### Points
1. **First fit:** allocate the first hole that is big enough. Searching stops as soon as a suitable
   hole is found.
2. **Best fit:** allocate the smallest hole that is big enough. The whole list of holes must be
   searched, unless the list is kept sorted by size.
3. **Worst fit:** allocate the largest hole. The leftover part is big and may be useful for another
   process. The whole list must be searched, unless it is sorted.
4. First fit is the fastest of the three, because it stops at the first suitable hole and does not
   search the whole list.
5. Best fit is the slowest, because it searches the entire list, and it produces the smallest
   leftover holes, which are often too small to be used (more external fragmentation).
6. Worst fit leaves the largest leftover hole, but it destroys the big holes that large processes
   need, so it is also not good.
7. Simulation studies show that first fit and best fit are better than worst fit in both time and
   storage use. First fit is generally the fastest and is often the best in practice.
8. Real life analogy: you are looking for a seat in a hall. First fit takes the first empty seat you
   see. Best fit takes the smallest seat that is still comfortable. Worst fit takes the biggest
   bench, leaving a big gap that others can use.

### Diagram (same holes, three choices)
```
 Holes:  [100K] [500K] [200K] [300K] [600K]      new process needs 212K

 FIRST FIT : takes 500K  (first hole that is big enough, stops searching)
 BEST FIT  : takes 300K  (smallest hole that is still big enough)
 WORST FIT : takes 600K  (largest hole available)
```

### Comparison table

| Point | First fit | Best fit | Worst fit |
|---|---|---|---|
| Hole chosen | First hole that fits | Smallest hole that fits | Largest hole that fits |
| Search needed | Stops at first fit, fast | Full search, slow | Full search, slow |
| Leftover hole | Medium | Very small, often unusable | Large, but big holes are destroyed |
| Fragmentation | Moderate | More small holes | Few large holes split |
| Practical use | Commonly used, good speed | Good storage use, slow | Rarely used alone |

### Small worked example (3 holes, one process)
```
Holes available: 200K, 400K, 600K.  Process needs 300K.
First fit -> 400K (leftover 100K)
Best fit  -> 400K (leftover 100K)
Worst fit -> 600K (leftover 300K)
```
In this small example first fit and best fit choose the same hole, which shows that the difference
between the algorithms appears only when the hole list is longer and mixed.

*In short:* First fit takes the first hole that fits and is fastest, best fit takes the smallest
hole that fits, worst fit takes the largest hole.

---

## 2.3 Fragmentation

### Definition
Fragmentation is the wasting of memory because the free memory is broken into pieces that cannot be
used properly, either wasted inside an allocated block or scattered as small free holes.

### Points
1. Fragmentation means memory is lost even though it is technically free.
2. There are two types: internal fragmentation and external fragmentation.
3. **Internal fragmentation:** the allocated block is bigger than the process, so the extra space
   inside the block is wasted and cannot be given to any other process. This happens in fixed
   partitioning, paging and segmentation with fixed size.
4. **External fragmentation:** enough total free memory exists to satisfy a request, but the free
   memory is not continuous, so the request cannot be satisfied. This happens in variable
   partitioning and in contiguous allocation.
5. Example of external fragmentation: total free memory is 100K plus 200K plus 183K, but a process
   needs 426K, so it must wait even though more than 426K is free in total.
6. **Compaction** is one solution to external fragmentation. The OS shifts all the used blocks to
   one end of memory so that all free memory joins into one big hole. It is possible only if
   address binding is done at execution time, because the program addresses must be changed.
7. Compaction is expensive because it copies a lot of memory and the CPU is idle during it. It is
   also not always possible (for example with some I/O operations in progress).
8. **Paging** and **segmentation** solve external fragmentation in a different way, by allowing a
   process to be placed in non continuous blocks.
9. The **50 percent rule** says that, with first fit, for every N allocated blocks about 0.5N blocks
   are lost to fragmentation. So about one third of memory may be unusable.
10. Real life analogy: you have 500 rupees in coins of 1 and 2 rupees, but the ticket counter takes
    only a 500 rupee note. Money exists but cannot be used, that is external fragmentation.

### Diagram (internal and external fragmentation)
```
 INTERNAL FRAGMENTATION (fixed partition of 300K, process needs 212K)
 +----------------------------------+
 | process 212K | wasted 88K        |
 +----------------------------------+

 EXTERNAL FRAGMENTATION (free holes scattered, request 426K)
 +--------+----------+--------+---------+----------+
 | 100K   | P1 used  | 200K   | P2 used | 183K     |
 | free   |          | free   |         | free     |
 +--------+----------+--------+---------+----------+
   free pieces: 100K, 200K, 183K.  None is 426K, so request fails.
```

### Diagram (compaction)
```
 before compaction:   [P1][free 50][P2][free 80][P3][free 120]
 after  compaction:   [P1][P2][P3][free 250]
```

### Comparison table (internal versus external fragmentation)

| Point | Internal fragmentation | External fragmentation |
|---|---|---|
| Where the waste is | Inside an allocated block | In the free memory outside blocks |
| Cause | Block is bigger than the process | Free memory is not continuous |
| Occurs in | Fixed partitions, paging, fixed segments | Variable partitions, contiguous allocation |
| Is memory free? | No, it is allotted but unused | Yes, it is free but scattered |
| Solution | Use smaller block size, use variable partitions | Compaction, paging, segmentation |
| Effect on new process | New process can still be placed | New process may fail even if total free memory is enough |

*In short:* Internal fragmentation wastes space inside an allotted block, external fragmentation
breaks free memory into pieces, and compaction or paging is the cure.

---

## 2.4 Numerical: First Fit, Best Fit and Worst Fit

### Given
Memory partitions, in order: 100K, 500K, 200K, 300K, 600K.
Processes, in order: P1 = 212K, P2 = 417K, P3 = 112K, P4 = 426K.
All partitions are free at the start.

### Step-by-step (First fit)
1. P1 needs 212K. Scan from the first partition: 100K is too small, 500K fits. Place P1 in 500K.
   500 - 212 = 288K left in that partition.
2. P2 needs 417K. 100K no, 288K no, 200K no, 300K no, 600K fits. Place P2 in 600K.
   600 - 417 = 183K left.
3. P3 needs 112K. 100K no, 288K (the remainder of the 500K partition) fits. Place P3 there.
   288 - 112 = 176K left.
4. P4 needs 426K. The free pieces are 100K, 176K, 200K, 300K, 183K. None is 426K, so P4 must wait.

### Table (First fit)
| Process | Size | Partition used (size before placing) | Space left in that partition |
|---|---|---|---|
| P1 | 212K | 500K | 288K |
| P2 | 417K | 600K | 183K |
| P3 | 112K | 500K partition (now 288K) | 176K |
| P4 | 426K | no partition big enough | must wait |

Partitions left over: 100K, 176K, 200K, 300K, 183K. Unplaced process: 426K.

### Step-by-step (Best fit)
1. P1 needs 212K. Holes that fit: 500K, 300K, 600K. Smallest is 300K. Place P1 there.
   300 - 212 = 88K left.
2. P2 needs 417K. Holes that fit: 500K, 600K. Smallest is 500K. Place P2 there.
   500 - 417 = 83K left.
3. P3 needs 112K. Holes that fit: 200K, 600K. Smallest is 200K. Place P3 there.
   200 - 112 = 88K left.
4. P4 needs 426K. Holes that fit: 600K only. Place P4 there. 600 - 426 = 174K left.
   All four processes are placed.

### Table (Best fit)
| Process | Size | Partition used (size before placing) | Space left in that partition |
|---|---|---|---|
| P1 | 212K | 300K | 88K |
| P2 | 417K | 500K | 83K |
| P3 | 112K | 200K | 88K |
| P4 | 426K | 600K | 174K |

Partitions left over: 100K, 83K, 88K, 88K, 174K. Unplaced process: none.

### Step-by-step (Worst fit)
1. P1 needs 212K. Largest hole is 600K. Place P1 there. 600 - 212 = 388K left.
2. P2 needs 417K. Largest hole now is 500K. Place P2 there. 500 - 417 = 83K left.
3. P3 needs 112K. Largest hole now is 388K (remainder of 600K). Place P3 there.
   388 - 112 = 276K left.
4. P4 needs 426K. Free pieces are 100K, 83K, 200K, 300K, 276K. None is 426K, so P4 must wait.

### Table (Worst fit)
| Process | Size | Partition used (size before placing) | Space left in that partition |
|---|---|---|---|
| P1 | 212K | 600K | 388K |
| P2 | 417K | 500K | 83K |
| P3 | 112K | 600K partition (now 388K) | 276K |
| P4 | 426K | no partition big enough | must wait |

Partitions left over: 100K, 83K, 200K, 300K, 276K. Unplaced process: 426K.

### Result
- First fit places 3 processes and leaves 426K waiting. Free pieces: 100K, 176K, 200K, 300K, 183K.
- Best fit places **all 4 processes**. Free pieces: 100K, 83K, 88K, 88K, 174K.
- Worst fit places 3 processes and leaves 426K waiting. Free pieces: 100K, 83K, 200K, 300K, 276K.
- **Best fit is the most efficient here, because it is the only algorithm that places all four
  processes.**
- Reason: best fit keeps the large 600K hole free until the large 426K process arrives. First fit
  and worst fit use up the 600K hole early, so 426K cannot be placed later. This is external
  fragmentation.

*In short:* First fit and worst fit place 3 of 4 processes, best fit places all 4, so best fit uses
memory most efficiently for this data.

# Module 4: Memory Management and Virtual Memory (BCS303)

> Arranged by syllabus topic. All PYQs of the 9 papers are placed under the topic they belong to.

## 4.1 Address Binding and Swapping

**PYQs:** MODEL Q7b

### Definition
Address binding is the step of deciding at which memory address a program will actually live. A program first uses symbolic addresses, then relocatable addresses, and finally absolute addresses. Swapping moves a whole process between main memory and the disk so memory can be shared.

### Points
1. **Compile time binding**: the compiler knows the exact address and produces absolute code. The program must always be loaded at that same address.
2. **Load time binding**: the compiler makes relocatable code and the loader fixes the final address when the program is loaded.
3. **Execution time binding**: the address is translated while the program runs, using hardware such as a base register. This is what modern systems use.
4. Binding at execution time allows a process to be moved in memory during its lifetime.
5. The set of addresses a program generates is the **logical address space**. The addresses seen by memory are the **physical address space**.
6. The MMU translates logical to physical using a relocation register, so the program never sees real addresses.
7. **Swapping** means copying a process out to a backing store and bringing it back later, which frees memory for other processes.
8. Swap time is dominated by transfer time, so only processes that are blocked for a long time are worth swapping out.
9. Swapping needs a large fast disk and must respect the binding method, since a process moved to a different address must be relocatable.

### Diagram (binding steps)
```
source code --compile--> symbolic addresses
            --link/load--> relocatable addresses
            --execution (MMU)--> absolute physical addresses
```

---

## 4.2 Contiguous Allocation, Fit Strategies and Fragmentation

**PYQs:** D23A Q7b, D24 Q7b, J25 Q7a, J25M Q7a, D25 Q7b, D23A Q7c, D24 Q7c, J24S Q8b, J24 Q7c (numerical), J24S Q6c (numerical)

### Definition
Contiguous allocation gives each process one single continuous block of memory. Main memory is divided into the resident OS part and the user part, and free blocks called holes are handed to processes. Because holes come in different sizes, the OS needs a rule to choose one, and that rule is the fit strategy.

### Points
1. Each process occupies one continuous range, described by a base register and a limit register.
2. The base register holds the start address and the limit register holds the length, so the CPU checks every address against them.
3. **First fit** takes the first hole that is big enough. It is the fastest because searching stops early.
4. **Best fit** takes the smallest hole that is big enough, which leaves the smallest leftover. It leaves many tiny useless holes.
5. **Worst fit** takes the largest hole, so the leftover is large enough to be useful again.
6. Simulation studies show first fit and best fit are better than worst fit in speed and storage use, and first fit is usually the fastest.
7. **Internal fragmentation** is wasted space inside the allocated block, because the block is slightly larger than the request.
8. **External fragmentation** is enough total free memory but not in one continuous piece, so a request cannot be satisfied.
9. Internal fragmentation happens in fixed size partitions and in paging. External fragmentation happens in variable size contiguous allocation.
10. External fragmentation is fixed by **compaction**, which shuffles processes together, or by **paging and segmentation**, which remove the need for one continuous block.
11. Compaction costs CPU time and is possible only when binding is done at execution time.

### Numerical (J24 Q7c, J24S Q6c): partitions 100K, 500K, 200K, 300K, 600K; processes 212K, 417K, 112K, 426K

**First fit**
```
212K -> 500K hole (288K left)
417K -> 600K hole (183K left)
112K -> 288K hole (176K left)
426K -> cannot fit anywhere, must wait
left over: 100, 176, 200, 300, 183
```
**Best fit**
```
212K -> 300K hole (88K left)
417K -> 500K hole (83K left)
112K -> 200K hole (88K left)
426K -> 600K hole (174K left)
left over: 100, 83, 88, 88, 174, none waiting
```
**Worst fit**
```
212K -> 600K hole (388K left)
417K -> 500K hole (83K left)
112K -> 388K hole (276K left)
426K -> cannot fit anywhere, must wait
left over: 100, 83, 200, 300, 276
```
**Which is most efficient:** best fit, because all four processes are placed and nothing waits. First fit and worst fit both leave the 426K process unplaced.

### Diagram (first fit scan)
```
[100][ 500 ][200][300][ 600 ]   request 212K
      ^ first hole big enough is 500K
```

---

## 4.3 Paging, TLB and Page Table Structure

**PYQs:** D23A Q7a, D24 Q7a, MODEL Q7a, J24 Q7b, D23B Q7b, J24 Q7a, J25 Q7b, J25M Q7b, D25 Q7a, MODEL Q8c

### Definition
Paging divides physical memory into fixed size blocks called frames and logical memory into blocks of the same size called pages. Any page can go into any free frame, so a process no longer needs one continuous block. A page table maps each page number to its frame number.

### Points
1. Logical address = page number + offset. Physical address = frame number + offset.
2. If the page size is 2^n bytes, the low n bits of the address are the offset and the rest are the page number.
3. The page table is kept in main memory and the page table base register points to it.
4. Paging removes external fragmentation completely, because any free frame will do.
5. Paging still has internal fragmentation, only in the last page of a process.
6. Every memory access becomes two accesses, one for the page table entry and one for the data, so it is twice as slow.
7. The **TLB** is a small fast associative cache holding the most recently used page table entries.
8. A TLB hit gives the frame number in one step. A TLB miss costs a page table lookup and then the entry is loaded into the TLB.
9. The TLB is usually searched in parallel with the page table, and only a miss needs the slow path.
10. **Structure of the page table**: the simple single level table becomes huge for a 32 bit or 64 bit address space.
11. Hierarchical (two level) paging splits the table into pages of the table, so unused parts never exist in memory.
12. A hashed page table stores entries in a hash table, which suits large address spaces.
13. An inverted page table keeps one entry per physical frame, so it uses little memory but needs a search.
14. Shared pages let several processes point to the same read only frame, which saves memory.

### Diagram (paging hardware with TLB)
```
logical address
  page no | offset
      |
      v
  +-------+     miss      +-------------+
  |  TLB  |-------------->|  page table | (in memory)
  +-------+               +-------------+
      | hit                      |
      +----------> frame no <----+
                      |
                      v
              physical address = frame no + offset
```

### Example (J25 Q7b): 32 byte memory with 4 byte pages
```
32 bytes / 4 bytes = 8 frames, so 3 bits for frame number
page size 4 bytes = 2^2, so 2 bits for offset
logical address = 3 bits page number + 2 bits offset
```
Page 0 goes to frame 5, page 1 to frame 6 and so on, and logical address 0 (page 0, offset 0) becomes physical address 5 x 4 = 20.

---

## 4.4 Segmentation

**PYQs:** MODEL Q8b, D23B Q7c, J25 Q7c, J25M Q7c, J24S Q7a

### Definition
Segmentation divides a program into variable length logical parts called segments, such as code, data, stack and heap. Each segment has a name and a length, and the logical address is a pair of segment number and offset.

### Points
1. Segments follow the programmer's view of the program, so each part has a meaningful length.
2. The segment table stores a base and a limit for every segment.
3. Base is the starting physical address of the segment and limit is its length.
4. The offset must be less than the limit, otherwise the hardware raises a trap, which gives protection.
5. Physical address = base of the segment + offset.
6. Because segments are variable length, segmentation suffers external fragmentation.
7. Unlike paging, there is no internal fragmentation in segmentation.
8. Segmentation and paging are often combined, where each segment is itself paged, giving both a logical view and no external fragmentation.
9. Sharing is easy in segmentation because a whole segment such as a library can be shared by pointing two segment tables at it.

### Diagram (segmentation hardware)
```
logical address
  segment no | offset
       |          |
       v          |
  +----------------+----+
  | segment table  |    |
  | base | limit   |    |
  +----------------+----+
       |         compare offset < limit  (else trap)
       v
  physical address = base + offset
```

---

## 4.5 Virtual Memory, Demand Paging and Page Faults

**PYQs:** MODEL Q8a, D23A Q8a, D24 Q8a, J24 Q8a, J24S Q7b, D23B Q8a, J25 Q8a, J25M Q8a, D25 Q8b, J25M Q8c

### Definition
Virtual memory lets a process run even when only part of it is in main memory. Demand paging is the usual implementation: a page is loaded only when it is actually referenced, so a program can be larger than physical memory and it starts faster.

### Points
1. The logical address space can be much larger than physical memory because only the needed pages are kept in memory.
2. A **lazy swapper** never swaps in a page that is not needed, which avoids loading useless pages.
3. A **page fault** happens when a process touches a page whose valid bit is 0, meaning the page is not in memory.
4. Step 1: the hardware traps to the OS and saves the state of the process.
5. Step 2: the OS checks the page table to confirm the address is legal, otherwise it kills the process.
6. Step 3: the OS finds a free frame, from the free list, or replaces a victim page if none is free.
7. Step 4: the OS reads the page from the backing store into the free frame.
8. Step 5: the OS updates the page table, sets the valid bit to 1 and marks the frame as in use.
9. Step 6: the process is restarted at the instruction that faulted, and this time it runs normally.
10. A page fault costs a disk read, so performance depends on the fault rate. If the fault rate is low, demand paging is fast.
11. Effective access time = (1 - p) x memory time + p x page fault time, where p is the fault rate.
12. **Copy on write** lets parent and child share the same pages after `fork()`. A page is copied only when one of them writes to it, which saves a lot of copying.

### Diagram (page fault handling)
```
process -> page referenced
   |           |
   |      valid bit = 0 ? --no--> normal access
   |           | yes
   v           v
 trap to OS -> check address legal -> find free frame
   -> read page from disk -> update page table (valid = 1)
   -> restart the faulting instruction
```

---

## 4.6 Thrashing and Allocation of Frames

**PYQs:** J25 Q8c, J24 Q8b, J24S Q8a

### Definition
Thrashing is a condition where a process spends more time paging than doing useful work. The OS keeps swapping pages in and out, the CPU utilization drops, and the OS responds by loading even more processes, which makes it worse.

### Points
1. Thrashing happens when a process does not have enough frames for its working set.
2. The process faults constantly, so it queues for the disk and the CPU sits idle.
3. The OS sees low CPU use and raises the degree of multiprogramming, adding more processes and reducing frames per process further. This is the vicious cycle.
4. The cure is to give a process enough frames for its **locality**, the set of pages it uses in a short period.
5. **Working set model** tracks the pages used in the last delta time and allocates exactly that many frames.
6. **Page fault frequency** control increases frames when the fault rate is too high and removes frames when it is too low.
7. Frame allocation can be fixed, giving every process the same number, or priority based, giving more frames to important processes.
8. Global replacement lets a process take frames from any other process, which is more efficient but lets one process hurt another.
9. Local replacement takes frames only from itself, so a process cannot damage others, but it may still thrash.
10. Demand paging slows the system when the fault rate rises, so keeping the working set in memory is what keeps it fast.

### Diagram (thrashing curve)
```
CPU use
   |        ****
   |      **    **
   |    *          *
   |  *              *        <-- thrashing region
   | *                 ****
   +----------------------------> degree of multiprogramming
```

---

## 4.7 Page Replacement Algorithms (theory)

**PYQs:** D23B Q8b (and the numericals in 4.8)

### Definition
When a page fault occurs and no frame is free, the OS must choose a page to remove. The rule it uses is a page replacement algorithm, and the aim is to pick a page that will not be needed soon so that the fault rate stays low.

### Points
1. **FIFO** replaces the page that has been in memory the longest, using a simple queue.
2. FIFO is easy to implement but suffers Belady's anomaly, where adding frames can increase faults.
3. **Optimal** replaces the page that will not be used for the longest time in the future.
4. Optimal gives the lowest possible faults but cannot be implemented, because the future is unknown. It is used as a benchmark.
5. **LRU** replaces the page that has not been used for the longest time, looking at the past instead of the future.
6. LRU is a good approximation of optimal and does not suffer Belady's anomaly.
7. LRU needs hardware support, such as a counter or a stack, so it is costly.
8. Approximations such as the reference bit and second chance algorithm are used in real systems.
9. A dirty bit tells whether a page must be written back to disk, which saves time when it is not dirty.

---

## 4.8 Page Replacement Numericals (all papers)

**PYQs:** MODEL Q7c, D23A Q8b, D24 Q8b, J25 Q8b, J25M Q8b, J24 Q8c, J24S Q7c, J24S Q8c, D25 Q8a

### Method (same for every sum)
1. Draw one column per page reference and one row per frame.
2. On a hit, write H and do not change the frames.
3. On a fault, write F and place the page, evicting the victim the algorithm names.
4. FIFO evicts the page loaded earliest, LRU evicts the page used least recently, Optimal evicts the page used farthest in the future.
5. Count the F marks to get the number of page faults.

### 4.8.1 String 1 0 7 1 0 2 1 2 3 0 3 2 4 0 3 6 2 1, 3 frames (MODEL Q7c, D23A Q8b)

FIFO working, showing the frames after each reference:

| Ref | 1 | 0 | 7 | 1 | 0 | 2 | 1 | 2 | 3 | 0 | 3 | 2 | 4 | 0 | 3 | 6 | 2 | 1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| F1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 2 | 1 | 1 | 1 | 3 | 3 | 3 | 2 | 2 | 2 |
| F2 | | 0 | 0 | 0 | 0 | 7 | 7 | 7 | 1 | 3 | 3 | 3 | 0 | 0 | 0 | 4 | 4 | 4 |
| F3 | | | 7 | 7 | 7 | 2 | 1 | 2 | 3 | 0 | 0 | 2 | 4 | 0 | 3 | 6 | 2 | 1 |
| | F | F | F | H | H | F | F | H | F | F | H | F | F | H | F | F | F | F |

**FIFO = 13 faults, Optimal = 9 faults, LRU = 12 faults.** Optimal is most efficient.

### 4.8.2 String 7 0 1 2 0 3 0 4 2 3 0 3 2 1 2 0 1 7 0 1, 3 frames (D24 Q8b, J25 Q8b, J25M Q8b, J24S Q7c)

**FIFO = 15 faults, Optimal = 9 faults, LRU = 12 faults.** Optimal is most efficient.

### 4.8.3 Same string, 4 frames (J24 Q8c)

**FIFO = 10 faults, Optimal = 8 faults, LRU = 8 faults.** Optimal and LRU are equally best.

Note: this string with 3 frames gave FIFO 15 and with 4 frames gives 10, so FIFO improves here. Compare with the classic Belady string to see the anomaly.

### 4.8.4 String 1 2 3 4 2 1 5 6 2 1 2 3 7 6 3 2 1 2 3 6, 4 frames (J24S Q8c)

**FIFO = 14 faults, Optimal = 8 faults, LRU = 10 faults.** Optimal is most efficient.

### 4.8.5 String 6 1 1 2 0 3 4 6 0 2 1 2 1 2 0 3 2 1 2 0, 3 frames (D25 Q8a)

**FIFO = 12 faults, Optimal = 10 faults, LRU = 13 faults.** Optimal is most efficient.

### Summary table

| Paper | Frames | FIFO | Optimal | LRU | Best |
|---|---|---|---|---|---|
| MODEL Q7c, D23A Q8b | 3 | 13 | 9 | 12 | Optimal |
| D24 Q8b, J25 Q8b, J25M Q8b, J24S Q7c | 3 | 15 | 9 | 12 | Optimal |
| J24 Q8c | 4 | 10 | 8 | 8 | Optimal and LRU |
| J24S Q8c | 4 | 14 | 8 | 10 | Optimal |
| D25 Q8a | 3 | 12 | 10 | 13 | Optimal |

### Answer line
Optimal always gives the fewest faults because it uses future knowledge, LRU comes close, and FIFO is the weakest of the three.

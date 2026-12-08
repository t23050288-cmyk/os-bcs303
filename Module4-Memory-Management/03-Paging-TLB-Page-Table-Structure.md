# 3. Paging, TLB and Structure of the Page Table

Covers: paging and its hardware (D23B Q7b, J25M Q7b, D25 Q7a i), paging hardware with TLB
(D23A Q7a, D24 Q7a, MODEL Q7a, J24 Q7b, D25 Q7a ii), paging versus segmentation (J24 Q7a),
structure of the page table (MODEL Q8c), and the 32-byte memory paging example (J25 Q7b).

---

## 3.1 Paging: Basic Method

### Definition
Paging is a memory management scheme in which physical memory is divided into fixed size blocks
called frames and logical memory is divided into blocks of the same size called pages, and pages are
loaded into any free frames.

### Points
1. Physical memory is divided into frames of fixed size, for example 4 KB. Logical memory is
   divided into pages of the same size.
2. A page of a process can be placed in any free frame. The frames given to a process need not be
   continuous. So external fragmentation is removed.
3. The CPU generates a logical address, which is divided into two parts: page number (p) and page
   offset (d).
4. The page number is used as an index into the page table. The page table gives the frame number
   (f) where that page is stored.
5. The physical address is formed by joining the frame number with the same offset: physical address
   = frame number x page size + offset.
6. The page size is a power of 2, so the split of the logical address into page number and offset is
   just a matter of taking bits. If the page size is 2^n bytes, the last n bits are the offset and
   the remaining high bits are the page number.
7. Every process has its own page table. A pointer to the page table is kept in the PCB and is
   loaded into the page table base register when the process runs.
8. Paging suffers from internal fragmentation only in the last page of a process. On average half a
   page is wasted per process.
9. Paging also allows sharing of pages. If two processes run the same program, both page tables can
   point to the same frames.
10. Real life analogy: a book is torn into pages and each page can be kept in any drawer of a
    cupboard. A contents list (page table) tells which drawer has which page.

### Diagram (paging model of logical and physical memory)
```
  logical memory (one process)            physical memory (frames)
  +-------------+  page 0                +-------------+ frame 0
  |     a       |                       |     x       |
  +-------------+  page 1                +-------------+ frame 1
  |     b       |                       |     a       |  <- page 0
  +-------------+  page 2                +-------------+ frame 2
  |     c       |                       |     c       |  <- page 2
  +-------------+  page 3                +-------------+ frame 3
  |     d       |                       |     b       |  <- page 1
  +-------------+                        +-------------+ frame 4
                                          |     d       |  <- page 3
                                          +-------------+
        pages can go into ANY free frame, not necessarily in order
```

### Diagram (paging hardware, address translation)
```
  CPU
   |  logical address
   v
 +---------------------+
 | page number | offset|      page number p , offset d
 +------+--------------+
        |
        v
  +-----------+        +-------------------+
  | page table| -----> | frame number f    |
  +-----------+        +-------------------+
                                |
                                v
                    +---------------------+
                    | frame number | offset|  ---> physical address ---> Memory
                    +---------------------+
```

### Small example
If the page size is 4 bytes and the logical address is 13, then page number = 13 / 4 = 3 and offset
= 13 mod 4 = 1. If page 3 is in frame 6, the physical address is 6 x 4 + 1 = 25.

*In short:* Paging breaks memory into fixed size pages and frames and uses a page table to map page
number to frame number, which removes external fragmentation.

---

## 3.2 Paging Hardware with TLB

### Definition
A Translation Lookaside Buffer (TLB) is a small, very fast hardware cache that stores the most
recently used page table entries, so that the page to frame translation can be done without
accessing the page table in memory every time.

### Points
1. The page table is stored in main memory. So every memory access needs two memory accesses: one
   to read the page table entry and one to read the actual data. This doubles the memory access
   time.
2. To remove this problem, a small fast associative memory called the TLB is placed inside or very
   near the CPU. It holds only a few entries (typically 64 to 1024).
3. Each TLB entry has two parts: the page number (key) and the frame number (value).
4. When the CPU generates a logical address, the page number is first searched in the TLB.
5. **TLB hit:** the page number is found in the TLB, the frame number is taken directly from the
   TLB, and only one memory access is needed for the data.
6. **TLB miss:** the page number is not in the TLB, so the frame number is read from the page table
   in memory (one extra memory access), and this entry is added to the TLB, replacing an old entry.
7. The TLB is searched in parallel with the comparison, so the search takes very little time (a few
   nanoseconds). Special hardware called an associative memory does this search in one clock cycle.
8. Some entries can be wired down, which means they can never be removed from the TLB. Kernel code
   entries are usually wired down.
9. The TLB must be flushed (cleared) when the CPU switches from one process to another, because each
   process has a different page table. Some TLBs store an address space identifier (ASID) in each
   entry, so only the entries of that process are used and the TLB need not be flushed.
10. The effective memory access time depends on the hit ratio, which is the percentage of times the
    page number is found in the TLB.

### Diagram (paging hardware with TLB)
```
            CPU
             |  logical address
             v
     +-------------------+
     | page no. | offset |        p            d
     +----+--------------+
          |
          v
    +-----------+   hit    +----------------+
    |    TLB    |--------->| frame number f |
    | p1 | f1   |          +-------+--------+
    | p2 | f2   |                  |
    | p3 | f3   |   miss           |
    +-----+-----+     |            |
          |           v            |
          |     +-------------+    |
          +---->| page table  |----+
                | (in memory) |  f
                +-------------+
                               |
                               v
                 +-----------------------+
                 | frame number | offset | ---> physical address ---> Memory
                 +-----------------------+
```

### Effective memory access time (EMAT)
1. Let the TLB search time be t, the memory access time be m, and the hit ratio be h (as a
   fraction).
2. TLB hit: the CPU needs the TLB search plus one memory access, so the time is (t + m).
3. TLB miss: the CPU needs the TLB search, one memory access for the page table, and one memory
   access for the data, so the time is (t + m + m).
4. EMAT = h x (t + m) + (1 - h) x (t + 2m).

### Worked example (illustrative)
Given t = 10 ns, m = 100 ns, h = 0.8 (80 percent hits):
```
EMAT = 0.8 x (10 + 100) + 0.2 x (10 + 100 + 100)
     = 0.8 x 110 + 0.2 x 210
     = 88 + 42
     = 130 ns
```
So the average access time is 130 ns instead of 210 ns without a TLB. A higher hit ratio gives a
time close to 110 ns.

### TLB and page table comparison

| Point | TLB | Page table |
|---|---|---|
| Location | Inside or near the CPU | In main memory |
| Speed | Very fast (few ns) | Slow, needs a memory access |
| Size | Small, tens to hundreds of entries | Full table, thousands to millions of entries |
| Content | Only recently used entries | All pages of the process |
| Purpose | Avoid a memory access for translation | Store the complete page to frame mapping |

*In short:* The TLB is a small fast cache of page table entries, a hit gives one memory access and a
miss costs one extra memory access.

---

## 3.3 Paging versus Segmentation

### Comparison table

| Point | Paging | Segmentation |
|---|---|---|
| Division | Memory is divided into fixed size pages and frames | Memory is divided into variable size segments |
| Size | Page size is fixed by hardware, for example 4 KB | Segment size is decided by the program logic (code, data, stack) |
| Visible to programmer | Not visible, the programmer does not know about pages | Visible, the programmer knows the segments |
| Address | One dimensional, a single logical address is split into page number and offset | Two dimensional, the address is a pair (segment number, offset) |
| Fragmentation | Internal fragmentation in the last page | External fragmentation between segments |
| Table used | Page table maps page number to frame number | Segment table holds base and limit for each segment |
| Purpose | Removes external fragmentation, gives virtual memory | Matches the programmer's view of a program (modules) |
| Sharing and protection | Done at page level, less natural | Done at segment level, natural because a segment is a logical unit |
| Hardware | Page table base register, TLB | Segment table base register, limit check for each access |

### Definition
Paging divides memory into equal fixed size blocks for the OS, while segmentation divides memory
into unequal logical blocks that match the parts of a program, such as code, data and stack.

### Points
1. In paging the division is done by the OS and hardware without the knowledge of the programmer.
2. In segmentation the division follows the program structure, so a segment may be a function, an
   array or the stack.
3. Paging suffers from internal fragmentation, segmentation suffers from external fragmentation.
4. Both can be combined into a paged segmentation scheme, where each segment is itself divided into
   pages. Intel processors use this combined scheme.
5. In paging the offset must be less than the page size, which is a hardware constant. In
   segmentation the offset must be less than the segment limit, which is checked for every access.

*In short:* Paging is a fixed size hardware view that removes external fragmentation, segmentation
is a variable size logical view that matches the programmer's modules.

---

## 3.4 Structure of the Page Table

### Definition
The structure of the page table is the way the page table is organised in memory, so that very
large logical address spaces (32 bit or 64 bit) can be mapped without wasting too much memory.

### Points
1. A single level page table is simple but becomes very large for big address spaces.
2. Example: with a 32 bit logical address and a 4 KB page, the offset needs 12 bits, so the page
   number has 20 bits. That means 2^20 = 1,048,576 entries. If each entry is 4 bytes, the page
   table itself needs 4 MB of continuous memory per process. With many processes this is not
   acceptable.
3. Three common structures are used to solve this: hierarchical (multi level) paging, hashed page
   tables and inverted page tables.
4. **Hierarchical paging:** the page number is split into several parts, and each part indexes one
   level of the page table. With two levels, the 20 bit page number is split into 10 bits and 10
   bits, so the outer page table has 1024 entries and each inner table has 1024 entries. Pages that
   are not used need no inner table, so memory is saved.
5. For 64 bit addresses, two levels are not enough. Three or four levels are needed. For example,
   with 4 KB pages a 64 bit address needs about 42 bits for the page number, which may need 3 levels
   of 14 bits each.
6. **Hashed page table:** the virtual page number is hashed into a hash table. Each bucket holds a
   linked list of (page number, frame number) pairs. The list is searched for the matching page
   number. This is good for large address spaces (64 bit).
7. **Clustered page table:** a variation of hashed paging where one entry stores several pages that
   are stored in continuous frames, so one entry covers many pages. This saves memory for sparse
   address spaces.
8. **Inverted page table:** there is only one page table for the whole system, with one entry per
   physical frame, not per virtual page. Each entry holds the virtual address of the page stored in
   that frame plus the process id. The table size is the number of frames, so it saves a lot of
   memory, but a lookup needs a search of the table (slowed down with a hash table), and shared
   pages become difficult because one frame can have only one virtual page entry.
9. **Comparison of memory use:** single level uses a lot of memory, hierarchical saves memory but
   makes the access slower (each level is one memory access), hashed is fast for large spaces,
   inverted is smallest in size but slow on a miss.

### Diagram (single level page table)
```
   CPU --- logical address
            |  page number p  |  offset d  |
                   |
                   v
          +------------------+
          | page table       |   (one entry per page, in memory)
          | entry 0 | frame  |
          | entry 1 | frame  |
          | ...              |
          +------------------+
                   |
                   v
            frame number f  +  offset d  ---> physical address
```

### Diagram (two level hierarchical page table)
```
  logical address:  | p1 (10 bits) | p2 (10 bits) | d (12 bits) |
                         |              |             |
                         v              |             |
                +-----------------+     |             |
                | outer page table|     |             |
                +-----------------+     |             |
                         |              |             |
                         v              v             |
                +--------------------------------+    |
                | inner page table (per p1)      |    |
                +--------------------------------+    |
                                 |                  |
                                 v                  v
                          frame number f  +  offset d  ---> physical address
```

### Diagram (inverted page table)
```
   CPU --- logical address:  | pid | page number p | offset d |
                                |          |
                                v          v
                        +---------------------------+
                        | inverted page table       |
                        | index = frame number      |
                        | entry: pid | page number  |
                        +---------------------------+
                                     |
                                     v
                        frame number (index) + offset ---> physical address

   One entry per frame, so the table size = number of frames.
```

### Comparison table

| Point | Hierarchical | Hashed | Inverted |
|---|---|---|---|
| Entries | One per virtual page, split over levels | One per hashed bucket | One per physical frame |
| Memory needed | Less than single level, more levels means less per table | Moderate | Smallest |
| Lookup time | One memory access per level | One hash plus a short chain search | One search of the table (with hash) |
| Best for | 32 bit and 64 bit spaces with locality | 64 bit sparse spaces | Systems that want small tables |
| Drawback | Slow when many levels | Needs a good hash function, chains can grow | Hard to support shared pages |

*In short:* The page table structure decides how the page table is stored, hierarchical splits it
into levels, hashed uses a hash of the page number, and inverted keeps one entry per frame.

---

## 3.5 Worked Example: Paging for a 32 Byte Memory with 4 Byte Pages

### Given
- Total physical memory = 32 bytes.
- Page size = 4 bytes.
- So the number of frames = 32 / 4 = 8 frames (frame 0 to frame 7).
- Logical address space of the process is also taken as 32 bytes, so the number of pages = 8
  (page 0 to page 7).
- Page table for this process:

| Page number | Frame number |
|---|---|
| 0 | 5 |
| 1 | 2 |
| 2 | 7 |
| 3 | 6 |
| 4 | 0 |
| 5 | 3 |
| 6 | 4 |
| 7 | 1 |

### Step-by-step (how many bits are needed)
1. Page size = 4 bytes = 2^2, so the offset needs **2 bits**.
2. Number of pages = 8 = 2^3, so the page number needs **3 bits**.
3. Logical address size = 3 + 2 = **5 bits**, which can address 32 bytes (0 to 31).
4. Number of frames = 8 = 2^3, so the frame number needs **3 bits**.
5. Physical address size = 3 + 2 = **5 bits**, which can address 32 bytes.
6. Logical address format: `[ page number (3 bits) | offset (2 bits) ]`.
   Physical address format: `[ frame number (3 bits) | offset (2 bits) ]`.

### Diagram (32 bytes of physical memory as 8 frames of 4 bytes)
```
  frame 0 : bytes  0 to  3
  frame 1 : bytes  4 to  7
  frame 2 : bytes  8 to 11
  frame 3 : bytes 12 to 15
  frame 4 : bytes 16 to 19
  frame 5 : bytes 20 to 23
  frame 6 : bytes 24 to 27
  frame 7 : bytes 28 to 31
  total 8 frames x 4 bytes = 32 bytes
```

### Diagram (page table and translation)
```
  page  frame            logical address (5 bits)
  ----  -----            +---------+--------+
    0     5              | page(3) | offset |
    1     2              +----+----+---+----+
    2     7                   |        |
    3     6                   v        |
    4     0            +-------------+ |
    5     3            | page table  | |
    6     4            +-------------+ |
    7     1                   |        |
                              v        v
                       +---------+--------+
                       | frame(3)| offset | ---> physical address
                       +---------+--------+
```

### Table (address calculation for four sample logical addresses)

| Logical address | Binary (5 bits) | Page | Offset | Frame | Physical address | Binary (5 bits) |
|---|---|---|---|---|---|---|
| 13 | 01101 | 3 (011) | 1 (01) | 6 (110) | 6 x 4 + 1 = 25 | 11001 |
| 22 | 10110 | 5 (101) | 2 (10) | 3 (011) | 3 x 4 + 2 = 14 | 01110 |
| 6 | 00110 | 1 (001) | 2 (10) | 2 (010) | 2 x 4 + 2 = 10 | 01010 |
| 31 | 11111 | 7 (111) | 3 (11) | 1 (001) | 1 x 4 + 3 = 7 | 00111 |

### Step-by-step for logical address 13
1. Write 13 in 5 bit binary: 01101.
2. The first 3 bits are the page number: 011 = 3.
3. The last 2 bits are the offset: 01 = 1.
4. Look in the page table at page 3. The frame number is 6 (binary 110).
5. Physical address = frame x page size + offset = 6 x 4 + 1 = 25.
6. In binary, join frame 110 with offset 01 to get 11001, which is 25.
7. So logical address 13 of the process is actually at byte 25 of physical memory.

### Result
- 8 frames of 4 bytes each.
- 3 bits for the page number, 2 bits for the offset, so the logical address is 5 bits.
- Logical address 13 maps to page 3, offset 1, frame 6, physical address **25**.
- Logical address 22 maps to page 5, offset 2, frame 3, physical address **14**.

*In short:* With 32 bytes and 4 byte pages we get 8 frames, a 5 bit address is split into 3 bit page
number and 2 bit offset, and page 3 offset 1 lands in frame 6 at physical address 25.

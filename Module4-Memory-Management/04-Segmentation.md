# 4. Segmentation

Covers: basic method of segmentation with an example (MODEL Q8b, J24S Q7a) and segmentation
hardware with a neat diagram (D23B Q7c, J25 Q7c, J25M Q7c).

---

## 4.1 Basic Method of Segmentation

### Definition
Segmentation is a memory management scheme that divides a program into variable size logical units
called segments, such as code, data, stack and symbol table, and each segment is loaded into one
continuous part of memory.

### Points
1. A segment is a logical unit of a program, not a fixed size block. Its size is decided by the
   meaning of the program, not by the hardware.
2. A typical program has these segments: the main program, procedures and functions, the stack, the
   global data, the heap, and the symbol table.
3. Each segment has a name (usually a number) and a length. The programmer or the compiler decides
   where one segment ends and the next begins.
4. A logical address in segmentation is two dimensional: it is a pair (segment number, offset). The
   segment number tells which segment, and the offset tells how far inside that segment.
5. The OS keeps a segment table for each process. Each entry of the segment table has two fields:
   the base (the starting physical address of the segment) and the limit (the length of the
   segment).
6. The segment number is used as an index into the segment table. The offset is checked against the
   limit. If offset is greater than or equal to limit, the hardware traps (address error). If it is
   inside the limit, the physical address is base + offset.
7. Since segments have different sizes, memory becomes a set of variable size holes. This causes
   external fragmentation, which is handled by compaction or by combining segmentation with paging.
8. Segmentation matches the programmer's view of memory, so it is natural for sharing and
   protection. A procedure segment can be shared by many processes, and a read only code segment can
   be marked as read only.
9. Real life analogy: a book has chapters of different lengths. Each chapter (segment) is stored in
   one continuous place, and the contents page (segment table) tells where each chapter starts and
   how long it is.

### Diagram (logical view of a segmented program)
```
   +---------------------------+
   |  segment 0: main program  |
   +---------------------------+
   |  segment 1: subroutines   |
   +---------------------------+
   |  segment 2: stack         |
   +---------------------------+
   |  segment 3: symbol table  |
   +---------------------------+
   |  segment 4: data          |
   +---------------------------+
      each segment has its own size, decided by the program
```

### Diagram (segmentation of physical memory)
```
  segment 0  +---------------------+  base 1400
             |                     |
  segment 1  +---------------------+  base 6300
             |                     |
  segment 2  +---------------------+  base 4300
             |                     |
  segment 3  +---------------------+  base 3200
             |                     |
  segment 4  +---------------------+  base 4700
             |                     |
             +---------------------+
  holes between segments cause external fragmentation
```

### Example (segment table and address calculation)
Segment table of a process:

| Segment number | Base | Length (limit) |
|---|---|---|
| 0 | 1400 | 1000 |
| 1 | 6300 | 400 |
| 2 | 4300 | 400 |
| 3 | 3200 | 1100 |
| 4 | 4700 | 1000 |

1. Logical address (segment 0, offset 53): offset 53 is less than limit 1000, so physical address =
   1400 + 53 = **1453**.
2. Logical address (segment 1, offset 200): offset 200 is less than limit 400, so physical address =
   6300 + 200 = **6500**.
3. Logical address (segment 2, offset 600): offset 600 is greater than limit 400, so the hardware
   raises a **trap (segmentation fault)**. The address is illegal.

### Result
- Segment 0 offset 53 gives physical address **1453**.
- Segment 1 offset 200 gives physical address **6500**.
- Segment 2 offset 600 is an **error**, because the offset is outside the segment limit.

### Advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| Matches the programmer's view of a program | External fragmentation because segments have different sizes |
| Segments can be shared easily (one code segment, many processes) | Needs compaction, which is expensive |
| Protection is natural, each segment can have its own rights | Address translation needs two values (segment, offset) |
| Segment sizes can grow if the OS allows it | A process may need a large continuous hole for a big segment |

*In short:* Segmentation divides a program into logical variable size segments, and each address is
a pair (segment number, offset) checked against the segment limit.

---

## 4.2 Segmentation Hardware

### Definition
Segmentation hardware is the set of registers and comparators that convert a two dimensional
logical address (segment number, offset) into a one dimensional physical address, using the segment
table.

### Points
1. The CPU generates a logical address with two parts: segment number s and offset d.
2. A segment table base register (STBR) holds the starting address of the segment table in memory.
   A segment table length register (STLR) holds the number of segments, so the hardware can check
   that s is a valid segment number.
3. The segment number s is used as an index into the segment table. The entry gives the base and the
   limit of that segment.
4. The offset d is compared with the limit. If d is greater than or equal to the limit, a trap is
   generated (illegal address). If d is smaller than the limit, the access is allowed.
5. The physical address is computed as base + offset. The adder does this in hardware.
6. Each segment table entry also has protection bits: read, write, execute. The hardware checks
   these bits before allowing the access.
7. Some systems keep a segment map table or use associative registers (a TLB for segments) to avoid
   reading the segment table from memory for every access.
8. The check and the addition happen for every memory reference, so segmentation is implemented
   completely in hardware for speed.
9. Real life analogy: a building directory (segment table) gives the floor (base) and the number of
   rooms (limit) of each department. You must check that the room number you want exists on that
   floor before walking there.

### Diagram (segmentation hardware)
```
              CPU
               |  logical address
               v
      +---------------------+
      | segment s | offset d|
      +-----+---------+-----+
            |         |
            |         |            +------------------+
            |         |            | segment table    |
            v         |            | base | limit     |
     +--------------+ |            |  1400| 1000      |
     | STLR check   | |            |  6300|  400      |
     | s < STLR ?   | |            |  4300|  400      |
     +------+-------+ |            |  3200| 1100      |
            |         |            |  4700| 1000      |
            v         |            +--------+---------+
     +--------------+ |                     |
     | index into   |-+-------------------->| base
     | segment table|                       | limit
     +--------------+                       |
                    +-----------------------+
                    |
                    v
             +--------------+       +------------------+
             | d < limit ?  |-- no->| trap (error)     |
             +------+-------+       +------------------+
                    | yes
                    v
             +--------------+
             | base + d     | ---> physical address ---> Memory
             +--------------+
```

### Step-by-step working
1. The CPU puts out the segment number s and the offset d.
2. The hardware checks s against the segment table length register. If s is too large, trap.
3. The hardware reads entry s of the segment table to get base and limit.
4. The hardware compares d with limit. If d is greater than or equal to limit, trap.
5. The hardware adds base and d to get the physical address.
6. The protection bits of the entry are checked (read, write, execute).
7. The physical address is sent to the memory unit.

### Segmentation versus paging hardware

| Point | Segmentation hardware | Paging hardware |
|---|---|---|
| Address split | Segment number + offset | Page number + offset |
| Table entry | Base and limit | Frame number (and valid, dirty bits) |
| Check | Offset must be less than the segment limit | Offset is always less than page size, no check needed |
| Address sum | Base + offset is added | Frame number is joined with offset, no addition |
| Fragmentation | External | Internal |
| Table size | One entry per segment (few entries) | One entry per page (many entries) |

*In short:* Segmentation hardware indexes the segment table with the segment number, checks the
offset against the limit, and adds the base to give the physical address.

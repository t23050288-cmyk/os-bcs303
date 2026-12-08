# 2. File Access Methods

Covers these paper questions:
- J25 Q10c: Discuss different file access methods. [6]
- J24S Q9a: Compare and contrast sequential access and direct access methods for extracting
  information from files. [6]
- D23B Q8c (second part): file accessing methods. [5]

---

## 2.1 What an Access Method Is

### Definition
An access method is the rule that tells the operating system how a program wants to read or write a
file: one record after another from the beginning, or a record at any position it asks for. The
access method decides which data structure the file system keeps and how the file pointer moves.

### Points
1. A file is only a set of bytes on the disk. The access method is the extra promise that makes those
   bytes usable: for example "give me the next record" or "give me record number 57".
2. The choice of access method is made when the file is created, because it decides how the blocks
   are arranged and which index structures are built.
3. The same physical file can be read sequentially even if it was created for direct access, but not
   the other way round: a pure sequential file (like a tape) cannot jump to the middle quickly.
4. Three access methods are used in practice: sequential access, direct (relative) access and
   indexed access. Modern systems offer all three on the same file, because the disk is a random
   access device anyway.
5. Real life analogy: a music cassette is sequential (you must fast forward through every song), a
   CD player is direct (jump to track 7 at once), and the index page of a book is indexed access
   (look up the topic, then go to that page).

---

## 2.2 Sequential Access

### Definition
In sequential access the file is read or written record by record, in order. The system keeps a file
pointer, and every read returns the next record and moves the pointer forward. There is no way to
jump directly to record 500 without passing through the earlier records.

### Points
1. The operations allowed are: read next, write next, reset (go back to the start) and skip forward
   n records. Nothing else is needed.
2. The file is treated like a magnetic tape. The cost of reaching a record is proportional to how far
   it is from the current position, so reading the whole file from the start is cheap and one random
   jump is expensive.
3. It is the most common method, because most programs (compilers, editors, copy commands, log
   readers) process a file from the first byte to the last byte.
4. Buffering helps a lot here. The OS reads one whole block into memory, and the next several "read
   next" calls are served from that block with no disk movement at all.
5. Writing is also sequential: the file grows at the end, so the OS only needs the address of the last
   block. This is why a linked allocation suits sequential access so well.
6. Real life analogy: reading a printed novel page after page. You cannot read page 200 without
   turning the earlier pages, but reading all pages in order is very natural.

### Diagram (sequential access with a moving file pointer)
```
  file on disk:   [ rec 0 ][ rec 1 ][ rec 2 ][ rec 3 ][ rec 4 ]
                     ^
                     |
                 file pointer

  read next  ->  returns rec 0, pointer moves right
  read next  ->  returns rec 1, pointer moves right
  write next ->  appends after the last record
```

---

## 2.3 Direct (Relative) Access

### Definition
In direct access, also called relative access, the file is seen as a numbered sequence of blocks or
records, and the program can read or write block number n directly, in any order, without touching
the blocks before it.

### Points
1. The operations allowed are: read n, write n, position to n, and read next (which means read n+1
   after the last access). The number n is called the relative block number.
2. The OS converts the relative block number into a real disk address using the allocation tables.
   For a file whose first block is b and whose blocks are contiguous, the disk address is simply
   b + n.
3. Direct access is essential for databases, because a query must reach one record among millions
   without scanning the file. It is also used by the loader when it maps an executable, and by
   virtual memory when it pages a program in.
4. It works best with contiguous or indexed allocation, because the OS can compute the block address
   from the number. With a linked allocation the OS would have to follow the chain, so direct access
   becomes slow.
5. A file can be used both ways: the program can read block 40, then block 2, then read next. The
   method is only a permission, the disk itself is random access.
6. Real life analogy: a dictionary. You go straight to the letter S, then to the exact word, without
   reading from page one.

### Diagram (direct access jumps to block n)
```
  file blocks:   [ 0 ][ 1 ][ 2 ][ 3 ][ 4 ][ 5 ][ 6 ][ 7 ]
                          ^                   ^
                          |                   |
                    read block 2        read block 6
                    (no need to pass through 0 and 1)
```

### Small worked example of the address calculation
Given: block size 512 bytes, record size 128 bytes, and a program asks for record 12.
Step 1: records per block = 512 / 128 = 4.
Step 2: block number = 12 / 4 = 3.
Step 3: record inside the block = 12 mod 4 = 0, so the byte offset is 0 * 128 = 0.
Result: the OS reads block 3 at offset 0, in one disk access.

---

## 2.4 Indexed Access

### Definition
In indexed access the file system keeps a separate index file. Each entry of the index holds a key
(for example the record's name or number) and a pointer to the block that holds that record. To find
a record, the OS first searches the index, then goes directly to the block.

### Points
1. The index is usually kept sorted by key, so a binary search finds the entry quickly, and the disk
   is touched only for the real data.
2. It is built on top of direct access: the index gives the block number, and the direct access
   machinery fetches that block.
3. For very large files the index itself becomes big, so a multi level index (index of indexes) is
   used. This is exactly the idea of the inode with single, double and triple indirect blocks, and of
   the B tree used in database file systems.
4. Indexed access costs extra disk space and extra time on insert, because the index must be updated.
   It pays back when the file is huge and searches are frequent.
5. Real life analogy: the index at the back of a textbook. You search a small list of words, get a
   page number, and jump there. You never read the whole book to find one topic.
6. ISAM (Indexed Sequential Access Method) is a common combination: the records are stored in order
   (so sequential scanning is fast) and an index is kept on top (so single lookups are fast).

### Diagram (index file points to data blocks)
```
  index file                          data file
  +--------+--------+            +-------------------+
  | key A  |  blk 7 |----------->| block 7: record A |
  +--------+--------+            +-------------------+
  | key B  |  blk 3 |----------> | block 3: record B |
  +--------+--------+            +-------------------+
  | key C  |  blk 9 |------------>| block 9: record C |
  +--------+--------+            +-------------------+
```

---

## 2.5 Comparison Table: Sequential vs Direct Access

| Point | Sequential access | Direct (relative) access |
|---|---|---|
| Basic idea | read or write the next record in order | read or write block or record number n |
| File pointer | moves only forward (plus reset) | can be set to any block |
| Operations | read next, write next, reset, skip n | read n, write n, position to n |
| Physical model | magnetic tape | disk, SSD, drum |
| Cost of one random record | high, must pass all earlier records | low, one seek plus one transfer |
| Cost of reading the whole file | very low | slightly higher, because each block is addressed |
| Good allocation method | linked allocation, contiguous also fine | contiguous or indexed allocation |
| Typical use | compilers, editors, copy, log files | databases, loaders, virtual memory paging |
| Suited to | batch processing | interactive and query processing |
| Example | playing a cassette from the start | jumping to track 7 on a CD |

*In short:* Sequential access reads record after record with a moving pointer, direct access jumps
straight to block n, and indexed access uses an index file to reach a record in one or two disk
reads.

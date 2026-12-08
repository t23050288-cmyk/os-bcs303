# 1. File Concept: Attributes and File Operations

Covers these paper questions:
- MODEL Q9a: What is a file? What are its attributes? Explain file operations. [6]
- MODEL Q9b: Explain in detail about various file operations in a file system. [6]
- D23A Q9a: Define file. List and explain the different file attributes and operations. [10]
- D24 Q9a: Define File. List and explain different file operations and file attributes. [10]
- J24 Q9a: Explain various file attributes and operations of files. [6]
- J25 Q9c: Define the file attributes, List different file operations and explain each in brief. [6]
- D23B Q8c: What are File operations and File accessing methods? [5] (operations part here, access methods in file 02)

---

## 1.1 What is a File, and its Attributes

### Definition
A file is a named collection of related information that is stored on secondary storage (disk, SSD,
pen drive). It is the smallest logical unit of storage as seen by the user. The operating system maps
each file to physical blocks on the disk.

### Points
1. From the user's point of view a file is the unit of storage. From the OS point of view a file is
   a set of blocks on the disk plus a small record of information about it.
2. A file has a name so that it can be created, found and used later by a human being. The name is
   only a label. The OS identifies the file internally by a number (the identifier or inode number).
3. The information inside a file is defined by the person who created it. It may be a C program, a
   text file, an image, an audio clip or a compiled binary. The OS does not care about the meaning of
   the bytes, it only moves the bytes.
4. A file is stored in a directory. The directory holds the file name and a pointer to the file's
   control block (FCB). The FCB holds the real details like size and disk location.
5. Files are non-volatile. The data stays on the disk after the power is switched off. This is the
   main difference between a file and the contents of main memory.
6. The OS gives a set of system calls (create, open, read, write, close, delete) so that a program
   can use a file without knowing which disk block it sits on.
7. Real life analogy: a file is like a paper file folder in an office cupboard. The label on the
   folder is the name, the cupboard is the directory, and the index register of the cupboard is the
   file control block.

### Diagram (a file, its attributes and where they are kept)
```
        User view                              OS view
  +---------------------+            +---------------------------+
  |  name:  notes.txt   |            |  FCB (inode)              |
  |  contents: bytes    |  <------>  |  id      : 1457           |
  |  icon / type        |            |  type    : text           |
  +---------------------+            |  location: blocks 40,41   |
                                     |  size    : 2 KB           |
                                     |  protect : rw-r--r--      |
                                     |  time    : 07-12-2026     |
                                     +---------------------------+
                                                |
                                                v
                                     disk blocks 40, 41, 42 ...
```

### Table: the seven attributes of a file
| Attribute | Meaning | Example |
|---|---|---|
| Name | Human readable name, unique inside one directory | notes.txt |
| Identifier | Unique number used inside the file system | inode 1457 |
| Type | Kind of file, needed by systems that support many types | .txt, .exe, .jpg |
| Location | Pointer to the device and the blocks holding the data | disk 0, block 40 |
| Size | Current size, and sometimes the maximum allowed size | 2048 bytes |
| Protection | Who may read, write or execute the file | rw-r--r-- |
| Time, date and user id | Creation time, last modification time, last use time, owner | 07-12-2026, user 1001 |

---

## 1.2 File Operations (basic six)

### Definition
File operations are the system calls that the operating system provides so that a process can
create, use and remove a file. Each operation is a request to the kernel, and the kernel checks the
protection bits before doing the work.

### Points
1. **Create**: the OS finds free space in the directory, makes a new directory entry and a new FCB,
   and sets the initial attributes (owner, protection, size zero). The file is empty at this moment.
2. **Open**: the OS searches the directory for the name, copies the FCB into the in-memory open file
   table, and returns a small integer called the file descriptor (handle). All later operations use
   this number, so the long directory search is done only once.
3. **Read**: the OS uses the file pointer to find the next block, copies the bytes from that block
   into a buffer in the user's memory, and moves the file pointer forward by the number of bytes
   read. The caller also passes the number of bytes wanted.
4. **Write**: the OS copies bytes from the user buffer into the file at the position of the file
   pointer, allocates new blocks if the file grows, updates the size, and moves the file pointer
   forward. A write destroys the old data at that position.
5. **Reposition (seek)**: the OS changes the value of the file pointer to a given position, without
   reading or writing any data. This is how random access is done on top of a sequential file.
6. **Delete**: the OS finds the directory entry, removes it, and frees all the disk blocks of the
   file, then frees the FCB. After this the data cannot be recovered by normal means.
7. **Truncate**: the OS keeps the attributes and the name but throws away the contents, so the size
   becomes zero. Useful when a program wants to rewrite a log file from the start.
8. **Close**: the OS removes the entry from the per-process open file table, reduces the open count
   in the system wide table, and writes back any buffered data. The descriptor becomes invalid.
9. Other common operations are append (write at the end), rename, and get or set attributes
   (for example changing the owner or the protection bits).
10. Real life analogy: a library book. Create is buying a new book, open is taking it to your table,
    read is reading pages, reposition is jumping to page 50, close is returning it, delete is
    throwing it out of the catalogue.

### Diagram (what happens inside the OS when a file is opened and read)
```
  process                 OS kernel                        disk
 +---------+   open()   +----------------------+        +---------+
 | fd = 3  | ---------> | per process table    |        |  FCB    |
 | buffer  |            | fd 3 -> sys table ---+------> | blocks  |
 +---------+            +----------------------+        +---------+
      |   read(fd, buf, n)     |                              ^
      +----------------------> | check protection bits        |
                               | use file pointer, get block -+--> data
                               | copy to user buffer          |
                               | file pointer = pointer + n   |
                               +------------------------------+
```

---

## 1.3 File Operations in Detail (long answer version)

### Definition
The file system is the part of the OS that gives a uniform logical view of storage. It does this
with a small set of operations, and it keeps two tables in memory (the system wide open file table
and the per-process open file table) so that repeated use of a file is fast and safe.

### Points
1. Every open file has one entry in the **system wide open file table**. This entry holds the disk
   location, the size, the open count and the file pointer. If two processes open the same file, they
   share this one entry and therefore share the file pointer.
2. Every process has its own **per-process open file table**. It maps the small descriptor (0, 1, 2,
   3, ...) used by the program to the entry in the system wide table. Descriptors 0, 1 and 2 are
   already used for standard input, standard output and standard error.
3. **Open count** is a counter in the system wide entry. It goes up on every open and down on every
   close. The entry is removed only when the count reaches zero, so one process closing a file does
   not pull the file away from another process.
4. The **file pointer** is the position for the next read or write. When several processes share one
   entry, they also share this pointer, which is why a `fork()` child continues reading where the
   parent stopped. A separate open call creates a separate pointer.
5. Reads and writes are done in blocks, not in single bytes, because the disk moves in blocks. The
   OS keeps a buffer cache, so a read of 1 byte may actually bring 4 KB from the disk and the next
   reads are served from memory.
6. The OS checks the access mode stored at open time on every read and write. A file opened read
   only will refuse a write even if the protection bits allow writing, so the check is done twice:
   once at open and once on each operation.
7. **File locking** is provided by some systems. A shared lock allows many readers, an exclusive
   lock allows one writer. Mandatory locking makes the OS enforce the lock, advisory locking only
   warns the cooperating processes.
8. All these operations are system calls, so each one costs a mode switch from user mode to kernel
   mode. A program that reads one byte at a time with a system call per byte is therefore very slow
   compared with reading one big block.
9. Real life analogy: the system wide table is the single issue register of a library, the per
   process table is the small slip in your hand, and the open count is the number of people who
   currently hold the same book.

### Diagram (two level open file table)
```
  Process A                 System wide table              Disk
  +-----------+          +------------------------+      +--------+
  | fd 0 in   |          | count = 2              |      | FCB    |
  | fd 1 out  |          | file pointer = 1200    |----->| blocks |
  | fd 3 -----+--------> | access = read          |      +--------+
  +-----------+     ^    +------------------------+
                    |               ^
  Process B         |               |
  +-----------+     |               |
  | fd 4 -----+-----+---------------+
  +-----------+
```

### Table: operation, system call example and effect
| Operation | System call (UNIX) | What the OS does |
|---|---|---|
| Create | creat, open with O_CREAT | new directory entry plus new FCB |
| Open | open | search directory, fill system table, return descriptor |
| Read | read | copy block data to user buffer, move file pointer |
| Write | write | copy user data to block, allocate blocks if needed |
| Reposition | lseek | only changes the file pointer |
| Delete | unlink | remove directory entry, free blocks and FCB |
| Truncate | truncate, ftruncate | free data blocks, keep attributes, size becomes 0 |
| Close | close | free per-process entry, decrease open count |

*In short:* A file is a named block of bytes on disk with seven attributes (name, id, type, location,
size, protection, time), and the OS works on it with create, open, read, write, seek, delete,
truncate and close.

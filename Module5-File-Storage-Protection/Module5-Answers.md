# Module 5: File Systems, Storage and Protection (BCS303)

> Arranged by syllabus topic. All PYQs of the 9 papers are placed under the topic they belong to.

## 5.1 File Concept: Attributes and Operations

**PYQs:** MODEL Q9a, MODEL Q9b, D23A Q9a, D24 Q9a, J24 Q9a, J25 Q9c, D23B Q8c

### Definition
A file is a named collection of related information stored on secondary storage. It is the smallest logical unit of storage from the user's point of view, and the OS gives it a name, attributes and a set of operations.

### Points
1. **Name** is the readable name the user gives the file, and it is the only information kept in human readable form.
2. **Identifier** is a unique tag, usually a number, used by the OS to identify the file internally.
3. **Type** tells whether the file is text, source code, executable or binary, which helps the OS decide what to do with it.
4. **Location** is a pointer to the device and position on that device where the file is stored.
5. **Size** is the current size of the file in bytes, words or blocks.
6. **Protection** holds read, write and execute permission bits, controlling who may use the file and how.
7. **Time, date and user identification** keep the creation time, last modification time and the owner, which help in protection and usage tracking.
8. **Create** finds free space and makes a new directory entry for the file.
9. **Write** puts data into the file at the current write pointer and moves the pointer forward.
10. **Read** takes data from the current read pointer and moves the pointer forward.
11. **Reposition (seek)** moves the read or write pointer to a chosen place, which allows random access.
12. **Delete** removes the directory entry and frees the space.
13. **Truncate** empties the file but keeps its attributes, so the file still exists with zero length.
14. **Open and close** load the file's attributes into memory for fast repeated access, and later free that entry.

### Diagram (file attributes in a directory entry)
```
name | id | type | location | size | protection | time | owner
```

---

## 5.2 Access Methods

**PYQs:** J25 Q10c, J24S Q9a, D23B Q8c (second part)

### Definition
An access method is the way a file's records are read or written. The two basic methods are sequential access, where records are read in order, and direct access, where any record can be read immediately by its number.

### Points
1. **Sequential access** reads records one after another, in the order they are stored, like a tape.
2. Sequential access suits batch processing such as compiling a file or printing a report.
3. Reading record 50 requires reading the first 49 records first, so random jumps are slow.
4. **Direct access** (relative access) treats the file as numbered blocks and reads block n directly, like a disk.
5. Direct access is needed for databases, where a record is found by its key.
6. A file can support both methods, with the current position used for sequential access and a block number for direct access.
7. **Indexed access** keeps an index of keys, and the index points to the block holding that record.
8. Indexed access is fast for large files with keyed records but costs extra space for the index.

### Comparison

| Basis | Sequential access | Direct access |
|---|---|---|
| Order | One after another | Any block by number |
| Device | Tape | Disk |
| Speed for random record | Slow | Fast |
| Example | Compiler reading source | Database record lookup |

---

## 5.3 Directory Structures

**PYQs:** MODEL Q9c, J24 Q9b, J25M Q9c, D23B Q9a, J24S Q10a, D25 Q9a

### Definition
A directory is a table that maps file names to their directory entries, so the OS can find a file by name. Its structure decides how files are organised, how names are resolved, and whether two users may have files with the same name.

### Points
1. **Single level directory**: one directory holds all files. It is simple, but names must be unique and it is unusable with many files.
2. **Two level directory**: each user gets a personal directory, so different users may use the same file name.
3. In a two level directory the path is user name plus file name, which gives a simple form of protection.
4. **Tree structured directory**: directories can contain files and subdirectories, giving a general hierarchy.
5. The tree gives a natural grouping by project and an absolute path from the root.
6. **Acyclic graph directory**: a file or subdirectory may be shared by appearing in two directories, so it is not a strict tree.
7. Sharing in an acyclic graph needs care, because deleting a shared file from one place must not destroy it for the other.
8. An acyclic graph uses links, and a reference count or a back pointer to know when the file is truly unused.
9. A cycle in such a graph would make searching loop forever, so cycles are not allowed.
10. **General graph directory** allows cycles, and needs garbage collection or a cycle detection scheme to free space correctly.
11. Directory operations include search, create file, delete file, list, rename and traverse the file system.

### Diagram (tree structure)
```
/ (root)
 |-- home
 |    |-- user1
 |    |     |-- notes.txt
 |    |     |-- project/
 |    |-- user2
 |-- bin
 |-- etc
```

---

## 5.4 File System Mounting

**PYQs:** J24 Q9c, J25 Q9b

### Definition
Mounting is the process of attaching a file system to a directory of another file system so that its files become reachable. The directory where it is attached is called the mount point.

### Points
1. The OS keeps a mount table recording each mounted file system and its mount point.
2. Before mounting, the OS asks the device driver to check that the device really contains a valid file system.
3. After mounting, the files of the new file system are reached through the mount point path.
4. The original contents of the mount point directory are hidden while something is mounted on it.
5. A file system may be mounted at several places at once, which is allowed because it is read the same way each time.
6. Mounting can be done at boot time for permanent file systems, or on demand when a disk is inserted.
7. Dismounting removes the entry from the mount table so the file system is no longer reachable.
8. A file system cannot be dismounted while files on it are still open, otherwise data can be lost.

### Diagram
```
/            (root file system)
 |-- home
 |-- mnt
      |-- usb      <-- mount point
             |-- photo.jpg   (lives on the USB file system)
```

---

## 5.5 File System Implementation

**PYQs:** D25 Q9b

### Definition
File system implementation is how the OS actually stores the directory structure, the file attributes and the file data on disk. It uses a set of on disk structures plus in memory structures while the system runs.

### Points
1. The **boot control block** holds the information needed to boot the OS from that volume.
2. The **volume control block** (superblock) holds the number of blocks, block size, free block count and free inode count.
3. The **directory structure** stores file names and their inode numbers.
4. The **per file control block (inode)** stores the file's attributes, size, owner, time stamps and the pointers to its data blocks.
5. In memory the OS keeps a mount table, a directory cache, an open file table for the whole system and a per process file table.
6. A per process file table records the current position, the access mode and a pointer into the system wide open file table.
7. **Partitioning** divides a disk into one or more volumes, each holding one file system.
8. **Layered design**: the logical file system handles names and directories, the file organisation module handles blocks, the basic file system issues block I/O, and the device driver talks to the hardware.
9. Layering keeps the file system independent of the disk, so a new device only needs a new driver.

### Diagram
```
application -> logical file system -> file organisation module
            -> basic file system -> I/O control -> device
```

---

## 5.6 Allocation Methods

**PYQs:** MODEL Q10a, D23A Q9b, D24 Q9b, J25 Q9a, J25M Q9b, D23B Q9b

### Definition
An allocation method decides how the blocks of a file are placed on the disk and how the OS remembers which blocks belong to which file. The three main methods are contiguous, linked and indexed allocation.

### Points
1. **Contiguous allocation** gives each file one continuous run of blocks, so the file is described by a start block and a length.
2. Contiguous allocation gives fast sequential and direct access, because block n is start + n.
3. Contiguous allocation suffers external fragmentation, and a file cannot grow if the next block is taken.
4. **Linked allocation** keeps each block anywhere on disk and stores a pointer to the next block inside each block.
5. Linked allocation has no external fragmentation and a file can grow easily, but direct access is slow because the chain must be followed.
6. A broken pointer loses the rest of the file, and the pointer takes space from every block.
7. A variation keeps the pointers in a separate table in memory called the **FAT** (file allocation table), which makes direct access much faster.
8. **Indexed allocation** keeps all the block pointers of a file in one index block, so block n is found by reading entry n of the index.
9. Indexed allocation supports direct access without external fragmentation, but the index block costs space.
10. A very large file needs several index blocks, handled by linked, multilevel or combined schemes.

### Comparison

| Basis | Contiguous | Linked | Indexed |
|---|---|---|---|
| Direct access | Yes, fast | No, must follow chain | Yes |
| External fragmentation | Yes | No | No |
| File growth | Hard | Easy | Easy |
| Extra space | None | Pointer per block | One index block per file |

### Diagram
```
Contiguous: [5][6][7][8]  start 5, length 4
Linked    : [5]->[9]->[2]->[7]
Indexed   : index block [5,9,2,7]
```

---

## 5.7 Free Space Management

**PYQs:** J25M Q9a, D25 Q10a

### Definition
Free space management keeps track of which disk blocks are free so that new files can be given space. The common methods are the bit vector, the linked list, grouping and counting.

### Points
1. **Bit vector** uses one bit per block, 1 for free and 0 for allocated, or the reverse.
2. Finding the first free block is fast, because the OS scans words of bits instead of single blocks.
3. The bit vector needs extra memory, 1 bit per block, so a 1 TB disk with 4 KB blocks needs 32 MB.
4. **Linked list** links all free blocks together, and the first free block pointer is kept in the superblock.
5. The linked list needs no extra space but traversing it is slow because it is not contiguous.
6. **Grouping** stores the addresses of n free blocks in the first free block, so many addresses are found in one read.
7. **Counting** stores the address of the first free block plus the number of free blocks that follow it, which suits contiguous free runs.
8. A free space list is also needed for allocation methods that hand out single blocks, such as linked and indexed allocation.

### Example (bit vector)
```
blocks : 0 1 2 3 4 5 6 7
bits   : 1 0 1 1 0 1 1 1     (1 = free)
first free block = 0, next free after that = 2
```

---

## 5.8 Mass Storage: Network Attached Storage

**PYQs:** J25M Q10a

### Definition
Network attached storage (NAS) is a storage device connected to a network that provides file level access to many clients. It is a dedicated storage appliance with its own file system, reached over the network using protocols such as NFS or CIFS.

### Points
1. NAS gives file level access, so clients see files and folders, not raw disk blocks.
2. It is a single purpose appliance with its own CPU, memory, disks and file system.
3. Clients reach it over a normal LAN using NFS on UNIX or CIFS on Windows.
4. It is easy to add storage without opening servers, and it can be shared by many machines at once.
5. It is cheaper and simpler than a storage area network, which gives block level access.
6. The network becomes the bottleneck, so NAS suits file sharing and backup more than heavy databases.
7. It supports RAID inside the appliance, so a disk failure does not lose data.
8. It is used for home and office file sharing, media storage and backup.

---

## 5.9 Disk Scheduling (theory and numericals)

**PYQs:** D23B Q9c (theory), MODEL Q10c, J24 Q10a, D23A Q10b, D24 Q10b, J24S Q10c, J25 Q10a, J24S Q9c, J25M Q10b, D25 Q9c, D25 Q10c

### Definition
Disk scheduling decides the order in which pending disk requests are served, to keep total head movement small. Less movement means less seek time, and seek time is the largest part of disk access time.

### Points
1. **FCFS** serves requests in the order they arrive. It is fair and simple but the head jumps around a lot.
2. **SSTF** serves the request closest to the current head position. It cuts movement sharply but can starve far requests.
3. **SCAN** (elevator) moves the head in one direction serving requests, then reverses at the end of the disk.
4. **LOOK** is like SCAN but reverses at the last request instead of the disk end, so it saves travel.
5. **C-SCAN** serves in one direction only and jumps back to the start, which gives fairer waiting times.
6. **C-LOOK** jumps back to the lowest pending request instead of track 0, which saves more movement.
7. SCAN and LOOK suit heavy loads, while SSTF is common because it is easy and good on average.
8. The head direction is known from the previous request, so always note whether the head is moving up or down.

### Numerical 1 (MODEL Q10c, J24 Q10a): head at 50, tracks 0 to 199, queue 95, 180, 34, 119, 11, 123, 62, 64

```
FCFS  : 50 -> 95 -> 180 -> 34 -> 119 -> 11 -> 123 -> 62 -> 64      total = 644
SSTF  : 50 -> 62 -> 64 -> 34 -> 11 -> 95 -> 119 -> 123 -> 180      total = 236
LOOK  : 50 -> 62 -> 64 -> 95 -> 119 -> 123 -> 180 -> 34 -> 11      total = 299
C-LOOK: 50 -> 62 -> 64 -> 95 -> 119 -> 123 -> 180 -> 11 -> 34      total = 322
```
SSTF is best here with 236.

### Numerical 2 (D23A Q10b, D24 Q10b, J24S Q10c): 5000 cylinders, head 143, previous 125 so moving up, queue 86, 1470, 913, 1774, 948, 1509, 1022, 1750, 130

```
FCFS  : 143 -> 86 -> 1470 -> 913 -> 1774 -> 948 -> 1509 -> 1022 -> 1750 -> 130   total = 7081
SSTF  : 143 -> 130 -> 86 -> 913 -> 948 -> 1022 -> 1470 -> 1509 -> 1750 -> 1774   total = 1745
SCAN  : 143 -> 913 -> 948 -> 1022 -> 1470 -> 1509 -> 1750 -> 1774 -> 4999 -> 130 -> 86   total = 9769
LOOK  : 143 -> 913 -> 948 -> 1022 -> 1470 -> 1509 -> 1750 -> 1774 -> 130 -> 86   total = 3319
C-LOOK: 143 -> 913 -> 948 -> 1022 -> 1470 -> 1509 -> 1750 -> 1774 -> 86 -> 130   total = 3363
```
SSTF is best with 1745. SCAN is the worst because it must travel to track 4999 even though nothing is there.

### Numerical 3 (J25 Q10a): 5000 cylinders, head 43, previous 125 so moving down, same queue

```
FCFS  : 43 -> 86 -> 1470 -> 913 -> 1774 -> 948 -> 1509 -> 1022 -> 1750 -> 130   total = 7067
SSTF  : 43 -> 86 -> 130 -> 913 -> 948 -> 1022 -> 1470 -> 1509 -> 1750 -> 1774   total = 1731
SCAN  : 43 -> 0 -> 86 -> 130 -> 913 -> 948 -> 1022 -> 1470 -> 1509 -> 1750 -> 1774   total = 1817
C-SCAN: 43 -> 86 -> 130 -> 913 -> 948 -> 1022 -> 1470 -> 1509 -> 1750 -> 1774 -> 4999   total = 4956
```
For C-SCAN, if your teacher counts the return jump from 4999 back to 0 as head movement, add 4999, giving 9955. Most VTU keys do not count it when no request is left below the head. Write the convention you use.

### Numerical 4 (J24S Q9c): 200 cylinders, head 53, previous 20 so moving up, queue 98, 183, 37, 122, 14, 124, 65, 67

```
SSTF  : 53 -> 65 -> 67 -> 37 -> 14 -> 98 -> 122 -> 124 -> 183   total = 236
C-SCAN: 53 -> 65 -> 67 -> 98 -> 122 -> 124 -> 183 -> 199 -> 0 -> 14 -> 37   total = 382
```

### Numerical 5 (J25M Q10b): 200 cylinders, head 53, queue 98, 183, 37, 122, 14, 124, 65, 67

```
FCFS  : 53 -> 98 -> 183 -> 37 -> 122 -> 14 -> 124 -> 65 -> 67   total = 640
SSTF  : 53 -> 65 -> 67 -> 37 -> 14 -> 98 -> 122 -> 124 -> 183   total = 236
C-SCAN: 53 -> 65 -> 67 -> 98 -> 122 -> 124 -> 183 -> 199 -> 0 -> 14 -> 37   total = 382
C-LOOK: 53 -> 65 -> 67 -> 98 -> 122 -> 124 -> 183 -> 14 -> 37   total = 322
```
SSTF is best with 236.

### Numerical 6 (D25 Q9c, D25 Q10c): start 50, max track 199, queue 176, 79, 34, 60, 92, 11, 41, 114

```
FCFS  : 50 -> 176 -> 79 -> 34 -> 60 -> 92 -> 11 -> 41 -> 114    total = 510
SSTF  : 50 -> 41 -> 34 -> 11 -> 60 -> 79 -> 92 -> 114 -> 176    total = 204
LOOK  : 50 -> 60 -> 79 -> 92 -> 114 -> 176 -> 41 -> 34 -> 11    total = 291
C-LOOK: 50 -> 60 -> 79 -> 92 -> 114 -> 176 -> 11 -> 34 -> 41    total = 321
```
SSTF is best with 204.

### Summary

| Numerical | FCFS | SSTF | SCAN | LOOK | C-SCAN | C-LOOK |
|---|---|---|---|---|---|---|
| 1 (head 50, 0-199) | 644 | 236 | - | 299 | - | 322 |
| 2 (head 143 up, 0-4999) | 7081 | 1745 | 9769 | 3319 | - | 3363 |
| 3 (head 43 down, 0-4999) | 7067 | 1731 | 1817 | - | 4956 | - |
| 5 (head 53, 0-199) | 640 | 236 | - | - | 382 | 322 |
| 6 (head 50, 0-199) | 510 | 204 | - | 291 | - | 321 |

### Answer line
SSTF gives the smallest head movement in every sum above, SCAN is worst when it must travel to the disk end, and LOOK and C-LOOK save that useless travel.

---

## 5.10 Protection: Goals, Domains and Access Matrix

**PYQs:** J25 Q10b, J24S Q9b, MODEL Q10b, D23A Q10a, D24 Q10a, J24 Q10b, J24S Q10b, J25M Q10c, D25 Q10b

### Definition
Protection means controlling which process may use which resource and in what way. A protection domain is a set of rights, and the access matrix records the rights of every domain over every object.

### Points
1. The goals of protection are to stop processes from damaging each other, to stop unauthorised use of memory, CPU and files, and to allow controlled sharing.
2. Protection is internal to the system, while security defends against outside attacks.
3. A **domain** is a set of access rights, for example domain D1 may read and write file F1 but only read F2.
4. A process runs in one domain and may switch domains if the rules allow it.
5. The **access matrix** has domains as rows and objects as columns, and each cell holds the rights of that domain over that object.
6. Objects can be files, devices, memory segments or even other domains.
7. Rights include read, write, execute, print, copy and owner.
8. **Implementation by global table**: store the whole matrix as a table. Simple, but the table is huge and mostly empty.
9. **Implementation by access lists for objects**: store, for each object, the list of domains and their rights. This is the access control list used by real systems.
10. **Implementation by capability lists for domains**: store, for each domain, the list of objects it may touch and the rights. This is fast but hard to revoke.
11. **Lock and key** is a compromise: each object has a bit pattern and each domain has the matching key.
12. Revocation of access is hard with capabilities, so systems often use access lists and check rights on each open.

### Diagram (access matrix)
```
        | F1  | F2  | Printer | D1
--------+-----+-----+---------+----
D1      | rwx | r   | -       | -
D2      | r   | rw  | w       | -
D3      | -   | -   | w       | switch
```

### Example (three protection domains, J24S Q9b)
```
D1: read and write file F1, read F2
D2: read F1 only
D3: write printer, and may switch to D1
```

---

## 5.11 C Programs on Process System Calls and Producer Consumer

**PYQs:** D23B Q10a, D23B Q10b

### 5.11.1 Process system calls: fork(), exec(), wait(), creat()

**Definition**
`fork()` creates a new child process that is a copy of the parent. `exec()` replaces the program of the calling process with a new program. `wait()` makes the parent wait until a child finishes. `creat()` creates a new file.

**Points**
1. `fork()` returns 0 in the child and the child's pid in the parent, so the two can be separated by an `if`.
2. After `fork()` both processes run the next line, so the return value is the only way to tell them apart.
3. `exec()` never returns on success, because the old program is gone.
4. `wait()` blocks the parent and also collects the child's exit status, which prevents zombie processes.
5. `creat()` makes an empty file with the given permission, and returns a file descriptor.
6. The parent creating the file after `wait()` proves the child finished first.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>
#include <fcntl.h>

int main(void) {
    pid_t pid = fork();                       /* fork(): create a child process */
    if (pid < 0) { perror("fork"); return 1; }
    if (pid == 0) {                           /* child */
        printf("Child: my pid is a new process, now running exec\n");
        fflush(stdout);
        execlp("echo", "echo", "Hello from exec(): child replaced by echo", (char *)NULL);
        perror("exec");                       /* reached only if exec fails */
        exit(1);
    }
    wait(NULL);                               /* parent waits for the child */
    printf("Parent: child finished, wait() returned\n");
    int fd = creat("demo.txt", 0644);         /* creat(): create a file */
    if (fd >= 0) { write(fd, "hi\n", 3); close(fd); printf("Parent: file demo.txt created\n"); }
    return 0;
}
```
Compile and run:
```
gcc fork_exec_wait.c -o fork_exec_wait
./fork_exec_wait
```
**Output (real run):**
```
Child: my pid is a new process, now running exec
Hello from exec(): child replaced by echo
Parent: child finished, wait() returned
Parent: file demo.txt created
```

### 5.11.2 Producer consumer problem simulation

**Definition**
A bounded buffer of N slots is shared by a producer that inserts items and a consumer that removes them. Semaphores stop the producer when the buffer is full and the consumer when it is empty, and a mutex keeps them from touching the buffer at the same time.

**Points**
1. `empty` counts free slots and starts at N, `full` counts filled slots and starts at 0.
2. `mutex` is a binary semaphore that protects the buffer index.
3. The producer waits on `empty`, so it blocks when all slots are used.
4. The producer inserts under `mutex`, then signals `mutex` and `full`.
5. The consumer waits on `full`, so it blocks when nothing is available.
6. The consumer removes under `mutex`, then signals `mutex` and `empty`.
7. Signalling `mutex` before `full` or `empty` avoids a deadlock.

```c
/* producer and consumer threads sharing a buffer of 3 slots */
sem_t empty, full, mutex;
int buf[3], in = 0, out = 0;
void *producer(void *a) {
    for (int i = 1; i <= 6; i++) {
        sem_wait(&empty); sem_wait(&mutex);
        buf[in] = i; in = (in + 1) % 3; printf("Produced %d\n", i);
        sem_post(&mutex); sem_post(&full);
    }
    return NULL;
}
void *consumer(void *a) {
    for (int i = 1; i <= 6; i++) {
        sem_wait(&full); sem_wait(&mutex);
        int v = buf[out]; out = (out + 1) % 3; printf("Consumed %d\n", v);
        sem_post(&mutex); sem_post(&empty);
    }
    return NULL;
}
```
Compile with the thread and semaphore libraries:
```
gcc prod_cons.c -pthread -o prod_cons
./prod_cons
```
**Output (real run):**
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

### Answer line
`fork`, `exec`, `wait` and `creat` are the core process system calls, and the producer consumer program shows the three semaphores `empty`, `full` and `mutex` keeping a shared buffer safe.

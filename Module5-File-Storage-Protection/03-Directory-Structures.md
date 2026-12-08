# 3. Directory Structures (Directory and Disk Structure)

Covers these paper questions:
- MODEL Q9c: Discuss various directory structures with neat diagrams. [8]
- J24 Q9b: With a neat diagram, explain two level and tree structured directory structure. [8]
- J25M Q9c: With neat diagram single level and two level directory structure. [6]
- D23B Q9a: Describe Tree structured and acyclic-Graph directories. [8]
- J24S Q10a: Differentiate between acyclic-graph directories and tree structured directories. [6]
- D25 Q9a: Explain in detail about directory and disc structure. [6] (directory part here, disk
  structure part in file 08)

---

## 3.1 What a Directory Is

### Definition
A directory is a special file that holds the names of files and subdirectories together with a
pointer to each file's control block. It is the table of contents of the file system: it converts a
name typed by the user into the internal file identifier used by the OS.

### Points
1. The user works with names, but the OS works with numbers. The directory is the bridge between the
   two, so it is also called the name to number translator.
2. Every directory entry normally holds only two things: the file name and a pointer to the FCB
   (inode). The size, location and protection live in the FCB, not in the entry. This keeps the
   directory small.
3. A directory is itself a file, so it has an owner and protection bits. Write permission on a
   directory means the right to create and delete files inside it, not the right to change the bytes
   of those files.
4. Directory operations are: search for a file, create a file, delete a file, list the directory,
   rename a file, and traverse the file system (walk from one directory to another).
5. The way directories are linked to each other is called the directory structure. The main types
   are single level, two level, tree, acyclic graph and general graph. Each one adds one more
   feature and one more problem.
6. Real life analogy: a directory is a drawer in a filing cabinet. The label on the drawer is the
   directory name, and each paper inside has a name tag and a reference number.

### Diagram (one directory entry points to an FCB)
```
   directory "docs"                 FCB / inode table            disk
  +-------------+----------+       +------------------+       +--------+
  | name        | inode no |       | inode 1457       |       | blocks |
  | notes.txt   |   1457   |-----> | size, owner,     |-----> | 40,41  |
  | report.doc  |   1458   |       | block list, time |       +--------+
  | photos      |   1459   |       +------------------+
  +-------------+----------+
```

---

## 3.2 Single Level Directory

### Definition
In a single level directory there is one directory for the whole file system. All files of all users
are kept in this one directory.

### Points
1. It is the simplest design: one table, one name space, no subdirectories at all.
2. Advantages: very easy to implement, very fast to search when the number of files is small, and
   easy to understand for the user.
3. Problem 1, name collision: two users cannot keep a file with the same name. If Ravi makes
   `test.c`, then Anita cannot make her own `test.c` without renaming it.
4. Problem 2, no grouping: related files cannot be kept together, so a user with 500 files sees one
   long flat list and cannot tell which files belong to which project.
5. Problem 3, no privacy: since all files sit in one place, protecting one user's files from another
   user needs per file protection, and there is no natural boundary between users.
6. Real life analogy: one big common room where every student drops all books on the same table. Two
   students cannot both bring a book called "OS".

### Diagram
```
              single directory
  +-------+-------+-------+-------+-------+-------+
  | a.c   | b.c   | test  | photo | notes | data  |
  +-------+-------+-------+-------+-------+-------+
       (every user and every file lives in this one list)
```

---

## 3.3 Two Level Directory

### Definition
In a two level directory there is one master file directory (MFD) at the top, and under it one user
file directory (UFD) for each user. A file name is then written as `user/file`, so two users may have
files with the same name.

### Points
1. The MFD holds one entry per user. The entry points to that user's UFD. The UFD holds the user's
   own files, with the same structure as a single level directory.
2. This solves the name collision problem: `ravi/test.c` and `anita/test.c` are different files with
   the same simple name, because the user name is part of the path.
3. It gives a natural protection boundary: the OS can check the logged in user against the UFD name
   before allowing any access, so one user cannot even see another user's directory.
4. It also gives efficient searching, because a search only walks the current user's UFD, not the
   files of everybody.
5. Remaining problem: it is only two levels deep, so a user cannot group files into projects. All of
   a user's files still sit in one flat directory. This is why tree structure came next.
6. Real life analogy: a hostel with one almirah per student. Every student may keep a notebook called
   "notes", because each almirah is separate.

### Diagram
```
                 MFD (master file directory)
        +-------------+-------------+-------------+
        |   ravi      |   anita     |   kiran     |
        +------+------+------+------+------+------+
               |             |             |
               v             v             v
          UFD(ravi)     UFD(anita)    UFD(kiran)
        +----+----+    +----+----+   +----+----+
        |a.c |b.c |    |a.c |x.doc|  |p.c |q.c |
        +----+----+    +----+----+   +----+----+
```

---

## 3.4 Tree Structured Directory

### Definition
In a tree structured directory there is one root directory, and every directory may contain both
files and further subdirectories. The result is a tree, so a file is named by a path from the root,
for example `/home/ravi/os/mod5/notes.txt`.

### Points
1. Every file has exactly one parent, so the structure is a tree with no cycles. This makes every
   algorithm simple and safe.
2. A file is identified by its path name. An **absolute path name** starts at the root and is unique,
   for example `/usr/lib/libm.so`. A **relative path name** starts at the current directory, for
   example `mod5/notes.txt` while sitting in `/home/ravi/os`.
3. The **current directory** (working directory) is kept by the OS for each process, so the user does
   not have to type the full path every time. `cd` changes it.
4. Searching is fast: to find a file the OS follows the path component by component, so it only
   reads the directories on that path, not the whole disk.
5. Grouping is natural: a user can keep one directory per subject or project, and can delete a whole
   project by deleting one directory. This is the main practical advantage.
6. Problem: a file cannot be shared by two users or two projects, because every file has exactly one
   parent. If two projects need the same library, it must be copied twice, which wastes space and
   creates two versions that drift apart.
7. Real life analogy: the folders inside folders on a Windows desktop. Every file sits in exactly one
   folder, and you reach it by opening folders one after another.

### Diagram
```
                          /  (root)
        +-----------------+------------------+
        |                 |                  |
      home              usr               etc
    +---+----+        +---+----+             |
    |        |        |        |             |
  ravi     anita    bin      lib          passwd
  +-+--+     |        |        |
  |    |     |      ls, cp   libm.so
 os  db   x.doc
  |
 mod5
  |
 notes.txt

  absolute path: /home/ravi/os/mod5/notes.txt
  relative path from /home/ravi: os/mod5/notes.txt
```

---

## 3.5 Acyclic Graph Directory

### Definition
An acyclic graph directory is a tree directory in which a file or a subdirectory may have more than
one parent, but no cycles are allowed. Sharing is done with links, so the same file appears in two
places without being copied.

### Points
1. Two kinds of links exist. A **hard link** is a second directory entry that points to the same
   inode, so both names are equally real. A **soft link (symbolic link)** is a small file that
   contains the path name of the target, so it is only a pointer by name.
2. Sharing saves space, because one copy of the file serves many users. It also keeps one single
   version, so an update is seen by everybody at once.
3. The structure is still acyclic, which means no path leads back to a directory already on the path.
   Traversal algorithms therefore still terminate.
4. Problem, deletion: if two users point to one file, deleting it for one user must not destroy it
   for the other. The OS keeps a **reference count** in the inode and frees the blocks only when the
   count reaches zero.
5. Problem, dangling pointer: a soft link can point to a file that has already been deleted. The link
   then holds an invalid path. The OS must detect this and report "no such file".
6. Hard links cannot cross file system boundaries and cannot point to a directory (to keep the graph
   acyclic). Soft links can point anywhere, including to a directory or to another machine.
7. Real life analogy: two doors in a building opening into the same room. The room is one, but it can
   be entered from two corridors.

### Diagram (shared file with two parents, plus a symbolic link)
```
                    /  (root)
        +-----------+-----------+
        |                       |
      ravi                   anita
        |                       |
      proj                    work
        |                       |
        +-------> shared.c <----+        (hard link, one inode, count = 2)
                     ^
                     |
                  link.c  (soft link, contains the text "/ravi/proj/shared.c")

  inode of shared.c:  reference count = 2, blocks 40,41
```

---

## 3.6 General Graph Directory

### Definition
A general graph directory allows cycles, that is, a directory may contain a link back to one of its
own ancestors. It gives the greatest freedom for sharing but needs extra work to stay correct.

### Points
1. A cycle means a naive traversal would loop for ever, for example `du` or a backup program would
   never finish.
2. Searching must therefore keep a list of visited directories, or must limit the number of levels it
   will follow, or must simply refuse to follow links to directories.
3. Deletion becomes hard: a file may still be reachable through another path, so a simple reference
   count is not enough. Real systems use **garbage collection**: they mark every reachable file and
   then free everything that was not marked.
4. Garbage collection is correct but slow, so it is run rarely (for example when the disk is full).
5. Because of these problems, most practical systems allow cycles only for files through soft links
   and forbid cycles among directories. Linux, for example, does not allow a hard link to a
   directory.
6. Real life analogy: two rooms with doors into each other. Walking from room to room you can go round
   for ever, so you need to mark the rooms you have already visited.

### Diagram (a cycle, which is not allowed in an acyclic graph)
```
        /  (root)
        |
      ravi
        |
      proj  --------->  shared  ---------> (link back to proj)
        ^                                     |
        |                                     |
        +-------------------------------------+
                 cycle: proj -> shared -> proj
```

---

## 3.7 Comparison Table: Tree Structured vs Acyclic Graph Directory

| Point | Tree structured directory | Acyclic graph directory |
|---|---|---|
| Parents per file | exactly one | one or more (sharing allowed) |
| Sharing of files | not possible, file must be copied | possible with hard or soft links |
| Cycles | impossible by definition | not allowed, but sharing creates many paths |
| Name space | one unique absolute path per file | a file may have several path names |
| Space used | more, because shared files are duplicated | less, one copy is shared |
| Deletion | simple, delete the file and its subtree | needs reference count, or dangling links may appear |
| Traversal | simple, always terminates | needs care, must handle many paths to one file |
| Extra data needed | none | reference count in the inode, link entries |
| Typical use | normal user files and folders | shared libraries, common project files, /usr/include |
| Example | `/home/ravi/os/notes.txt` | `/usr/lib/libm.so` reachable by many programs |

---

## 3.8 Directory Structure and Disk Structure Together (for D25 Q9a)

### Points
1. The directory structure is the **logical** view: names, folders and paths that the user sees.
2. The disk structure is the **physical** view: platters, tracks, sectors and cylinders, plus the
   blocks that the file system allocates.
3. The link between them is the FCB or inode. The directory entry gives the name and the inode
   number, the inode gives the list of disk blocks, and the disk gives the sectors.
4. The OS is organised in layers for this: the logical file system handles names and directories, the
   file organisation module converts block numbers, the basic file system issues block reads, and the
   device driver talks to the disk controller.
5. A file system also keeps a superblock (volume control block) which stores the total number of
   blocks, the number of free blocks, the block size and the location of the root directory.
6. Partitions divide one disk into several independent volumes, and each volume has its own directory
   tree and its own superblock. This is why a disk can hold both Windows and Linux file systems.

*In short:* Directory structures grow from single level to two level, then tree (one parent, no
sharing), then acyclic graph (sharing with links, no cycles) and finally general graph (cycles, needs
garbage collection).

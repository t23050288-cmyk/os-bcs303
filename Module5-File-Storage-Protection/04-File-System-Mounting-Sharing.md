# 4. File System Mounting and File Sharing

Covers these paper questions:
- J24 Q9c: What is file? Explain the file mounting. [6]
- J25 Q9b: With a neat diagram Explain File system mounting? [6]

---

## 4.1 File System Mounting

### Definition
Mounting is the operation of attaching a file system (a whole directory tree that lives on some
device or partition) to a directory of the currently visible file system. The directory where it is
attached is called the mount point, and after mounting the files of that file system can be reached
by ordinary path names.

### Points
1. A disk may hold several file systems: one per partition, plus file systems on pen drives, CDs and
   network servers. Each one is an independent tree with its own root directory.
2. The OS keeps one single name space for the user. Mounting is how separate trees are joined into
   that one name space, so the user never has to think about devices.
3. The mount point is an ordinary empty directory, for example `/mnt/usb`. The mount operation makes
   the root of the new file system appear at that directory.
4. The OS records every mount in a **mount table**. An entry holds the device name, the mount point,
   the file system type, the mount flags (read only, no setuid) and a pointer to the superblock.
5. When the user types `/mnt/usb/photo.jpg`, the OS walks the path, finds the mount point, sees from
   the mount table that another file system starts there, and continues the search in the root of
   that file system. This is called **crossing a mount point**.
6. Mounting over a non empty directory hides the old contents until the file system is unmounted.
   This is why a mount point is normally kept empty.
7. Mounting may be done at boot time for permanent file systems (the list is in `/etc/fstab` on
   Linux), or on demand by the user, for example `mount /dev/sdb1 /mnt/usb`.
8. **Unmounting** (`umount`) removes the entry from the mount table. It fails if some process is
   still using a file in that file system, because pulling the device out then would lose data.
9. Real life analogy: a joint family house. Each son's family has its own kitchen and its own rooms
   (a separate file system), but one main door and one address (one name space). Mounting is the act
   of opening an inner door so that the family can be reached from the main hall.

### Diagram (two file systems joined at a mount point)
```
   Before mounting                      After mounting

   /  (root fs on /dev/sda1)            /  (root fs on /dev/sda1)
   +-- home                             +-- home
   |   +-- ravi                         |   +-- ravi
   +-- mnt                              +-- mnt
   |   +-- usb   (empty)                |   +-- usb  <== mount point
   +-- etc                              |       +-- dcim
                                        |       |   +-- photo.jpg
   separate fs on /dev/sdb1:            |       +-- notes.txt
   +-- dcim                             +-- etc
   +-- notes.txt
                                        (the tree of /dev/sdb1 now hangs
                                         under /mnt/usb)
```

### Diagram (what the mount table holds)
```
  mount table (in memory)
  +-------------+-------------+--------+-------------+------------+
  | device      | mount point |  type  | flags       | superblock |
  +-------------+-------------+--------+-------------+------------+
  | /dev/sda1   | /           | ext4   | rw          | sb1        |
  | /dev/sdb1   | /mnt/usb    | vfat   | rw, noexec  | sb2        |
  | server:/os  | /nfs/os     | nfs    | ro          | sb3        |
  +-------------+-------------+--------+-------------+------------+
```

---

## 4.2 What is a File (short part of J24 Q9c)

### Definition
A file is a named collection of related bytes stored on secondary storage, which the OS maps to
physical disk blocks. Its main attributes are name, identifier, type, location, size, protection and
timestamps.

### Points
1. The name is for the user, the identifier (inode number) is for the OS.
2. The file control block holds the location, the size, the owner and the access rights.
3. The file system is the collection of all files plus the directories that organise them.
4. A file system must be mounted before its files can be used, which is the link between this part
   and the mounting part above.

---

## 4.3 File Sharing

### Definition
File sharing is the facility that lets several users or several processes use the same file at the
same time, either on one machine (local sharing) or across the network (remote sharing), while the
protection system decides who may do what.

### Points
1. **Local sharing** needs only one name space and a protection scheme. The owner of a file sets the
   rights for the owner, the group and all others, for example `rw-r--r--`.
2. The **owner** is the user who created the file. The **group** is a set of users who work together.
   Rights are checked as owner first, then group, then others.
3. **Remote sharing** is done by a distributed file system. NFS (Network File System) is the standard
   on UNIX and Linux, CIFS or SMB is the standard on Windows. The client mounts a directory exported
   by the server, and the files look local.
4. The server exports a directory and keeps a list of clients that may mount it. The client sends
   read and write requests over the network, so every file operation becomes a message.
5. **Failure handling** is the hard part. If the server crashes, the client cannot know whether the
   last write reached the disk. NFS reports the server as not responding and the user retries.
6. **Consistency semantics** decide what a reader sees when a writer has changed the file. UNIX
   semantics: a read sees every completed write at once. Session semantics: changes are visible only
   after the file is closed, so two clients may see different data in one session. Immutable files:
   a file can be read but never changed, so sharing is trivially safe.
7. **Protection versus sharing**: sharing is allowed only through the access matrix. A user with no
   rights in the entry simply gets an error, even if the file is exported.
8. Real life analogy: a whiteboard in a meeting room. Everybody can read it (shared read), only the
   person holding the marker should write (write right), and the room rule book says who may hold the
   marker (protection).

### Diagram (remote file sharing with NFS)
```
  client machine                          server machine
  +------------------+                  +--------------------+
  | process          |                  | NFS server         |
  |   open("/nfs/a") |   RPC request    |  export list:      |
  |        |         | ---------------> |   /os  to client1  |
  |  NFS client      |                  |        |           |
  |  (VFS layer)     | <--------------- |  local file system |
  +------------------+   data reply     +--------------------+
          |                                       |
     mount table entry                    disk with the real file
     server:/os -> /nfs
```

*In short:* Mounting attaches a file system at a mount point so that one name space covers many
devices, and sharing lets many users use one file under the control of the protection bits.

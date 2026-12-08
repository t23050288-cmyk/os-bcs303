# 03. Inter Process Communication (IPC)

Covers syllabus group 2.4: "What is IPC, discuss message passing and shared memory", "direct and indirect communication", "differentiate shared memory and message passing", "advantages and disadvantages of synchronous and asynchronous communication".

---

## 2.4.1 Inter Process Communication: Overview

### Definition
Inter process communication (IPC) is the set of mechanisms provided by the operating system that allows processes to exchange data and to synchronize their actions with each other.

### Points
1. Processes running at the same time may be **independent** or **cooperating**. An independent process cannot affect or be affected by other processes. A cooperating process can affect or be affected by others.
2. Cooperating processes are needed for **information sharing**, **computation speedup** (split a task into sub tasks), **modularity** (system built as separate processes) and **convenience**.
3. Cooperating processes need a way to pass data. IPC provides exactly this: a mechanism to send and receive data, plus a way to know when the other side is ready.
4. There are two fundamental models of IPC: **shared memory** and **message passing**.
5. In shared memory, a region of memory is created and mapped into the address space of both processes. The processes then read and write that memory directly, like a common whiteboard.
6. In message passing, the processes exchange messages through the kernel using `send()` and `receive()` operations. The kernel copies data between the processes.
7. Shared memory is faster after setup because there are no system calls for every exchange, but the programmer must handle synchronization (with semaphores or mutexes) to avoid race conditions.
8. Message passing is slower because every message needs a system call and a copy through the kernel, but it is easier to use and it works between processes on different computers (distributed systems).
9. IPC also includes **synchronization** (blocking or non blocking send and receive), **buffering** (how many messages can be in transit), and naming (direct or indirect).
10. Real life analogy: two friends doing a project. Shared memory is a common notebook both can write in (fast, but they must not write at the same time). Message passing is sending WhatsApp messages (safe and works from anywhere, but slower).

### Diagram (two models of IPC)
```
  (a) SHARED MEMORY                     (b) MESSAGE PASSING
  ┌──────────┐  ┌──────────┐            ┌──────────┐   ┌──────────┐
  │ process A│  │ process B│            │ process A│   │ process B│
  └────┬─────┘  └────┬─────┘            └────┬─────┘   └────┬─────┘
       │             │                       │  send()      │ receive()
       v             v                       v              v
  ┌─────────────────────────┐          ┌──────────────────────────┐
  │   shared memory region  │          │   kernel (message queue) │
  │  (no kernel involvement │          │  copies every message    │
  │   after it is set up)   │          │  through the kernel      │
  └─────────────────────────┘          └──────────────────────────┘
```

*In short:* IPC lets cooperating processes exchange data and synchronize, using either shared memory or message passing.

---

## 2.4.2 Shared Memory and Message Passing (the two models)

### Definition
Shared memory IPC gives two or more processes a common region of memory that they can read and write directly. Message passing IPC lets processes exchange data by sending messages to each other through the kernel.

### Points (shared memory)
1. The OS creates a shared memory segment with a system call such as `shmget()` and attaches it to each process with `shmat()` (POSIX uses `mmap()` or `shm_open()`).
2. After the segment is attached, all reads and writes are ordinary memory operations. There are **no system calls** during the data exchange, so it is the fastest IPC method for large amounts of data.
3. The kernel is involved only at setup and at removal, so CPU overhead is small.
4. The processes must synchronize themselves, using semaphores, mutexes or spin locks, otherwise a race condition can corrupt the shared data.
5. Shared memory works only between processes on the **same machine**, because it is physical memory.
6. It is best when large data must be shared very often, for example a database buffer pool, a video frame buffer, or a producer consumer buffer.

### Points (message passing)
1. Processes communicate by two primitives: `send(message)` and `receive(message)`. The message can be fixed size (simpler for the OS) or variable size (simpler for the programmer).
2. The kernel provides a message queue (or a mailbox). The sender copies the message into the kernel, and the receiver copies it out, so there are **two copies** for every message, which costs time.
3. No synchronization of the data itself is needed, because the kernel serializes the messages. Ordering is preserved inside one queue.
4. Message passing works between processes on **different computers** over a network, so it is the base of distributed systems, client server systems and microkernels.
5. The number of messages in transit at one time is decided by the **buffer capacity**: zero capacity (rendezvous), bounded capacity, or unbounded capacity.
6. It is best for small amounts of data, for control information, and when the processes are not on the same machine.

### Diagram (message passing with a mailbox)
```
  sender                              receiver
  ┌──────────┐                        ┌──────────┐
  │ process A│                        │ process B│
  └────┬─────┘                        └────┬─────┘
       │ send(m1)                          ^ receive(m1)
       v                                   │
  ┌────────────────────────────────────────────┐
  │        kernel mailbox / message queue      │
  │   [ m1 ][ m2 ][ m3 ]  -> FIFO order        │
  └────────────────────────────────────────────┘
```

### Comparison table (shared memory vs message passing)
| Point | Shared memory | Message passing |
|---|---|---|
| Basic idea | Common memory region used by both processes | Messages sent and received through the kernel |
| Speed | Fast, no system call for each exchange | Slower, two copies and system calls |
| Kernel involvement | Only at setup and detach | On every send and receive |
| Synchronization | Programmer must do it (semaphores, mutexes) | Kernel handles the message order |
| Amount of data | Good for large data | Good for small data |
| Machines | Same machine only | Same or different machines (network) |
| Ease of use | Harder, race conditions possible | Easier, clean send and receive interface |
| Example | Producer consumer buffer, shared DB cache | Client server request, microkernel, sockets |

*In short:* Shared memory is fast but needs manual synchronization, message passing is slower but simpler and works across machines.

---

## 2.4.3 Direct and Indirect Communication

### Definition
In **direct communication** the sender names the receiver (and usually the receiver names the sender). In **indirect communication** the messages are sent to and received from an intermediate object called a mailbox or port, and the processes do not name each other.

### Points (direct)
1. Primitives: `send(P, message)` and `receive(Q, message)`, where P and Q are process identifiers.
2. A link is established **automatically** between every pair of processes that want to communicate. There is exactly **one link per pair** and it is associated with exactly two processes.
3. **Symmetric addressing**: both the sender and the receiver name each other, as in `send(P, m)` and `receive(Q, m)`.
4. **Asymmetric addressing**: only the sender names the receiver, as in `send(P, m)` and `receive(id, m)`, where `id` is filled with the sender identity by the kernel. The receiver accepts a message from any sender.
5. Advantage: simple and fast, no mailbox needs to be created or managed.
6. Disadvantage: the processes must know each other identifiers in advance, and changing a process identifier means changing the code. It is not flexible for a server with many clients.

### Points (indirect)
1. Primitives: `send(A, message)` and `receive(A, message)`, where A is a mailbox (also called a port).
2. A link is established only if the two processes **share a mailbox**. One link can be shared by many processes.
3. The link can be **one to one** (two processes share one mailbox), **one to many** (one sender, many receivers), **many to one** (many senders, one receiver), or **many to many** (a mailbox shared by many senders and many receivers).
4. Advantage: flexible. A server can use one mailbox and serve many clients, and processes do not need to know each other.
5. Disadvantage: the mailbox must be created and destroyed, and the ownership of the mailbox must be decided (whose process owns it, and what happens to messages when the owner dies).
6. A mailbox can hold messages in a queue, so sender and receiver do not need to be active at the same time (this is called decoupling).

### Diagram (direct vs indirect)
```
  DIRECT                                INDIRECT
  ┌────┐  send(P,m)   ┌────┐            ┌────┐   send(A,m)   ┌─────┐   receive(A,m)  ┌────┐
  │ Q  │─────────────>│ P  │            │ Q  │─────────────>│  A  │───────────────>│ P  │
  └────┘  names P     └────┘            └────┘              │mail │                └────┘
                                                            │ box │
  one link per pair                                         └─────┘
  processes must know each other                    many processes may share mailbox A
```

### Comparison table (direct vs indirect communication)
| Point | Direct communication | Indirect communication |
|---|---|---|
| Naming | Process identifiers | Mailbox or port identifier |
| Link established | Automatically for each pair | Only if both share a mailbox |
| Number of links | One link per pair of processes | A mailbox may be shared by many processes |
| Knowledge needed | Each process must know the other | Only the mailbox name is needed |
| Flexibility | Low | High |
| Setup cost | None | Mailbox creation and ownership |
| Typical use | Two cooperating processes | Client server, many clients one server |

*In short:* Direct communication names the process, indirect communication names a mailbox that many processes can share.

---

## 2.4.4 Synchronous and Asynchronous (Blocking and Non Blocking) Communication

### Definition
A **blocking** (synchronous) send or receive makes the calling process wait until the message is delivered or received. A **non blocking** (asynchronous) send or receive returns control immediately and the process continues its work.

### Points
1. **Blocking send**: the sender waits until the message is copied into the mailbox or received by the receiver.
2. **Blocking receive**: the receiver waits until a message is available.
3. **Non blocking send**: the sender hands over the message and continues at once. This is also called asynchronous send.
4. **Non blocking receive**: the receiver gets either a valid message or a null value, and continues immediately.
5. **Rendezvous**: when both send and receive are blocking, the sender and receiver meet at the same point in time. This gives the strongest guarantee of delivery but the least concurrency.
6. When both are non blocking, the processes run fully independently but the program must poll for messages and handle the case of no message.
7. Most real systems use blocking receive with non blocking send, because the receiver usually has nothing else to do, while the sender may have more work.
8. Real life analogy: blocking send is like a registered post where you wait at the counter for the receipt; non blocking send is like dropping a letter in the post box and walking away.

### Advantages and disadvantages table (synchronous vs asynchronous)
| Point | Synchronous (blocking) | Asynchronous (non blocking) |
|---|---|---|
| Sender behaviour | Waits until the message is accepted | Continues immediately |
| Receiver behaviour | Waits until a message arrives | Gets a message or null at once |
| Advantage | Simple to reason about, no lost messages, natural flow control | High concurrency, no waiting, good for real time and GUI programs |
| Advantage | Sender automatically slows down when the receiver is slow (back pressure) | One slow process does not stop the others |
| Disadvantage | Low concurrency, one slow process can block the system | Program must poll, buffer and handle overrun |
| Disadvantage | Deadlock is possible if both sides wait for each other | Harder to debug, messages may be dropped or reordered |
| Buffering needed | None or small | Large buffers needed |
| Typical use | Producer consumer with bounded buffer, RPC | Event notification, GUI, network servers, sensor data |

*In short:* Blocking communication is simple and safe but slow, non blocking communication is fast and concurrent but needs polling and buffering.

---

## 2.4.5 Buffering and Other IPC Details

### Points
1. **Zero capacity**: the queue has no buffer, so the sender must block until the receiver receives the message. This is the rendezvous or synchronous case.
2. **Bounded capacity**: the queue holds at most n messages. The sender blocks only when the queue is full, and the receiver blocks only when the queue is empty.
3. **Unbounded capacity**: the queue can grow without limit, so the sender never blocks and the receiver blocks only when the queue is empty.
4. **Pipes** are an early form of IPC on UNIX. An ordinary (anonymous) pipe is unidirectional and can be used only between related processes (parent and child). A named pipe (FIFO) has a name in the file system and can be used by unrelated processes.
5. **Sockets** are the IPC method used across a network. A socket is identified by an IP address and a port number.
6. **Remote procedure calls (RPC)** let a program call a procedure on another machine as if it were local. **Remote method invocation (RMI)** is the Java version for objects.
7. Shared memory in POSIX is created with `shm_open()` and mapped with `mmap()`. In System V it is `shmget()`, `shmat()`, `shmdt()` and `shmctl()`.

### Diagram (buffer capacities)
```
  zero capacity      sender ──> [ ] ──> receiver    sender must wait (rendezvous)
  bounded capacity   sender ──> [ ][ ][ ] ──> recv  sender waits only when full
  unbounded capacity sender ──> [ ][ ][ ][ ]... ──> recv  sender never waits
```

*In short:* Buffer capacity decides how much a sender may run ahead of a receiver: zero (rendezvous), bounded, or unbounded.

---

## 2.4.6 Example: Producer Consumer with Shared Memory and with Message Passing

### Points (shared memory version)
1. A shared buffer of n slots is created and mapped into both processes.
2. Two semaphores are used: `empty` (initially n) counts free slots and `full` (initially 0) counts filled slots, plus a mutex for mutual exclusion.
3. The producer waits on `empty`, inserts the item, signals `full`. The consumer waits on `full`, removes the item, signals `empty`.
4. This is the classic bounded buffer problem and shows why shared memory needs synchronization.

### Points (message passing version)
1. The producer calls `send(message)` into a mailbox and the consumer calls `receive(message)` from the same mailbox.
2. The kernel queue itself acts as the buffer, so no semaphores are needed for the data. If the mailbox is bounded and full, the producer blocks automatically.
3. The same program can be split across two machines by changing only the mailbox address to a socket address.

*In short:* Shared memory needs semaphores around the buffer, message passing gets the buffer and the ordering from the kernel.

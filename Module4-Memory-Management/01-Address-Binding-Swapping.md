# 1. Memory Management Background: Address Binding and Swapping

Covers: "With the help of a neat diagram, explain the various steps of address binding" (MODEL Q7b),
memory management background, logical and physical addresses, the MMU, and swapping.

---

## 1.1 Memory Management Background

### Definition
Memory management is the part of the OS that keeps track of every byte of main memory, decides
which process gets which part of memory, and converts the address used by a program into the real
address in RAM.

### Points
1. Main memory is a large array of bytes, each with its own address. It is the only storage the CPU
   can read and write directly.
2. A program must be brought from disk into memory and placed inside a process before it can run.
3. The CPU fetches the instruction from memory using the program counter (PC), then fetches the
   operands, then stores the result back to memory. So the CPU needs memory access at every step.
4. The OS must share memory among many processes, so it needs to know which parts of memory are
   free and which are used.
5. The OS also must protect one process's memory from another process (base and limit registers do
   this).
6. The user program never sees real physical addresses. It only sees its own logical addresses, so
   the programmer is free from worrying where the program is actually loaded.
7. Real life analogy: a hotel manager (OS) decides which room (memory) each guest (process) gets,
   and the guest only knows the room number printed on the key, not the building plan.

### Diagram (memory as seen by the CPU and the OS)
```
     CPU                         Memory
 +---------+                +---------------+
 |   PC    |  address --->  |  instructions |
 | registers|               |  and data     |
 +---------+                +---------------+
      ^                            ^
      |                            |
      +------ OS decides where ----+
              each process lives
```

---

## 1.2 Address Binding

### Definition
Address binding is the job of converting the addresses used in a program (symbolic addresses) into
the actual addresses of memory where the program is placed.

### Points
1. A program on disk is a binary file. The addresses inside it are not fixed real memory addresses.
2. In the source program, addresses appear as symbols (variable names, function names, labels).
3. The compiler binds these symbols to relocatable addresses, for example "14 bytes from the start
   of this module".
4. The linker or loader binds these relocatable addresses to absolute addresses, for example
   74014.
5. Each binding is a mapping from one address space to another. The mapping can be done at three
   different times, and the time decides how much freedom the OS has.
6. The three times are: compile time, load time and execution time. Only execution time binding
   allows a process to be moved in memory after it has started.

### Diagram (the three steps of address binding)
```
  Source code            Compiler            Relocatable code
  int x;        --------------------->      (offset from module start)
  main() {}                                  "14 bytes from start"

        |
        |  Linker / Loader  (bind relocatable to absolute)
        v
  Absolute address in memory      e.g. 74014
        |
        |  (if execution time binding, MMU changes it at run time)
        v
  Physical address used by the CPU
```

### The three binding times

| Binding time | When it happens | What the compiler does | Can the process move at run time? |
|---|---|---|---|
| Compile time | While compiling | Knows the exact address where the process will live, generates absolute code | No. If the start address changes, the code must be recompiled |
| Load time | While loading into memory | Compiler makes relocatable code, loader fixes the final addresses | No, but it can be loaded anywhere at load time |
| Execution time | While the process is running | Compiler makes code that uses relative addresses, MMU adds the base at run time | Yes, the process can be moved while running (needed for swapping and paging) |

### Explanation of each step
1. **Compile time binding.** The compiler already knows that the process will be loaded starting at
   address, say, 1000. It then produces absolute code with real addresses. MS-DOS .COM programs
   worked like this. If later the OS wants to load the program at 2000, the program will not run,
   it must be recompiled.
2. **Load time binding.** The compiler produces relocatable code, which means addresses are counted
   from the start of the program. When the loader loads the program, it adds the starting address
   to every address once. After loading, the addresses are fixed for the whole run. The process
   cannot be moved after this.
3. **Execution time binding.** The compiler produces code with relative addresses, and the hardware
   adds a base value to every address at the moment the address is used. The base register is
   loaded by the OS. If the process is moved, the OS only changes the base register, the program
   is not touched. This is the most flexible method and modern systems use it.

### Diagram (execution time binding with a relocation register)
```
  logical address (from CPU)
         |
         v
   +-----------+      +---------------------+
   |  limit    |      | relocation register |  <- set by the OS
   | register  |      |      (base)         |
   +-----------+      +---------------------+
         |                     |
         |   compare           | add
         v                     v
   [is address < limit?] --> physical address ---> Memory
        no -> trap (error)                        (RAM)
```

### Comparison of logical and physical address

| Point | Logical address | Physical address |
|---|---|---|
| Meaning | Address generated by the CPU | Address seen by the memory unit |
| Also called | Virtual address | Real address |
| Who sees it | The user program | The memory hardware |
| Range | Logical address space | Physical address space |
| Conversion | Done by MMU | Result of the conversion |

1. The set of all logical addresses used by a program is its logical address space.
2. The set of all physical addresses that correspond to those logical addresses is the physical
   address space.
3. The hardware device that converts logical to physical at run time is the Memory Management Unit
   (MMU). One simple MMU is the relocation register: physical address = logical address + value in
   the relocation register.
4. The user program never deals with physical addresses. It works only with logical addresses.

### Diagram (MMU with relocation register)
```
  CPU --- logical address 346 ---> [ + relocation register 14000 ] ---> 14346 ---> Memory
```

*In short:* Address binding fixes program addresses to memory addresses at compile time, load time
or execution time, and only execution time binding lets the OS move a process while it runs.

---

## 1.3 Swapping

### Definition
Swapping is the technique of copying a whole process from main memory to the backing store (disk)
and later copying it back, so that the memory freed can be given to another process.

### Points
1. Swapping is needed when memory is full and a process must be removed to make room for another
   process.
2. The area on disk used to hold swapped out processes is called the backing store. It must be
   large enough to hold copies of all memory images and must allow direct access to these images.
3. The time taken by swapping is mostly the transfer time, which is proportional to the amount of
   memory swapped. Transfer time = amount of data divided by the transfer rate.
4. Example: if a process image is 100 MB and the disk transfer rate is 50 MB per second, then one
   swap out takes about 2 seconds. This is very slow compared with CPU speeds, so swapping must be
   used carefully.
5. A process that is swapped out cannot run until it is swapped back in. The OS keeps the process
   in the suspended state and keeps its PCB in memory, only the memory image goes to disk.
6. To get a reasonable performance, the OS should swap only when there are no free frames, and it
   should swap processes that are blocked (waiting for I/O) rather than ready processes.
7. Modern general purpose systems do not swap whole processes. They use paging, where only pages
   (small fixed size blocks) are moved between memory and disk. This is much faster and more
   flexible.
8. Mobile systems like Android and iOS do not support swapping at all. They use flash memory, which
   has limited write cycles and slow write speed, so swapping would wear out the device and slow it
   down. Instead they ask applications to free memory or they kill background applications.
9. Swapping also needs execution time address binding, because the process may come back to a
   different place in memory.

### Diagram (swapping between memory and backing store)
```
   Main memory                     Backing store (disk)
 +--------------+                +----------------------+
 |  OS          |                |  swap area           |
 +--------------+                | +------------------+ |
 | process P1   |                | | image of P2      | |
 +--------------+  ---swap out--> | +------------------+ |
 | free (of P2) |                | | image of P3      | |
 +--------------+  <--swap in---  | +------------------+ |
 | process P3   |                |                      |
 +--------------+                +----------------------+
```

### Sequence of a swap out and swap in
```
1. OS finds that memory is full.
2. OS picks a victim process (usually one that is waiting for I/O).
3. OS copies the whole memory image of the victim to the backing store.
4. OS marks that memory as free.
5. OS loads the new process into the freed memory.
6. Later, when the victim must run, the OS copies it back from the backing store.
```

### Advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| Frees memory for other processes | Very slow, transfer time is in milliseconds while CPU works in nanoseconds |
| Allows more processes than memory can hold | Needs a large backing store |
| Simple idea, easy to understand | Wastes disk bandwidth, whole process is moved even if only a small part is needed |
| Helps in multiprogramming with small memory | Not suitable for flash based mobile devices |

*In short:* Swapping copies a whole process to disk and back to free memory, but it is slow, so
modern systems swap pages instead of whole processes.

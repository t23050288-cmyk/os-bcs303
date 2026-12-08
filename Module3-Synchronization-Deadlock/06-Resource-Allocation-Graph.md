# 6. Resource Allocation Graph (RAG)

Covers: "What is a resource allocation graph? Consider an example to explain how
it is very useful in describing a deadly embrace", "Explain with neat diagram
resource-allocation graph for deadlock avoidance", "Describe a resource
allocation graph with an example".

---

## 6.1 Definition and notation

### Definition
A **resource allocation graph** is a directed graph that shows the current
allocation of resources to processes and the requests of processes, using
**process nodes (circles)**, **resource nodes (rectangles with one dot per
instance)**, **assignment edges** and **request edges**, and it is used to detect
and describe deadlocks.

### Points
1. The graph has a set of vertices V and a set of edges E.
2. Vertices are of two types: **process** Pi, drawn as a circle, and **resource**
   Rj, drawn as a rectangle with one dot for each instance of the resource.
3. A **request edge** Pi -> Rj means process Pi has requested one instance of
   resource Rj and is waiting for it.
4. An **assignment edge** Rj -> Pi means one instance of Rj has been allocated to
   process Pi.
5. The number of dots inside a resource rectangle is the number of instances. A
   rectangle with 3 dots means 3 printers.
6. A process can have many request edges (it may wait for more than one resource)
   but a request edge is drawn only once per resource.
7. The graph shows the state of the system at one moment. It changes as processes
   request and release resources.
8. The graph is small and easy to draw, which is why it is used in exams and in
   deadlock detection for single instance resources.

### Diagram (basic notation)
```
   Process Pi              Resource Rj (2 instances)
     ( Pi )  ──────────>  ┌─────┐        request edge  Pi -> Rj
                           │ . . │
                           └─────┘

     ( Pi )  <──────────  ┌─────┐        assignment edge Rj -> Pi
                           │ .   │
                           └─────┘
```

---

## 6.2 Example: a graph with no cycle and no deadlock

### Definition
If the resource allocation graph has **no cycle**, then no process in the system
is deadlocked, whatever the number of instances.

### Points
1. Take three processes P1, P2, P3 and three resources R1 (1 instance), R2
   (2 instances), R3 (1 instance).
2. Edges: P1 -> R1, R1 -> P2, P2 -> R3, R3 -> P3, R2 -> P1, R2 -> P3.
3. P2 holds R1 and asks for R3. P3 holds R3. P1 holds one instance of R2.
4. There is no cycle in this graph, so no deadlock. P3 will finish, release R3,
   then P2 gets R3, finishes, releases R1, then P1 gets R1 and finishes.
5. A safe sequence exists: P3, P2, P1.

### Diagram
```
        ┌─────┐
        │ . . │ R2
        └──┬──┘
      ┌────┴─────┐
      v          v
   ( P1 )      ( P3 ) ───────> ┌─────┐
      │                        │  .  │ R3
      │ request                └──┬──┘
      v                           │
   ┌─────┐                        v
   │  .  │ R1                  ( P2 )
   └──┬──┘                        ^
      │                           │
      └───────────────────────────┘
             R1 -> P2,  P2 -> R3

   No cycle, so no deadlock.
```

---

## 6.3 Example: a graph with a cycle and a deadlock

### Definition
If the graph has a **cycle** and every resource in the cycle has only one
instance, then the processes in the cycle are deadlocked.

### Points
1. Take P1, P2, P3 and resources R1, R2, R3, each with a single instance.
2. Edges: P1 -> R1, R1 -> P2, P2 -> R2, R2 -> P3, P3 -> R3, R3 -> P1.
3. Follow the arrows: P1 waits for R1 which P2 holds, P2 waits for R2 which P3
   holds, P3 waits for R3 which P1 holds. This is a closed circle.
4. Every resource has one instance, so the cycle means deadlock. This picture of
   a circle of waits is exactly what is meant by a **deadly embrace**.
5. P1, P2 and P3 are all blocked and none of them can ever be woken, so the OS
   must break the cycle by killing a process or taking a resource away.

### Diagram (deadly embrace)
```
              ┌─────┐                ┌─────┐
      ┌──────>│  .  │ R1    R2       │  .  │<──────┐
      │       └──┬──┘      ┌─────┐   └──┬──┘       │
      │          │         │  .  │      │          │
      │          v         └──┬──┘      v          │
   ( P1 ) <───────────────────┼────── ( P2 )       │
      ^                       │          │          │
      │                       │          │          │
      │       ┌─────┐         │          │          │
      └───────┤  .  │ R3      │          │          │
              └──┬──┘         │          │          │
                 │            │          │          │
                 └──────> ( P3 ) <───────┴──────────┘

   P1 -> R1 -> P2 -> R2 -> P3 -> R3 -> P1     cycle  =>  DEADLOCK
```

---

## 6.4 Cycle with multiple instances (cycle but no deadlock)

### Definition
If a cycle exists but some resource in the cycle has more than one instance, the
cycle is **necessary but not sufficient** for deadlock, so the graph must be
reduced to decide.

### Points
1. Take P1, P2, P3 and resources R1 (2 instances), R2 (1 instance), R3 (1
   instance).
2. Edges: P1 -> R1, R2 -> P1, R1 -> P2, P2 -> R2, P2 -> R3, R3 -> P3, P3 -> R3
   (waiting for a second instance of R3, which is free).
3. There is a cycle P1 -> R1 -> P2 -> R3 -> P3 ... but R1 has a free instance and
   R3 has a free instance.
4. P3 can get the free instance of R3, finish and release its resources. Then P2
   can finish, then P1. So there is no deadlock even though there is a cycle.
5. Rule to remember: cycle + one instance each = deadlock. Cycle + multiple
   instances = maybe deadlock, must reduce the graph.

### Diagram
```
      ┌─────┐
      │ . . │ R1   (2 instances, one free)
      └──┬──┘
    ┌────┴────┐
    v         v
 ( P1 )    ( P2 ) ─────> ┌─────┐
    ^                    │  .  │ R3  (1 instance, 1 free? no, held by P3)
    │                    └──┬──┘
    │                       │
 ┌──┴──┐                    v
 │  .  │ R2              ( P3 ) ──> R3 (asks for the free one)
 └─────┘
   cycle exists, but a free instance of R1 lets P1/P2 finish  =>  no deadlock
```

---

## 6.5 Graph reduction (how to test a RAG)

### Definition
**Graph reduction** means repeatedly removing the edges of a process that can
finish (a process whose requests can all be met), until no more reduction is
possible. If all edges are removed the graph is completely reducible and there is
no deadlock.

### Points
1. A process is **reducible** (can finish) if all the resources it requests can be
   given to it from the currently free instances.
2. When the process finishes, delete all its request edges and assignment edges,
   and add its held instances back to the free pool.
3. Repeat for other processes. If all edges disappear, the graph is fully
   reducible and no process is deadlocked.
4. If some edges remain and no process can be reduced, the processes left with
   edges are deadlocked.
5. This reduction is the graph version of the detection algorithm with Work and
   Finish.
6. For single instance graphs, reduction gives the same answer as looking for a
   cycle.

### Diagram (reduction in steps)
```
   Step 0:  P1 -> R1 -> P2 -> R2 -> P1     (cycle)
   Step 1:  P2 can get R2? no.  P1 can get R1? no.  nothing reducible
   Step 2:  edges remain  =>  DEADLOCK

   Step 0:  P1 -> R1 -> P2,  R2 free
   Step 1:  P2 can finish (R1 given), remove R1 -> P2, P2 -> R1
   Step 2:  P1 can finish, remove P1 -> R1
   Step 3:  no edges  =>  NO DEADLOCK
```

---

## 6.6 Wait for graph

### Definition
A **wait for graph** is a resource allocation graph with the resource nodes
removed, where an edge Pi -> Pj means process Pi is waiting for a resource that
process Pj holds.

### Points
1. It is used when every resource type has only one instance.
2. Draw one node per process. Draw Pi -> Pj if Pi waits for something Pj holds.
3. A cycle in the wait for graph means deadlock. No cycle means no deadlock.
4. It is smaller than the full RAG, so detection is faster. A wait for graph on n
   processes needs about n squared checks in the worst case.
5. It is used by real systems for lock tables (for example database row locks).
6. Example: P1 waits for a file held by P2, P2 waits for a printer held by P3, P3
   waits for a tape held by P1 gives the cycle P1 -> P2 -> P3 -> P1, so deadlock.

### Diagram
```
   Full RAG                          Wait for graph
   P1 -> R1 -> P2                    P1 ──> P2
   P2 -> R2 -> P3                    P2 ──> P3
   P3 -> R3 -> P1                    P3 ──> P1
                                     (cycle => deadlock)
```

---

## 6.7 RAG for deadlock avoidance (claim edges)

### Definition
For deadlock **avoidance** with single instance resources, the graph also contains
**claim edges** (drawn as dashed lines) Pi - - > Rj, which say that Pi may request
Rj in the future.

### Points
1. A claim edge is added when the process starts, for every resource it may ever
   need. It becomes a request edge when the process actually asks, and an
   assignment edge when the resource is given.
2. Before granting a request, the OS pretends to convert the request edge into an
   assignment edge and checks whether this creates a **cycle** in the graph.
3. If no cycle is created, the request is granted. If a cycle is created, the
   process must wait, because granting it would make the state unsafe.
4. When a resource is released, the assignment edge becomes a claim edge again.
5. This works only when every resource has a single instance. For multiple
   instances, Banker's algorithm is used instead.
6. Example: P1 holds R1 and requests R2. P2 holds R2 and may request R1 (claim
   edge). Granting R2 to P1 would close the cycle P1 -> R2 -> P2 -> R1 -> P1, so
   P1 must wait.

### Diagram (claim edge prevents the cycle)
```
   Before request:                    If granted: cycle  => wait
   ( P1 ) ──> [ R1 ]                  ( P1 ) ──> [ R1 ]
     - - - - -> [ R2 ]  (claim)         ────────> [ R2 ]
   ( P2 ) ──> [ R2 ]                  ( P2 ) ──> [ R2 ]
     - - - - -> [ R1 ]  (claim)         - - - -> [ R1 ]

   dashed = claim edge, solid = assignment edge
```

---

*In short:* The resource allocation graph has process circles, resource rectangles
with dots for instances, request edges and assignment edges; a cycle means deadlock
only when every resource in it has a single instance.

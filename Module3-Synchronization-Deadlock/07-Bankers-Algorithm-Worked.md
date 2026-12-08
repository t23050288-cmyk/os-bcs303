# 7. Banker's Algorithm: Theory and All Four Worked Tables

Covers: all the Banker's algorithm numericals in Module 3 (3.6b), that is MODEL Q5c,
J25 Q6b, D25 Q6c (table T1), D23A Q6b (table T2), J24 Q6b (table T3), D24 Q6b,
J25M Q6c, D25 Q5b, J24S Q5c (table T4).

All numbers in this file are copied from `os_work/os_calc_out.md` (tables T1 to T4).

---

## 7.1 Banker's algorithm: data structures and idea

### Definition
**Banker's algorithm** is a deadlock **avoidance** algorithm that, before granting
any request, pretends to grant it and then runs a **safety algorithm** to check
whether the system is still in a safe state; if it is not, the request is refused
and the process waits.

### Points
1. The algorithm is named after a bank. A bank never lends cash if that would
   leave it unable to satisfy the maximum possible withdrawals of all its
   customers. Here cash = resource instances and customers = processes.
2. For n processes and m resource types, it keeps four matrices:
   `Available[m]` (free instances now), `Max[n][m]` (maximum claim of each
   process), `Allocation[n][m]` (what each process holds now) and
   `Need[n][m]` (what each process may still ask for).
3. **Need = Max minus Allocation.** This one formula gives the first part of every
   exam question.
4. A state is **safe** if there is at least one **safe sequence** in which every
   process can finish using the current free resources plus the resources released
   by the processes before it.
5. The safety algorithm uses two vectors: `Work` (copy of Available) and
   `Finish[n]` (all false). It repeatedly finds a process whose Need <= Work, adds
   its Allocation to Work and sets Finish true.
6. If all Finish become true, the state is safe and the order in which the
   processes were picked is the safe sequence. If some process is left, the state
   is unsafe.
7. The **resource request algorithm** has three steps: (1) if Request_i > Need_i
   then error (the process exceeded its maximum claim), (2) if Request_i >
   Available then the process must wait, (3) pretend to allocate and run the
   safety check; grant only if the result is safe, otherwise roll back and wait.
8. Different safe sequences can exist for the same table. So in the exam always
   write "one safe sequence is" and show the one you found.

### Diagram (the three checks before granting a request)
```
        Request_i arrives
               |
   (1) Request_i <= Need_i ?  ── no ──> ERROR: exceeds maximum claim
               | yes
   (2) Request_i <= Available ? ── no ──> WAIT: not enough free instances
               | yes
   (3) pretend:  Available = Available - Request
                Allocation_i = Allocation_i + Request
                Need_i = Need_i - Request
                run SAFETY algorithm
               |
        safe ? ── yes ──> GRANT
          |
          no  ──> ROLL BACK and let the process WAIT
```

---

## 7.2 TABLE T1 (MODEL Q5c, J25 Q6b, D25 Q6c)

### Given
5 processes, 4 resource types (A, B, C, D).

| Process | Allocation | Max |
|---|---|---|
| P0 | 0 0 1 2 | 0 0 1 2 |
| P1 | 1 0 0 0 | 1 7 5 0 |
| P2 | 1 3 5 4 | 2 3 5 6 |
| P3 | 0 6 3 2 | 0 6 5 2 |
| P4 | 0 0 1 4 | 0 6 5 6 |

Available = (1, 5, 2, 0)

### Step 1: Need matrix (Need = Max minus Allocation)

| Process | Need |
|---|---|
| P0 | 0 0 0 0 |
| P1 | 0 7 5 0 |
| P2 | 1 0 0 2 |
| P3 | 0 0 2 0 |
| P4 | 0 6 4 2 |

Working shown for one row: P2 Need = (2,3,5,6) minus (1,3,5,4) = (1,0,0,2).

### Step 2: Safety check (Work = Available = 1 5 2 0)

| Step | Process picked | Need | Work before | Work after (Work + Allocation) |
|---|---|---|---|---|
| 1 | P0 | 0 0 0 0 | 1 5 2 0 | 1 5 3 2 |
| 2 | P2 | 1 0 0 2 | 1 5 3 2 | 2 8 8 6 |
| 3 | P3 | 0 0 2 0 | 2 8 8 6 | 2 14 11 8 |
| 4 | P4 | 0 6 4 2 | 2 14 11 8 | 2 14 12 12 |
| 5 | P1 | 0 7 5 0 | 2 14 12 12 | 3 14 12 12 |

All five processes finish, so the state is **SAFE**.

### Step 3: Request from P1 = (0, 4, 2, 0)

1. Step 1: Request (0,4,2,0) <= Need of P1 (0,7,5,0)? Yes, so the request is
   inside the maximum claim.
2. Step 2: Request (0,4,2,0) <= Available (1,5,2,0)? Yes.
3. Step 3: pretend to allocate. Available becomes (1,1,0,0) and P1 Allocation
   becomes (1,4,2,0).
4. Run the safety check on this pretended state: it is SAFE, with the sequence
   <P0, P2, P3, P4, P1>.

### Result
- Need matrix: P0 (0,0,0,0), P1 (0,7,5,0), P2 (1,0,0,2), P3 (0,0,2,0),
  P4 (0,6,4,2).
- The system is in a **safe state**.
- **One safe sequence is <P0, P2, P3, P4, P1>**.
- The request (0,4,2,0) from P1 **can be granted immediately**, because the state
  after the pretend allocation is still safe.

---

## 7.3 TABLE T2 (D23A Q6b)

### Given
5 processes, 4 resource types.

| Process | Allocation | Max |
|---|---|---|
| P0 | 2 0 0 1 | 4 2 1 2 |
| P1 | 3 1 2 1 | 5 2 5 2 |
| P2 | 2 1 0 3 | 2 3 1 6 |
| P3 | 1 3 1 2 | 1 4 2 4 |
| P4 | 1 4 3 2 | 3 6 6 5 |

Available = (3, 3, 2, 1)

### Step 1: Need matrix (Max minus Allocation)

| Process | Need |
|---|---|
| P0 | 2 2 1 1 |
| P1 | 2 1 3 1 |
| P2 | 0 2 1 3 |
| P3 | 0 1 1 2 |
| P4 | 2 2 3 3 |

### Step 2: Safety check (Work = 3 3 2 1)

| Step | Process picked | Need | Work before | Work after |
|---|---|---|---|---|
| 1 | P0 | 2 2 1 1 | 3 3 2 1 | 5 3 2 2 |
| 2 | P3 | 0 1 1 2 | 5 3 2 2 | 6 6 3 4 |
| 3 | P4 | 2 2 3 3 | 6 6 3 4 | 7 10 6 6 |
| 4 | P1 | 2 1 3 1 | 7 10 6 6 | 10 11 8 7 |
| 5 | P2 | 0 2 1 3 | 10 11 8 7 | 12 12 8 10 |

All five finish, so the state is **SAFE**.

### Step 3: Request from P2 = (0, 1, 1, 3)

1. Step 1: Request (0,1,1,3) <= Need of P2 (0,2,1,3)? Yes.
2. Step 2: Request (0,1,1,3) <= Available (3,3,2,1)? **No**, because the fourth
   component 3 is greater than the available 1.
3. So step 3 is not done. The request cannot be granted now.

### Result
- Need matrix: P0 (2,2,1,1), P1 (2,1,3,1), P2 (0,2,1,3), P3 (0,1,1,2),
  P4 (2,2,3,3).
- The system is in a **safe state**.
- **One safe sequence is <P0, P3, P4, P1, P2>**.
- P2's request (0,1,1,3) **cannot be granted immediately**, because it is more than
  the available vector (3,3,2,1). **P2 must wait** until other processes release
  resources.

---

## 7.4 TABLE T3 (J24 Q6b)

### Given
5 processes, 4 resource types.

| Process | Allocation | Max |
|---|---|---|
| P0 | 0 1 1 0 | 0 2 1 0 |
| P1 | 1 4 4 1 | 1 6 5 2 |
| P2 | 1 3 6 5 | 2 3 6 6 |
| P3 | 0 6 3 2 | 0 6 5 2 |
| P4 | 0 0 1 4 | 0 6 5 6 |

Available = (1, 3, 1, 0)

### Step 1: Need matrix (Max minus Allocation)

| Process | Need |
|---|---|
| P0 | 0 1 0 0 |
| P1 | 0 2 1 1 |
| P2 | 1 0 0 1 |
| P3 | 0 0 2 0 |
| P4 | 0 6 4 2 |

### Step 2: Safety check (Work = 1 3 1 0)

| Step | Process picked | Need | Work before | Work after |
|---|---|---|---|---|
| 1 | P0 | 0 1 0 0 | 1 3 1 0 | 1 4 2 0 |
| 2 | P3 | 0 0 2 0 | 1 4 2 0 | 1 10 5 2 |
| 3 | P4 | 0 6 4 2 | 1 10 5 2 | 1 10 6 6 |
| 4 | P1 | 0 2 1 1 | 1 10 6 6 | 2 14 10 7 |
| 5 | P2 | 1 0 0 1 | 2 14 10 7 | 3 17 16 12 |

All five finish, so the state is **SAFE**.

### Step 3: Request from P1 = (2, 1, 1, 0)

1. Step 1: Request (2,1,1,0) <= Need of P1 (0,2,1,1)? **No.** The first component
   2 is greater than the need 0, and the second component 1 is not greater but the
   first one already fails. A request must be less than or equal to the need in
   **every** component.
2. Because the request is more than the declared maximum claim, the process has
   broken its promise. This is a programming error, not a resource shortage.
3. The correct answer: **the request cannot be granted, because it exceeds the
   maximum claim of P1.** Steps 2 and 3 are not done at all.
4. Note: the request is smaller than the Available vector (1,3,1,0)? No, 2 is
   greater than 1 as well. But the first check already fails, so the answer is
   "error, exceeds maximum claim". Write this line clearly, because the examiner
   is testing whether you check Need first.

### Result
- Need matrix: P0 (0,1,0,0), P1 (0,2,1,1), P2 (1,0,0,1), P3 (0,0,2,0),
  P4 (0,6,4,2).
- The system is in a **safe state**.
- **One safe sequence is <P0, P3, P4, P1, P2>**.
- P1's request (2,1,1,0) **cannot be granted**, because it **exceeds the maximum
  claim (Need) of P1**, which is (0,2,1,1).

---

## 7.5 TABLE T4 (D24 Q6b, J25M Q6c, D25 Q5b, J24S Q5c)

### Given
5 processes, 3 resource types A, B, C. Total instances: A = 10, B = 5, C = 7.

| Process | Allocation | Max |
|---|---|---|
| P0 | 0 1 0 | 7 5 3 |
| P1 | 2 0 0 | 3 2 2 |
| P2 | 3 0 2 | 9 0 2 |
| P3 | 2 1 1 | 2 2 2 |
| P4 | 0 0 2 | 4 3 3 |

Available = (3, 3, 2)

### Step 1: Need matrix (Max minus Allocation)

| Process | Need |
|---|---|
| P0 | 7 4 3 |
| P1 | 1 2 2 |
| P2 | 6 0 0 |
| P3 | 0 1 1 |
| P4 | 4 3 1 |

Check of the totals: allocation sum is (7, 2, 5), and (7,2,5) + Available (3,3,2)
= (10, 5, 7), which matches the total instances. So the table is consistent.

### Step 2: Safety check (Work = 3 3 2)

| Step | Process picked | Need | Work before | Work after |
|---|---|---|---|---|
| 1 | P1 | 1 2 2 | 3 3 2 | 5 3 2 |
| 2 | P3 | 0 1 1 | 5 3 2 | 7 4 3 |
| 3 | P4 | 4 3 1 | 7 4 3 | 7 4 5 |
| 4 | P0 | 7 4 3 | 7 4 5 | 7 5 5 |
| 5 | P2 | 6 0 0 | 7 5 5 | 10 5 7 |

All five finish, so the state is **SAFE**.

### Step 3: Request from P1 = (1, 0, 2)

1. Step 1: Request (1,0,2) <= Need of P1 (1,2,2)? Yes.
2. Step 2: Request (1,0,2) <= Available (3,3,2)? Yes.
3. Step 3: pretend to allocate. Available becomes (2,3,0) and P1 Allocation
   becomes (3,0,2).
4. Safety check on the pretended state: it is SAFE, with the sequence
   <P1, P3, P4, P0, P2>.

### Result
- Need matrix: P0 (7,4,3), P1 (1,2,2), P2 (6,0,0), P3 (0,1,1), P4 (4,3,1).
- The system is in a **safe state**.
- **One safe sequence is <P1, P3, P4, P0, P2>**.
- P1's request (1,0,2) **can be granted immediately**, because the state after the
  pretend allocation is still safe.

---

## 7.6 Table summary (all four tables in one place)

| Table | Papers | Available | One safe sequence | Request answer |
|---|---|---|---|---|
| T1 | MODEL Q5c, J25 Q6b, D25 Q6c | 1 5 2 0 | P0, P2, P3, P4, P1 | P1 (0,4,2,0) granted |
| T2 | D23A Q6b | 3 3 2 1 | P0, P3, P4, P1, P2 | P2 (0,1,1,3) must wait |
| T3 | J24 Q6b | 1 3 1 0 | P0, P3, P4, P1, P2 | P1 (2,1,1,0) exceeds Need, error |
| T4 | D24 Q6b, J25M Q6c, D25 Q5b, J24S Q5c | 3 3 2 | P1, P3, P4, P0, P2 | P1 (1,0,2) granted |

### Safety algorithm (write this if the question asks for the algorithm)
```
Work   = copy of Available
Finish = { false, false, ..., false }        /* n entries */

while (there exists i with Finish[i] == false and Need_i <= Work) {
    Work      = Work + Allocation_i
    Finish[i] = true
}

if (Finish[i] == true for all i)
    system is SAFE, the order of picking is the safe sequence
else
    system is UNSAFE (it may deadlock)
```

### Resource request algorithm
```
if (Request_i > Need_i)      error, the process exceeded its maximum claim
else if (Request_i > Available)  the process must wait, resources not free
else {
    Available  = Available  - Request_i
    Allocation_i = Allocation_i + Request_i
    Need_i     = Need_i     - Request_i
    run the safety algorithm on this new state
    if safe    -> grant the request
    else       -> roll back the three changes and let the process wait
}
```

---

*In short:* Need = Max minus Allocation, then repeatedly run a process whose Need
is inside Work and add its Allocation to Work; if all finish the state is safe, and
a request is granted only if it is inside Need, inside Available, and the pretend
state is still safe.

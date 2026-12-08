# Operating Systems (BCS303) — VTU Important Questions

This repo has **exam-ready, structured answers** for VTU 3rd semester "Operating
Systems" (BCS303) — starting with **Module 1: Introduction to Operating
Systems**.

Source material: 9 previous-year/model BCS303 question papers (Dec 2023 → Dec
2025, + Model Paper) + the Silberschatz "Operating System Concepts" textbook
(Chapter 1) + the official vtucode.com Module 1 notes. This is a theory-heavy
module (no C programs) — explanations use plain definitions, bullet points, and
ASCII diagrams where the question asks for one.

## ⚠️ Note on source papers

Two different question papers in the source files were both labeled
"Dec.2023/Jan.2024" but contain **different questions** — they're kept as
separate files here: **Set A** and **Set B**. Two other files sent
("June/July 2025", non-makeup) were **identical duplicates** of the same paper
— only one Question-Answer file covers both.

## How every answer is structured

1. **Definition** — one or two lines, exam-safe.
2. **Points** — 5 to 10 easy bullet points explaining it.
3. **Diagram** — ASCII diagram wherever the question asks for one.
4. **Comparison table** — for "differentiate/distinguish" questions.

## Contents

### Blue Book Assignment (5 questions x 10 marks)

| File | Covers |
|---|---|
| [OS-BlueBook-Assignment.md](OS-BlueBook-Assignment.md) | Q1 OS definition, services, dual-mode; Q2 system calls + layered/microkernel/modular structures; Q3 process states, PCB, fork() trace and process tree; Q4 multithreading models + web server analysis; Q5 shared memory vs message passing with justification |

### Module 1 — Introduction to Operating Systems

| Format | Where |
|---|---|
| **Question-Answer** (each question exactly as in the source papers, answer below it) | [Module1-Question-Answers/](Module1-Question-Answers/) — 9 files, one per paper |
| **Topic-organized** (by concept, with question-mapping index) | [Module1-OS-Introduction/](Module1-OS-Introduction/) — 10 files |
| **Definitions Cheat Sheet** (every term, one-line summaries at the end) | [Module1-Definitions-CheatSheet.md](Module1-Definitions-CheatSheet.md) |

Topic files: [01-OS-Overview-and-Services.md](Module1-OS-Introduction/01-OS-Overview-and-Services.md) ·
[02-System-Calls.md](Module1-OS-Introduction/02-System-Calls.md) ·
[03-Computer-System-Organization-Architecture.md](Module1-OS-Introduction/03-Computer-System-Organization-Architecture.md) ·
[04-OS-Operations-Dual-Mode.md](Module1-OS-Introduction/04-OS-Operations-Dual-Mode.md) ·
[05-Resource-Management-Overview.md](Module1-OS-Introduction/05-Resource-Management-Overview.md) ·
[06-Protection-and-Security.md](Module1-OS-Introduction/06-Protection-and-Security.md) ·
[07-OS-Design-Implementation-Structure.md](Module1-OS-Introduction/07-OS-Design-Implementation-Structure.md) ·
[08-Virtual-Machines.md](Module1-OS-Introduction/08-Virtual-Machines.md) ·
[09-Computing-Environments-and-Distributed-Systems.md](Module1-OS-Introduction/09-Computing-Environments-and-Distributed-Systems.md) ·
[10-Question-Mapping-Index.md](Module1-OS-Introduction/10-Question-Mapping-Index.md)

## Why three formats

- **Question-Answer** files let you revise **by paper** — exact wording from the
  source papers, answer immediately below.
- **Topic-organized** files let you revise **by concept** — no duplicate answers
  across papers that ask the same thing differently.
- The **Cheat Sheet** is the fastest pre-exam skim — every term's definition in
  one place, with a one-line summary table at the end for quick recall.

More modules will be added here as they're prepared.

## All five modules

| Module | Folder | What is inside |
|---|---|---|
| 1 | [Module1-OS-Introduction/](Module1-OS-Introduction/) + [Module1-Question-Answers/](Module1-Question-Answers/) | 10 topic notes, 9 paper answer files, cheat sheet, mapping index |
| 2 | [Module2-Process-Management/](Module2-Process-Management/) + [Module2-Question-Answers/](Module2-Question-Answers/) | 7 topic notes, 9 paper files, all 12 CPU scheduling numericals |
| 3 | [Module3-Synchronization-Deadlock/](Module3-Synchronization-Deadlock/) | 7 topic notes plus Module3-Answers.md covering all 45 PYQs by topic, with 4 verified Banker's tables |
| 4 | [Module4-Memory-Management/](Module4-Memory-Management/) | 4 topic notes plus Module4-Answers.md covering all 48 PYQs by topic, with fit and page replacement numericals |
| 5 | [Module5-File-Storage-Protection/](Module5-File-Storage-Protection/) | 4 topic notes plus Module5-Answers.md covering all 49 PYQs by topic, with disk numericals and 2 C programs |

Every answer follows the same pattern: definition, numbered points, one line syntax or rule, diagram wherever the question asks for one, and a closing line. Questions are arranged by **syllabus topic**, not by paper order, and every PYQ is placed under the topic it belongs to.

All numericals were computed by code and checked: CPU scheduling averages, Banker's safe sequences, page replacement fault counts and disk head movement.


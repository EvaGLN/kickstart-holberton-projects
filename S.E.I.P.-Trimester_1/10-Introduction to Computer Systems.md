<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# Introduction to Computer Systems

## Table of Contents :

  - [0. Von Neumann Architecture: Understanding Execution](#subparagraph0)
  - [1. CPU Cycle Simulation (Introductory, Linear Program)](#subparagraph1)
  - [2. CPU Loop Simulation (Program with Conditional Jump)](#subparagraph2)
  - [3. Binary Representation](#subparagraph3)
  - [4. Hexadecimal Representation](#subparagraph4)
  - [5. ASCII Representation](#subparagraph5)
  - [6. One File, Many Meanings — Interpreting Binary Data](#subparagraph6)
  - [7. Operating System Responsibilities and Filesystem Paths](#subparagraph7)
  - [8. Programs, Processes, and Simple CPU Scheduling](#subparagraph8)
  - [9. What Happens When You Run a Program?](#subparagraph9)
## **Introduction and Context**

Before learning programming, Linux tools, or debugging techniques, it’s essential to understand how a computer actually works.
This project gives you a practical introduction to the fundamentals of computer systems:

* How data is represented (binary, hex, ASCII, bitmaps)
* How the CPU executes instructions
* How the operating system manages files and processes
* How the same bytes can have different meanings depending on context

Through a series of small, hands-on tasks, you will explore the inner workings of computer systems using precise, deterministic outputs that can be automatically checked.

This foundation will make the upcoming modules on Linux and C programming far easier and more intuitive.

---

## **Learning Objectives**

After completing this project, you will be able to:

- Explain the Von Neumann architecture.
- Identify CPU, memory, input/output, and how data flows inside a computer.
- Describe the fetch–decode–execute cycle.
- Simulate simple instruction execution and small branching programs.
- Understand programs versus processes.
- Convert between decimal, binary, and hexadecimal.
- Interpret ASCII and encode characters.
- Understand context-dependent interpretation of bytes.
- Classify OS responsibilities: processes, memory, filesystem, devices, UI.
- Resolve absolute and relative filesystem paths.
- Describe the full lifecycle of launching a program.

---

## **Resources**

* Crash Course Computer Science — “Early Computing”
  [https://www.youtube.com/watch?v=O5nskjZ_GoI](/rltoken/MuSv9jzwFo2G88KCwwzf2g)
* CPU Architecture Explained
  [https://www.youtube.com/watch?v=GtVDTp826DE](/rltoken/h5_Q9CkcQfy5asQfTke63w)
* Crash Course Computer Science — “Instructions & Programs”
  [https://www.youtube.com/watch?v=zltgXvg6r3k](/rltoken/_1-hl4bbRXinWkj9A-sxrw)
* Binary Numbers
  [https://www.tutorialspoint.com/binary-number-system](/rltoken/8Iw0O7SdRKSN3M7_kHFdMg)
* Hexadecimal Numbers
  [https://www.tutorialspoint.com/hexadecimal-number-system](/rltoken/dfPHctcRA0_IDt5iZ4rs9w)
* The Complete ASCII Table
  [https://www.asciitable.com](/rltoken/UGW9ymtONov2v5Y_WY21aQ)
* “What is ASCII?”
  [https://www.computerhope.com/jargon/a/ascii.htm](/rltoken/quHMrsTbd7GIzksYAc5B0w)
* “Bitmap Graphics Explained”
  [https://www.computerhope.com/jargon/b/bitmap.htm](/rltoken/J1ii5lAFV1y87MYpFV8IaQ)
* All about Bitmap Images
  [https://www.youtube.com/watch?v=2mWc3YqlM7c](/rltoken/6qMprKbD9VhpmJ2xziirPw)
* Crash Course Computer Science — “Operating Systems”
  [https://www.youtube.com/watch?v=26QPDBe-NB8](/rltoken/VUnF6euYuzqSTjCYoxWzCQ)
* What is an operating system?
  [https://www.ibm.com/think/topics/operating-systems](/rltoken/FHdu3q2jUjHFEltK9xRixA)
* OS Responsibilities Overview (GeeksForGeeks)
  [https://www.geeksforgeeks.org/functions-of-operating-system/](/rltoken/x_q0qbXzwTsq_wXHpES0lA)
* Linux Filesystem Structure Explained (free, text-based)
  [https://linuxhandbook.com/linux-directory-structure/](/rltoken/R42nLIBT1zn6s8BvaCA_3A)
* Absolute vs Relative Paths
  [https://www.geeksforgeeks.org/linux-unix/absolute-relative-pathnames-unix/](/rltoken/7nZQ-wgW_f4K8JDbrRgKsg)
* First-Come, First-Served (FCFS) Explained
  [https://www.geeksforgeeks.org/dsa/first-come-first-serve-cpu-scheduling-non-preemptive/](/rltoken/-frm7mt7SoMPRvqp2EcEhA)
* Crash Course — “Operating Systems: Memory & Processes”
  [https://www.youtube.com/watch?v=26QPDBe-NB8](/rltoken/VUnF6euYuzqSTjCYoxWzCQ)


## Task
### 0. Von Neumann Architecture: Understanding Execution <a name='subparagraph0'></a>

## **Introduction and Context**

Modern computers are built around a simple but powerful model known as the **Von Neumann architecture**. This model explains how programs run by defining:

* The core components of a computer system
* How data moves while a program is executing
* The primary responsibility of each component

Understanding this architecture is essential. All upcoming topics in this project—CPU execution, memory behavior, files, processes—are based on this model.

In this task, you will analyze a running system and reason about **how execution actually happens**, not just what the components are called.

## **Scenario**

A program is already running on the computer.

An external event occurs (for example, a user action), and the program reacts, producing a visible result.

Your goal is to reason about:

* Which components are involved **during execution**
* How data moves between those components
* What each component is primarily responsible for

## **Objective**

Complete two conceptual quizzes that test your understanding of the Von Neumann architecture:

1. **Reconstructing the execution data flow**
2. **Identifying component responsibilities**

To succeed, you must understand the model. Guessing or relying on superficial clues will not be sufficient.

## **What This Task Is Evaluating**

This task evaluates whether you can:

* Distinguish **memory** from **storage**
* Understand that the **CPU executes**, but does not store data permanently
* Recognize that **input and output** are about interaction, not computation
* Reason about **execution flow**, not just component definitions

## **Why This Task Matters**

A correct understanding of the Von Neumann architecture is the foundation for everything that follows in this project.

If this model is clear:

* CPU simulations will make sense
* Memory behavior will be intuitive
* Program vs process will be obvious

If it is not:

* Later topics will feel confusing and arbitrary

Take your time. Reason through the system step by step.

## **General Instructions**

* Read the scenario carefully before answering
* Base your reasoning on how a computer works **while a program is running**
* Distinguish between:
* execution vs persistence
* temporary vs permanent storage
* interaction vs computation

---

### 1. CPU Cycle Simulation (Introductory, Linear Program) <a name='subparagraph1'></a>

## Introduction and Context

In this task you will simulate the execution of a very simple program on a fictional CPU.

The purpose of this exercise is to help you understand, step by step, how a CPU:

* Fetches instructions from memory
* Updates its internal registers
* Produces a final result

You will not write any code. Instead, you will carefully follow the execution of the program and record how the CPU state changes at each step.

This task focuses on reasoning about execution, not on syntax or programming languages.

## Objective

Simulate the execution of a short, linear program (no loops, no jumps) and:

* Complete an execution trace table showing how the CPU registers change at each step
* Determine the final result produced by the program

### Fictional CPU Model

The CPU contains the following registers:

`PC` (Program Counter) Holds the address of the next instruction to execute.

`CIR` (Current Instruction Register) Holds the instruction currently being executed.

`ACC` (Accumulator) Holds the numeric value used during calculations.

Initial state:

`PC = 0` `ACC = 0`

### Instruction Set

The CPU understands the following instructions.

* `LOAD X`

Effect: `ACC` becomes `X`
After execution: `PC` **increases** by 1
* `ADD X`

Effect: `ACC` becomes `ACC + X`
After execution: PC **increases** by 1
* `PRINT`

Effect: `ACC` does not change
After execution: `PC` **increases** by 1
The value currently in `ACC` is considered the output of the program.

### Program to Simulate

The program stored in memory is:

* `Address 0`: `LOAD 4`
* `Address 1`: `ADD 3`
* `Address 2`: `ADD 2`
* `Address 3`: `PRINT`

You must simulate execution starting from the initial state and continue until after the `PRINT` instruction is executed.

## Instructions

* Execute the program step by step
* For each instruction, determine the values of the CPU registers before and after execution
* Fill in the execution trace table
* Finally, provide the result produced by the program

Be precise. An incorrect value in one step will affect all following steps.

---

### 2. CPU Loop Simulation (Program with Conditional Jump) <a name='subparagraph2'></a>

## Introduction and Context

Real programs rarely run straight from start to finish. They often repeat actions using **loops** and make decisions based on conditions.

At the CPU level, this behavior is implemented using instructions that can modify the **Program Counter (`PC`)**, allowing execution to return to earlier addresses in memory or continue forward.

In this task, you will manually simulate the execution of a simple program that includes:

* Repeated execution of instructions
* A conditional jump
* Multiple printed outputs
* A final stopping point

You will not write any code. Instead, you will simulate execution step by step and reason about how the CPU state changes over time.

## Objective

Simulate the execution of a program that contains a loop and determine:

* How the CPU registers change at each step
* How many instructions are executed
* Which values are printed
* When the program stops

## Fictional CPU Model

The CPU contains the following registers:

* **`PC` (Program Counter)**
Holds the address of the next instruction to execute.
* **`CIR` (Current Instruction Register)**
Holds the instruction currently being executed.
* **`ACC` (Accumulator)**
Holds an integer value used during execution.

### Initial State

* `PC = 0`
* `ACC = 0`

## Instruction Set

The CPU understands the following instructions.

* **`LOAD X`**

Effect: `ACC = X`
After execution: `PC = PC + 1`
* **`DEC`**

Effect: `ACC = ACC - 1`
After execution: `PC = PC + 1`
* **`JNZ A`** (Jump if Not Zero)

If `ACC != 0`, then `PC = A`
If `ACC == 0`, then `PC = PC + 1`
`ACC` does not change
* **`PRINT`**

`ACC` does not change
After execution: `PC = PC + 1`
The current value of `ACC` is sent to the output
* **`HALT`**

`ACC` does not change
Program execution stops immediately

## Program to Simulate

The program stored in memory is:

* Address `0`: `LOAD 3`
* Address `1`: `PRINT`
* Address `2`: `DEC`
* Address `3`: `JNZ 1`
* Address `4`: `HALT`

## Instructions

To complete this task:

* Start from the initial state (`PC = 0`, `ACC = 0`).
* Execute **one instruction at a time**.
* For each executed instruction, determine:
* `PC` before execution
* `PC` after execution
* `ACC` before execution
* `ACC` after execution
* Stop only after executing `HALT`.
* Record the values printed by the program **in the order they occur**.

Precision matters. An incorrect value early in the simulation will affect all following steps.

> We recommend you to use an execution table to keep track of each step.

Example:




Step
CIR
PC (before)
PC (after)
ACC (before)
ACC (after)




1
LOAD 3
0
…
…
…


2
…
…
…
…
…


…
…
…
…
…
…


…
…
…
…
…
…

---

### 3. Binary Representation <a name='subparagraph3'></a>

## Introduction and Context

Computers store and process all information (numbers, text, images) using only **bits** (`0` and `1`).

To understand how computers work internally, you must understand how numbers are represented in **binary** and how those binary values relate to **decimal numbers**.

In this task, you will practice converting between decimal and binary **manually**, without using calculators or external tools.

The goal is not speed, but understanding.

## Learning Objective

By completing this task, you should be able to:

* Understand that binary numbers are a **sum of powers of two**
* Interpret the meaning of each bit in an **8-bit value (1 byte)**
* Convert from **decimal to binary** by reasoning about bit weights
* Convert from **binary to decimal** by interpreting active bits
* Perform these conversions step by step

## General Instructions

* Do **not** use calculators or conversion tools.
* Reason about each bit and its weight.
* Each exercise is evaluated **independently**.
* An exercise is considered correct **only if all its blanks are correct**.

---

### 4. Hexadecimal Representation <a name='subparagraph4'></a>

## Introduction and Context

Although computers internally store all data using **binary** (`0` and `1`), working directly with binary values is often impractical for humans.

To make binary data easier to read and work with, computer systems frequently use **hexadecimal (base 16)** notation. Hexadecimal provides a compact and structured way to represent binary values without losing precision.

Hexadecimal is especially useful because:

* Each hexadecimal digit represents **exactly 4 bits**
* One byte (8 bits) can be represented using **two hexadecimal digits**
* Long binary values become easier to read, compare, and debug

For this reason, hexadecimal notation is commonly used in:

* Memory addresses
* Low-level debugging and machine instructions
* Binary file inspection
* Networking and communication protocols
* Color representation (for example, `#FF00AA`)

Understanding hexadecimal requires understanding how values are represented and converted between **binary**, **decimal**, and **hexadecimal**.

## Objective

In this task, you will practice converting numeric values between different bases:

* **Binary (base 2)**
* **Decimal (base 10)**
* **Hexadecimal (base 16)**

You will work through a series of exercises that require you to:

* Interpret binary values as numbers
* Group binary digits to form hexadecimal values
* Convert hexadecimal values back into decimal
* Reason about these conversions step by step, without using calculators or external tools

The goal of this task is to help you understand how the **same value** can be represented in different bases, and why hexadecimal is such a common representation in computer systems.

---

### 5. ASCII Representation <a name='subparagraph5'></a>

## Introduction and Context

Computers do not store text as letters or symbols. Instead, every character is represented internally using a **numeric code**.

One of the earliest and most widely used character encoding systems is **ASCII** (American Standard Code for Information Interchange).

In ASCII:

* Each character is assigned a **decimal value between 0 and 127**
* That value can also be represented in **binary** and **hexadecimal**
* The same numeric code represents the same character across different systems

This numeric representation allows text to be:

* Stored in files
* Transmitted over networks
* Processed by programs
* Interpreted consistently by different machines

Understanding ASCII is essential for understanding how computers handle text internally, from simple text files to network protocols and programming languages.

## Objective

In this task, you will work with **ASCII character encoding** by converting between different representations of the same information:

* **Characters** (such as letters, digits, and symbols)
* **Decimal ASCII values**
* **Binary representations**
* **Hexadecimal representations**

You will practice:

* Interpreting characters as numeric codes
* Converting numeric ASCII values into binary and hexadecimal
* Converting numeric representations back into characters
* Recognizing that text is ultimately just **numbers with meaning**

The goal is to understand how characters are encoded and why multiple numeric representations can describe the same underlying value.

## Scope of the Task

Across the exercises in this task, you will be asked to:

* Convert **characters → numeric representations**
* Convert **numeric representations → characters**
* Work with both **uppercase and lowercase letters**
* Work with digits, symbols, and non-printable spacing characters
* Reason carefully about representations without using calculators or external tools

Special attention is required when working with characters that may not be visually obvious (such as the space character), since they still have a numeric ASCII value even if they are not easily visible.

---

### 6. One File, Many Meanings — Interpreting Binary Data <a name='subparagraph6'></a>

## Introduction and Context

At the lowest level, computers do not understand text, images, or programs. They only store and process **binary data**, organized as sequences of **bytes**.

A binary file has **no inherent meaning** by itself. Its meaning depends entirely on the **context** used to interpret those bytes.

The same sequence of bytes can represent:

* Text, when interpreted using a character encoding such as ASCII
* An image, when interpreted as pixel data
* A program, when interpreted as machine instructions

In previous tasks, you have already seen how a sequence of hexadecimal bytes can represent a **text string** when interpreted using ASCII.

In this task, you will use that same idea to explore **other interpretations** of binary data, focusing on how **the meaning changes while the data stays the same**.

## Objective

In this task, you will work with a fixed sequence of bytes and interpret it using different contexts.

You will learn to:

* Understand how binary data can control **physical output**, such as an LED matrix
* Interpret bytes as **visual patterns** using binary representations
* Interpret bytes as **code**, using a simplified opcode mapping
* Recognize that data only gains meaning through agreed-upon interpretation rules

## The Binary Data

Throughout this task, you will work with the following hexadecimal byte sequence:

```undefined
444154412E42494E
```

Important facts:

* Each pair of hexadecimal digits represents **one byte**
* There are **8 bytes** in total
* The order of bytes always matters
* The byte sequence itself never changes

Only the **interpretation context** changes.

## Interpretation 1 — Bytes Driving an 8×8 LED Matrix

In this interpretation, the byte sequence is sent to a simple **8×8 LED matrix driver**.

The driver works as follows:

* The matrix has **8 rows and 8 columns**
* Each byte controls **one row** of the matrix
* Each bit in the byte controls one LED:

`1` turns the LED **on**
`0` turns the LED **off**
* Rows are processed **from top to bottom**, in the order they appear

Using this interpretation, the same bytes can form a **recognizable symbol or character** on the LED matrix.

## Interpretation 2 — Bytes as Code (Opcodes)

In this interpretation, the same bytes are treated as **machine instructions**.

Each byte is interpreted as an **opcode**, using a predefined mapping between byte values and instruction names.

Under this context:

* Bytes do not represent numbers or pixels
* They represent **actions**
* The sequence of bytes can be read as a **program**

You will reason about what the program **does**, not how it is implemented internally.

## What You Are Expected to Do

Across the quizzes associated with this task, you will be asked to:

* Interpret a sequence of bytes as LED matrix data and identify the symbol displayed
* Determine which bytes are needed to display a given symbol on the matrix
* Interpret a sequence of bytes as instructions and reason about the result of executing that program

The focus is on **understanding representation and meaning**, not on memorizing conversions.

---

### 7. Operating System Responsibilities and Filesystem Paths <a name='subparagraph7'></a>

## Introduction and Context

An operating system (OS) is the software that sits between the hardware and your programs. It is responsible for:

* Managing running programs (processes)
* Managing memory
* Organizing files and directories
* Handling devices like disks, keyboard, and screen
* Providing a user interface (CLI or GUI)

## Objective

1. Classify a set of actions according to which OS responsibility they belong to.
2. Resolve a few filesystem operations into their final, absolute paths.

---

### 8. Programs, Processes, and Simple CPU Scheduling <a name='subparagraph8'></a>

## Introduction and Context

A **program** is a file stored on disk (for example, `editor`, `browser`, `game`). A **process** is a program that is currently running in memory.

The Operating System:

* Loads programs from disk into memory.
* Creates processes and assigns them a PID (Process ID).
* Decides which process uses the CPU and for how long (CPU scheduling).

## Objective

Classify a set of descriptions as “Program” vs “Process”.

* `Program`  (if it refers to a file on disk / static code)
* `Process`  (if it refers to a running instance in memory / dynamic execution)

---

### 9. What Happens When You Run a Program? <a name='subparagraph9'></a>

## Introduction and Context

When you double-click an application (or run a command in a terminal), the computer performs a specific sequence of steps. Although many things happen inside the operating system and hardware, we can model it using a simplified lifecycle:

1. The program (a file on disk) is located.
2. The operating system loads it into memory.
3. A process is created.
4. The CPU is assigned to run the process.
5. The program executes instructions.
6. The process completes and is removed.

In this task, you will produce a **strict step-by-step trace** of these events for a fictional program called **`hello`**.

## Objective

Order a **list of events** representing the steps the OS and CPU take to run a program from disk.

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)

<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# Python - Debugging Strategies

## Table of Contents :

  - [0. Reading the Bug](#subparagraph0)
  - [1. Debugging with `print()`](#subparagraph1)
  - [2. First Steps with `pdb`](#subparagraph2)
  - [3. Following the Data](#subparagraph3)
  - [4. Debugging with `logging`](#subparagraph4)
  - [5. Defensive Debugging](#subparagraph5)
  - [6. Debugging Strategies Quiz](#subparagraph6)
## Introduction and Context

Writing code is only part of programming. Equally important is the ability to **understand why code does not behave as expected** and to identify the root cause of problems.

This process is known as **debugging**. Debugging involves observing program behavior, collecting evidence, forming hypotheses, and verifying the cause of an issue before applying a fix. Professional developers rarely solve bugs by guessing; instead, they rely on systematic techniques and tools that help them inspect program execution.

In this laboratory-style project, you will explore several practical debugging strategies used in Python development. You will work with intentionally faulty programs and investigate how they behave in order to identify and fix the underlying issues.

Throughout the tasks, you will practice:

* Reading and interpreting Python error messages and tracebacks
* Inspecting values and program flow
* Using the Python debugger (`pdb`)
* Using logging to observe program behavior
* Following data through multiple functions
* Validating assumptions to detect issues earlier

This project is designed as a **hands-on debugging lab**. The goal is not only to correct the code but also to understand **how the bug occurs and how the debugging tools help reveal it**.

Each task includes a **Self-Validation checklist**. Use it to confirm that you followed the intended debugging process and covered the learning objectives.

The final task of the project is a **timed quiz** to evaluate your understanding of the debugging strategies explored in this lab.

---

# Learning Objectives

By the end of this project, you should be able to:

* Explain what debugging is and why it is an essential programming skill
* Interpret Python exceptions and stack traces to locate errors
* Use `print()` strategically to inspect program state and execution flow
* Use the Python debugger (`pdb`) to pause execution and inspect variables
* Step through code execution to observe how program state changes
* Trace how incorrect data propagates through multiple functions
* Use the `logging` module to record useful runtime information
* Recognize the difference between a **symptom** of a bug and its **root cause**
* Apply a structured debugging process rather than trial-and-error changes

---

# Resources

Use the following resources during this project:

* [Python Tutorial — Errors and Exceptions](/rltoken/CAXfSZ7nlB94V98joLUBGg)
* [Python Documentation — pdb (The Python Debugger)](/rltoken/jjavkWD7IhsYkQORjDGWBg)
* [Python Documentation — logging](/rltoken/RWsFmsd7cre4yUovUUiDkw)
* [Python Logging HOWTO](/rltoken/s3QuS-5f20Cv5fzBgDI48g)

---


## Task
### 0. Reading the Bug <a name='subparagraph0'></a>

## Objective

Learn how to interpret Python error messages and stack traces in order to identify where and why a program fails.

## Scenario

You are given a Python script that crashes when executed. The program attempts to process some data but fails with an exception.

Your first responsibility as a developer is **not to immediately modify the code**, but to understand what the error message is telling you.

When a Python program crashes, the interpreter prints a **traceback** showing:

* the type of error
* the sequence of function calls that led to the error
* the line where the failure occurred

Carefully analyze the traceback and the code before making any changes.

## Instructions

1. Run the provided script.
2. Observe the error message and traceback.
3. Identify:

the type of exception raised
the line where the failure occurs
the function or part of the program responsible for the error
4. Examine the code around that location.
5. Determine the likely cause of the error.
6. Apply a fix and confirm that the program runs successfully.

### Sample Code

> Use this code for the task

---

### 1. Debugging with `print()` <a name='subparagraph1'></a>

## Objective

Use strategic `print()` statements to inspect values and understand how program execution leads to incorrect behavior.

## Scenario

Not all bugs cause a crash. Sometimes a program runs successfully but produces **incorrect results**.

In these situations, developers often begin debugging by temporarily adding `print()` statements to inspect:

* input values
* intermediate calculations
* decision points in the code
* unexpected variable states

This approach helps reveal where the program begins to behave incorrectly.

## Instructions

1. Run the provided program and observe the incorrect output.
2. Identify the function responsible for producing the result.
3. Add temporary `print()` statements to inspect:

input parameters
intermediate variable values
conditional branches
4. Run the program again and analyze the output.
5. Determine where the logic diverges from the expected behavior.
6. Fix the bug.
7. Remove unnecessary debugging prints once the issue is resolved.

### Sample Code

> Use this code for the task

---

### 2. First Steps with `pdb` <a name='subparagraph2'></a>

## Objective

Use the Python debugger (`pdb`) to pause execution, inspect variables, and step through code.

## Scenario

While `print()` statements can be useful, they are limited. In more complex situations, developers use debugging tools that allow them to **pause execution and inspect program state interactively**.

Python includes a built-in debugger called **pdb**. It allows you to:

* pause program execution
* inspect variables
* step through code line by line
* continue execution after inspection

## Instructions

1. Identify a suitable location in the provided program to start debugging.
2. Insert a breakpoint using either:

```scss
breakpoint()
```

or

```cpp
import pdb; pdb.set_trace()
```

1. Run the program.
2. When execution stops, use the debugger commands to explore the program state.
3. Inspect variables involved in the incorrect behavior.
4. Step through the code to observe how values change.
5. Identify the source of the bug.
6. Apply a fix and confirm that the program works correctly.

### Sample Code

> Use this code for the task

---

### 3. Following the Data <a name='subparagraph3'></a>

## Objective

Trace how data flows across multiple functions to locate the origin of a bug.

## Scenario

In many programs, the place where a bug **appears** is not the place where it **originates**. Incorrect data may be introduced earlier in the execution and only cause visible problems later.

Debugging often requires following the flow of data through multiple functions to determine where the incorrect state first appears.

## Instructions

1. Run the provided program and observe the incorrect behavior.
2. Identify the function where the incorrect result becomes visible.
3. Trace the origin of the values used by that function.
4. Follow the sequence of function calls that produce the data.
5. Use debugging techniques such as:

`print()` inspection
`pdb` stepping
6. Determine where the incorrect value is first introduced.
7. Fix the bug at its true source rather than only addressing the visible symptom.

### Sample Code

> Use this code for the task

---

### 4. Debugging with `logging` <a name='subparagraph4'></a>

## Objective

Use the `logging` module to monitor program behavior and help diagnose issues.

## Scenario

While `print()` statements are useful during development, they are not always the best way to observe program behavior. In larger programs, developers use **logging** to record useful runtime information.

The `logging` module allows programs to emit structured messages at different severity levels, such as:

* `DEBUG`
* `INFO`
* `WARNING`
* `ERROR`

Logging can help developers understand what the program was doing when a problem occurred.

## Instructions

1. Examine the provided program and identify points where visibility into program behavior would be useful.
2. Configure logging using `logging.basicConfig`.
3. Replace or complement existing `print()` statements with logging calls.
4. Use different logging levels appropriately.
5. Run the program and observe the log output.
6. Use the logs to help identify and fix the bug.

### Sample Code

> Use this code for the task

---

### 5. Defensive Debugging <a name='subparagraph5'></a>

## Objective

Improve code reliability by validating assumptions and detecting invalid states early.

## Scenario

Some bugs occur because code assumes that inputs or conditions will always be valid. When these assumptions are violated, the program may fail in unexpected ways.

By adding validation checks and clear error messages, developers can detect incorrect conditions earlier and make debugging easier.

## Instructions

1. Review the provided program and identify assumptions it makes about its inputs or internal state.
2. Determine which assumptions may lead to errors if violated.
3. Add validation checks where appropriate.
4. Ensure that the program produces clear error messages when invalid conditions occur.
5. Test the program with both valid and invalid cases.
6. Confirm that issues are detected earlier and are easier to understand.

### Sample Code

> Use this code for the task

---

### 6. Debugging Strategies Quiz <a name='subparagraph6'></a>

## Objective

Evaluate your understanding of the debugging techniques explored in this project.

This quiz focuses on the **concepts and strategies** used during debugging rather than specific syntax.

## Before You Start

Review the following concepts before beginning the quiz:

* What debugging is and why it is important
* How to read and interpret Python tracebacks
* When `print()` statements are useful during debugging
* How the Python debugger (`pdb`) helps inspect program execution
* The difference between a bug's **symptom** and its **root cause**
* When logging is more useful than print debugging
* Why reproducing a bug consistently is important before fixing it
* How validating assumptions can help detect problems earlier

## Quiz Format

* **10 questions**
* **Single-choice and multiple-choice**
* **Time limit per question: 45–60 seconds**
* **One attempt only (one-shot)**

Read each question carefully before answering. Once the quiz begins, you must complete it without restarting.

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)

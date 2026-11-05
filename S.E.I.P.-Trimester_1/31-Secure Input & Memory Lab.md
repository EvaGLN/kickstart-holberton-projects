<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# Secure Input & Memory Lab

## Table of Contents :

  - [0. Vulnerable Code Familiarization (Baseline & Risk Identification)](#subparagraph0)
  - [1. Memory Error Detection with Valgrind (Evidence & Classification)](#subparagraph1)
  - [2. Unsafe Input & Buffer Overflow Analysis (Exploitability Reasoning + Safer Design Plan)](#subparagraph2)
  - [3. Dangling Pointers & Memory Lifetime Analysis (Ownership, Scope, and Validity)](#subparagraph3)
  - [4. Patching and Hardening (Fixes + Regression Proof)](#subparagraph4)
  - [5. AI-Assisted Commentary (Validate Reasoning, Not Code)](#subparagraph5)
  - [6. Final Integrative Evaluation](#subparagraph6)
## Introduction and Context

Memory safety issues remain one of the most common and critical sources of vulnerabilities in systems written in C and C++. Buffer overflows, use-after-free bugs, and memory leaks are not abstract academic problems: they are the root cause of real-world security incidents, crashes, and undefined behavior.

In this laboratory project, you will work with **intentionally vulnerable C programs** that misuse memory and input handling. Your task is to **detect**, **analyze**, and **patch** these issues using a combination of:

* Manual code inspection
* Runtime analysis with **Valgrind**
* Structured reasoning about ownership, lifetimes, and bounds
* AI-assisted explanations to articulate *why* a bug exists and *how* it was fixed

The focus of this project is **not** to write new features, but to develop the discipline required to reason about memory correctness and security. You will finish the lab by producing a concise technical report explaining the vulnerabilities found, the tools used, and the corrections applied.

This project intentionally simulates a common professional scenario: inheriting unsafe legacy code and being responsible for making it safer without changing its external behavior.

---

## Learning Objectives

By completing this project, you should be able to:

* Identify common memory safety vulnerabilities in C programs (buffer overflows, dangling pointers, leaks).
* Use Valgrind to detect invalid memory accesses and memory leaks.
* Reason precisely about pointer ownership, allocation lifetimes, and deallocation responsibilities.
* Apply safer input-handling strategies to replace insecure patterns.
* Patch memory-related bugs without introducing new regressions.
* Explain memory errors clearly, using correct technical vocabulary.
* Use AI tools critically to support analysis and documentation, not as a replacement for understanding.

---

## Resources

You are expected to consult the following resources during the lab:

* Valgrind Documentation
  [https://valgrind.org/docs/manual/manual.html](/rltoken/eK6sQUOfB0KAr7-W2Om5Xw)
* OWASP – C/C++ Security Considerations (General Reference)
  [https://owasp.org/www-community/attacks/](/rltoken/mutlqgaRzVvZCvhgzVntpw)
* CERT C Secure Coding Standard (Selected Sections)
  [https://wiki.sei.cmu.edu/confluence/display/c](/rltoken/qymAlL11FETW7cwqO-w9aQ)
* Linux manual pages (`man malloc`, `man free`, `man fgets`, `man scanf`, `man strncpy`)

AI tools may be used **only** to help explain findings and validate reasoning. Blindly applying AI-generated fixes is strongly discouraged and will likely lead to incorrect patches.

---

## Source Code

Download and use the following source code for this project: [https://github.com/hbtn-edu/secure-input-memory-lab/archive/refs/heads/main.zip](https://github.com/hbtn-edu/secure-input-memory-lab/archive/refs/heads/main.zip)

### Setup Requirements

You'll work with the provided codebase.

```
secure-input-memory-lab/
  src/
    (provided .c and .h files)
  README.md
```

Compile the program using strict warnings.

```
-std=gnu89 -Wall -Wextra -Werror -pedantic -g
```

Use `-fsanitize=address` as optional exploration

---

This lab is intentionally uncomfortable. If you feel uncertain while reasoning about memory, that is expected and appropriate. 
What matters is whether you can **systematically reduce uncertainty** using tools, careful analysis, and precise thinking.


## Task
### 0. Vulnerable Code Familiarization (Baseline & Risk Identification) <a name='subparagraph0'></a>

### Context

Memory vulnerabilities in C often exist long before any tool reports them. Programs may compile successfully, run without crashing, and still rely on unsafe assumptions about input size, memory ownership, or pointer lifetime.

Before using dynamic analysis tools, you must first understand:

* What the program does
* Where input enters the system
* How data flows between modules
* Which invariants are assumed but not enforced

This task focuses on disciplined observation and reasoning using the **provided base bundle only**.

You will compile and execute the program, inspect the source code carefully, and analyze potential risk areas. You will **not** modify the code in this task.

Your understanding will be evaluated through a multiple-choice quiz.

### Objective

You will:

* Compile the provided C programs using strict compiler warnings.
* Execute them with controlled baseline inputs.
* Analyze the code to identify and document likely memory- and input-related risk areas without drawing premature conclusions.

### Relevant CERT Sections:

* EXP33-C – Do not read uninitialized memory
* EXP34-C – Do not dereference null pointers
* ENV30-C – Do not rely on unspecified behavior

### Instructions

1. Compile the program using strict warnings.
2. Execute it with:

A normal expected input
A boundary-style input (short input, empty input, or unusually long input)

> You are not expected to stress or break the program yet.

1. Read all source files carefully.
2. Identify:

All input sources
All stack-allocated buffers
All dynamic allocations
Where pointers are passed across functions
3. Think about:

Whether input size is enforced
Whether ownership is clearly defined
Whether assumptions are explicit or implicit

You are encouraged to:

* Trace how `username` is read and propagated.
* Compare buffer sizes to possible input lengths.
* Ask: *What condition would violate this assumption?*
* Ask: *Who owns this memory?*

You must not:

* Modify the code.
* Patch anything.
* Run Valgrind yet.

### Hints

* Compiler warnings often correlate with real defects, even if execution appears correct.
* If you cannot clearly justify *why* something is risky, do not list it.
* Ambiguity in ownership or bounds is more important than stylistic issues.

---

### 1. Memory Error Detection with Valgrind (Evidence & Classification) <a name='subparagraph1'></a>

## Memory Error Detection with Valgrind (Evidence & Classification)

### Context

Many memory bugs in C do not immediately crash the program. Instead, they silently corrupt memory and only manifest under specific execution paths. Dynamic analysis tools like **Valgrind (Memcheck)** instrument the program at runtime to detect:

* Invalid reads and writes
* Use-after-free
* Use of uninitialized memory
* Memory leaks

This task is about transforming raw Valgrind output into structured reasoning. You are not fixing anything yet. You are learning to:

* Interpret error categories correctly
* Separate primary errors from cascaded ones
* Correlate stack traces to source code
* Understand leak severity levels

### Relevant CERT Sections:

* MEM30-C – Do not access freed memory
* MEM31-C – Free dynamically allocated memory exactly once
* MEM35-C – Allocate sufficient memory for an object
* EXP33-C – Do not read uninitialized memory

### Instructions

Using the provided codebase, perform the following steps:

1. Compile the program with debug symbols enabled.
2. Run the program under Valgrind using **Memcheck** with options that maximize debugging value.
3. Execute at least:

One normal input
One boundary-style input (longer input than typical use)
4. Observe:

The first invalid access reported
Whether memory leaks are reported
Whether any use-after-free appears
The stack traces for each reported issue
5. Identify:

The category of each issue
Which source file and function is referenced
Whether the error appears input-dependent

You must not:

* Modify the code
* Silence Valgrind
* Change program logic
* Patch anything

You are encouraged to:

* Compare baseline vs boundary input behavior
* Look at the *first* invalid access before analyzing secondary errors
* Trace stack traces back to specific lines

### Hints

* If Valgrind output is noisy, focus on the **first** invalid access error in the log; later errors may be downstream effects.
* “Still reachable” memory is not always a bug; “definitely lost” usually is.
* If a crash occurs without Valgrind, rerun under Valgrind with the same input to capture the stack trace.

---

### 2. Unsafe Input & Buffer Overflow Analysis (Exploitability Reasoning + Safer Design Plan) <a name='subparagraph2'></a>

### Context

Buffer overflows arise from violated invariants — specifically when:

```undefined
maximum_possible_input_size > buffer_capacity
```

In C, safety depends on:

* Explicit bounds enforcement
* Correct null termination guarantees
* Matching allocation sizes to validated lengths
* Understanding where overflow occurs (stack vs heap)
* Identifying when corruption occurs before subsequent logic executes

In this task, you must reason about the base bundle’s input path and determine precisely:

* Where overflow is possible
* Under what numeric condition
* Whether the risk exists before heap allocation
* What invariants are missing

You must not modify the code.

This task focuses on **unsafe input paths and overflow risk** through evidence-driven reasoning. You will not patch yet. Instead, you will produce a precise analysis and a clear hardening plan that you will implement later.

#### Relevant CERT Sections:

* ARR30-C – Do not form or use out-of-bounds pointers or array subscripts
* ARR37-C – Ensure that array indices are within valid range
* STR31-C – Ensure storage for strings includes space for the null terminator
* FIO42-C – Ensure input functions do not result in buffer overflows

### Instructions

1. Identify every stack-allocated buffer involved in input handling.
2. Determine its exact size.
3. Analyze how input is read and stored.
4. Identify numeric overflow boundaries.
5. Determine whether heap allocation plays any protective role.
6. Evaluate whether safety depends on assumptions or enforced invariants.

### Hints

* Reason using invariants: “buffer size is X; input may be unbounded; overflow when …”
* If a Valgrind log reports an invalid write, treat it as evidence, then locate the specific code path and condition.
* If you cannot derive a numeric bound from the code, state that and explain why.

---

### 3. Dangling Pointers & Memory Lifetime Analysis (Ownership, Scope, and Validity) <a name='subparagraph3'></a>

### Context

Not all memory errors are caused by overflow. Some of the most dangerous bugs arise when:

* Memory is freed too early
* Memory is freed by the wrong owner
* A pointer remains accessible after its lifetime ends
* Ownership rules are implicit instead of explicit

These bugs may not crash immediately. They may:

* Corrupt unrelated logic
* Appear only under specific execution paths
* Be detected only by dynamic analysis

In this task, you will analyze the **base bundle** to reason about:

* Who owns dynamically allocated memory
* When memory becomes invalid
* Whether multiple components assume ownership
* Whether a pointer is used after being freed

You must not modify the code.

### Relevant CERT Sections:

* MEM30-C – Do not access freed memory
* MEM31-C – Free dynamically allocated memory exactly once
* MEM34-C – Only free memory allocated dynamically
* EXP39-C – Do not access objects through incompatible pointer types

### Instructions

Using the base bundle:

1. Identify every dynamic allocation (`malloc`).
2. Determine which function performs each allocation.
3. Identify where each allocated object is freed.
4. Trace pointer propagation across modules.
5. Determine:
Whether ownership is clearly defined
Whether double-free is possible
Whether use-after-free is possible
Whether lifetime depends on call order

You are encouraged to ask:

* Who allocates this memory?
* Who frees it?
* Is ownership transferred explicitly or implicitly?
* What happens if call order changes?
* What happens if one function assumes ownership but another also frees?

### Hints (non-solutions)

* If two functions both believe they own the same allocation, that is already a bug—even if it “works.”
* A pointer does not need to be dereferenced to be dangerous; merely being accessible after free is a design flaw.
* Error paths are often where ownership assumptions break first.

---

### 4. Patching and Hardening (Fixes + Regression Proof) <a name='subparagraph4'></a>

### Context

Analysis is only valuable if it leads to correct, stable changes. In C, “fixing” a bug can easily introduce new ones: changing ownership rules can cause double frees, tightening input validation can break expected behavior, and silencing Valgrind without understanding the root cause often leaves vulnerabilities in place.

Fixing memory issues is not about silencing tools — it is about enforcing **explicit safety rules**.

A correct patch must:

* Enforce size invariants
* Define and respect ownership
* Prevent use-after-free
* Avoid introducing new defects
* Preserve intended behavior

A weak patch:

* Adds random `free()` calls
* Enlarges buffers without enforcing limits
* Fixes symptoms but not root causes
* Breaks valid execution paths

In this task, you must modify the **base bundle** to eliminate:

* Stack overflow risk
* Ownership ambiguity
* Use-after-free or double-free potential

You must then:

1. Recompile the program.
2. Re-run the same input cases as before.
3. Re-run Valgrind.
4. Confirm that the previous memory errors are eliminated.
5. Ensure no new memory errors were introduced.

### Relevant CERT Sections:

* MEM35-C – Allocate sufficient memory for an object
* STR31-C – Guarantee space for string data and terminator
* ERR33-C – Detect and handle standard library errors
* FIO37-C – Do not assume input functions read complete lines

### Instructions

1. Implement bounded input handling.
2. Enforce a consistent ownership rule.
3. Ensure exactly one component frees each allocation.
4. Re-run Valgrind with previous inputs.
5. Confirm behavior remains correct.

You must not:

* Remove functionality.
* Silence Valgrind artificially.
* Ignore new warnings.
* Introduce defensive code without reasoning.

### Hints

* Prefer explicit lengths and validated conversions over assumptions.
* If Valgrind still reports errors, locate the earliest one in the log and fix causes, not symptoms.

---

### 5. AI-Assisted Commentary (Validate Reasoning, Not Code) <a name='subparagraph5'></a>

## AI-Assisted Commentary (Validate Reasoning, Not Code)

### Context

AI tools can:

* Summarize memory errors
* Suggest explanations
* Propose design improvements

They can also:

* Hallucinate root causes
* Overstate exploitability
* Suggest incorrect fixes
* Ignore evidence

In memory safety work, **confidence is not correctness**.

This task evaluates whether you can:

* Provide AI with structured evidence
* Ask precise technical questions
* Detect unsupported or incorrect claims
* Validate AI output against real logs and code

### Relevant CERT Sections:

* ENV30-C – Do not rely on unspecified behavior
* EXP33-C – Do not read uninitialized memory
* MEM30-C – Do not access freed memory

### Instructions

Using your patched version of the base bundle:

1. Select one memory issue you identified earlier.
2. Extract:

A short Valgrind snippet (not the entire log)
The relevant source file and function
The triggering input condition
3. Provide this information to an AI tool.
4. Ask the AI to:

Explain the root cause
Classify the memory issue
Identify residual risks after patching
5. Evaluate the AI response:

Which claims match evidence?
Which claims are unsupported?
Which claims are incorrect?
Did the AI overgeneralize?

You must not:

* Blindly apply AI suggestions.
* Accept exploitability claims without evidence.
* Provide incomplete context and blame AI for confusion.

### Hints

* AI responses tend to be strongest when you provide: error category, stack trace lines, and the minimal code context.
* If the AI gives generic advice (“use safer functions”), downgrade it unless it maps clearly to your evidence.
* Treat confident statements without citations to your evidence as suspect by default.

---

### 6. Final Integrative Evaluation <a name='subparagraph6'></a>

### Context

This laboratory focused on:

* Buffer overflow invariants
* Input validation boundaries
* Memory ownership and lifetime
* Use-after-free and double-free reasoning
* Leak classification
* Valgrind interpretation
* Rule-based patching
* Critical evaluation of AI explanations

The goal of this final evaluation is to measure **conceptual mastery and transfer ability**, not recall of the specific base bundle.

You will analyze new code snippets and scenarios that require applying the principles learned throughout the lab.

This evaluation replaces the traditional final written report.

### Evaluation Format

* Team-based (max. 2 students)
* Multiple-choice (single and multiple selection)
* Code snippets and scenario-based questions
* Concept integration across all lab topics
* Automatically graded
* No manual review

### Time Constraints

* Each question has an individual time limit (90–120 seconds depending on complexity).
* Once time expires, the question is locked.
* Once you submit an answer, you **cannot return to the question**.
* There is no total quiz time limit — timing is enforced per question.

The time limit is intentionally designed to:

* Allow careful reading and discussion
* Prevent external research
* Prevent use of AI tools
* Encourage conceptual fluency

### Allowed and Prohibited Actions

#### Allowed

* Discussion between the two team members assigned to this submission.
* Use of personal notes created during the lab.
* Careful reasoning and elimination of options.

#### Prohibited

* Using AI tools (ChatGPT, Copilot, etc.)
* Searching online resources (Google, StackOverflow, etc.)
* Consulting other teams
* Sharing answers between teams
* Copying content from external materials
* Reproducing prior quiz questions or distributing them

Violation of these rules invalidates the evaluation.

### Scope of the Questions

The questions may include:

* Small C code snippets
* Valgrind output excerpts
* Ownership scenarios
* Patch comparison cases
* Input validation reasoning
* Leak category interpretation
* AI claim evaluation scenarios

Questions are **not tied to the exact base bundle**, but rely on the same conceptual foundations.

You must apply principles, not memorize patterns.

### Expectations

You are expected to:

* Identify violated invariants
* Reason about stack vs heap behavior
* Recognize lifetime violations
* Distinguish between root causes and symptoms
* Evaluate patch quality
* Detect overgeneralized or unsupported claims
* Interpret Valgrind categories precisely

You are not expected to:

* Write code
* Patch snippets
* Produce exploit payloads
* Recall exact memory addresses

### Strategic Advice

Because you cannot return to previous questions:

* Read carefully.
* Identify the invariant being tested.
* Eliminate clearly incorrect options.
* Discuss reasoning explicitly with your teammate.
* Commit confidently once the reasoning is sound.

Avoid guessing based on familiarity — reason based on principles.

### Evaluation Objective

This assessment measures whether you can:

* Transfer memory safety concepts to unseen code
* Think under mild time pressure
* Defend reasoning through discussion
* Apply invariant-based thinking consistently

A strong performance indicates readiness for more advanced systems and security work.

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)

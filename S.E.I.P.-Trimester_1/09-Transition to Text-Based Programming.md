<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# Transition to Text-Based Programming

## Table of Contents :

  - [0. Print Numbers 1, 2, 3 Using a Loop](#subparagraph0)
  - [1. Making a Decision with a Condition](#subparagraph1)
  - [2. Comparing Two Values with Multiple Outcomes](#subparagraph2)
  - [3. Summation with a Loop](#subparagraph3)
  - [4. Computing a Factorial](#subparagraph4)
## **Introduction and Context**

This project introduces you to the fundamentals of **text-based programming** through the use of **structured pseudocode**.
Instead of relying on visual representations, you will describe algorithms using simple text instructions that resemble real code but are easier to read and write.

Pseudocode allows you to focus on the **logic** of a program without worrying about the exact rules of a formal programming language. Through small, structured exercises, you will practice:

* Sequencing actions
* Using variables
* Making decisions with conditionals
* Repeating actions with loops
* Tracking how values change step by step

These skills form the foundation of all text-based programming and will prepare you for future work in real programming languages.

---

## **Learning Objectives**

By completing this project, you will be able to:

* Translate simple algorithms into text-based pseudocode
* Use **variables**, **conditionals**, and **loops** in a structured way
* Read and write **sequential** and **repetitive** logic
* Follow strict formatting rules (very important for programming in C)
* Perform a **manual trace** (table simulation) to understand how a program runs
* Produce deterministic solutions that can be checked automatically

These exercises will give you the confidence needed to begin writing actual code in the next module.

---

## **Resources**

You may use these resources to support your understanding of algorithms and pseudocode:

* [GeeksForGeeks — Introduction to Algorithms](/rltoken/EKRKEkVMzqfrDQ5Tf6wjWQ)
* [CodeLucky — What is an Algorithm?](/rltoken/j1upE-ewQfHzpJGiZ5m2pQ)
* [SchmidScience — A Beginner’s Guide to Computer Science Pseudocode](/rltoken/8D2lmsagtK_x3cPTUhH9HA)

These resources help you understand why we use pseudocode and how algorithms are built.


## Task
### 0. Print Numbers 1, 2, 3 Using a Loop <a name='subparagraph0'></a>

### Objective

In this task, you will work with a **loop that repeats an action a fixed number of times**.

You will complete a structured pseudocode template so that an algorithm:

* Starts from a given value
* Repeats while a condition is true
* Displays a value on each repetition
* Updates that value to ensure the loop eventually stops

This task builds on previous ones by combining **initialization**, **repetition**, and **progression** in a single algorithm.

### Problem Description

An algorithm follows these rules:

1. A variable named `N` is initialized.
2. A loop repeats while a condition involving `N` is true.
3. During each repetition:

* The current value of `N` is displayed.
* The value of `N` is increased.

1. The loop stops automatically after a fixed number of repetitions.

The algorithm must perform **exactly three repetitions**, starting from the initial value.

### How This Activity Works

* You will be shown a **fixed pseudocode template**.
* You cannot change the structure or order of the lines.
* Your task is to select the correct values for each blank.
* Each selection must be logically consistent with the algorithm description.

### Rules Specific to This Task

* The control variable must be named **`N`**.
* The algorithm must start at **`1`**.
* The loop condition must allow **exactly three repetitions**.
* The displayed value must depend on `N`.
* The value of `N` must change during each repetition.
* No extra logic or lines are allowed.

---

### 1. Making a Decision with a Condition <a name='subparagraph1'></a>

### Objective

In this task, you will work with a **simple decision** in pseudocode.

You will translate a short algorithm into a structured form by completing a fixed template. The focus of this task is understanding **how a condition controls whether an action is executed**.

### Problem Description

An algorithm follows these rules:

1. A variable named `NUMBER` is created and given an initial value.
2. A condition checks whether the value of `NUMBER` is equal to zero.
3. If the condition is true, a message is displayed.
4. The algorithm then ends.

There are no alternative actions if the condition is false.

### How This Activity Works

* You will be given a **fixed pseudocode template**.
* You cannot modify the structure or order of the lines.
* Your task is to complete the missing parts by interacting with the blanks.
* Each blank must be completed so that the algorithm behaves exactly as described.

### Rules Specific to This Task

* The variable used in the algorithm must be named **`NUMBER`**.
* The algorithm must start by assigning an initial value to `NUMBER`.
* The condition must check whether `NUMBER` is equal to zero.
* The message displayed must be exactly `"ZERO"`.
* The message must be displayed **only if** the condition is true.
* No additional logic or branches are allowed.

---

### 2. Comparing Two Values with Multiple Outcomes <a name='subparagraph2'></a>

### Objective

In this task, you will practice **making a decision with more than two outcomes**.

You will complete a structured pseudocode template that compares two values and prints a message depending on:

* whether the first value is greater,
* whether the second value is greater,
* or whether both values are equal.

This task introduces the idea of checking **multiple conditions in sequence**.

### Problem Description

An algorithm follows these rules:

1. A variable `A` is created with the value `7`.
2. A variable `B` is created with the value `4`.
3. The algorithm compares `A` and `B`:

* If `A` is greater than `B`, it prints `"A IS LARGER"`.
* If `B` is greater than `A`, it prints `"B IS LARGER"`.
* Otherwise, it prints `"A AND B ARE EQUAL"`.

To solve the task correctly, your choices must produce exactly one of these three outcomes depending on the comparison.

### Rules Specific to This Task

* The variables must be named `A` and `B`.
* The values assigned must be `7` for `A` and `4` for `B`.
* The first condition must represent “`A` is greater than `B`”.
* The second condition must represent “`B` is greater than `A`”.
* The final branch must represent the “equal” case.
* The printed messages must match exactly.

---

### 3. Summation with a Loop <a name='subparagraph3'></a>

#### Objective

Complete a structured pseudocode algorithm that calculates a total using repetition and then displays the final result.

#### Problem Description

Build an algorithm that:

1. Starts a counter to 1.
2. Starts an accumulator to 0.
3. Repeats a process until the counter reaches 5.
4. During each repetition:

* Adds the current counter value to a running total.
* Increases the counter by 1.

1. After the loop ends, displays the final total.

The intended result is the sum of the numbers from **1 to 5**, printed **once**, after the loop finishes.

---

### 4. Computing a Factorial <a name='subparagraph4'></a>

### **Introduction**

A **factorial** is a mathematical operation applied to positive integers. The factorial of a number **n** (written as **n!**) is the product of all whole numbers from **1** to **n**.

For example:

* **4! = 1 × 2 × 3 × 4 = 24**
* **5! = 1 × 2 × 3 × 4 × 5 = 120**

Factorials appear in many areas of computer science, such as combinatorics, probability, recursion, and algorithm design. In this exercise you will compute the factorial of **4** using structured pseudocode.

### Objective

Complete a structured pseudocode algorithm that computes the **factorial of a number** using a loop and prints the final result.

### Problem Description

A factorial is computed by multiplying all whole numbers from **1** up to a given number.

Your algorithm must:

* Assume the input value (the number whose factorial you want) is already stored in a variable.
* Use a loop to multiply a running result step by step.
* Print the final result **once**, after the loop finishes.

**Example (only to understand the goal):** If the input value were `4`, the factorial would be:

```undefined
4! = 24
```

Your solution must work for **any valid input value** stored in the `INPUT` variable.

#### **How to Manually Trace (Run) Your Pseudocode**

To check your work before submitting it, you can perform a **hand-trace** of the algorithm using a simple table. This is a common technique in programming: you simulate the code step-by-step and track how the variables change.

Here is how to do it (you must fill the table yourself):

1. Create a table with columns:

* **Iteration**
* **N**
* **RESULT**

1. Start by writing the **initial values** before the loop starts:

* `N = 1`
* `RESULT = 1`

1. For each loop iteration:

* Write the current value of `N`
* Compute the new value of `RESULT` after multiplying
* Then compute the new value of `N` after the increment
* Move to the next row

When the loop finishes, the last value of **RESULT** is the final factorial value that will be printed.

This hand-tracing method is something you will use often when programming in C and other languages.

If the pseudocode is executed correctly, the final printed output will be:

```undefined
24
```

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)

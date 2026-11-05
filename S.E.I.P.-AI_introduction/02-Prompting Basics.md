<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# Prompting Basics

## Table of Contents :

  - [0. Understanding Unfamiliar Code](#subparagraph0)
  - [1. Reviewing a Script Before Using It](#subparagraph1)
  - [2. Explaining a Risky Practice](#subparagraph2)
  - [3. Investigating an Error Message](#subparagraph3)
  - [4. Asking for Critical Feedback](#subparagraph4)
  - [5. Applying Prompting Outside of Software](#subparagraph5)
  - [6. Concept Validation Quiz](#subparagraph6)
## Introduction and Context

Large Language Models (LLMs) respond to written instructions. These instructions — commonly called *prompts* — shape what the model focuses on, what it ignores, and how it structures its response.

In real technical workflows, prompts are rarely abstract. They appear in concrete situations: trying to understand unfamiliar code, diagnosing an error, reviewing a script, or asking for feedback on a risky command.

This project places you in **realistic scenarios** and asks you to practice writing prompts as if you were actually performing the task. You will start from a basic example prompt, observe its limitations, and then write a more intentional prompt for the same situation.

The goal is not to learn C or Linux here, but to learn **how to ask better questions when context matters**.

---

## Learning Objectives

By completing this project, you should be able to:

* Write clearer prompts based on real situations.
* Infer relevant context from a problem description.
* Use context and constraints intentionally, not artificially.
* Apply role-based prompting when appropriate.
* Improve prompts through iteration rather than manual correction.
* Ask for critical feedback instead of confirmation.
* Transfer prompting techniques across technical and non-technical tasks.

---

## Resources

Use the resources provided for this project before starting the tasks.
They introduce prompting concepts and common failure modes.

---

## General Requirements

* You must test the provided example prompts.
* You must then write your own prompt for the same scenario.
* You are not expected to fully understand all technical details.
* Focus on improving the **instruction**, not fixing the output manually.
* All prompts you write must be in your own words.


## Task
### 0. Understanding Unfamiliar Code <a name='subparagraph0'></a>

### Scenario

You join a project and are asked to review a very small C program written by someone else. You are not expected to modify it, only to understand what it does before moving forward.

You encounter the following code:

```c
#include <stdio.h>

int main(void)
{
    int x = 5;
    int *p = &x;

    printf("%d\n", *p);
    return 0;
}
```

You decide to ask an AI tool for help understanding it.

**Example prompt (to test as-is):**

```kotlin
Explain what this code does.
```

After observing the output, reflect on:

* What the explanation assumes about your background
* Whether it explains more than you need or less than you need
* Why the explanation may feel generic

Now write **your own prompt** for this same situation that:

* Clarifies what you want to understand
* Narrows the scope (for example: focus on one concept)
* Reflects your role in the scenario (reviewing unfamiliar code)

---

### 1. Reviewing a Script Before Using It <a name='subparagraph1'></a>

### Scenario

You find a shell script in a shared repository. Before running it on your system, you want to understand whether it is safe and appropriate for your use case.

The script is:

```bash
#!/bin/bash

for f in *.txt
do
    cat $f >> all.txt
done
```

You want feedback before executing it.

**Example prompt (to test as-is):**

```cpp
Review this script and tell me if there are any problems.
```

After observing the output, reflect on:

* What kinds of issues the model focuses on
* What it ignores
* Whether the feedback helps you decide whether to run the script

Now write **your own prompt** for this scenario that:

* Makes clear why you want to review the script
* Specifies what kind of problems you care about
* Asks for feedback in a format you could act on

---

### 2. Explaining a Risky Practice <a name='subparagraph2'></a>

### Scenario

You notice that a teammate frequently runs commands with `sudo`, even when it might not be necessary. You want to understand why this habit is discouraged before discussing it with them.

**Example prompt (to test as-is):**

```css
Act as a Linux expert and explain why using sudo all the time can be dangerous.
```

After observing the output, reflect on:

* How the assigned role affects tone and confidence
* Whether the explanation feels useful for explaining the issue to someone else
* Whether it introduces assumptions not stated in the scenario

Now write **your own prompt** that:

* Clearly reflects your situation
* Defines the intended audience (for example, a beginner teammate)
* States the purpose of the explanation

---

### 3. Investigating an Error Message <a name='subparagraph3'></a>

### Scenario

You try to run a script you just downloaded or wrote, and you get the following error:

```bash
bash: ./script.sh: Permission denied
```

You want to understand what went wrong and what your next step should be.

**Example prompt (to test as-is):**

```kotlin
I got this error. What does it mean?
```

After observing the output, reflect on:

* What information is missing
* Whether the explanation leads to a concrete next action

Now write a **refined prompt** that:

* Includes relevant context from the scenario
* Clarifies what kind of help you are looking for
* Increases the chances of getting a practical answer

You may iterate once more if needed.

---

### 4. Asking for Critical Feedback <a name='subparagraph4'></a>

### Scenario

You are about to run a command you found online, and you are unsure whether it is safe.

The command is:

```bash
rm -rf *
```

Before running it, you decide to ask for feedback.

**Example prompt (to test as-is):**

```kotlin
Is this command okay to use?
```

After observing the output, reflect on:

* Whether the response is cautious enough
* Whether risks and consequences are clearly explained

Now write **your own prompt** for this scenario that:

* Explicitly asks for critical evaluation
* Encourages the model to point out risks and edge cases
* Focuses on consequences, not just syntax

---

### 5. Applying Prompting Outside of Software <a name='subparagraph5'></a>

### Scenario

You want to learn a new topic efficiently, but you have limited time and a specific goal.

You decide to ask an AI tool for guidance.

**Example prompt (to test as-is):**

```cpp
How can I learn something new quickly?
```

After observing the output, reflect on:

* Why the advice is generic
* What information is missing

Now write **your own refined prompt** that:

* Reflects your goal and constraints
* Applies the same prompting techniques used in technical tasks
* Makes the request more actionable

---

### 6. Concept Validation Quiz <a name='subparagraph6'></a>

### Introduction to the Evaluation

This final task evaluates your understanding of the **key concepts and practices** explored in the Prompting Basics project.

The quiz is designed to verify whether you understand:

* Why prompts fail or succeed
* How context and constraints affect outputs
* The role of iteration in prompting
* The difference between asking for confirmation and asking for critique
* How prompting principles transfer across domains

The goal is not to test memorization, but **conceptual clarity and judgment**.

Some questions have **one correct answer**, others have **multiple correct answers**.

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)

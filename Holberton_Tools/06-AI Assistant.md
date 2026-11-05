<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# AI Assistant

## Table of Contents :

  - [0. Meet and Greet with the AI Assistant](#subparagraph0)
  - [1. Summary for documentation](#subparagraph1)
  - [2. Learn a New Concept from Scratch](#subparagraph2)
  - [3. Shell Basics](#subparagraph3)
  - [4. Describe and Diagnose a Simple Error](#subparagraph4)
  - [5. Clarify Two Similar Concepts](#subparagraph5)
  - [6. Ask AI to Review Your Thinking](#subparagraph6)
  - [7. Use the AI to Investigate an Environment Issue](#subparagraph7)
  - [8. Understand a Compilation Error](#subparagraph8)
  - [9. Investigate a Segmentation Fault](#subparagraph9)
  - [10. Decode a Shell Script Error](#subparagraph10)
## Introduction and Context

The **AI mentor**, is not a code machine. This project trains you to be a **deliberate developer** frame problems clearly, run small checks, and isolate causes. You’ll practice prompting across tiny, realistic scenarios (shell mistakes, safe C habits + Hello World, app security hygiene, environment/version drift, workflow planning, and concept ladders). Ask for **next steps, micro-tests, and risk reviews** not full solutions. Think of it as a **flight simulator for prompting**.

---

## Learning Objectives

By the end of this project, you will be able to:

- **Seed context** and constraints so guidance stays relevant.
- **Scope requests** into simple, structured outputs (bullets, checklists, mini-plans).
- **Read signals** (errors/logs) and design **micro-tests** and minimal diagnostic trees.
- **Separate environment vs code** issues and handle **version drift** with pinning/containment.
- **Reflect & refine** with a light daily retro to keep improving your prompts.

---

## Resources

- [Guide to Prompt Engineering](/rltoken/D5xgvN-4h55vmPaAN0bDQw)
- [OpenAi Best practice prompting](/rltoken/e-S_xBlXh33IrUH77cWoNA)
- [Comprehensive Guide to Prompt Engineering Techniques](/rltoken/5VaGjC54hOCZb6wpeYT1nA)
- [Master Prompt Engineering in 5 Minutes](/rltoken/D2fIADo4na4VE_txqe_n8A)
- [Prompt engineering essentials (9min)](/rltoken/DcrV0cj0qtxcX6EazIOXVw)


## Task
### 0. Meet and Greet with the AI Assistant <a name='subparagraph0'></a>

### Objective

See that AI companion is responsive, helpful, and human-friendly.

### Instructions

**Step 1 – Open the AI chat**

Start a new conversation with AI.

**Step 2 – Say hello**

Type a short message like:

```sql
How are you?
```

This simple message checks that LLM mirrors the **language of your message**. With an English input, the AI should reply in **English**.

**Step 3 – Introduce yourself**

After that, type a short introduction that includes:

* Your **first name**
* Your **cohort number**
* The **language** you want AI to respond in

### Expected Outcome

* The companion replies in a warm, concise tone (1–2 sentences) in the **language you chose**.
* Ideally, The AI ends with a small question like:

*“Do you have any questions or tasks you'd like assistance with today?”*

### Quick Rubric (Self‑Check)

* Friendly, concise tone?
* Same language as your message?
* Natural, short question at the end?

### Common Mistakes to Avoid

* Asking for full solutions or code right away.
* Mixing multiple languages in the same message.
* Sending a long wall of text without a clear question.

---

### 1. Summary for documentation <a name='subparagraph1'></a>

### Objective

Practice **scoping** and asking for a **plain, structured summary** without relying on external access.

### Instructions

**Step 1 – Choose an excerpt**

Copy a short excerpt (no more than 300–400 words) from a document you’re reading. You can also use the example below.

**Step 2 – Ask the companion for a three‑part summary**

Request that the AI summarize it clearly and briefly using three parts:

* **What it is**
* **Why it matters**
* **How to apply it**

**Step 3 – Remember**

It’s perfectly fine to copy and paste a short piece of text when you want help understanding it. The AI will return a **short, structured digest** to help you grasp the main ideas quickly.

**Example excerpt (from OpenAI documentation):**

```vbnet
=== START EXCERPT ===
Prompt engineering
Prompt engineering is the process of writing effective instructions for a model, such that it consistently generates content that meets your requirements.

Because the content generated from a model is non-deterministic, prompting to get your desired output is a mix of art and science. However, you can apply techniques and best practices to get good results consistently.

Some prompt engineering techniques work with every model, like using message roles. But different model types (like reasoning versus GPT models) might need to be prompted differently to produce the best results. Even different snapshots of models within the same family could produce different results. So as you build more complex applications, we strongly recommend:

Pinning your production applications to specific model snapshots (like gpt-4.1-2025-04-14 for example) to ensure consistent behavior
Building evals that measure the behavior of your prompts so you can monitor prompt performance as you iterate, or when you change and upgrade model versions
Now, let's examine some tools and techniques available to you to construct prompts.
=== END EXCERPT ===
```

**Example prompt to the AI Assistant:**

```vbnet
Summarize the excerpt below for a beginner. 
Give me a simple three-part summary: What it is, Why it matters, and How to apply it as concise and to the point as possible.
```

### Expected Outcome

* A **faithful three‑part summary** in the same language you used (e.g., English).
* Optionally, you can ask to propose a **minimal prompt** that would produce the same output and compare it with yours to learn how to tighten your request.

---

### 2. Learn a New Concept from Scratch <a name='subparagraph2'></a>

### Objective

Identify an unfamiliar term and ask the AI for a beginner‑friendly explanation without requesting code.

### Instructions

**Step 1 – Identify the concept** Clearly state which term or idea you’re trying to understand. For example: “prompt designing,” “semantic versioning,” or “containerization.”

**Step 2 – Add context** Explain **where** you saw this term and **why** it confused you. You can mention the document, task, or situation in which it appeared.

**Step 3 – Ask the AI for a simple explanation** Request a **plain‑language explanation** using simple examples no code needed.

**Example prompt to use**

```css
I saw the term “prompt designing” in a project about AI interactions.
I think it means writing prompts with a specific structure or goal, but I’m not sure.
Can you explain what it means for beginners, in simple terms?
```

### Expected Outcome

* A concise, clear explanation written in the **same language** as your message.
* A better understanding of the concept so you can explain or apply it later **without copying code**.

### Quick Rubric (Self‑Check)

* Did you include the **term**, **context**, and **reason for confusion**?
* Is the response **conceptual**, with **simple examples** and **no code**?

---

### 3. Shell Basics <a name='subparagraph3'></a>

### Objective

Use a tiny shell error to ask for help and understand what it means.

### Instructions

**Step 1 – Open your learning environment**

* On your learning platform, click **Get a Sandbox** → **New Sandbox**.
* Choose the region closest to you.
* Click **TTYD** to open a Bash terminal in your browser.

**Step 2 – Run a simple command** Type the following **mistyped command** and press Enter:

```bash
psd
```

You should see something like:

```bash
root@xxxx:~# psd
bash: psd: command not found
root@xxxx:~#
```

**Step 3 – Ask for help** Copy and paste what appeared in your terminal, then write to the AI:

```javascript
I ran `psd` in Bash and got `bash: psd: command not found`. 
Can you explain what this means and how I could fix it?
```

### Expected Outcome

* The AI explains that the shell doesn’t recognize the command because it’s mistyped or missing.
* You learn to describe what you did and what you saw before asking for help a key debugging habit.

---

### 4. Describe and Diagnose a Simple Error <a name='subparagraph4'></a>

### Objective

Learn how to describe clearly what went wrong and ask the AI for a small, safe plan to find out why **without fixing anything yet**.

### Context

In the previous task, you ran a command like `psd` and saw an error message such as:

```bash
bash: psd: command not found
```

Now, you’ll practice explaining what happened and asking the companion for tiny tests to understand **why** it failed.

### Instructions

**Step 1 – Describe what you expected** Write what you thought would happen.

Example:

```bash
I thought the command would list something on the screen.
```

**Step 2 – Copy exactly what happened** Paste the exact line you saw in your terminal.

Example:

```bash
bash: psd: command not found
```

**Step 3 – Share your guess** Say what you think went wrong, even if you’re unsure.

Example:

```bash
Maybe I typed the command wrong.
```

**Step 4 – Ask to the assistant for help** Request 2–3 very small checks to understand the problem.

Example:

```vbnet
Can you give me 2 or 3 small checks to understand why Bash says “command not found”?
```

### Expected Outcome

* You write a **short, clear message** describing the error in your own words.
* The AI gives you **a few simple checks** to understand what the message means.
* You start building a habit of **explaining before fixing**, which is key in debugging.

### Quick Rubric (Self‑Check)

* Did I explain what I expected?
* Did I copy the exact message?
* Did I make one simple guess?
* Did I ask for **checks**, not fixes?

---

### 5. Clarify Two Similar Concepts <a name='subparagraph5'></a>

### Objective

Learn how to tell to the AI that two words or ideas seem similar, and ask for a **clear, beginner‑friendly distinction** between them when to use one or the other.

This helps you avoid confusion when reading documentation, tutorials, or code comments.

### Context

Sometimes, two technical terms look or sound almost the same. For example:

* “**Design prompting**” vs “**Optimization prompting**”
* “**Variable**” vs “**Constant**”
* “**Command**” vs “**Function**”

When you’re learning, it’s normal not to know which one to use. The Companion can help by explaining the difference in plain language and giving a simple “when to use” rule.

### Instructions

**Step 1 – Write the two terms**

Example:

```undefined
design prompting vs optimization prompting
```

**Step 2 – Explain what you currently think each means**

Example:

```csharp
I think “design prompting” is about writing new prompts,  
and “optimization prompting” means improving an existing one.
```

**Step 3 – Ask AI for a clear distinction**

Example:

```sql
Can you explain the difference between design prompting and optimization prompting in simple words?  
When should I use each one?
```

### Expected Outcome

* A short, **side‑by‑side comparison** of the two terms.
* A simple “when to use” explanation that you can remember later.
* More confidence in recognizing similar terms in documentation or projects.

### Quick Rubric (Self‑Check)

* Did I name exactly two terms?
* Did I explain what I *think* they mean?
* Did I ask for a **plain difference** and **when to use** each (no code)?

### Common Mistakes

* Asking for code or long examples.
* Forgetting to share what you already think.
* Requesting complex or overly detailed answers instead of clear comparisons.

---

### 6. Ask AI to Review Your Thinking <a name='subparagraph6'></a>

### Objective

Confirm that you really understand AI advice before taking action. Learn to **summarize**, **plan your next step**, and **test your reasoning** with a tiny example.

### Instructions

**Step 1 – Summarize what you understood**

Write in your own words what you think the Companion meant.

Example:

```css
I understood that “command not found” means Bash can’t find the program I typed.
```

**Step 2 – Say what you think the next step is and why**

Example:

```sql
I think I should check if the program exists using `which psd`.
```

**Step 3 – Add one small example or output** Use a simple case that supports your idea.

Example:

```bash
When I type `which ls`, it shows /bin/ls, so it’s installed.
```

**Step 4 – Ask to review your reasoning**

Example:

```kotlin
Can you confirm if this reasoning makes sense or if I’m missing something?
```

### Expected Outcome

* A short, confident summary of your understanding.
* One clear next step with reasoning.
* A small example to illustrate your thinking.
* Feedback from the AI before moving forward.

### Quick Rubric (Self‑Check)

* Did I restate what I learned in my own words?
* Did I explain my next step and why?
* Did I include a simple example?
* Did I ask the AI for a review before acting?

---

### 7. Use the AI to Investigate an Environment Issue <a name='subparagraph7'></a>

### Objective

Learn how to ask for help when your code suddenly stops working not because of your code, but because something changed in your **environment** (like missing libraries or version mismatches).

### Instructions

**Step 1 – Imagine this situation** You’re working on a small Python project. Last week, your script ran fine, but today it shows this error:

```vbnet
ModuleNotFoundError: No module named 'requests'
```

You didn’t change the code. That usually means something changed in your setup maybe a missing package or a new virtual environment.

**Step 2 – Tell what’s happening**

Write a short message that includes:

* What you **expected** to happen.
* What **actually** happened (copy the error).
* Why you think it’s an **environment** problem.

Example:

```vbnet
Expected: my script prints some data.
Actual: it crashes with “ModuleNotFoundError: No module named 'requests'”.
I think it’s an environment issue because the same code worked yesterday.
```

**Step 3 – Ask how to check and fix it safely**

Ask for:

* A few **small checks** to confirm it’s really an environment issue.
* A **simple, safe fix** (like reinstalling or using a virtual environment).
* **One quick command** to verify that it works again.

Example prompt:

```diff
Can you give me:
- a few small checks to confirm it’s the environment,
- an easy fix,
- and one command to test if it works again?
```

**Step 4 – Ask follow‑up questions if needed** If the AI answer is too technical, ask for a **simpler explanation** in your own words.

### Expected Outcome

* A short list of **checks** to confirm the issue.
* A **safe, minimal fix** for your environment.
* **One verification command** to ensure your setup works again.

### Quick Rubric (Self‑Check)

* Did I explain what I expected and what happened?
* Did I copy the exact error message?
* Did I ask for checks and a fix, not just the solution?
* Did I ask for clarification when needed?

---

### 8. Understand a Compilation Error <a name='subparagraph8'></a>

### Objective

Learn how to use AI to understand a confusing **compiler error message** what it means, what usually causes it, and what to check next.

### Instructions

**Step 1 – Imagine this situation** You try to compile a small C program, but instead of running, you get an error like this:

```vbnet
error: undefined reference to 'main'
```

or

```go
error: expected ';' before 'return'
```

These errors can look scary, but they often mean something simple a missing semicolon, a typo, or a wrong file setup.

**Step 2 – Tell what happened** Write a short message that includes:

* The **exact error message** you saw.
* What you were trying to do (for example, “compile my Hello World program”).

**Step 3 – Ask to explain**

Ask the AI to tell you:

* What this error message **means** in plain English.
* The most common **causes** of this kind of error.
* What you should **check next** (without fixing it yet).

**Example prompt to use**

```vbnet
Error: undefined reference to 'main'
I was trying to compile my first C program.
Can you explain what this error means, what might cause it, and what I should check next?
```

### Expected Outcome

* You understand **why** the compiler shows this error.
* You learn what to **inspect** before trying to fix it.
* You start recognizing common compiler error patterns.

---

### 9. Investigate a Segmentation Fault <a name='subparagraph9'></a>

### Objective

Learn how to understand and investigate a **segmentation fault**, a common crash when a program tries to access memory it shouldn’t.

### Context

You try to run this simple C program:

```c
#include <stdio.h>
#include <math.h>

int main(void) {
    int x = 49;
    printf("%i \n", char(x));
    return 0;
}
```

When you compile and run it, the program **crashes** and prints:

```java
Segmentation fault (core dumped)
```

This means the program tried to use memory incorrectly but you don’t yet know why.

### Instructions

**Step 1 – Describe what happened to the AI**

Include:

* What you **expected** to happen (e.g., “print a number”).
* What **actually** happened (the segmentation fault message).
* What you **think** might have caused it (a simple hypothesis, even if unsure).

**Step 2 – Ask the Companion to help you investigate**

Request:

* A few **tiny, safe checks** you can do to confirm the cause.
* A short explanation of **why segmentation faults happen** in general.

**Step 3 – Focus on understanding first**

Do **not** ask for a fix yet aim to understand the cause step by step.

**Example prompt to use**

```vbnet
Expected: print a number.
Actual: Segmentation fault (core dumped).
I think it might be because of how I used 'char(x)'.
Can you explain what a segmentation fault means and give me small checks to confirm the cause?
```

### Expected Outcome

* You understand what a segmentation fault is and **why** it happened.
* You receive a few **simple checks** to confirm your hypothesis safely.
* You learn to slow down and investigate, not just patch.

---

### 10. Decode a Shell Script Error <a name='subparagraph10'></a>

### Objective

Learn how to ask for help when a **small script doesn’t run as expected**, even if you don’t understand the error message.

### Context

You create a small script called `hello.sh` that should say hello to someone:

```sh
#!/bin/sh
echo "Hello, $name!"
```

Then you try to run it like this:

```undefined
sh hello.sh
```

…but instead of seeing:

```undefined
Hello, Alex!
```

you get:

```undefined
Hello, !
```

It printed nothing after “Hello,” because the script doesn’t know who `$name` is yet. That’s a very common beginner mistake the program didn’t crash, but it didn’t behave as expected either.

### Instructions

**Step 1 – Explain what you expected vs what happened**

Example:

```makefile
Expected: Hello, Alex!
Actual: Hello, !
```

**Step 2 – Share what you think might be wrong**

Example:

```bash
Maybe the script doesn’t know who Alex is.
```

**Step 3 – Ask to help you understand**

Request:

* Why the result is empty.
* How scripts get information (like a name).
* What to check next, without writing new code yet.

**Example prompt to use**

```vbnet
Expected: Hello, Alex!
Actual: Hello, !
I think the script doesn’t know what $name is.
Can you explain why this happens and what I should check next?
```

### Expected Outcome

* You understand that variables need to be **defined or passed** before use.
* You learn that describing **expected vs actual** helps identify issues quickly.
* You see that **not all errors are crashes** some are just missing information.

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)

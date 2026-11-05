<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# Large Language Models (LLMs): Models, Capabilities, and Trade-offs

## Table of Contents :

  - [0. Observing Differences Between Models](#subparagraph0)
  - [1. Comparing Models on a Software-Oriented Task](#subparagraph1)
  - [2. Observing Failure Modes and Hallucinations](#subparagraph2)
  - [3. Running a Local LLM with Ollama](#subparagraph3)
  - [4. Comparing Local and Remote Models](#subparagraph4)
  - [5. Choosing the Right Model for the Job](#subparagraph5)
  - [6. Concept Validation Quiz](#subparagraph6)
## Introduction and Context

Large Language Models (LLMs) are not interchangeable. Even when given the same prompt, different models can produce outputs that vary significantly in clarity, depth, tone, assumptions, and reliability.

As a developer, it is important to understand that:

* An AI tool is not a single, uniform system
* Model choice influences results as much as prompt quality
* Platforms expose different models with different defaults
* Some models run remotely, while others can run locally with hardware constraints

This project focuses on **comparing different LLMs in practice**, using the same prompts across multiple models and platforms. You will also explore the feasibility of running open-source models locally, while explicitly considering installation and compute limitations.

The goal is not to find “the best model”, but to develop **judgment** about which model is appropriate for a given task and context.

---

## Learning Objectives

By completing this project, you should be able to:

* Explain, at a high level, what an LLM is and how it differs from other generative models.
* Distinguish between a model and the platform that exposes it.
* Compare outputs from different LLMs using identical prompts.
* Identify strengths, weaknesses, and failure modes of different models.
* Understand trade-offs between local and remote models.
* Reason about hardware, memory, and system constraints.
* Make informed decisions about model suitability for specific tasks.

---

## Resources

Use the **Models, LLMs, and Platforms** resources provided for this project before starting the tasks.

You are not expected to memorize terminology.
You are expected to **apply the concepts** when comparing models and interpreting results.

---

## General Requirements

* Always use **the same prompt** when comparing models.
* Focus on **differences and trade-offs**, not on correctness.
* You are not expected to tune or optimize models.
* If your system cannot support local models, documenting the limitation is acceptable.
* All prompts and reflections must be written in your own words.


## Task
### 0. Observing Differences Between Models <a name='subparagraph0'></a>

### Scenario

You are evaluating AI tools to help explain technical concepts to beginners. Before choosing one, you want to see how different models behave when given the same instruction.

**Suggested platforms / models**

Use **at least two**, preferably three, from this list:

* ChatGPT (OpenAI, free tier)
* Gemini (Google AI Studio, free tier)
* Claude (Anthropic, free tier)
* Grok (free tier)
* lmarena.ai (blind comparison)

**Prompt to use (as-is)**

```csharp
Explain what a pointer is in simple terms.
```

**Task**

Compare the outputs and observe:

* Tone and verbosity
* Assumptions about prior knowledge
* Structure and clarity
* Whether limitations or caveats are mentioned

Then write **your own refined version of the prompt** that:

* Clearly defines the audience
* Narrows the scope

Run the refined prompt against the same platforms and compare again.

---

### 1. Comparing Models on a Software-Oriented Task <a name='subparagraph1'></a>

### Scenario

You want to understand a small shell script before deciding whether to run it.

```bash
#!/bin/bash

for f in *.log
do
    grep "ERROR" "$f" >> errors.txt
done
```

**Suggested platforms / models**

Choose two from:

* ChatGPT
* Gemini
* Claude
* Grok
* lmarena.ai

**Prompt to use (as-is)**

```kotlin
Review this script and explain what it does.
```

**Task**

Compare:

* Precision of explanation
* Whether edge cases or risks are mentioned
* Whether assumptions are explicit or implicit

Then write **your own improved prompt** reflecting the scenario (for example, deciding if it is safe to run) and compare again.

---

### 2. Observing Failure Modes and Hallucinations <a name='subparagraph2'></a>

### Scenario

You encounter a warning message with little context:

```vbnet
warning: implicit declaration of function
```

**Suggested platforms / models**

Use:

* One stronger general-purpose model (ChatGPT, Claude, or Gemini)
* One alternative model (Grok or lmarena.ai)

**Prompt to use (as-is)**

`` What does this warning mean?`

**Task**

Observe:

* Whether explanations are generic or specific
* Whether details are invented
* Whether the model asks for missing context

Then write a **refined prompt** adding realistic context inferred from the scenario, and compare again.

---

### 3. Running a Local LLM with Ollama <a name='subparagraph3'></a>

### Scenario

You want to experiment with open-source LLMs running locally.

**Suggested local models (start small)**

Choose **one or two** from this list:

* `phi-3:mini`
Very small and fast; often insufficient for reasoning-heavy tasks
* `mistral:7b`
Balanced baseline; commonly usable on modest hardware
* `llama3:8b`
More capable but heavier; may stress limited systems

Some models are intentionally included even if they may be:

* too limited to be useful
* too heavy for your machine

Discarding a model based on constraints is part of the task.

**Task**

If your system allows:

* Install Ollama
* Download at least one suggested model
* Run a simple prompt and observe behavior

If installation is not possible:

* Identify the limiting factor (RAM, OS, permissions, CPU/GPU)
* Review model requirements and reflect on feasibility

---

### 4. Comparing Local and Remote Models <a name='subparagraph4'></a>

### Scenario

You are deciding whether a local model could replace or complement a cloud-based tool.

**Suggested comparison**

* One local model (if available)
* One remote model (ChatGPT, Gemini, Claude, or Grok)

**Prompt to use**

```bash
Explain the risks of running a shell command you do not fully understand.
```

**Task**

Compare:

* Depth and clarity
* Caution and risk awareness
* Responsiveness
* Practical limitations

---

### 5. Choosing the Right Model for the Job <a name='subparagraph5'></a>

### Scenario

Another student asks which AI model they should use for different tasks.

**Task**

Based on your observations:

* Identify tasks where a lightweight local model is sufficient
* Identify tasks that require a stronger remote model
* Identify tasks where using an LLM is inappropriate

Justify your reasoning using examples from previous tasks.

---

### 6. Concept Validation Quiz <a name='subparagraph6'></a>

### Introduction to the Evaluation

This final task validates your understanding of the **core concepts** explored in the LLMs project.

The quiz focuses on:

* Differences between models and platforms
* Why identical prompts produce different outputs
* Model suitability for different tasks
* Local vs remote model trade-offs
* Failure modes and limitations of LLMs

Some questions have **one correct answer**, others have **multiple correct answers**.

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)

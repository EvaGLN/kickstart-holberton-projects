<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# AI Agents in Python: Local Agents, Tools, and Basic Orchestration

## Table of Contents :

  - [0. Create the Project Structure](#subparagraph0)
  - [1. Set Up the Local Model Environment](#subparagraph1)
  - [2. Create Your First Agent](#subparagraph2)
  - [3. Add a Tool to Save Markdown Output](#subparagraph3)
  - [4. Add a Validation Tool](#subparagraph4)
  - [5. Create a Practice Designer Agent](#subparagraph5)
  - [6. Create a Reviewer Agent](#subparagraph6)
  - [7. Build the Sequential Workflow](#subparagraph7)
  - [8. Add Basic Error Handling and Configuration](#subparagraph8)
  - [9. Complete the README and Reflection](#subparagraph9)
  - [10. One-Step Revision](#subparagraph10)
  - [11. Final Quiz](#subparagraph11)
## Introduction and Context

Artificial intelligence agents are systems that use a language model together with instructions, tools, and execution logic to complete a task in a structured way.

In this project, you will build a small AI agent system using Python. You will start with a single agent, then add deterministic tools, and finally organize multiple agents into a simple workflow where each agent has a specific responsibility.

You will use:

* **Python** as the programming language.
* **Google ADK** to define and run agents.
* **LiteLLM** to connect the agent system with a model provider.
* **Ollama** to run a small language model locally.

The default setup uses a local model through Ollama. If you already have access to another model provider, such as Gemini, OpenAI, Claude, or another LiteLLM-compatible provider, you may use it instead. Your project must still be documented clearly so that the chosen provider and configuration can be understood.

The final result will be a small **AI Study Guide Generator**. The system will receive a programming topic and generate a Markdown study guide with an explanation, key concepts, an example, a practice exercise, common mistakes, and review comments.

---

### General Objective

The objective of this project is to introduce the basic development of AI agents through a practical Python application that uses local model execution, deterministic tools, and simple multi-agent orchestration.

### Skills You Will Develop

By completing this project, you will practice:

* Creating and configuring AI agents.
* Writing clear agent instructions.
* Connecting an agent system to a local language model.
* Defining deterministic tools that agents can use.
* Separating responsibilities across multiple agents.
* Passing information between steps in a workflow.
* Generating structured Markdown output.
* Validating generated content using programmatic checks.
* Documenting setup, execution, limitations, and design decisions.

---

## Learning Objectives

By the end of this project, you should be able to:

1. Explain the difference between a direct LLM call and an AI agent.
2. Create a basic AI agent using Python and Google ADK.
3. Configure an agent to use a local model through LiteLLM and Ollama.
4. Define Python functions that can be used as agent tools.
5. Use deterministic tools to save and validate generated output.
6. Design agents with specific roles and clear responsibilities.
7. Build a sequential workflow involving multiple agents.
8. Identify common risks in agent behavior, such as vague instructions, missing structure, hallucinated details, and inconsistent outputs.
9. Document how to run and validate an AI agent project.

---

## Resources

Use the official documentation and references for the tools used in this project:

* Google ADK documentation.
* LiteLLM documentation.
* Ollama documentation.
* Python virtual environment documentation.
* Python file handling documentation.
* Markdown syntax reference.

You are expected to consult documentation, test small examples, and adapt your implementation based on what you observe.

- [Python - Agent Development Kit](/rltoken/wBtHrBGPEyLCAOfQ0J_ljw)
- [LiteLLM - Agent Development Kit (ADK)](/rltoken/C53kBsfy3-J8YpFrH85HUA)
- [Introduction - Ollama](/rltoken/dwB4F_FDxWn6zZg2o7WvjQ)
- [Ollama - Agent Development Kit (ADK)](/rltoken/ZRP9JLxk12X7DQoOWyqZSg)

---

### General Requirements

Your repository must include:

```text
ai-agents-intro/
├── agents/
│   ├── explainer_agent.py
│   ├── practice_designer_agent.py
│   └── reviewer_agent.py
├── tools/
│   ├── file_writer.py
│   └── validation.py
├── output/
│   └── study_guide.md
├── data/
│   └── topic_examples.json
├── .env.example
├── .gitignore
├── requirements.txt
├── README.md
└── main.py
```

Your project must meet the following requirements:

* The project must run locally.
* The project must be completed individually.
* The repository must include clear setup instructions.
* API keys, tokens, and secrets must not be committed.
* The selected model provider must be documented.
* The project must include at least three agents.
* The project must include at least two deterministic Python tools.
* The final output must be saved as a Markdown file.
* The README must include usage instructions, examples, and a short reflection.
* Each task must be validated using the provided self-validation checklist.

---

## Project Scenario

You will build an **AI Study Guide Generator**.

The system receives a programming topic such as:

```text
Python decorators
```

It must generate a Markdown study guide containing:

* Topic.
* Simple explanation.
* Key concepts.
* Example.
* Practice exercise.
* Common mistakes.
* Review comments.
* Final summary.

The system should not only generate text. It should use agents with different responsibilities and tools that perform deterministic actions, such as saving files and validating required sections.

### How to Work Through the Tasks

Each task builds on the previous one. Do not skip ahead before validating that the current step works.

For each task:

1. Read the context.
2. Review the suggested resources, if provided.
3. Build a small working version first.
4. Test it with simple inputs.
5. Update your documentation.
6. Complete the self-validation checklist.

Some tasks include small snippets. These snippets are not full solutions. They are meant to show the direction of the implementation, naming style, or expected structure. You must adapt them to your own project.


## Task
### 0. Create the Project Structure <a name='subparagraph0'></a>

### Context

Before implementing agents, you need a clean project structure. Agent-based applications can become difficult to maintain if all logic is placed in a single file. In this project, agents, tools, data, and output files should be separated from the beginning.

### Instructions

Create the project directory and the initial files.

Your structure should include:

```text
agents/
tools/
output/
data/
README.md
requirements.txt
.env.example
.gitignore
main.py
```

You do not need to implement the full logic yet. At this stage, focus on creating a structure that will support the rest of the project.

### Expected Result

Your repository has a clear structure with separate locations for agents, tools, generated output, and project documentation.

### Hints

* Keep Python modules small and focused.
* Use empty `__init__.py` files if you want to treat directories as packages.
* Add `.env` to `.gitignore`.
* Do not commit generated virtual environment folders.

---

### 1. Set Up the Local Model Environment <a name='subparagraph1'></a>

### Context

An agent cannot work without a model. In this project, the model runs locally through Ollama. Your Python code will not call Ollama directly in every step. Instead, ADK will use LiteLLM as the connector between the agent and the selected model.

This separation matters because the agent framework, the model connector, and the model runtime are different parts of the system:

```text
Google ADK  →  LiteLLM  →  Ollama  →  Local model
```

If one part is misconfigured, the agent may fail even if the other parts are installed correctly.

### Instructions

Set up your Python environment and local model provider.

You must:

1. Create and activate a Python virtual environment.
2. Install the required Python dependencies.
3. Install Ollama.
4. Pull a small local model.
5. Confirm that the model responds locally.
6. Document your setup in `README.md`.

Your `requirements.txt` should include the dependencies needed to run your project.

Your `.env.example` should document the configuration variables your project expects.

### Expected Result

You can run a local model and confirm that it responds to a basic prompt.

### Hints

* Start with the smallest model that gives acceptable results on your machine.
* If a model is too slow, try a smaller one.
* Use official documentation instead of relying only on copied commands.
* Keep your real `.env` file local and untracked.
* Your `.env.example` should show variable names but not real secrets.

### Reference Snippet

This is not a complete setup script. It shows the kind of environment variables you may need to document:

```bash
OLLAMA_API_BASE=http://localhost:11434
MODEL_NAME=ollama_chat/<your-local-model-name>
```

Your actual model name depends on the model you pull with Ollama.

### Additional Hint

After pulling a model, test it directly with Ollama before connecting it to ADK. If the model does not respond outside your Python project, debugging the agent code will be harder.

---

### 2. Create Your First Agent <a name='subparagraph2'></a>

### Context

A basic agent combines three essential elements:

* A model.
* A role.
* Instructions.

The model generates text, but the role and instructions guide how the model should behave. Vague instructions usually produce vague outputs. Clear instructions make the agent easier to test, reuse, and improve.

Use the ADK documentation to review how agents are defined and how model configuration is passed to an agent. The ADK Ollama documentation includes an example of using `LiteLlm(model="ollama_chat/...")` when connecting an ADK agent to an Ollama-hosted model.

### Instructions

Create an **Explainer Agent**.

The agent must receive a topic and produce:

* A short explanation.
* A list of key concepts.
* One simple example.

Create this agent in:

```text
agents/explainer_agent.py
```

Then update `main.py` so that you can run the agent from the command line or from a simple script execution.

Test the agent with at least two topics.

Example topics:

```text
Python decorators
Python list comprehensions
HTTP status codes
```

### Expected Result

Running your project with a topic produces a short structured explanation.

### Hints

* Avoid giving the agent too many responsibilities.
* Write instructions that define the expected structure of the response.
* Ask for Markdown output early; it will help later tasks.
* Test with both easy and moderately difficult topics.
* Local models may produce inconsistent formatting, so keep instructions simple.

### Reference Snippet

This snippet shows the expected shape of the configuration. It is intentionally incomplete:

```python
from google.adk.agents import Agent
from google.adk.models.lite_llm import LiteLlm

explainer_agent = Agent(
    name="explainer_agent",
    model=LiteLlm(model="ollama_chat/<your-model-name>"),
    instruction="Explain programming topics clearly for beginner students."
)
```

You must adapt this to your project structure and include the behavior required by the task.

### Additional Hint

Do not start with a complex agent. First, make sure one agent can receive a topic and return a structured answer. Complexity should be added only after the basic path works.

---

### 3. Add a Tool to Save Markdown Output <a name='subparagraph3'></a>

### Context

A tool is regular code that performs a specific action. In an agent system, tools are useful because they make some parts of the workflow deterministic.

For example, a model may generate different text each time, but a file-writing function should behave predictably: given a path and content, it should write the file or return a clear error.

### Instructions

Create a function named:

```text
save_markdown_file()
```

Place it in:

```text
tools/file_writer.py
```

The function should receive:

* A file path.
* Markdown content.

It should write the content to disk and return a useful result, such as the saved file path or a success message.

Use this tool to save the output generated by your Explainer Agent.

### Expected Result

After running the project, a Markdown file is created inside the `output/` directory.

### Hints

* Make sure the `output/` directory exists before writing the file.
* Handle simple file-writing errors gracefully.
* Keep the tool independent from the agent framework.
* Test the function directly before connecting it to the agent flow.

### Reference Snippet

This snippet shows the expected function direction without giving the full implementation:

```python
from pathlib import Path

def save_markdown_file(file_path: str, content: str) -> str:
    path = Path(file_path)
    # Ensure the parent directory exists.
    # Write the Markdown content.
    # Return a useful message or the saved path.
```

### Additional Hint

Test this function independently before connecting it to the agent workflow. If the tool does not work by itself, it will be harder to debug once it is called from the agent system.

---

### 4. Add a Validation Tool <a name='subparagraph4'></a>

### Context

Generated output can be incomplete or poorly structured. A validation tool does not judge whether the explanation is perfect, but it can check whether the required sections exist.

This is a useful pattern in AI applications: use the model for flexible generation, and use deterministic code for structural checks.

### Instructions

Create a function named:

```text
validate_required_sections()
```

Place it in:

```text
tools/validation.py
```

The function should receive Markdown content and check for the required sections:

```text
Topic
Simple Explanation
Key Concepts
Example
Practice Exercise
Common Mistakes
Review Comments
Final Summary
```

The function should return:

* Whether the content is valid.
* Which sections are missing, if any.

Use this tool after generating the Markdown output.

### Expected Result

Your project can check whether a generated study guide contains all required sections.

### Hints

* Start with a simple string-based validation.
* You do not need to understand the meaning of each section.
* Check for headings consistently.
* Design your agent prompts so that generated headings match the validator.
* Keep validation strict enough to be useful but simple enough to maintain.

### Reference Snippet

This snippet shows one possible validation direction:

```python
REQUIRED_SECTIONS = [
    "Topic",
    "Simple Explanation",
    "Key Concepts",
    "Example",
    "Practice Exercise",
    "Common Mistakes",
    "Review Comments",
    "Final Summary",
]

def validate_required_sections(markdown: str) -> dict:
    missing = []
    # Check whether each required section appears in the Markdown.
    # Return a dictionary with validation status and missing sections.
```

### Additional Hint

Make your validator and your agent prompts agree on the same section names. If the validator expects `Simple Explanation` but the agent generates `Explanation`, your validation may fail even when the content is reasonable.

---

### 5. Create a Practice Designer Agent <a name='subparagraph5'></a>

### Context

A multi-agent system is useful when different parts of a task require different responsibilities. The Practice Designer Agent should not explain the topic again. Its purpose is to create an exercise based on the explanation produced earlier.

This keeps each agent focused and makes the workflow easier to understand.

### Instructions

Create a **Practice Designer Agent**.

Place it in:

```text
agents/practice_designer_agent.py
```

The agent must receive:

* The original topic.
* The explanation generated by the Explainer Agent.

It must produce:

* A practice exercise.
* Expected input, if applicable.
* Expected output, if applicable.
* One or two hints.

### Expected Result

The system can generate a practice exercise based on the topic and explanation.

### Hints

* The agent should not rewrite the full explanation.
* Use the previous agent’s output as context.
* Keep the exercise small enough for a beginner to attempt.
* Ask for practical and concrete exercises.
* Avoid exercises that require large applications or external services.

### Reference Snippet

Use this as a prompt-design reference, not as a full solution:

```text
You are a practice designer agent.
Your task is to create a short beginner-friendly exercise based on the topic and explanation provided.
Do not rewrite the full explanation.
Return only the exercise, expected input/output when relevant, and one or two hints.
```

### Additional Hint

If the exercise is too large, the study guide becomes less useful. Prefer small exercises that can be completed in 10 to 20 minutes.

---

### 6. Create a Reviewer Agent <a name='subparagraph6'></a>

### Context

A reviewer agent adds a quality-control step. Its role is not to produce the whole answer again, but to inspect the current draft and identify weaknesses.

This is an important design distinction. If every agent tries to solve the entire task, the workflow becomes repetitive and harder to control.

### Instructions

Create a **Reviewer Agent**.

Place it in:

```text
agents/reviewer_agent.py
```

The agent must receive the current draft of the study guide and produce:

* Missing information.
* Ambiguous or unclear explanations.
* Suggestions for improvement.
* A short approval or revision recommendation.

The Reviewer Agent should not generate a completely new guide. Its role is to review and comment.

### Expected Result

The system can generate review comments for a draft study guide.

### Hints

* Give the reviewer a critical but constructive role.
* Ask it to focus on structure, clarity, and usefulness.
* Do not let the reviewer replace the other agents.
* Keep the review short and actionable.

### Reference Snippet

Use this as a prompt-design reference:

```text
You are a reviewer agent.
Review the draft study guide for clarity, completeness, and usefulness.
Identify missing or unclear parts.
Provide short, actionable suggestions.
Do not rewrite the entire guide.
```

### Additional Hint

A good reviewer output should be specific. "Improve the explanation" is too vague. "The example does not show the function call" is more useful.

---

### 7. Build the Sequential Workflow <a name='subparagraph7'></a>

### Context

Sequential orchestration means that each step depends on previous results. In this project, the explanation should influence the practice exercise, and the draft guide should influence the review.

The goal is to build a simple pipeline where each component has a clear input and output.

### Instructions

Update `main.py` so that the system runs in this order:

```text
Topic input
↓
Explainer Agent
↓
Practice Designer Agent
↓
Draft Study Guide
↓
Reviewer Agent
↓
Final Markdown Assembly
↓
Validation Tool
↓
Save Markdown Tool
```

The final Markdown file must include:

```text
# Topic

## Simple Explanation

## Key Concepts

## Example

## Practice Exercise

## Common Mistakes

## Review Comments

## Final Summary
```

### Expected Result

Running the project produces a complete Markdown study guide and saves it in the `output/` directory.

### Hints

* Build the final Markdown content in one place.
* Keep agent execution separate from file writing.
* Print useful progress messages while running the workflow.
* If the validator fails, display the missing sections.
* Do not try to solve every quality issue automatically.

### Reference Snippet

This pseudocode shows the workflow shape, not the exact implementation:

```python
topic = get_topic_from_user()

explanation = run_explainer_agent(topic)

practice = run_practice_designer_agent(
    topic=topic,
    explanation=explanation,
)

draft = assemble_markdown(
    topic=topic,
    explanation=explanation,
    practice=practice,
)

review = run_reviewer_agent(draft)

final_markdown = assemble_final_markdown(
    draft=draft,
    review=review,
)

validation_result = validate_required_sections(final_markdown)

save_markdown_file("output/study_guide.md", final_markdown)
```

### Additional Hint

Do not hide all logic inside one large function. The workflow should be easy to read from `main.py`.

---

### 8. Add Basic Error Handling and Configuration <a name='subparagraph8'></a>

### Context

Agent projects often fail because of configuration problems, not because of agent logic. Missing environment variables, an unavailable local model, or an empty input can stop the workflow before the agents run.

Good error messages help users understand what failed and what they should check.

### Instructions

Improve your project so that it handles common problems:

* Missing environment variables.
* Ollama not running.
* Model not available.
* Empty topic input.
* File-writing errors.
* Validation failure.

Update your README with troubleshooting notes.

### Expected Result

The project gives understandable feedback when common problems occur.

### Hints

* You do not need complex exception handling.
* Start by checking input before running the agents.
* Use readable error messages.
* Include examples of common failures in the README.
* Avoid hiding exceptions completely; they are useful during development.

### Reference Snippet

This snippet shows the kind of check you should add:

```python
if not topic.strip():
    raise ValueError("Topic cannot be empty.")
```

For configuration, prefer readable checks over silent failures.

### Additional Hint

Do not catch every exception and replace it with a generic message. During development, detailed errors are useful. Handle the most common expected problems clearly.

---

### 9. Complete the README and Reflection <a name='subparagraph9'></a>

### Context

A working project is incomplete if other people cannot understand how to run it, what it does, and what its limitations are. Documentation is especially important in AI projects because behavior may vary depending on the model and prompts used.

### Instructions

Update `README.md` with the following sections:

```text
# AI Agents in Python

## Description

## Requirements

## Setup

## Configuration

## How to Run

## Example Input

## Example Output

## Project Structure

## Agents

## Tools

## Self-Validation Checklist

## Reflection

## Known Limitations
```

In the Reflection section, answer:

1. What is the difference between a direct LLM call and an AI agent?
2. What role does each agent have in your system?
3. What role does each tool have in your system?
4. What was the most difficult part of the project?
5. What limitation did you observe when using your selected model?

### Expected Result

Your README explains the project clearly enough for another student or mentor to run it.

### Hints

* Include commands only after testing them.
* Do not include real API keys.
* Keep the example output short.
* Be specific about limitations.
* Mention the model you used and any relevant hardware constraints.

---

### 10. One-Step Revision <a name='subparagraph10'></a>

### Context

Sometimes generated content is missing required sections. You can improve the workflow by allowing one controlled revision attempt.

This is optional because revision loops add complexity and can easily become hard to control.

### Instructions

Add a single revision step:

```text
Generate study guide
↓
Validate required sections
↓
If sections are missing, ask an agent to revise once
↓
Validate again
↓
Save final version
```

Rules:

* Only one revision attempt is allowed.
* Save the first draft and the final version.
* Display whether the final version passed validation.

### Expected Result

The project can attempt one controlled improvement when the first output is incomplete.

### Hints

* Do not create an infinite loop.
* Pass the missing sections to the revision prompt.
* Keep the revision focused only on missing structure.
* Save files with clear names, such as `study_guide_draft.md` and `study_guide_final.md`.

---

### 11. Final Quiz <a name='subparagraph11'></a>

The final quiz will validate your understanding of the core concepts practiced in this project.

You should be prepared to answer questions about:

* What an AI agent is.
* The difference between a direct LLM call and an agent.
* The role of instructions in agent behavior.
* The purpose of tools in an agent system.
* The difference between model-generated output and deterministic tool output.
* Why agent responsibilities should be specific.
* What sequential orchestration means.
* How information can be passed between agents.
* Why validation checks are useful.
* What risks appear when prompts or roles are vague.
* Why local model behavior may differ from larger hosted models.
* Why API keys and secrets must not be committed.
* What information belongs in a useful README.

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)

<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# MCP Servers in Python: Tools, Resources, and Agent Integration

## Table of Contents :

  - [0. Create the Project Structure](#subparagraph0)
  - [1. Explain the MCP Architecture in Your README](#subparagraph1)
  - [2. Create a Basic FastMCP Server](#subparagraph2)
  - [3. Create the Local Topic Dataset](#subparagraph3)
  - [4. Add Your First MCP Tool](#subparagraph4)
  - [5. Add a Topic Details Tool](#subparagraph5)
  - [6. Add a Read-Only MCP Resource](#subparagraph6)
  - [7. Test the Server with MCP Inspector or a FastMCP Client](#subparagraph7)
  - [8. Connect the MCP Server to a Simple Agent](#subparagraph8)
  - [9. Inspect or Configure a Third-Party MCP Server](#subparagraph9)
  - [10. Complete Documentation and Reflection](#subparagraph10)
  - [11. Optional Challenge - Add a Prompt Template](#subparagraph11)
  - [12. Final Quiz](#subparagraph12)
## Introduction and Context

Modern AI agents are more useful when they can interact with external systems in a controlled and structured way. However, connecting each agent directly to every external tool, API, file system, or database can quickly become difficult to maintain.

The **Model Context Protocol**, usually called **MCP**, provides a standard way for AI applications and agents to connect to external capabilities. Instead of building a custom integration for every tool, developers can expose capabilities through an MCP server, and compatible clients can discover and use those capabilities.

In this project, you will build a simple MCP server using **FastMCP**. Your server will expose programming study data through MCP tools and resources. Then, you will create a small agent or client that connects to your MCP server and uses it to answer questions.

You will also inspect or configure an MCP server developed by a third party, so you can understand how existing MCP servers are installed, connected, and reviewed before use.

---

## General Objective

The objective of this project is to introduce the Model Context Protocol through a practical Python implementation where students build, test, and consume a simple MCP server.

---

## Skills You Will Develop

By completing this project, you will practice:

* Explaining the purpose of MCP.
* Identifying the roles of MCP hosts, clients, and servers.
* Creating a local MCP server with FastMCP.
* Exposing Python functions as MCP tools.
* Exposing read-only data as MCP resources.
* Testing an MCP server with development tools.
* Connecting a small agent or client to an MCP server.
* Reviewing the risks of using third-party MCP servers.
* Documenting setup, available tools, resources, limitations, and safety considerations.

---

## Learning Objectives

By the end of this project, you should be able to:

1. Explain what MCP is and why it is useful.
2. Describe the difference between an MCP host, MCP client, and MCP server.
3. Explain the difference between MCP tools and MCP resources.
4. Build a simple MCP server using FastMCP.
5. Expose at least two tools through an MCP server.
6. Expose at least one read-only resource through an MCP server.
7. Test an MCP server before connecting it to an agent.
8. Connect a simple agent or client to a local MCP server.
9. Explain how third-party MCP servers are configured and what should be reviewed before using them.
10. Document MCP server capabilities clearly.

---

## Project Scenario

You will build a **Programming Learning MCP Server**.

The server will expose a small local dataset of programming topics. A connected agent will be able to ask the server for information and use that information to generate a useful response for a student.

Example user request:

```text
I want to study Python decorators. What should I review first?
```

The agent should use the MCP server to retrieve structured information and then produce a student-friendly answer.

Your MCP server should expose capabilities such as:

* Searching available programming topics.
* Retrieving details about a specific topic.
* Suggesting a small practice activity.
* Providing a read-only resource with the available topic catalog.

---

## Resources

### Model Context Protocol

- [What is the Model Context Protocol (MCP)? - Model Context Protocol](/rltoken/Y4UmrOZmACOA5dAlGkrfjA)
- [Architecture overview - Model Context Protocol](/rltoken/o7eMlQouIZ0_tEqH_Mrumg)
- [Build an MCP server - Model Context Protocol](/rltoken/OP-D0tqCMl8ddouk8G98JQ)
- [Quickstart - FastMCP](/rltoken/QSvyaH4Qda_HSoFi8O6DaQ)

> NOTE: FastMCP requires **Python 3.10+**

### Test Your Server

- [MCP Inspector](/rltoken/MCtdMFhzagewpqEjt82m7g)
- [Insomnia](/rltoken/3w-nm2uaVY2dyln4WEt14Q)

---

## General Requirements

Your repository must include:

```text
mcp-intro/
├── server/
│   ├── learning_server.py
│   └── __init__.py
├── client/
│   ├── mcp_client.py
│   ├── agent.py
│   └── __init__.py
├── data/
│   └── topics.json
├── output/
│   └── sample_agent_response.md
├── README.md
├── requirements.txt
├── .env.example
└── .gitignore
```

Your project must include:

* A working FastMCP server.
* At least two MCP tools.
* At least one MCP resource.
* A small local JSON dataset.
* A simple client or agent that connects to the MCP server.
* Documentation explaining how to run and test the server.
* Documentation explaining the exposed tools and resources.
* A short section explaining how to evaluate third-party MCP servers before using them.
* No committed secrets, tokens, or API keys.


## Task
### 0. Create the Project Structure <a name='subparagraph0'></a>

### Context

An MCP project has multiple parts: the server, the client or agent that consumes the server, the data exposed by the server, and the documentation. Keeping these parts separated will make the project easier to understand and debug.

### Instructions

Create the initial repository structure:

```text
server/
client/
data/
output/
README.md
requirements.txt
.env.example
.gitignore
```

Create the following initial files:

```text
server/learning_server.py
client/mcp_client.py
client/agent.py
data/topics.json
```

### Expected Result

Your project has a clear structure separating the MCP server, the consuming client or agent, data files, and generated outputs.

### Hints

* Add `.env` to `.gitignore`.
* Do not commit virtual environment directories.
* Keep the server code independent from the agent code.

---

### 1. Explain the MCP Architecture in Your README <a name='subparagraph1'></a>

### Context

Before writing code, you should understand the basic architecture. MCP is not just a Python library. It is a protocol that defines how AI applications can connect to external capabilities.

The most important roles are:

* **MCP Host:** the AI application that manages the overall interaction.
* **MCP Client:** the component that connects to a specific MCP server.
* **MCP Server:** the program that exposes tools, resources, or prompts.

### Instructions

Add a section to your README named:

```text
## MCP Architecture Summary
```

In that section, explain:

* What MCP is.
* What an MCP host does.
* What an MCP client does.
* What an MCP server does.
* What tools are.
* What resources are.
* Why a server should expose only the capabilities it really needs.

### Expected Result

Your README contains a short explanation of MCP architecture in your own words.

### Task-Specific Resources

Use the MCP introduction and architecture documentation. The architecture documentation explains that an MCP host can connect to one or more MCP servers by creating one MCP client per server.

### Hints

* Do not copy definitions directly.
* Keep the explanation short and practical.
* Use a simple example, such as an agent asking a server for topic information.

---

### 2. Create a Basic FastMCP Server <a name='subparagraph2'></a>

### Context

FastMCP lets you create an MCP server using regular Python code. A server starts as a `FastMCP` instance. You then add capabilities to it, such as tools or resources.

At this stage, your server does not need useful functionality yet. The goal is to create a minimal server that can start successfully.

### Instructions

In `server/learning_server.py`, create a basic FastMCP server named:

```text
Programming Learning Server
```

Add an entry point so the server can run as a script.

### Reference Snippet

This snippet shows the general shape. You must adapt it to your project:

```python
from fastmcp import FastMCP

mcp = FastMCP("Programming Learning Server")

if __name__ == "__main__":
    mcp.run()
```

### Expected Result

You can start the MCP server without errors. Update instructions in your `README.md`.

### Task-Specific Resources

Use the FastMCP quickstart. It shows how to create a `FastMCP` instance and run the server.

### Hints

* Start with the smallest working server.
* Do not add tools until the server runs.
* If you use stdio transport, avoid writing debug output to stdout.

---

### 3. Create the Local Topic Dataset <a name='subparagraph3'></a>

### Context

Your MCP server needs data to expose. For this project, you will use a small local JSON file instead of a database or external API. This keeps the focus on MCP rather than backend infrastructure.

### Instructions

Create `data/topics.json`.

The file should contain at least five programming topics. Each topic should include:

* `id`
* `title`
* `summary`
* `prerequisites`
* `key_concepts`
* `common_mistakes`
* `practice_idea`

Example shape:

```json
{
  "id": "python-decorators",
  "title": "Python Decorators",
  "summary": "A short explanation of what this topic covers.",
  "prerequisites": ["Functions", "Scope"],
  "key_concepts": ["Higher-order functions", "Wrapper functions"],
  "common_mistakes": ["Forgetting to return the wrapper function"],
  "practice_idea": "Create a decorator that logs function calls."
}
```

### Expected Result

Your project includes a small dataset that the MCP server can read.

### Hints

* Keep the data small and readable.
* Use topics you already understand.
* Validate that the JSON file is syntactically correct.
* Avoid making the dataset too large; this is not a data engineering project.

---

### 4. Add Your First MCP Tool <a name='subparagraph4'></a>

### Context

An MCP tool is a callable capability exposed by the server. A client or agent can ask the server to execute the tool with specific inputs.

In this task, you will expose a tool that searches the local topic dataset.

### Instructions

Add a tool named:

```text
search_topics
```

The tool should receive a search query and return matching topics from `data/topics.json`.

The result should include enough information for an agent to decide which topic is relevant.

### Reference Snippet

This snippet shows the direction, not the full solution:

```python
@mcp.tool
def search_topics(query: str) -> list[dict]:
    """Search programming topics by title or keyword."""
    # Load topics from data/topics.json.
    # Return matching topic summaries.
```

### Expected Result

A client can call `search_topics` and receive matching topic information.

### Task-Specific Resources

Use the FastMCP tools documentation. FastMCP exposes functions as executable capabilities for MCP clients, and the quickstart shows the `@mcp.tool` decorator pattern.

### Hints

* Search in the title and key concepts.
* Return a small result instead of the full dataset.
* Handle no-match cases clearly.
* Keep the tool deterministic.

---

### 5. Add a Topic Details Tool <a name='subparagraph5'></a>

### Context

Search results usually provide a summary, not full details. A second tool allows the agent to retrieve complete information about one selected topic.

This models a common MCP pattern: one tool helps discover candidates, and another tool retrieves detailed information.

### Instructions

Add a tool named:

```text
get_topic_details
```

The tool should receive a topic id and return the full topic information.

### Reference Snippet

```python
@mcp.tool
def get_topic_details(topic_id: str) -> dict:
    """Return full information for a topic by id."""
    # Load topics.
    # Find the topic with the requested id.
    # Return the topic or a clear error result.
```

### Expected Result

A client can call `get_topic_details` with a valid topic id and receive full topic data.

### Hints

* Use topic ids instead of titles for exact lookup.
* Return a clear message if the topic id does not exist.
* Do not let the tool crash on invalid input.

---

### 6. Add a Read-Only MCP Resource <a name='subparagraph6'></a>

### Context

Tools are used for actions or computations. Resources are used to expose readable data. In this project, your topic catalog is a good candidate for a read-only resource.

FastMCP supports resources through the `@mcp.resource` decorator. Resources are identified by URIs and can return text or serialized data.

### Instructions

Add a resource with a URI similar to:

```text
topics://catalog
```

The resource should return a JSON string containing the available topic ids and titles.

### Reference Snippet

```python
import json

@mcp.resource("topics://catalog")
def get_topic_catalog() -> str:
    """Return the list of available topic ids and titles."""
    # Load topics.
    # Return json.dumps(...) with a compact catalog.
```

### Expected Result

An MCP client can read the `topics://catalog` resource and see the available topics.

### Hints

* Resources should be read-only.
* Return only the information needed to browse the catalog.
* Use `json.dumps()` for structured data.

---

### 7. Test the Server with MCP Inspector or a FastMCP Client <a name='subparagraph7'></a>

### Context

Before connecting your server to an agent, you should test the server directly. This helps you separate server problems from agent problems.

MCP Inspector can list tools, inspect schemas, and execute tools with custom inputs. FastMCP also provides a Python client that can connect to a running server and call tools.

### Instructions

Test your server using either MCP Inspector or a small FastMCP client script.

You must verify:

* The server starts.
* The tools are listed.
* `search_topics` works.
* `get_topic_details` works.
* The catalog resource can be read.
* Invalid inputs return understandable errors.

### Reference Snippet

For a FastMCP HTTP client, the general shape is:

```python
import asyncio
from fastmcp import Client

client = Client("http://localhost:8000/mcp")

async def main():
    async with client:
        result = await client.call_tool("search_topics", {"query": "decorators"})
        print(result)

asyncio.run(main())
```

You may need to adapt the transport and server startup depending on how you run your server.

### Expected Result

You can prove that the MCP server works before using it from an agent.

### Hints

* Test one tool at a time.
* Keep one or two sample outputs in your README.
* If the server fails, check whether the path to `topics.json` is correct.
* If using stdio, avoid writing logs to stdout.

---

### 8. Connect the MCP Server to a Simple Agent <a name='subparagraph8'></a>

### Context

You have already built and tested an MCP server that exposes programming topic information through tools such as `search_topics` and `get_topic_details`.

Now you will connect that MCP server to a simple agent or agent-like application.

The goal of this task is **not** to evaluate the complexity or quality of the agent implementation. The goal is to validate that your MCP server can be consumed from an external client that behaves like an agent.

Your implementation may use any agent framework or client approach, as long as it calls the MCP server through MCP.

The expected interaction is:

```text
Agent or agent-like client
        ↓
MCP client integration
        ↓
Your MCP server
        ↓
search_topics / get_topic_details
        ↓
Local topic dataset
```

The agent must not import the MCP server functions directly. It must interact with the MCP server as an external capability.

### Instructions

Create or update:

```text
client/agent.py
```

Your program must:

1. Receive a student question or topic.
2. Connect to your MCP server.
3. Call `search_topics` through the MCP server.
4. Call `get_topic_details` through the MCP server.
5. Generate a short student-facing answer using the data returned by the MCP server.
6. Save one sample response in:

```text
output/sample_agent_response.md
```

The response should include, when available:

* Recommended topic.
* Why the topic is relevant.
* Prerequisites.
* Key concepts.
* Practice idea.
* Common mistakes to avoid.

If no matching topic is found, the response should state that clearly.

### Agent Requirements

Your agent should stay simple.

It does not need to implement memory, planning, multiple agents, autonomous loops, or advanced reasoning. The only required behavior is that it receives a request, calls the MCP server, and produces a response using the returned data.

You may implement the agent in one of two ways:

1. **LLM-based agent:** uses a language model to decide how to call the MCP tools and how to write the final answer.
2. **Agent-like client:** uses deterministic code to call the MCP tools and then formats the response.

Using an LLM is recommended if you want to observe how a model uses external tools, but it is not mandatory. The main validation target is the MCP server integration.

### Important Constraint

Do not bypass MCP.

This is not valid for this task:

```python
from server.learning_server import search_topics, get_topic_details
```

That approach calls Python functions directly. It does not prove that your MCP server works as an external capability provider.

Your implementation must call the MCP server through an MCP-compatible client, tool integration, or agent framework.

### Prompt Guidance for LLM-Based Agents

If your implementation uses an LLM, keep the prompt short and explicit.

Your prompt or agent instruction should tell the model to:

* Use the MCP tools before answering.
* Call `search_topics` to find a relevant topic.
* Call `get_topic_details` to retrieve complete topic information.
* Use only the returned MCP data for topic-specific details.
* Avoid inventing topic details that are not returned by the server.
* Clearly state when no matching topic is found.
* Produce a concise student-facing answer.

Example instruction fragment:

```text
You are a programming study assistant.

When the user asks about a topic, first use the MCP tools to search for a matching topic and retrieve its details.

Use the returned MCP data to answer. Include prerequisites, key concepts, common mistakes, and one practice idea when available.

Do not invent topic details that were not provided by the MCP server.
If no topic matches, explain that clearly.
```

Do not create a long or overly complex prompt. The objective is to test MCP consumption, not advanced prompt engineering.

### Small ADK Reference Fragment

The following fragment shows one possible way to expose MCP server tools to an agent using Google ADK and HTTP transport.

This is only an example. Google ADK is not required. If you use another framework, consult that framework’s documentation for its MCP integration pattern.

This fragment is not a complete agent implementation. It only shows how an ADK-based agent can connect to an MCP server that is already running over HTTP.

```python
import os

from google.adk.tools.mcp_tool import McpToolset
from google.adk.tools.mcp_tool.mcp_session_manager import StreamableHTTPConnectionParams


MCP_SERVER_URL = os.getenv("MCP_SERVER_URL", "http://localhost:8000/mcp")

mcp_tools = McpToolset(
    connection_params=StreamableHTTPConnectionParams(
        url=MCP_SERVER_URL,
        # If your server requires authentication, add the required headers here.
        # headers={"Authorization": "Bearer <token>"}
    ),
    tool_filter=[
        "search_topics",
        "get_topic_details",
    ],
)
```

If you use ADK, this `mcp_tools` object would be passed to your agent as part of its tool configuration.

If you use another framework, look for the equivalent mechanism for:

* connecting to an MCP server over HTTP,
* listing or selecting available MCP tools,
* calling those tools from the agent,
* passing the returned data into the final response.

If you decide to use stdio instead of HTTP, review your framework’s documentation for stdio-based MCP connections. In that case, the client usually starts the MCP server as a local subprocess instead of connecting to a running HTTP endpoint.

### Suggested Test Prompt

Use a prompt similar to:

```text
I want to study Python decorators. What should I review first?
```

A successful result should show that:

* The program receives the user request.
* The program calls `search_topics` through the MCP server.
* The program calls `get_topic_details` through the MCP server.
* The final response uses information from your local topic dataset.

The exact wording of the generated answer may vary depending on your model, framework, and implementation.

### Expected Result

Running your agent or agent-like client produces a short student-facing answer based on information retrieved from your MCP server.

The output must be saved in:

```text
output/sample_agent_response.md
```

The quality of the agent’s reasoning is not the focus of this task. What matters is that the MCP server is actually called and used as the source of topic information.

### Hints

* Test the MCP server directly before connecting it to an agent.
* Keep the agent simple.
* Use the minimum framework features needed to call the MCP server.
* If you use ADK, expose only the tools needed for this task with `tool_filter`.
* If you use another framework, document how it connects to the MCP server.
* If your implementation answers without calling MCP, it does not satisfy the task.
* If you use stdio transport, avoid printing debug logs to standard output from the server.
* Save one real example output so your implementation can be reviewed.

---

### 9. Inspect or Configure a Third-Party MCP Server <a name='subparagraph9'></a>

### Context

Many MCP servers are developed by third parties. Before using one, you should understand what it exposes, what permissions it requests, and what systems it can access.

This task is about careful inspection, not blind installation.

### Instructions

Choose one third-party MCP server from official or community sources.

You must:

1. Identify what the server does.
2. Identify whether it runs locally or remotely.
3. Identify what tools or resources it exposes.
4. Identify what permissions or credentials it requires.
5. Explain one risk of using it.
6. Explain one safety measure you would apply before using it.

You may inspect the server through documentation, configuration examples, MCP Inspector, or an MCP-compatible client.

### Expected Result

Your README includes a short third-party MCP server review.

### Task-Specific Resources

The MCP documentation explains how local servers are configured through a client configuration file and warns that access should be limited to directories the user is comfortable allowing the AI application to read or modify. The remote server documentation recommends verifying server authenticity, reviewing permissions, and being cautious with sensitive data or systems.

### Hints

* Prefer a low-risk server for this task.
* Do not grant broad file-system access.
* Do not use personal credentials unless absolutely necessary.
* Read the README before running the server.
* Document what you reviewed.

---

### 10. Complete Documentation and Reflection <a name='subparagraph10'></a>

### Context

An MCP server is only useful if another developer can understand what it exposes and how to connect to it. Your README should explain both usage and design decisions.

### Instructions

Update `README.md` with the following sections:

```text
# MCP Servers in Python

## Description

## MCP Architecture Summary

## Requirements

## Setup

## How to Run the Server

## How to Test the Server

## How to Run the Agent

## Available Tools

## Available Resources

## Third-Party MCP Server Review

## Example Output

## Known Limitations

## Reflection
```

In the Reflection section, answer:

1. What problem does MCP solve?
2. What is the difference between an MCP tool and an MCP resource?
3. What does your MCP server expose?
4. How does your agent use the MCP server?
5. What should you check before using a third-party MCP server?
6. What limitation did you observe in your implementation?

### Expected Result

Your README is complete enough for another student or mentor to run and inspect your project.

### Hints

* Include tested commands only.
* Keep examples short.
* Document errors you encountered.
* Do not include secrets.
* Be specific about limitations.

---

### 11. Optional Challenge - Add a Prompt Template <a name='subparagraph11'></a>

### Context

MCP servers can also expose prompts. A prompt is a reusable template that helps the client or user perform a specific task.

This is optional because tools and resources are enough for the required project.

### Instructions

Add one MCP prompt that helps a student ask for a study recommendation.

The prompt should accept a topic or goal and produce a structured request that can be used with your agent.

### Expected Result

Your server exposes one prompt in addition to tools and resources.

---

### 12. Final Quiz <a name='subparagraph12'></a>

### Final Quiz Scope

* What MCP is.
* Why MCP is useful.
* The difference between MCP host, client, and server.
* The difference between tools, resources, and prompts.
* What FastMCP does.
* How a Python function becomes an MCP tool.
* How a read-only resource differs from a tool.
* How an agent can consume MCP server capabilities.
* Why testing the server before connecting the agent is useful.
* What to check before using third-party MCP servers.
* Why permissions and credentials matter.
* Why MCP server documentation is important.

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)

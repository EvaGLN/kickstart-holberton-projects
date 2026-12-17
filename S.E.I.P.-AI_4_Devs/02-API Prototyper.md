<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# API Prototyper

## Table of Contents :

  - [0. Warm Up with Your AI Helper](#subparagraph0)
  - [1. Requirements in Plain Language](#subparagraph1)
  - [2. API Concept](#subparagraph2)
  - [3. Endpoints and Methods](#subparagraph3)
  - [4. OpenAPI Spec Generation](#subparagraph4)
  - [5. Data Schemas](#subparagraph5)
  - [6. Mock Responses and Testing](#subparagraph6)
  - [7. Final Quiz](#subparagraph7)
## **Introduction and Context**

Before engineers write a single line of backend code, someone has to agree on what the API will actually do. An API is simply the menu of things a program lets other programs (or phones, or websites) ask it to do. Writing that menu down clearly, before anyone builds it, saves a huge amount of time and arguments later.

In this project you will play the role of a beginner API designer. With the help of free AI assistants and a free online editor, you will take a small idea (a library, a bakery, a student club, anything you like), shape it in conversation with the AI, and slowly build one formal document that any developer could pick up and build from.

No coding is required. You do not need to write notes or keep documents on your computer. You learn by conversing with the AI and doing. The only artifacts you will end up with are a small endpoints table and one `openapi.yaml` file: the genuine design outputs.

By the end, you will understand the vocabulary that engineers use when they talk about "what an API does", and you will have a real OpenAPI spec you designed yourself.

---

## **Learning Objectives**

By the end of this project, you will be able to:

- Turn a simple app idea into clear API requirements in plain words.
- Use a free AI helper to propose endpoints and data shapes, and edit its answers out loud in the chat.
- Read and write a small OpenAPI document without prior YAML experience.
- Reuse data shapes across a spec instead of repeating yourself.
- Try your design with fake example answers, before any real code exists.
- Talk about REST APIs without feeling scared by the vocabulary.

---

## **Resources**

- [Swagger Editor (free online tool that checks your OpenAPI file as you type)](/rltoken/181cIYg2HACuABw9oVVF2w)
- [OpenAPI 3.0 spec overview](/rltoken/8HzvUVal5E9DfMZMToLdhA)
- [REST API basics (MDN)](/rltoken/KkIq0cQk7vBLXXz-iGDMpQ)
- [ChatGPT (free)](/rltoken/59xClawlxaXm6VDVpt4ysg)
- [Claude (free)](/rltoken/Lxnn7k4LLpmVPU0Ucx7lAA)
- [Gemini (free)](/rltoken/rw7kuu0M6JQOxwSTOAWB_A)
- [Mistral Le Chat (free)](/rltoken/o0I6lD0spASynmZ2QLifow)

> You do not need to install anything. Every tool on this list runs inside your browser.


## Task
### 0. Warm Up with Your AI Helper <a name='subparagraph0'></a>

* **Objective:** Before touching any design, have a short conversation with a free AI assistant so it is ready to guide you.
* **Instructions:**

1. Open any free AI assistant (ChatGPT, Claude, Gemini, or Mistral Le Chat).
2. Ask: *"Imagine I have never coded. Can you explain in very simple words what an 'API' is and why a team would write documentation for it BEFORE building it?"*
3. Read the answer. If anything is unclear, ask follow-up questions until it makes sense in your head.
4. Ask a second question: *"As a beginner, how should you and I work together to design a small API from scratch, step by step?"*
5. Read the answer and keep the chat tab open. You will keep talking with the same AI across all tasks.

* **Expected Outcome:** You have had a short warm-up conversation with your AI helper. No file to save, no notes to write. You just feel ready to design an API together.

---

### 1. Requirements in Plain Language <a name='subparagraph1'></a>

* **Objective:** Describe what the API must do in everyday words, by talking it through with the AI. You do NOT need to invent something original - a basic idea like "a small library where people can reserve books" is perfect.
* **Instructions:**

1. Pick a small idea you understand (library, gym, bakery orders, student clubs, etc.). If you are stuck, ask your AI helper: *"Can you suggest 5 simple domains a beginner can easily describe for a small API?"* and pick one you like.
2. In the same chat, describe the project out loud (by typing). Cover these four points in a single message:
**Business goal** (one or two plain sentences: what is this API for?).
**Target users** (who will call this API: a mobile app, a dashboard, a third party?).
**Main use cases** (3 to 5 short sentences starting with "As a user, I can…").
**Data handled** (the main kinds of information the API will store, for example books, members, reservations).
3. Ask your AI helper: *"Is anything unclear or missing in my description for someone who has never heard of this project?"*
4. Read the feedback and keep refining your description in the chat until the AI agrees a stranger could follow it.

* **Expected Outcome:** You and your AI helper share a clear picture of the business need in the chat. You understand in your head what the API has to do. Nothing to save.

---

### 2. API Concept <a name='subparagraph2'></a>

* **Objective:** Shape the "API concept" with the AI in conversation: its purpose, main resources, user roles, and how it will know who is calling. You do NOT need to define URLs yet.
* **Instructions:**

1. In the same chat, ask your AI helper: *"Given the project I just described, can you help me shape the API concept? Please walk me through: the one-sentence purpose, the main resources (the 3 to 6 nouns the API handles), the user roles (for example guest, member, admin), and the authentication approach."*
2. Discuss each point with the AI until you can describe it in your head. A resource is a kind of "thing" the API lets you read or change. Authentication is how the API knows who is calling it: pick one of "none", "API key" (a secret string that identifies the caller), or "login with email and password".
3. For each choice, ask: *"Why would a beginner pick this, and what is the trade-off?"* Push back when an answer feels one-sided.
4. At the end, tell the AI, in the chat, the exact concept you landed on: purpose, resources, roles, authentication with a one-line reason. Let it confirm it is consistent.

* **Expected Outcome:** You can describe in your head the API's purpose, main resources, user roles, and authentication choice. Nothing to save.

---

### 3. Endpoints and Methods <a name='subparagraph3'></a>

A REST API is a way of designing APIs where each web address represents a thing you can read, create, update, or delete. Engineers talk about CRUD, which is just the 4 basic things you can do with data: Create, Read, Update, Delete. An endpoint is a single address of an API where you can do one specific thing.

* **Objective:** Produce the endpoints table of your API: this table is the core design artifact.
* **Instructions:**

1. Ask your AI helper: *"From the API concept we shaped together, can you propose a list of REST endpoints that cover the 4 basic operations (Create, Read, Update, Delete) on each main resource? Return the answer as a small Markdown table with columns Method, Path, Purpose, Auth Required."*
2. Read the answer. Edit it with the AI until it matches your idea and has at least **8 endpoints** covering Create, Read, Update, Delete on at least 2 of your resources.
3. Quick reminder on methods (ask your AI helper if you want more detail):
`GET` is for reading.
`POST` is for creating.
`PUT` or `PATCH` is for updating.
`DELETE` is for deleting.
4. Save the final table on your computer. You can save your work as `endpoints` (a small markdown file, the exact name does not matter).

* **Expected Outcome:** A file named `endpoints` on your computer with a Markdown table of at least 8 rows. This table is the artifact of the task.
* **Example Format:**

```markdown
# Endpoints

| Method | Path                    | Purpose                       | Auth Required |
|--------|-------------------------|-------------------------------|---------------|
| GET    | /books                  | List or search books          | No            |
| GET    | /books/{id}             | Get one book                  | No            |
| POST   | /books                  | Add a new book                | Admin         |
| DELETE | /books/{id}             | Remove a book                 | Admin         |
| POST   | /reservations           | Reserve a book                | Member        |
| GET    | /reservations/{id}      | Get a reservation             | Member        |
| PATCH  | /reservations/{id}      | Update a reservation status   | Staff         |
| DELETE | /reservations/{id}      | Cancel a reservation          | Member        |
```

---

### 4. OpenAPI Spec Generation <a name='subparagraph4'></a>

OpenAPI (sometimes called Swagger) is a standard way of writing down exactly what an API does, as a text file other tools can read. The file is written in YAML, which is a human-friendly text format, a bit like a shopping list with sections. You do NOT need to memorise the syntax - your AI helper and the Swagger Editor will guide you.

* **Objective:** Produce a valid `openapi.yaml` file that any tool can read.
* **Instructions:**

1. Open Swagger Editor in your browser. The left pane is where you type; the right pane shows a preview; the bottom pane lists any errors.
2. Ask your AI helper: *"Convert the API concept and endpoints table we shaped together into a small OpenAPI 3.0 YAML spec, with paths, operations, and simple placeholder responses. Please keep it beginner-friendly."*
3. Paste the answer into the left pane of Swagger Editor.
4. If the bottom pane shows errors, do NOT panic. Copy the error text and paste it back to your AI helper: *"I got this error in Swagger Editor. How do I fix it, in simple words?"* Repeat until the editor shows no errors.
5. Save the final file on your computer. You can save your work as `openapi.yaml` (the exact name is common for this kind of file).

* **Expected Outcome:** A file named `openapi.yaml` on your computer that passes validation in Swagger Editor and matches your endpoints table from Task 3.
* **Tiny YAML primer:** YAML is indented key/value pairs. No quotes needed for simple words, two spaces to nest. Here is what the top of your file will look like:

```yaml
openapi: 3.0.3
info:
  title: Library Reservation API
  version: 0.1.0
paths:
  /books:
    get:
      summary: List books
      responses:
        '200':
          description: A list of books
```

---

### 5. Data Schemas <a name='subparagraph5'></a>

A schema is the shape of a piece of data (what fields it has, what types they are). For example, a "Book" schema could say "a book has an id, a title, an author, and a boolean saying if it is available". In OpenAPI you can define these shapes once and reuse them with `$ref`, a way to reuse a schema definition across the spec, like saying "see the other document".

* **Objective:** Add data schemas directly INSIDE your `openapi.yaml` file. No separate notes document - the spec is the artifact.
* **Instructions:**

1. Ask your AI helper: *"Given my endpoint list, draft OpenAPI schemas for each main resource, including required fields and simple types. Please explain each field in plain words as you go."*
2. In Swagger Editor, add a `components.schemas` section with at least **4 schemas** (for the library example: `Book`, `Reservation`, `Member`, `Error`).
3. Reference these schemas from the relevant endpoints using `$ref`, for example `$ref: '#/components/schemas/Book'`, so you do not copy the same structure in every response.
4. For each field, ask your AI helper in the chat: *"Is this field really required? What does it mean in plain English?"* Adjust the YAML until the spec is clean and Swagger Editor shows no errors.
5. Save the updated file as `openapi.yaml`.

* **Expected Outcome:** Your `openapi.yaml` file now contains at least 4 schemas under `components.schemas`, referenced from the relevant endpoints with `$ref`. Still a single file. No separate notes.
* **Example Format (a `Book` schema):**

```yaml
components:
  schemas:
    Book:
      type: object
      required:
        - id
        - title
        - author
      properties:
        id:
          type: string
          example: "b-0421"
        title:
          type: string
        author:
          type: string
        available:
          type: boolean
```

---

### 6. Mock Responses and Testing <a name='subparagraph6'></a>

A mock response is a fake example answer, used to test the design before real code exists. Mock responses let you check "does this API feel right?" before any backend has been built.

* **Objective:** Try out your design in Swagger Editor and discuss what you see with your AI helper.
* **Instructions:**

1. Open your `openapi.yaml` in Swagger Editor.
2. Pick at least **3 endpoints** to exercise.
3. For each, either click "Try it out" (which sends a request to the editor's built-in mock) or add an `example` value under the response schema so the preview shows a realistic payload.
4. In your AI chat, describe what you tested and what the preview showed. Ask: *"Does this mock response match what a real user would expect? Anything I should improve in my spec?"*
5. Discuss each observation until you understand it. If a finding leads to a change in the spec, apply the fix directly in `openapi.yaml`.

* **Expected Outcome:** You have tried at least 3 endpoints in Swagger Editor and discussed observations with your AI helper. Any real fixes land inside `openapi.yaml`. Nothing else to save.

---

### 7. Final Quiz <a name='subparagraph7'></a>

* **Objective:** Check that you have understood the whole project.
* **Instructions:**

1. Answer the 10 quiz questions at the bottom, one by one.

* **Expected Outcome:** The 10 quiz questions answered.

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)

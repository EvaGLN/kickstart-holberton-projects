<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# Architecture Blueprint Assistant

## Table of Contents :

  - [0. Set the Scene: Architecture is Drawing Before Building](#subparagraph0)
  - [1. Describe Your App Idea to Two AIs](#subparagraph1)
  - [2. Draw the Single-Block Version (Monolith)](#subparagraph2)
  - [3. Draw the Connected-Mini-Services Version (Microservices)](#subparagraph3)
  - [4. Compare the Two Designs (and the Two AIs)](#subparagraph4)
  - [5. Sketch the Data Relationships](#subparagraph5)
  - [6. Final Quiz](#subparagraph6)
## **Introduction and Context**

When a product team builds a new app, they almost always start with a drawing. Not code, not a database, not a fancy interface - just a small picture that shows how the pieces of the app will fit together. This picture is called a "software architecture". It is the plan before the building.

In this project you will play the role of a beginner product designer. With the help of **two different free AI assistants**, you will take a small app idea, turn it into two different drawings (a "single-block" version and a "connected mini-services" version), compare them, and sketch the data relationships. You will see, with your own eyes, that two AIs do not always design the same thing - and that is exactly why comparing them makes you a better designer.

The big idea of this project is simple: **AI helpers are powerful, but no single AI catches everything.** Asking two of them and comparing what they say gives you a much sharper picture of your idea.

No coding required. You do not need to install anything. You do not need to download or save any file - all your diagrams will live inside Mermaid Live Editor in your browser. If you want to keep a copy of any diagram, you may - but it is entirely optional.

By the end, you will understand the vocabulary engineers use when they talk about "how an app is built inside", and you will have shaped three real diagrams from nothing more than a conversation.

## **Learning Objectives**

By the end of this project, you will be able to:

- Feel comfortable describing an app idea in plain, everyday words.
- Use free AI helpers to turn your descriptions into simple diagrams.
- Compare what two different AIs draw for the same idea, and notice their blind spots.
- Understand the big trade-offs between a "single-block" app and a "connected mini-services" app.
- Draw a simple picture that shows how pieces of data relate to each other.
- Talk about software architecture without feeling scared by the vocabulary.
- Recognise when an AI is being too confident about a design choice and push back politely.

## **Resources**

- [Mermaid Live Editor (free tool that turns small text descriptions into diagrams)](/rltoken/MXjJTzI34MmrzjLo3OeQ4w)
- [Excalidraw (free drag-and-drop drawing tool)](/rltoken/H2jFpB08DAVT4_iuQJ_35A)
- [diagrams.net (free diagramming website)](/rltoken/5NAE2RsXgs0CjLYx_RJhhA)
- [System Design Primer (beginner-friendly overview)](/rltoken/yqKS_k59u6kUtjwtXnPS0g)
- [ChatGPT (free)](/rltoken/jyUhPdvpHQlkXzsHN8LpcQ)
- [Claude (free)](/rltoken/SIhn9punGAYrPSW3Qb_uvA)
- [Gemini (free)](/rltoken/vQpjxf_mCSnt2wSG4E4NUw)
- [Mistral Le Chat (free)](/rltoken/zibZA7_k5fRIof2D7dO6QQ)

> You do not need to install anything and you do not need to pay for anything. Every tool on this list runs inside your browser on a free tier.


## Task
### 0. Set the Scene: Architecture is Drawing Before Building <a name='subparagraph0'></a>

**Objective**

Before sketching anything, set the scene with a free AI assistant and agree on the rule of this project: **AI helpers are powerful, but no single AI catches everything - so we will compare two of them.**

**Story so far**

Imagine you have just joined a small startup. The team has a great idea but no plan for how to build it. They have asked you to come up with the first picture - a simple drawing of how the pieces of the app will fit together. You will use AI helpers to do it, but you will keep two of them open at the same time and let them check each other.

**Instructions**

1. Open any free AI assistant (ChatGPT, Claude, Gemini, or Mistral Le Chat). This will be your **first** AI helper - remember which one you picked, you will need a different one later.
2. Ask: *"Imagine I have never worked in software. Can you explain, in very simple words, what 'software architecture' is, and why a product team would draw diagrams before building anything?"*
3. Read the answer. If anything is unclear, ask follow-up questions until it makes sense in your head.
4. Ask a second question: *"As a beginner working with two AI helpers at the same time, how should we work together to sketch the architecture of a small app idea?"*
5. Agree out loud (in the chat) on the rule of this project: *"I will use you as a helper, but I will compare your designs with another AI, because no single AI catches everything."*
6. Keep this chat tab open. You will need it throughout the project.

**Expected Outcome**

You have had a short warm-up conversation with your first AI helper, you understand why architecture diagrams matter, and you have agreed on the rule of comparing two AIs. No file to save, no notes to write.

---

### 1. Describe Your App Idea to Two AIs <a name='subparagraph1'></a>

**Objective**

Pick a simple app idea and describe it twice - once to your first AI helper, once to a second one. Notice how each AI hears the same description differently.

**Instructions**

1. Think of a small app idea. If you are stuck, ask your first AI helper: *"Can you suggest 5 simple app ideas a beginner can easily describe?"* and pick one you like.
2. In your first AI chat, describe your idea in a single message. Cover these four short points:

* **What the app does**, in one or two plain sentences.
* **The main things people can do with it** (3 to 5 bullet points).
* **Who uses the app** (regular users, admins, etc.).
* **Any limits or special needs** (must work on phones, must handle many users at once, etc.).

1. Ask the first AI: *"Is anything unclear or missing in my description for someone who has never heard of this app?"* Apply its feedback in the chat until it says a stranger could understand your idea.
2. Now open a **second** free AI assistant (a different one from the first). Paste the **same description** into it.
3. Ask the second AI the same question: *"Is anything unclear or missing in my description for someone who has never heard of this app?"*
4. Compare the two AIs' feedback in your head: did one notice a hole the other missed? Did they ask different questions?

**Expected Outcome**

You have described your app idea to two different AI helpers. You can describe your idea out loud clearly enough that a stranger would understand it, and you noticed at least one thing one AI saw that the other missed. Nothing to save.

---

### 2. Draw the Single-Block Version (Monolith) <a name='subparagraph2'></a>

**Objective**

Make a first sketch that shows your app as one single block (a "monolith"), with all its parts inside, by generating Mermaid text with one of your AIs and viewing it in the browser.

**Instructions**

1. Open Mermaid Live Editor in a new tab: https://mermaid-js.github.io/mermaid-live-editor/. You do NOT need to register.
2. In your **first** AI helper chat, ask: *"Based on the app idea I described, can you give me a simple Mermaid diagram, in `graph TD` format, showing my app as ONE single block (a 'monolith') with all its parts inside? Use beginner-friendly labels like 'Frontend', 'Login part', 'Payments part', 'Database'. The diagram should have at least 6 inside parts."*
3. Copy the Mermaid text the AI gives you and paste it into the LEFT side of Mermaid Live Editor. The diagram appears on the right.
4. If a label feels too technical, ask the AI: *"Can you rename this part so a beginner understands it?"* and update the text in the editor.
5. **Optional, not required:** if you want to keep a copy of the diagram, click the export button in Mermaid Live Editor. Saving it is entirely optional.

**Example Mermaid text**

```mermaid
graph TD
  A[Frontend App] --> B[Backend Single-Block]
  B --> C[Login Part]
  B --> D[Ride Matching Part]
  B --> E[Payments Part]
  B --> F[Database]
  B --> G[Notifications Part]
```

**Expected Outcome**

You can see your monolith diagram, with at least 6 inside parts, rendered in your browser. You can describe in your head what each part does. Nothing to save unless you want to.

**Friendly Vocabulary**

* **monolith:** an app where all features live in one single block of code.
* **frontend:** the part of the app the user actually sees and clicks on.
* **backend:** the part that runs on a server and does the work behind the screen.

---

### 3. Draw the Connected-Mini-Services Version (Microservices) <a name='subparagraph3'></a>

**Objective**

Draw the same app idea again, but this time as several small connected services - and use your **SECOND** AI helper to draw it. You will see, with your own eyes, how a different AI imagines the same idea differently.

**Instructions**

1. Keep Mermaid Live Editor open. Switch to your **second** AI helper chat.
2. Make sure your app description is also pasted in this second chat (paste it again if needed).
3. Ask: *"Can you give me a Mermaid diagram, in `graph TD` format, showing the same app as small connected services (a 'microservices' design), each doing one job, behind a single 'API Gateway' as the front door? Please use beginner-friendly labels and show at least 6 small services."*
4. Copy the Mermaid text and paste it into Mermaid Live Editor (replace the previous diagram, or open a new tab so you can keep both side by side).
5. If you feel lost, ask the second AI: *"Explain each small service to me in one sentence, as if I were 12 years old."*
6. **Optional, not required:** if you want to keep a copy of this diagram, you can export it from Mermaid Live Editor.

**Example Mermaid text**

```mermaid
graph TD
  A[API Gateway] --> B[Login Service]
  A --> C[Ride Service]
  A --> D[Payment Service]
  A --> E[Notification Service]
  A --> F[Analytics Service]
  A --> G[Each Service has its Own Database]
```

**Expected Outcome**

You can see your microservices diagram, with at least 6 small services behind an API Gateway, rendered in your browser. You can describe in your head what each service does. Nothing to save unless you want to.

**Friendly Vocabulary**

* **microservices:** an app where each feature lives in its own small service that talks to the others.
* **API Gateway:** a single front door that forwards requests to the right small service.

---

### 4. Compare the Two Designs (and the Two AIs) <a name='subparagraph4'></a>

**Objective**

Look at your two diagrams side by side and discuss the trade-offs - then notice which AI made better design choices. This is where you become a real product designer.

**Instructions**

1. Open both Mermaid diagrams next to your two AI chats.
2. Ask **both AIs** the same question: *"Looking at the monolith and microservices designs of my app, can you walk me through their trade-offs, one topic at a time? Please cover at least 5 topics: starting small, handling many users, cost, fixing a broken part, and adding a new feature."*
3. For each topic, read both AIs' answers and ask follow-up questions until you can say out loud which design wins for that topic and why.
4. Push back when an answer feels one-sided: *"Is that always true? Are there cases where the other design would win instead?"*
5. Ask both AIs: *"Looking back at the diagram you drew earlier, is there anything you would change now after this discussion?"* Notice if one AI is more humble than the other.
6. Finish by telling both AIs which design you think fits your app idea better and why. Let them challenge or confirm your reasoning.

**Expected Outcome**

You can describe in your head the main trade-offs between the two designs and which one fits your app better. You also noticed that the two AIs do not always have the same opinion - and that is normal. Nothing to save.

---

### 5. Sketch the Data Relationships <a name='subparagraph5'></a>

**Objective**

Draw a small picture that shows how the pieces of data in your app relate to each other ("entities"). You do NOT need to list every field - just the main links.

**Instructions**

1. Stay in Mermaid Live Editor.
2. Pick the AI helper whose explanations you found clearest in the previous tasks. Ask: *"Can you give me a simple Mermaid diagram, in `erDiagram` format, that shows how pieces of data (User, Order, Payment…) relate to each other for my app? Show at least 4 entities and label the lines with what they mean (for example 'a User can have many Orders')."*
3. Paste the Mermaid text into Mermaid Live Editor and look at the diagram.
4. Ask the AI: *"Does this drawing match the app I described earlier? If not, what would you adjust?"* Update the text if needed.
5. **Optional, not required:** if you want to keep a copy of this diagram, you can export it from Mermaid Live Editor.

**Example Mermaid text**

```mermaid
erDiagram
  USER ||--o{ RIDE : books
  RIDE ||--|{ VEHICLE : uses
  RIDE ||--o{ PAYMENT : has
  PAYMENT ||--|| TRANSACTION : records
```

**Expected Outcome**

You can see your data-relationships diagram with at least 4 entities, rendered in your browser, and you can describe each link in plain words ("a User has many Orders", etc.). Nothing to save unless you want to.

**Friendly Vocabulary**

* **entity:** a piece of data your app cares about (a User, an Order, a Payment…).
* **relationship:** how two entities are linked (a User has many Orders).

---

### 6. Final Quiz <a name='subparagraph6'></a>

**Objective**

Check that you have understood the whole project.

**Instructions**

1. Answer the **10 quiz questions** at the bottom, one by one.

**Expected Outcome**

The 10 quiz questions answered.

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)

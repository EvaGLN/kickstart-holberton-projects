<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# Database Alternative Data Models: Beyond Relational

## Table of Contents :

  - [0. Phase 1 – Exploration and research](#subparagraph0)
  - [1. Phase 2 – Practical proof of concept](#subparagraph1)
  - [2. Phase 3 – Presentation and demo](#subparagraph2)
## Introduction

This project purpose is to broaden your perspective beyond relational storage by introducing **polyglot persistence**: the idea that modern applications often store data in different kinds of databases rather than relying on one type exclusively.  Non‑relational databases support unstructured and semi‑structured data and are built for scalability and modern workloads.  Working with a new model will help you appreciate why relational databases are not always the best fit.

During the Peer Learning Day (PLD) you will work in teams to explore one non‑relational model.  The models available in this edition are **document**, **key‑value**, **graph** and **time series**.  Each team will research the assigned model, build a small proof of concept (POC), and teach the rest of the class about its characteristics, strengths, trade‑offs and typical use cases.

## PLD workflow

Your day will follow three phases.  A mentor will introduce the schedule and assign or confirm team models at the beginning.

1. **Phase 1 – Exploration and research**.  Teams spend roughly the first third of the day reading curated resources about the assigned model.  Investigate what the model stores, how it organises data, how you perform basic operations, and why it exists.  Use the supplied Docker container to start the database locally so you can experiment without installation issues.

2. **Phase 2 – Practical proof of concept**.  In the middle portion of the day your team develops a small POC.  This should demonstrate how to connect to the database, insert data, query it, update it and delete it.  You should also explore at least one feature that is distinctive to your model (e.g. nested documents in a document DB or TTL in a key‑value store).  Keep the POC simple; the goal is to understand the model, not to build a full application.

3. **Phase 3 – Presentation and demo**.  In the final third of the day each team presents its findings to the rest of the cohort.  You will explain how the model works, demonstrate your POC, discuss strengths and trade‑offs, and compare it with relational storage.  Mentors and peers will ask questions.  Plan for a 10–15 minute presentation per team.  Depending on local logistics the activity may run in one long session or across two shorter sessions.

Throughout the PLD, mentors will circulate to answer questions and ensure teams remain on task.  They will not solve the exercises for you but will provide guidance where needed.

## Shared objectives

Regardless of the model assigned to your team, you should achieve the following objectives by the end of the PLD:

* **Understand the core idea of your model.**  Know what kind of data it stores, how it structures that data and why someone would choose it.  For example, document databases store JSON‑like documents and allow a flexible schema, while key‑value stores map unique keys directly to values.

* **Build and run a small proof of concept.**  Use the provided Docker image and client library to connect to the database.  Insert sample data, retrieve it, modify it and delete it.  Demonstrate at least one feature that distinguishes your model from a relational database (e.g. nested documents, TTL, graph traversals or time‑window aggregations).  Keep the demo self‑contained and understandable.

* **Identify strengths, trade‑offs and use cases.**  Draw on your research and your POC to evaluate where the model performs well and where it struggles.  Document databases provide flexible schemas but lack enforced relationships; key‑value stores offer extreme speed but limited query expressiveness; graph databases excel at relationship‑centric queries; time‑series databases are optimized for time‑stamped data and support retention and summarization.

* **Compare the model with relational storage.**  Reflect on which tasks are simpler than in SQL and which are harder.  When would a relational database still be a better choice?  When would it make sense to combine models in a polyglot architecture?  Use specific examples from your POC to support your arguments.

* **Communicate your findings clearly.**  Produce a concise final summary and deliver a presentation that is clear, structured and accessible to your peers.  Explain terminology and avoid unexplained jargon.  Each team member should contribute to the presentation.

## Common mandatory deliverables

To keep expectations consistent across teams, everyone must submit the following deliverables:

1. **Research summary** – A brief written summary (1–2 pages) of your model explaining how it works, core concepts, and the most useful findings from your research.  Cite the resources you used and highlight anything that surprised you.

2. **Working proof of concept** – A small project in your preferred programming language that connects to the database using a client library or API, inserts data, queries it, updates it and deletes it.  The POC should also demonstrate at least one distinguishing feature of your model (e.g. nested document queries, TTL, graph traversal or time‑window aggregation).  Include clear instructions on how to run the POC.

3. **Presentation** – Slides or a shared document prepared for a 10–15 minute talk.  The presentation must address the seven questions listed in the final presentation guide below and show your POC running (either live or recorded).

4. **Final demo** – A demonstration during Phase 3 where your team walks through the POC and answers questions from mentors and peers.  The demo should be well rehearsed and highlight the features you chose to explore.

5. **Visible participation** – Each team member must actively participate in the research, POC development and presentation.  Your mentor will observe and evaluate individual engagement.

6. **Comparison section** – Within your research summary or slides include a concise comparison of your model with relational storage and at least one other model explored in the PLD.  Explain when your model is a good fit and when it might be a poor fit.

## Mentor evaluation rubric (summary)

Mentors will evaluate teams across four dimensions:

| Category                          | Key questions |
|-----------------------------------|---------------|
| **Technical understanding**       | Does the team accurately explain the model’s data structures and operations?  Are the strengths and limitations presented honestly?  Are statements supported by credible references and evidence? |
| **Practical work**                | Does the POC demonstrate actual understanding rather than copied commands?  Does it cover CRUD operations and at least one distinctive feature?  Is the code clearly documented? |
| **Communication**                 | Is the presentation clear, well structured and appropriately technical?  Do the slides answer all required questions?  Can team members explain their decisions and field questions? |
| **Participation and dedication**   | Did all members contribute to research, coding and presentation?  Was the team engaged and collaborative throughout the activity? |

Performance will be rated as **Excellent**, **Good**, **Partial** or **Insufficient** along each dimension.  See the separate rubric document for detailed descriptions of each level.

## Final presentation guide

Your presentation should address these seven questions.  They will help structure your talk and ensure completeness:

1. **What is this model?**  Describe its core idea and why it exists.  For example, a document database stores data as JSON‑like documents instead of rows.

2. **How is data represented?**  Explain the main building blocks (documents and collections, keys and values, nodes and relationships, measurements and tags) and show a simple diagram.

3. **How do basic operations work?**  Demonstrate how to insert, query, update and delete data.  Use your POC to illustrate these operations in code.

4. **What is this model good at?**  Discuss use cases where the model excels.  For instance, key‑value stores provide extremely fast lookups and are ideal for caching or session storage.

5. **What trade‑offs does it introduce?**  Identify limitations or risks.  Document databases lack enforced foreign keys; time‑series databases are less suited to complex relational queries.

6. **How does it compare with relational databases?**  Highlight tasks that are simpler and tasks that are harder.  Provide examples from your POC.

7. **Where would it fit in a polyglot persistence architecture?**  Suggest scenarios where your model might complement relational storage, and how different models could coexist within one system.

During your presentation, speak clearly and engage your audience.  Use citations to support factual claims.  Conclude with a summary of what you learned.

## Additional notes

*Do not attempt to build a full application.*  The goal is to understand the model and share your insights with your peers.  Focus on clarity rather than breadth.

If you encounter conflicting or unclear information during your research, discuss this in your summary and presentation.  Critical thinking is valued; pointing out inconsistencies or caveats demonstrates understanding.


## Task
### 0. Phase 1 – Exploration and research <a name='subparagraph0'></a>

**Understand the core idea of your model.**

* Spend roughly the first third of the day reading resources about the assigned model.
* Investigate what the model stores, how it organises data, how to perform basic operations, and why it exists.
* Use the supplied Docker container to start the database locally so you can experiment without installation issues.

---

### 1. Phase 2 – Practical proof of concept <a name='subparagraph1'></a>

**Build and run a small proof of concept.**

* Use the provided Docker image and client library to connect to the database.
* Insert sample data, retrieve it, modify it and delete it.
* Demonstrate at least one feature that distinguishes your model from a relational database (e.g. nested documents, TTL, graph traversals or time‑window aggregations).
* Keep the demo self‑contained and understandable.

**Identify strengths, trade‑offs and use cases.**

* Draw on your research and your POC to evaluate where the model performs well and where it struggles.

**Compare the model with relational storage.**

* Reflect on which tasks are simpler than in SQL and which are harder.
* When would a relational database still be a better choice?
* When would it make sense to combine models in a polyglot architecture?
* Use specific examples from your POC to support your arguments.

---

### 2. Phase 3 – Presentation and demo <a name='subparagraph2'></a>

In the final third of the day each team presents its findings to the rest of the cohort.

**Communicate your findings clearly.**

* You will explain how the model works, demonstrate your POC, discuss strengths and trade‑offs, and compare it with relational storage.
* Mentors and peers will ask questions.
* Plan for a 10–15 minute presentation per team.
* Depending on local logistics the activity may run in one long session or across two shorter sessions.
* Each team member should contribute to the presentation.

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)

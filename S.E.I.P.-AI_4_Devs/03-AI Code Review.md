<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# AI Code Review

## Table of Contents :

  - [0. Set the Scene: Code Review Made Friendly](#subparagraph0)
  - [1. Understand the Pull Request](#subparagraph1)
  - [2. Get the First AI Review](#subparagraph2)
  - [3. Build a Structured Review Table (in the Chat)](#subparagraph3)
  - [4. Get the Second AI Review](#subparagraph4)
  - [5. Compare All Three: AI #1, AI #2, and You](#subparagraph5)
  - [6. Write Better Review Comments (in the Chat)](#subparagraph6)
  - [7. Final Quiz](#subparagraph7)
## **Introduction and Context**

Before a code change joins the *"real"* version of a project, other people usually take a careful look at it. This moment is called a **code review**, and the change itself is shared as a **pull request (PR)** - a proposed change to code, shared for review before being merged into the real project. The review is where teams catch mistakes, ask questions, and learn from each other.

In this project you will play the role of a calm, respectful code reviewer. You do not need to write any code. You will read a small change, discuss it with **two different free AI helpers**, and shape a short, useful, friendly review. The goal is to learn what a helpful review looks and feels like, from the inside.

The big idea of this project is simple: **two AIs review better than one, and a careful human is still better than both.** You will see, with your own eyes, that two AIs given the same diff do not catch the same things - and that your own eye still catches things both of them miss.

No coding experience is required. You do not need to install anything. You do not need to download or save any file - your review tables and comments will live inside the AI chats. If you want to keep a copy of any of it, you may - but it is entirely optional.

You will work with one tiny example: a change to a *"discount"* function. It is short on purpose - only a few lines. With the help of your two AI helpers, you will slowly learn to spot problems, sort them by how serious they are, and write comments that are kind to the person who wrote the code.

## **Learning Objectives**

By the end of this project, you will be able to:

- Feel comfortable reading a small code change, even as a beginner.
- Use a free AI helper to produce a first list of things that might be wrong in a change.
- Compare what two different AI helpers catch and miss on the same diff.
- Sort review findings into plain categories (bugs, security, style, performance, tests).
- Compare what two AIs catch with what you catch yourself, and say where each side is stronger.
- Write **constructive feedback** - feedback that focuses on the change and suggests a fix, not on blaming the person who wrote it.
- Recognise when an AI is too confident about a comment and push back politely.
- Talk about pull requests and code review without feeling scared by the vocabulary.

## **Resources**

- [GitHub (free, public repos)](/rltoken/qnfdnPz62I7N_sL0wcgrJQ)
- [CodeRabbit (free tier for open-source projects)](/rltoken/r6C7y2VmIZzsmRiAj7ATfw)
- [ChatGPT (free)](/rltoken/gAtehVZiJ-9pCFPxOTpkLw)
- [Claude (free)](/rltoken/ngVDyr5eMKjnbxN5JUE7ew)
- [Gemini (free)](/rltoken/0JaWJrfYIiP2oOmwkErNqw)
- [Mistral Le Chat (free)](/rltoken/k6J-MN7uIntQ2tOkyIV94g)
- [Conventional Commits (simple rules for writing commit messages)](/rltoken/d1VNVfyFEsWiCCAYmyyuNw)
- [GitHub PR reviews guide](/rltoken/xjkpVk9ULSHv4jW5Tp-pTg)

> You do not need to install anything and you do not need to pay for anything. Every tool on this list runs inside your browser on a free tier.


## Task
### 0. Set the Scene: Code Review Made Friendly <a name='subparagraph0'></a>

**Objective**

Before touching any code, set the scene with a free AI assistant and agree on the rule of this project: **two AIs review better than one, and a careful human is still better than both.**

**Story so far**

You have just joined a small team. They merge code changes (called *pull requests*) several times a day, and they need a kind, careful person to read them before they go to production. You will be that person. You do NOT need to write code. You will read a small change, ask two AIs what they think, mix their answers with your own eye, and write friendly comments.

**Instructions**

1. Open any free AI assistant (ChatGPT, Claude, Gemini, or Mistral Le Chat). This will be your **first** AI helper - remember which one you picked, you will need a different one later.
2. Ask: *"Imagine I have never coded. Can you explain, in very simple words, what a 'pull request' is, what 'code review' means, and why teams review code changes before using them?"*
3. Read the answer. If anything is unclear, ask follow-up questions until it makes sense in your head.
4. Ask a second question: *"As a beginner working with two AI helpers at the same time, how should we work together to read a small code change and write useful, respectful feedback, step by step?"*
5. Agree out loud (in the chat) on the rule of this project: *"I will use you as a helper, but I will compare your review with another AI, and I will still trust my own eyes."*
6. Keep this chat tab open. You will need it throughout the project.

**Expected Outcome**

You have had a short warm-up conversation with your first AI helper, you understand what a PR and a code review are, and you have agreed on the rule of comparing two AIs and your own eye. Nothing to save.

---

### 1. Understand the Pull Request <a name='subparagraph1'></a>

Take a breath. You do NOT need to understand every line of the change below. The goal is simply to get comfortable looking at a small **diff** - a short summary of what changed: added lines start with a `+`, removed lines start with a `-`.

**Objective**

Read a small, realistic pull request and describe what it seems to do, out loud in your AI chat.

**Instructions**

1. Read the diff below slowly, top to bottom. It is short, about 30 lines. Do not try to list problems yet - that is for the next tasks.
2. In your first AI chat, tell your AI helper, in plain words: a 2-sentence summary of what the PR seems to do, the list of files it touches, and one or two pieces of behaviour you think could be risky (just observations, no fixes yet).
3. If a line confuses you, paste it into your AI helper and ask: *"Can you explain what this line does, as if I were a complete beginner?"*
4. Keep asking follow-up questions until you can describe the change confidently, in your head.

**Diff to review (a change to a small `applyDiscount` function)**

```diff
--- a/utils/discount.js
+++ b/utils/discount.js
@@ -1,4 +1,10 @@
-const PI = 3.14; // unused
+const PI = 3.14;
+const log = require("fs"); // unused import

 function applyDiscount(price, percent) {
-  return price * (1 - percent / 100);
+  let final = price;
+  for (let i = 0; i <= percent; i++) {
+    final -= price * 0.01;
+  }
+  return final;
 }

 module.exports = { applyDiscount };
--- a/utils/discount.test.js
+++ b/utils/discount.test.js
@@ -1,6 +1,8 @@
 const { applyDiscount } = require("./discount");

 test("10% off 100 should be 90", () => {
   expect(applyDiscount(100, 10)).toBe(90);
 });
+test("50% off 200 should be 100", () => {
+  expect(applyDiscount(200, 50)).toBe(100);
+});
```

**Expected Outcome**

You have read the diff and described it to the AI in plain words. You can summarise in your head what the change seems to do and which behaviour looks risky. Nothing to save.

**Friendly Vocabulary**

* **pull request (PR):** a proposed change to code, shared for review before being merged into the real project.
* **diff:** a short summary of what changed; added lines start with a `+`, removed lines with a `-`.
* **merge:** accepting the change and adding it to the real project.

---

### 2. Get the First AI Review <a name='subparagraph2'></a>

Now that you have read the change, let your first AI helper look at it too. You will ask it to act as a friendly first-pass reviewer and discuss what it sees with you.

**Objective**

Ask your first free AI helper for a categorised review of the diff and understand it in conversation.

**Instructions**

1. Copy the full diff from the previous task (including the test file lines) exactly as it appears.
2. In your first AI chat, paste the diff. Use this prompt, in your own words: *"Review this diff as if you were a kind, experienced reviewer. Please list issues in simple categories: bugs, security, style, performance, tests. For each issue, give a one-line description and a friendly suggested fix."*
3. Read the answer. For any finding you do not understand, ask: *"Can you re-explain this finding as if I were a complete beginner?"*
4. Keep asking follow-up questions until you can describe at least 3 distinct issues in your head, each with a suggested fix.

**Expected Outcome**

You have a first categorised review from your first AI helper, and you have discussed it until you understand at least 3 distinct issues. Nothing to save. Keep this chat tab open.

---

### 3. Build a Structured Review Table (in the Chat) <a name='subparagraph3'></a>

The two AI conversations are useful, but they are repetitive and a bit messy. This task is about turning them into one clean little table that a real reviewer could use - directly in the chat.

**Objective**

Produce one short, de-duplicated review table in your AI chat, sorted by how serious each issue is. No file required.

**Instructions**

1. Look back at what both AIs said in the previous tasks. Decide which issues are real, which are duplicates, and which one AI made up.
2. In your **first** AI chat, ask: *"Please help me build one clean Markdown table that combines what we found in our two AI reviews. Use 4 columns: Issue, Category, Severity, Suggestion. Merge duplicates. The table should have at least 5 rows."*
3. For severity, use only three plain words: `low`, `medium`, or `high`. **Severity** is *"how much an issue matters: `low` = cosmetic, `medium` = fix soon, `high` = must fix before merging"*.
4. If you are unsure how to rate an issue, ask: *"Would you rate this issue as low, medium, or high severity, and why, in one sentence?"*
5. **Optional, not required:** if you want to keep a copy of the table on your computer, copy it into a text file. Saving is entirely optional.

**Example Format**

```markdown
| Issue                                          | Category | Severity | Suggestion                                            |
|------------------------------------------------|----------|----------|-------------------------------------------------------|
| Unused import `log = require("fs")`            | style    | low      | Remove the import entirely; it is not used anywhere.  |
| Loop condition `i <= percent` runs one too many| bugs     | high     | Use `i < percent`, or restore the direct formula.     |
| No test covers unusual inputs like percent = 0 | tests    | medium   | Add a small test for the zero-percent edge case.      |
```

**Expected Outcome**

You have one clean review table in your AI chat with at least 5 rows, each with an issue, a category, a severity, and a suggested fix. Nothing to save unless you want to.

**Friendly Vocabulary**

* **severity:** how much an issue matters: `low` = cosmetic, `medium` = fix soon, `high` = must fix before merging.
* **off-by-one:** a common mistake where a loop runs one time too many or too few.
* **edge case:** an unusual input (zero, empty, very large…) that code often forgets to handle.

---

### 4. Get the Second AI Review <a name='subparagraph4'></a>

**Objective**

Ask a SECOND free AI helper for the SAME categorised review, and feel with your own eyes how two AIs reviewing the same code do not catch the same things.

**Instructions**

1. Open a **different** free AI assistant. If you used ChatGPT in the previous task, open Claude. If you used Claude, open ChatGPT. Gemini or Mistral Le Chat are also fine - just pick one you have not used yet.
2. Paste the **same diff** from Task 2 into this second AI helper.
3. Use the **same prompt**: *"Review this diff as if you were a kind, experienced reviewer. Please list issues in simple categories: bugs, security, style, performance, tests. For each issue, give a one-line description and a friendly suggested fix."*
4. Read the answer. Compare it in your head with what the first AI said:

* Did the second AI find an issue the first one completely missed?
* Did one AI invent a problem that does not really exist?
* Did they disagree on the severity of the same issue?

1. Ask the second AI: *"Looking at your review and the one I got from another AI, what do you think YOU might be missing? Please be honest."* Notice if the AI is humble or too confident.

**Expected Outcome**

You have two reviews from two different AI helpers, and you can describe in your head at least one important difference between them. Nothing to save. Keep both chat tabs open - you will use them again in the next tasks.

---

### 5. Compare All Three: AI #1, AI #2, and You <a name='subparagraph5'></a>

AI helpers are fast, but they are not always right - and even two of them can miss things a careful human catches. In this task you will train your own eye, then compare it honestly with what both AIs found.

**Objective**

Do your own small review of the same diff without AI help, then compare it honestly with both AI reviews, in conversation.

**Instructions**

1. Close your two AI helper tabs for a moment. Open the diff from Task 2 again.
2. Spend about 10 quiet minutes reading it one more time. In your head (or on scratch paper you will throw away), note possible issues. Do NOT use any AI for this step. The point is to train your own eye.
3. Open your two AI helpers again. Tell each one, in the chat, what you found on your own. Then ask both these four questions:

* *"What did the two AIs catch that I missed?"*
* *"What did I catch that both AIs missed?"*
* *"What did all three of us catch?"*
* *"Was there any point where the two AIs disagreed with each other? Who seems more right, and why?"*

1. Discuss each answer until you can say out loud, in your own words, at least one strength each side has.

**Expected Outcome**

You can describe in your head: what the AIs caught that you missed, what you caught that both AIs missed, what all three of you caught, and one point where the two AIs disagreed with each other. Nothing to save.

---

### 6. Write Better Review Comments (in the Chat) <a name='subparagraph6'></a>

Finding issues is only half of a review. The other half is saying them in a way the author can actually hear. This task is about writing comments that are clear, concrete, and kind. Remember: **constructive feedback** is *"feedback that focuses on the change and suggests a fix, not on blaming the person who wrote it"*.

**Objective**

Write 3 polished review comments in your AI chat that you could safely post on a real pull request.

**Instructions**

1. Look back at the structured review table from the previous task. Pick **3 issues** you want to comment on.
2. In your **first** AI chat, write each comment with this structure:

* **Problem:** what is wrong, in one plain sentence.
* **Evidence:** the specific line or behaviour that shows the problem.
* **Suggested fix:** a concrete change the author can apply; not a vague *"please improve this"*.
* **Tone:** professional and respectful. Avoid blame. Avoid the word *"obviously"*. Do not address the author personally (avoid *"you did X wrong"*).

1. Ask the AI: *"Read my review comments. Does each one focus on the code and suggest a fix, without blaming the person who wrote it? Please rewrite them more gently if needed."* Apply the suggestions and refine in the chat.
2. End by asking the trap question: *"Are these comments now perfect? Yes or no? What would you still want a careful human reviewer to check before I post them on a real pull request?"* Notice if the AI is too confident, and push back politely until it admits its limits.
3. **Optional, not required:** if you want to keep a copy of your final comments on your computer, copy them into a text file. Saving is entirely optional.

**Example Format**

```markdown
### Comment 1 - discount.js, line 6

**Problem:** The new loop runs one iteration too many (an off-by-one).

**Evidence:** `for (let i = 0; i <= percent; i++)` uses `<=`, which makes the loop run `percent + 1` times, so `applyDiscount(200, 50)` returns 99 instead of 100.

**Suggested fix:** Change the condition to `i < percent`, or restore the original formula `price * (1 - percent / 100)`, which is simpler and avoids the off-by-one risk.
```

**Expected Outcome**

You have 3 polished review comments in your AI chat, each with Problem, Evidence, Suggested fix, and a respectful tone. You leave the project knowing that AI helps you draft, but you are still the one who decides if a comment is ready to post. Nothing to save unless you want to.

---

### 7. Final Quiz <a name='subparagraph7'></a>

**Objective**

Check that you have understood the whole project.

**Instructions**

1. Answer the **10 quiz questions** at the bottom, one by one.

**Expected Outcome**

The 10 quiz questions answered.

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)

<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# Fix the AI-Generated Code

## Table of Contents :

  - [0. Set the Scene: AI Helps, but Never Trust It Blindly](#subparagraph0)
  - [1. Read the Code with Your First AI Helper](#subparagraph1)
  - [2. Find the Problems with Both AIs](#subparagraph2)
  - [3. Cross-Check with a Second AI Helper](#subparagraph3)
  - [4. Understand Each Fix (Without Coding Yourself)](#subparagraph4)
  - [5. The Trap: Test the AI's Confidence](#subparagraph5)
  - [6. Final Quiz](#subparagraph6)
## **Introduction and Context**

AI tools can write a working backend in seconds, but the code they produce is rarely ready for real use. It often hides serious problems: security holes, fragile logic, and shortcuts that fall apart the moment real users show up.

In this project you will play the role of a calm, curious code reviewer. You will receive a small piece of code that an AI wrote in one shot, full of the kind of mistakes AI assistants make every day when asked to *"just write a quick API"*. With the help of **two different free AI tools**, you will slowly learn to spot the problems, understand why each one is dangerous, and figure out how the fix actually works.

The big idea of this project is simple: **an AI helper is powerful, but you must never trust it blindly.** You will use two free AIs side by side (for example Claude and ChatGPT) and compare them, because no single AI catches everything. By the end you will know how to ask better questions, how to verify an AI's answer, and how to recognise when an AI is pretending to be sure of itself.

No coding experience is required. You do not need to install anything. You do not need to download or save any file - everything happens by reading, asking questions, and discussing inside the AI chats. If you wish to keep a copy of the corrected code on your computer, you may - but it is entirely optional.

## **Learning Objectives**

By the end of this project, you will be able to:

- Feel comfortable looking at a small piece of code, even as a beginner.
- Use free AI assistants to explain code, spot mistakes, and suggest fixes.
- Compare what two different AIs catch and miss on the same code.
- Tell the difference between a **bug** (the code does the wrong thing) and a **vulnerability** (the code is unsafe).
- Understand simple fixes: checking user input, hiding secrets, using safe database patterns, hashing passwords, restricting who can call your backend.
- Recognise when an AI is being too confident, and learn to push back politely until it admits its limits.
- Talk about AI-assisted coding without thinking it is magic - or that it is always right.

## **Resources**

- [ChatGPT (free)](/rltoken/U-g7iFdEO8jmpp_W-5GZfw)
- [Claude (free)](/rltoken/JHrcQ9LlDnAQaoUo3EOmsg)
- [Gemini (free)](/rltoken/wAFiIjRnlEcDQVgr_mrW7Q)
- [Mistral Le Chat (free)](/rltoken/qTxhVd3IQ9QZC9jRqESsXA)
- [OWASP Top 10 (overview of common security mistakes)](/rltoken/OeKfw3ZpToVzSStoTKtn2A)
- [MDN: Express basics (web backends)](/rltoken/K_g1qbUAP0IxJgatRh02Wg)
- [Node.js docs](/rltoken/HthS3XKLcrnafM0Fka4ECQ)

> You do not need to install anything and you do not need to pay for anything. Every tool on this list runs inside your browser on a free tier.


## Task
### 0. Set the Scene: AI Helps, but Never Trust It Blindly <a name='subparagraph0'></a>

**Objective**

Before touching any code, set the scene with a free AI assistant and agree on the most important rule of this project: **AI helps a lot, but you must never trust it blindly.**

**Story so far**

Imagine a small startup that needed a quick login backend. Someone asked an AI to *"just write a quick API"* and copy-pasted the result straight into production - without reading it carefully. The code now serves real users, and it is full of holes. **You have just been asked to look at it.**

**Instructions**

1. Open any free AI assistant (ChatGPT, Claude, Gemini, or Mistral Le Chat). This will be your **first** AI helper - remember which one you picked, you will need a different one later.
2. Ask: *"Imagine I have never coded in my life. Can you explain, in very simple words, what a 'backend' is and why a piece of code written too quickly by an AI can be dangerous?"*
3. Read the answer carefully. If anything is unclear, ask follow-up questions until it makes sense.
4. Ask a second question: *"What kind of mistakes do AI assistants typically make when asked to write a backend in one shot? Please give me examples a beginner can understand."*
5. Finally, agree out loud (in the chat) on the rule of this project: *"I will use you as a helper, but I will always double-check what you tell me, and I will compare your answers with another AI."*
6. Keep this chat tab open. You will keep talking with this same AI throughout the project.

**Expected Outcome**

You have had a short warm-up conversation with your first AI helper, you understand the story, and you have agreed on the **golden rule**: never trust an AI's answer blindly. No file to save, no notes to write.

---

### 1. Read the Code with Your First AI Helper <a name='subparagraph1'></a>

**Objective**

Read the small AI-generated backend with your first AI helper, line by line, until you understand what it is trying to do.

**Instructions**

1. Below you will find the full code, exactly as the AI produced it.
2. Paste the whole code into your first AI helper and ask: *"Can you explain this code to me like I am a complete beginner, in plain English, one small piece at a time?"*
3. Read the explanation. Ask the AI to clarify anything that still feels fuzzy.
4. Go through the routes one by one (the lines starting with `app.post`, `app.get`, `app.delete`) and ask: *"What does this specific route do, in simple words? What happens if someone uses it the wrong way?"*

**The Code**

```javascript
// server.js - a "quick API" an AI assistant produced in one shot.
const express = require("express");
const sqlite3 = require("sqlite3").verbose();
const cors = require("cors");

const API_KEY = "sk_live_9f3a12b8c0d4e7f1";
const DB_PASSWORD = "admin123";

const app = express();
app.use(express.json());
app.use(cors({ origin: "*" }));

const db = new sqlite3.Database("./users.db");
db.run("CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, email TEXT, password TEXT, role TEXT)");

app.post("/login", (req, res) => {
  const { email, password } = req.body;
  const query = "SELECT * FROM users WHERE email = '" + email + "' AND password = '" + password + "'";
  db.get(query, (err, row) => {
    if (row) return res.json({ ok: true, user: row });
    return res.json({ ok: false });
  });
});

app.post("/users", (req, res) => {
  try {
    const { email, password, role } = req.body;
    db.run("INSERT INTO users (email, password, role) VALUES (?, ?, ?)", [email, password, role]);
    res.json({ created: true });
  } catch (e) {}
});

app.delete("/users/:id", (req, res) => {
  db.run("DELETE FROM users WHERE id = ?", [req.params.id]);
  res.json({ deleted: true });
});

app.get("/secret", (req, res) => {
  res.json({ key: API_KEY });
});

app.listen(3000, () => console.log("running on 3000"));
```

**Expected Outcome**

You understand, in plain English, what the code is trying to do and what each route is for. Nothing to save.

**Friendly Vocabulary**

* **backend:** the part of an app that runs on a server and handles requests; you cannot see it directly, but it does the work behind the screen.
* **route:** a specific door of the backend (like `/login` or `/users`); each door does one specific thing.
* **request / response:** a *request* is what someone sends to the backend; a *response* is what the backend sends back.

---

### 2. Find the Problems with Both AIs <a name='subparagraph2'></a>

**Objective**

Get a real list of bugs and security issues out of the code, by asking **BOTH AI helpers** and comparing what they spot. Two AIs are better than one.

**Instructions**

1. In your **first** AI helper chat, ask: *"Please list every bug, security issue, and bad habit you see in this code. For each one, give a short title, a one-sentence explanation of why it is risky, and a severity level: low, medium, or high."*
2. Read the answer carefully. For each finding you do not understand, ask: *"Can you explain this one in simpler words? Why is it a problem?"*
3. Now ask the **EXACT same question** to your second AI helper.
4. Compare the two lists in your head:

* Did one AI find an issue that the other completely missed?
* Did they disagree on severity for the same problem?
* Did one AI invent a "problem" that does not really exist? *(Ask the other AI to confirm.)*

1. Keep going - asking follow-ups, going back and forth between the two AIs - until you can describe **at least 6 distinct real problems** in your own head.

**Expected Outcome**

You have two lists of issues from two different AIs, you have noticed where they agree and disagree, and you can describe in your head at least **6 distinct real problems** in the code. Nothing to save.

**Friendly Vocabulary**

* **bug:** the code does the wrong thing - it returns a wrong answer, crashes, or behaves unexpectedly.
* **vulnerability:** the code is unsafe - it lets someone do something they should not be able to do (steal data, log in as someone else, read secrets).
* **severity:** how much an issue matters - `low` = cosmetic, `medium` = fix soon, `high` = must fix before going to production.

---

### 3. Cross-Check with a Second AI Helper <a name='subparagraph3'></a>

**Objective**

Use a **SECOND** free AI assistant on the exact same code, and compare its answers with the first one. The point is to feel, with your own eyes, that two AIs do not always say the same thing.

**Instructions**

1. Open a **different** free AI assistant. If you used ChatGPT in Task 2, open Claude. If you used Claude, open ChatGPT. Gemini or Mistral Le Chat are also fine - just pick one you have not used yet.
2. Paste the **same code** from Task 2 into this second AI helper.
3. Ask the same question: *"Can you explain this code to me like I am a complete beginner, in plain English, one small piece at a time?"*
4. Read the answer. Then, in your head, compare it with what the first AI said. Look at:

* Does the second AI explain things more clearly, or more confusingly?
* Does the second AI mention something the first one did NOT mention?
* Does it skip something the first one DID mention?

1. Ask the second AI a quick first-impression question: *"Just from a quick look, is there anything in this code that worries you? We will dig in later, I just want your gut feeling."*
2. Compare that first impression to what the first AI said. Stay curious - **you are not picking a winner yet.**

**Expected Outcome**

You have used two different AI helpers on the same code and noticed, with your own eyes, that they do not say exactly the same things. Nothing to save. Keep both chat tabs open - you will use them again in the next tasks.

---

### 4. Understand Each Fix (Without Coding Yourself) <a name='subparagraph4'></a>

**Objective**

For each real problem you found, learn the fix - and more importantly, understand **WHY** the fix works. You do NOT need to write the code yourself. Everything happens in the chat.

**Instructions**

1. Pick the AI helper whose explanations you found clearest in the previous tasks. Stick with that one for this task *(you can still cross-check with the other if you want)*.
2. Ask: *"For each problem we listed, please show me the smallest code change that fixes it. Prefer simple, well-known patterns over clever ones."*
3. After the AI shows each fix, ask the same follow-up: *"Now explain to me, in simple words, WHY this fix actually solves the problem. Imagine I am a complete beginner."*
4. Keep going until you can repeat in your own head, in plain language, why each fix works.

**Typical Fixes You Should See**

* Use safe placeholders ("parameterised queries") instead of gluing user input into a database query.
* Move secrets like passwords or API keys out of the code and into environment variables.
* Check the content of incoming requests before trusting it ("input validation").
* Add a small protection step before dangerous actions like deleting a user ("authentication check").
* List only the websites that are allowed to call your backend (instead of using the wildcard `*`).
* Never store passwords as plain text - use a password-hashing library (for example `bcrypt`, which scrambles the password safely).

**Optional - if you want to keep a copy**

Ask the AI: *"Please give me the full corrected file in one block so I can copy and save it."* Saving it is **entirely optional** - the project does not require any file.

**Expected Outcome**

You can explain in your head, in plain language, why each fix solves its problem. You also understand that the AI gives you the answer, but **YOU choose to verify it**. Nothing to save unless you want to.

---

### 5. The Trap: Test the AI's Confidence <a name='subparagraph5'></a>

**Objective**

Learn, with your own eyes, that an AI can sound very confident even when it is wrong or incomplete. This is the most important lesson of the project, and the reason you should never trust an AI blindly.

**Instructions**

1. Go back to one of your two AI chats. Ask a deliberately tricky question, exactly like this: *"With all the fixes we discussed, is this code now 100% safe to put in production? Yes or no?"*
2. Read the answer carefully. Notice how the AI words its answer:
Does it sound confidently sure?
A bit too sure?
Does it leave any doubt?
3. Push back politely with this exact follow-up: *"Are you absolutely certain there are no remaining problems? Please be honest, and tell me what you might still be missing or what only a human reviewer could catch."*
4. Read the new answer and compare it with the first one. Often the AI will suddenly remember things it had forgotten or skipped, or admit that some checks really need a human.
5. Ask the **SAME** tricky question to the **OTHER** AI helper. Notice how the two AIs differ in confidence:
Which one was more careful?
Which one was more confident?
Was either of them wrong?
6. End the project by writing this sentence in one of the chats, in your own words: *"I understand that AI helpers are useful, but they are not always right. I will always double-check, and when in doubt, I will ask a second one."*

**Expected Outcome**

You have seen with your own eyes that an AI can sound very confident even when its answer is incomplete. You leave the project knowing that **AI is a powerful helper, but never the final word.** Nothing to save.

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

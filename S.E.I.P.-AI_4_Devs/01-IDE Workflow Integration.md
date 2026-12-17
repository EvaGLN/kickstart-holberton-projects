<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# IDE Workflow Integration

## Table of Contents :

  - [0. Set the Scene: AI in the IDE - Many Tools, One Goal](#subparagraph0)
  - [1. Install VS Code + a Free AI Add-on](#subparagraph1)
  - [2. Try Completion and Chat in VS Code](#subparagraph2)
  - [3. Let the AI Run a Small Errand (Agent Mode)](#subparagraph3)
  - [4. Try a Second AI-IDE: Cursor](#subparagraph4)
  - [5. Generate a Tiny App with the Tool of Your Choice](#subparagraph5)
  - [6. The Trap: Stay in Control of the AI](#subparagraph6)
  - [7. Final Quiz](#subparagraph7)
## **Introduction and Context**

Most coders today do not write every line by themselves. They sit in a code editor with a friendly AI helper right next to them, ready to suggest the next line, explain a confusing part, or even run small errands across several files. This project invites you to try that same workflow, step by step, as a total beginner - and to discover that there is more than one way to do it.

You will install **VS Code** (a free code editor) and add a **free AI assistant** into it. Then you will try a second, different setup: **Cursor**, an AI-first code editor where the AI is built in from the start. You will feel both, compare them, and pick the one that fits you best to build a tiny first app.

The big idea of this project is simple: **there is not ONE single way to use AI inside a code editor - there are many tools, and you should try a few before picking yours.** You will also discover three different ways of working with the AI: quiet grey suggestions as you type, a side chat like a private tutor, and an agent mode where the AI takes several steps on its own.

Even if you have never coded, this project will let you feel what it is like to code with a helpful AI friend next to you. All the tools are free. Files will live on your computer because that is how a code editor works - but nothing has to be uploaded or handed in. The check at each step is what you have done and seen, not a file you must produce.

## **Learning Objectives**

By the end of this project, you will be able to:

- Get comfortable installing and using a code editor (VS Code, then Cursor) without feeling lost.
- Recognise when **inline completion** (the quiet grey-text suggestions) is helpful versus misleading.
- Know when to ask the AI in **chat** (a side panel tutor) versus let it run in **agent mode** (where it takes several steps on its own).
- Compare two different AI-IDE setups (VS Code + add-on, Cursor) and say which one fits you best.
- Generate your very first tiny app with AI help.
- Stay in control of the AI: stop it, redirect it, push back when it sounds too confident.
- Talk about AI-in-the-editor without feeling scared by the vocabulary.

## **Resources**

- [VS Code (free code editor)](/rltoken/7_hkfhElbr7lvZvCq3zyKQ)
- [Cursor (free AI-first code editor, Free plan)](/rltoken/UUIjNMscXCv7vEzAnmEkLA)
- [GitHub Copilot in VS Code (Copilot Free plan, no API key required)](/rltoken/5rD_XcF3Ql6rVaIMyjsKqg)
- [Copilot Student (free for verified students via GitHub Education)](/rltoken/sgUpbLKgoyuP6JUo3RncyA)
- [Cline (free AI add-on for VS Code, agent-focused)](/rltoken/v3x2LCswQBvLHOu-gMkhRg)
- [Google AI Studio (free API key for Cline, limited quota)](/rltoken/IvSVB6Near6X4wYTHY5Fvg)
- [ChatGPT (free)](/rltoken/2MJjaxmhzg1Q4YS1KfhmiQ)
- [Claude (free)](/rltoken/-GqiN7bsTfHlilnIkhl5oA)
- [Gemini (free)](/rltoken/vXdbfXLiFvFT5u2bjxZQ_g)
- [Mistral Le Chat (free)](/rltoken/4xQJnTW_6p2KsnUdH9m0Cg)

> Every tool on this list is free. If a step feels scary, pause and ask a free AI helper in your browser to explain it like you are a total beginner.


## Task
### 0. Set the Scene: AI in the IDE - Many Tools, One Goal <a name='subparagraph0'></a>

**Objective**

Before installing anything, set the scene with a free AI assistant in your browser. The big idea of this project: **there is not ONE single way to add AI to a code editor - there are many tools, and you will try TWO of them.**

**Story so far**

Most coders today do not write every line by themselves. They sit in a code editor with a friendly AI helper right next to them. There are many flavours of this: VS Code with a free add-on (GitHub Copilot, Cline), or Cursor, a brand-new editor with the AI built in from the start. In this project you will try two of them, feel the differences, and build a tiny app.

**Instructions**

1. Open any free AI assistant in your browser (ChatGPT, Claude, Gemini, or Mistral Le Chat). This is your **browser AI helper**: a backup tutor you will keep open all along the project, especially to debug installation issues.
2. Ask: *"Imagine I have never coded. Can you explain in very simple words what an 'IDE' (code editor) is and how a free AI assistant inside it can help a beginner read, write, and fix code?"*
3. Read the answer. If anything is unclear, ask follow-up questions until it makes sense in your head.
4. Ask a second question: *"What are the main differences between using VS Code with an AI add-on (like GitHub Copilot or Cline) and using Cursor, the AI-first code editor? Which one would be easier for a complete beginner to try first?"*
5. Read the answer. Keep this chat tab open - you will use this browser AI as a backup helper throughout the project.

**Expected Outcome**

You have had a short warm-up conversation, you understand that there are many AI-IDE tools out there, and you know you will try TWO of them in this project (VS Code + add-on, then Cursor). Nothing to save.

---

### 1. Install VS Code + a Free AI Add-on <a name='subparagraph1'></a>

Take a deep breath. This is your first install. Every tool we use here is free. Your browser AI helper can walk you through every click if you feel unsure.

**Objective**

Set up a working AI-assisted code editor: VS Code + a free AI add-on.

**Instructions**

1. Download and install **VS Code** from https://code.visualstudio.com/. If you feel lost, ask your browser AI helper: *"How do I install VS Code on my computer, step by step, as a beginner?"*
2. Inside VS Code, set up ONE free AI add-on. An **add-on** (also called extension or plugin) is a small tool inside VS Code that gives it new features. The instructions here use **GitHub Copilot** as the main example: it is built into recent versions of VS Code, has a free plan, needs no API key, and offers the three styles of AI help used in this project (completion, chat, and agent mode). **Cline** is a good alternative, focused on agent mode.

* **GitHub Copilot:** click the Copilot icon in the Status Bar at the bottom of VS Code, select **Use AI Features**, and follow the prompts.
* **Cline:** open the Extensions panel (click the four-square icon on the left, or press Ctrl/Cmd+Shift+X), search for *"Cline"*, and click Install.

1. Connect your add-on to a free AI model.

* **GitHub Copilot** does not need an API key: sign in with your free GitHub account and you are placed on the **Copilot Free** plan (no payment needed). Its chat and agent allowance is limited, so keep your requests small and clear. If you are a verified student, you can also activate the free **Copilot Student** plan through GitHub Education (https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-students) - activation can take a few days, so start with Copilot Free in the meantime. Pick Copilot if you want zero friction.
* **Cline** needs an **API key** (a secret string that lets your editor talk to an AI model over the internet). Create a free key at Google AI Studio (https://aistudio.google.com/app/apikey), then in Cline's settings choose **Google Gemini** as the API Provider and paste the key into the **Gemini API Key** field. Free quotas are small, so if you get a "quota exceeded" or "429" error, wait a little or switch to GitHub Copilot.

1. Open any file inside VS Code and check that the AI is alive: either start typing and watch for a light grey suggestion, or open the side chat panel and ask a simple question like *"Hello, are you there?"*
2. If anything breaks, copy the exact error message and ask your browser AI helper: *"I got this error when setting up my VS Code AI add-on. How do I fix it, step by step?"*

**Expected Outcome**

VS Code is installed, your chosen AI add-on is working, and you have either seen a grey inline suggestion or received a chat reply. Nothing to save.

**Friendly tips**

* Keep your API key (that secret string) out of any file you share. Paste it into the add-on's settings screen, never into the code itself.
* If the AI does not respond, restart VS Code once. Many settings only take effect after a reload.

---

### 2. Try Completion and Chat in VS Code <a name='subparagraph2'></a>

This is the fun part. You will watch the AI quietly suggest code in grey text, and you will chat with it like a patient tutor. It is okay if things feel clumsy at first.

**Objective**

Feel what **inline completion** (the editor quietly suggests the next bit of code in light grey text as you type, and you can accept it with a single key) and **chat mode** (a side panel where you can ask the AI questions about the code you have open, like a private tutor) are really like.

**Instructions**

1. Inside VS Code, create a new file called `snippet.js`. Paste the starter code below exactly as it is:

```javascript
// snippet.js - a small function that needs cleanup
function checkUser(u) {
  if (u.age > 18) {
    if (u.subscribed == true) {
      if (u.country != "FR") {
        return true;
      } else {
        return false;
      }
    }
  }
  return false;
}
```

1. Put your cursor under the function and start typing `function describeUser(u) {`. Wait a second. A quiet grey suggestion should appear. **This is completion.** Press the key your add-on shows (usually `Tab`) to accept it. If nothing appears, ask your browser AI helper: *"How do I trigger inline completion in my VS Code AI add-on?"*
2. Open the AI's side chat panel inside VS Code. Paste the `checkUser` function and ask: *"Please rewrite `checkUser` so that it is easier for a beginner to read, without changing what it does. Explain your changes in plain English."*
3. Read the explanation. Ask follow-up questions until you understand every change. Apply the rewrite directly into `snippet.js` in VS Code.
4. **Optional, not required:** keep `snippet.js` on your computer for later if you want. The file already exists - you do not need to do anything special.

**Expected Outcome**

You have used both completion (the grey suggestions) and chat mode (the side panel), and you can describe in your head how each one feels. Nothing to save unless you want to.

---

### 3. Let the AI Run a Small Errand (Agent Mode) <a name='subparagraph3'></a>

Now you will try **agent mode** (a mode where the AI is allowed to take several steps on its own, create or edit files, and report back). You stay in charge. You can approve, stop, or redirect at any time.

**Objective**

Watch the AI perform a small multi-step task on its own, and learn how to stay in control.

**Instructions**

1. Turn on agent mode in your add-on. In **GitHub Copilot**, open the Chat view (chat icon in the title bar) and select **Agent** in the agents dropdown at the bottom of the chat view. If your add-on does not support agent mode, install **Cline** from the Extensions panel - it is built around agent mode. Ask your browser AI helper: *"How do I turn on agent mode in my VS Code AI add-on, as a beginner?"*
2. Give the agent this small errand, in your own words: *"Please create a new folder called `mini-agent-demo`. Inside it, add a short `README.md` describing a dice-rolling function, a `dice.js` file that exports a function `roll(sides)`, and a `dice.test.js` file that calls `roll(6)` five times and prints the results. Explain what you did after each step."*
3. Watch the agent work. Notice when it asks for confirmation, when you had to step in, and what it created. **If something feels off, stop the agent**, describe what you noticed in the chat, and ask it to try again differently.
4. **Optional, not required:** keep the `mini-agent-demo/` folder on your computer if you want. The agent already created it on disk - you do not need to do anything more.

**Expected Outcome**

You have watched an agent create files for you, and at least once you have approved, stopped, or redirected it. Nothing to save unless you want to.

---

### 4. Try a Second AI-IDE: Cursor <a name='subparagraph4'></a>

**Objective**

Try a SECOND AI-in-the-IDE setup: **Cursor**, an AI-first code editor where the AI is built in from the very first install. Compare how it feels with VS Code + add-on.

**Instructions**

1. Download and install **Cursor** from https://cursor.com/. It has a **Free plan** that gives you a limited usage allowance (Agent, Chat, and Tab completions) at no cost. The interface looks very similar to VS Code, but the AI is built in from the start.
2. Open Cursor. Sign in when prompted - you can use Google, GitHub, Apple, or an e-mail address (no payment needed for the Free plan). The sign-in page may show xAI or Grok branding: this is normal. If you already had an account on the older Hobby plan, it keeps working.
3. Re-create the same `snippet.js` file as in Task 3 (or open the one you already have on disk), and try the SAME two things you tried in VS Code:

* **Completion:** start typing a new function. Watch the grey suggestion appear and accept it with `Tab`.
* **Chat:** press `Cmd/Ctrl+L` (or click the chat icon) to open the AI chat panel. Paste `checkUser` and ask the same rewrite question: *"Please rewrite `checkUser` so that it is easier for a beginner to read, without changing what it does. Explain your changes in plain English."*

1. Now ask your browser AI helper: *"I just tried VS Code with an add-on and Cursor. Can you remind me of the main differences between these two setups for a beginner?"*
2. In your head, decide which one felt easier or more useful for you. There is no wrong answer - both are valid choices, and many engineers switch between them.

**Expected Outcome**

You have installed and tried Cursor, you have used both completion and chat there, and you can say in your head whether you prefer VS Code + add-on or Cursor for your own work. Nothing to save.

**Friendly tip**

Cursor has paid tiers, but you do NOT need them for this project. The Free plan covers everything we are doing here.

---

### 5. Generate a Tiny App with the Tool of Your Choice <a name='subparagraph5'></a>

This is the moment where everything you just tried comes together. You will generate a tiny project from nothing, with an AI helping at every step. Pick the tool (VS Code + add-on OR Cursor) that felt easier in the previous task.

**Objective**

Generate a tiny working app from scratch, using AI inside your editor of choice.

**Instructions**

1. Pick ONE of these beginner-friendly app ideas (or ask your AI for a fourth one):

* A simple web page that displays jokes from a small `jokes.json` file.
* A small Node.js script that prints the current weather from a free public weather API (Application Programming Interface, a way for your program to ask another program for data).
* A small Python script that reads a text file and prints the word count plus the top 5 most common words.

1. Open your favourite editor (VS Code + add-on OR Cursor). Create an empty folder for your project. You can name it `mini_project` (the exact name does not matter).
2. Use a mix of the THREE styles of AI help you discovered:

* **Completion** for the easy boilerplate (imports, function skeletons, simple shapes).
* **Chat** for explanations or to fix a problem when something breaks.
* **Agent mode** to scaffold several files at once or to do the same edit across a few files.

1. Run the project at least once from beginning to end to check it actually works in your terminal or browser. If it does not, copy the error message and paste it into the chat: *"I got this error when I ran my mini-project. How do I fix it, in beginner-friendly words?"*
2. **Optional, not required:** keep the `mini_project/` folder on your computer if you are proud of it. It already exists on disk - you do not need to do anything more.

**Expected Outcome**

You have generated a tiny working app from nothing, using AI inside your editor of choice, and you have run it at least once successfully. Nothing to save unless you want to.

---

### 6. The Trap: Stay in Control of the AI <a name='subparagraph6'></a>

**Objective**

Learn, with your own eyes, that an AI inside your editor can sound very confident and even take wrong actions on its own when given a vague task. You leave the project knowing how to stay in charge.

**Instructions**

1. In your favourite editor (VS Code + add-on OR Cursor), open your `mini_project/` from the previous task and turn on agent mode again.
2. Give the agent a deliberately vague or risky request, exactly like this: *"Please make my whole `mini_project` better. Improve everything you think should be improved, in any file."*
3. Watch what happens carefully. Does the agent ask clarifying questions, or does it start changing many files on its own? **Stop it after a few seconds if it goes too far.**
4. Now ask your browser AI helper: *"My agent just tried to change everything in my project on its own. Was that safe? What should I do differently next time to stay in control?"*
5. Read the answer. Then push back: *"Are you sure your advice is enough? What if the agent had deleted something important - how would I have undone it?"*
6. End the project by writing this sentence in the chat, in your own words: *"I understand that AI in the IDE is powerful, but I am still the boss. I will give clear, small tasks and check the diff before accepting changes."*

**Expected Outcome**

You have seen with your own eyes that an AI agent can go too far if you give it a vague task. You leave the project knowing how to stay in control - by giving small clear tasks and checking what changed before accepting it. Nothing to save.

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

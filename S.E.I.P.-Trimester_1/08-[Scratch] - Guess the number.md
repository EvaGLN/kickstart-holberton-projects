<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# [Scratch] - Guess the number

## Table of Contents :

  - [0. Create the Game Variables](#subparagraph0)
  - [1. Generate a Random Secret Number](#subparagraph1)
  - [2. Ask the Player for a Guess](#subparagraph2)
  - [3. Add Range Selection](#subparagraph3)
  - [4. Add Sound and Visual Feedback](#subparagraph4)
  - [5. Add Limited Attempts](#subparagraph5)
  - [6. Validate your knowledge](#subparagraph6)
### Introduction and Context

This project challenges you to create a complete interactive game where the computer chooses a **random number**, and the player must **guess it**.

It’s a milestone project: learners will design a full **input–process–output system**, reinforcing logic, flow control, and debugging skills.
The goal is to simulate a real-world problem-solving scenario using **decision making**, **looping**, and **variables** to manage game state.

---

### Learning Objectives

By the end of this project, learners will be able to:

1. Generate random values and store them using variables.
2. Use **conditional statements** to compare user input with a hidden value.
3. Design and control **game loops** with win/lose outcomes.
4. Implement input validation and feedback logic.
5. Combine multiple Scratch concepts into a self-contained interactive game.

---

### Resources

* [Scratch Wiki – Variables](/rltoken/nSkmUsbDv0i2w39t0O4iOA)
* [Scratch Wiki – Operators (Comparison)](/rltoken/uSVnFmScrR7duKO7pSWEAw)
* [Scratch Wiki – Ask and Answer Blocks](/rltoken/LodvI3FAirSrqHFXI52A6A)
* [Scratch Wiki – Pick Random (Block)](/rltoken/QkIejO0EoiSDBiNZzMubUg)
* [Scratch Wiki – Repeat Until (Block)](/rltoken/p7NX2Ftzg7I1DPyR1uhTsg)
* [Scratch Wiki – Sounds](/rltoken/Sk8LF6k6O_CN9fYBhplstw)


## Task
### 0. Create the Game Variables <a name='subparagraph0'></a>

**Concept:**

Variables act as containers for data that can change — in this case, the **secret number**, the **player’s guess**, and the **attempt counter**. Understanding how to manage state with variables is critical for all future programming projects.

**References:**

* Scratch Wiki – Variables Overview

**Instructions:**

1. Open a new project and name it `Scratch_05_Guess_The_Number`.
2. Create the following variables (for all sprites):

* `SecretNumber`
* `Guess`
* `Attempts`

1. Add the **Cat_Main** sprite and clear the stage.
2. Save your project.

**Expected Outcome:**

A project with three global variables initialized and ready to track gameplay.

---

### 1. Generate a Random Secret Number <a name='subparagraph1'></a>

**Concept:**

The `pick random` block lets the computer make unpredictable choices — introducing **randomization** and **non-deterministic behavior**, both key in game development and simulation.

**References:**

* Scratch Wiki – Pick Random (Block)

**Instructions:**

1. Add the following blocks to `Cat_Main`:

* `when green flag clicked`
* `set [SecretNumber] to (pick random 1 to 10)`
* `set [Attempts] to 0`
* `say "I’m thinking of a number between 1 and 10..." for 2 seconds`

**Expected Outcome:**

Each time the game starts, a new random secret number is generated between 1 and 10.

---

### 2. Ask the Player for a Guess <a name='subparagraph2'></a>

**Concept:**

Interactivity requires player input. The `ask` and `answer` blocks let you read user input dynamically and store it — an essential step for creating games, forms, or conversational interfaces.

**References:**

* Scratch Wiki – Ask and Answer

**Instructions:**

1. Add to the script:

* `repeat until <(Guess) = (SecretNumber)>`

`ask "What’s your guess?" and wait`
`set [Guess] to (answer)`
`change [Attempts] by 1`
`if <(Guess) < (SecretNumber)> then`
`say "Too low!" for 2 seconds`
`if <(Guess) > (SecretNumber)> then`
`say "Too high!" for 2 seconds`

1. After the loop, add:

* `say "You got it! The number was " + (SecretNumber) for 2 seconds`
* `say "It took you " + (Attempts) + " tries!" for 2 seconds`

**Expected Outcome:**

The player can enter guesses repeatedly until they find the correct number, receiving feedback after each guess.

---

### 3. Add Range Selection <a name='subparagraph3'></a>

**Concept:**

Scalable design means allowing **parameter customization**. Adding a range selector introduces flexible difficulty and generalizes your program — an important step toward **code reusability**.

**References:**

* Scratch Wiki – Input Blocks

**Instructions:**

1. Before generating the secret number, add:

* `ask "Choose the maximum number for the range:" and wait`
* `set [MaxRange] to (answer)`
* `set [SecretNumber] to (pick random 1 to (MaxRange))`

1. Update your first message to:

* `say "I’m thinking of a number between 1 and " + (MaxRange) for 2 seconds`

**Expected Outcome:**

Players can define the difficulty by setting the maximum number for the random range.

---

### 4. Add Sound and Visual Feedback <a name='subparagraph4'></a>

**Concept:**

Audio and visuals improve engagement and **user feedback**, reinforcing the connection between user actions and program responses — a key aspect of UI/UX design.

**References:**

* Scratch Wiki – Sound Blocks

**Instructions:**

1. When the guess is correct, add:

* `play sound "tada" until done`
* `change color effect by 25`

1. When the guess is incorrect, add:

* `play sound "boing" until done`

**Expected Outcome:**

Correct guesses trigger a success sound and color change, while wrong guesses trigger a feedback sound.

---

### 5. Add Limited Attempts <a name='subparagraph5'></a>

**Concept:**

Adding a limit introduces **game state control** and **conditional termination**, important in resource management and loop handling.

**References:**

* Scratch Wiki – Logical Operators

**Instructions:**

1. Modify your program to print `"Game over! You ran out of attempts."` for 2 seconds if the player fails to guess the number in 5 attempts.

**Expected Outcome:**

The player can make up to 5 guesses before losing the game.

---

### 6. Validate your knowledge <a name='subparagraph6'></a>

This final quiz is an opportunity for you to honestly assess the knowledge and skills you have developed throughout the project. By revisiting the work done in previous tasks, you will be able to validate the learning objectives, identify gaps in your understanding, and focus on real improvement. Academic honesty is essential in this process: the goal is not to rush through requirements, but to ensure genuine learning that will support your progress in future projects.

**Notes:**

* The use of external resources such as search platforms (Google, etc.), AI tools (ChatGPT, Gemini, or similar), or consulting with other peers is not strictly prohibited. However, you are strongly encouraged to avoid them in order to genuinely validate that the concepts have been properly understood and incorporated.
* Relying on external help during this quiz undermines its purpose and ultimately means cheating yourself out of an accurate assessment of your learning.
* This quiz is designed to validate real understanding, not the ability to look up answers.
* The questions are meant to be reasoned and analyzed, not answered by memorization.

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)

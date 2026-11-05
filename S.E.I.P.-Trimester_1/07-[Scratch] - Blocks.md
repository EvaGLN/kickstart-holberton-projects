<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# [Scratch] - Blocks

## Table of Contents :

  - [0. Review Drawing with Loops](#subparagraph0)
  - [1. Make the Polygon Shape Dynamic](#subparagraph1)
  - [2. Ask the User for Input](#subparagraph2)
  - [3. Create a Custom Block](#subparagraph3)
  - [4. Handle Invalid Inputs](#subparagraph4)
  - [5. Draw Nested Polygons](#subparagraph5)
  - [6. Validate your knowledge](#subparagraph6)
### Introduction and Context

In this project, you’ll use Scratch to draw **geometric shapes** — starting with simple polygons and expanding to user-defined shapes.
You’ll learn to **parameterize your code** using variables and custom blocks, transforming repetitive motion into reusable drawing logic.

This project connects programming with **mathematical reasoning** and helps develop a structured approach to problem-solving through pattern recognition and generalization.

---

### Learning Objectives

By the end of this project, learners will be able to:

1. Use **variables** and **input blocks** to control program behavior.
2. Apply **loops** and **angle calculations** to draw regular polygons.
3. Build **custom blocks (My Blocks)** to encapsulate repeated logic.
4. Combine **mathematical reasoning** and **program control flow**.
5. Request and validate user input for more flexible programs.

---

### Resources

* [Scratch Wiki – Variables](/rltoken/g4bB2C-0bGuzVzkuFb8JKw)
* [Scratch Wiki – My Blocks (Custom Blocks)](/rltoken/_y-6Cz1C2PGzix61U4-JJg)
* [Scratch Wiki – Ask and Answer Blocks](/rltoken/nbD2dXRSjLWPREhGYtbvnA)
* [Scratch Editor](/rltoken/FMInbN_tMLFJOh0EzOkjoQ)


## Task
### 0. Review Drawing with Loops <a name='subparagraph0'></a>

**Concept:**

Before building polygons, review how repetition defines shape. A **polygon** is a closed figure made of equal-length sides and equal-turn angles. Repetition and angle calculation will allow you to automate this process with code.

**References:**

* Scratch Wiki – Repeat Block

**Instructions:**

1. Create a new project named `Scratch_04_Polygons`.
2. Add the **Pen extension**.
3. Create a script to draw a **square**:

* `when green flag clicked`
* `erase all`
* `pen down`
* `repeat 4`

`move 100 steps`
`turn 90 degrees`

1. Test your project.

**Expected Outcome:**

The sprite draws a perfect square on the stage.

---

### 1. Make the Polygon Shape Dynamic <a name='subparagraph1'></a>

**Concept:**

You can draw any regular polygon if you adjust the number of sides and turning angle. The relationship is:

> **Exterior Angle = 360 ÷ Number of Sides**

This demonstrates **parametric design** — programming behavior based on variables instead of fixed values.

**References:**

* Scratch Wiki – Variables

**Instructions:**

1. Create two variables: `sides` and `length`.
2. Set `sides` to 5 and `length` to 80.
3. Update your code:

* `repeat (sides)`

`move (length) steps`
`turn (360 / sides) degrees`

1. Test different values of `sides` (e.g., 3, 5, 6, 8).

**Expected Outcome:**

The sprite draws regular polygons based on the variable values.

---

### 2. Ask the User for Input <a name='subparagraph2'></a>

**Concept:**

Interactivity makes your program flexible and user-driven. By using the `ask` and `answer` blocks, you can let users decide the polygon’s properties — an introduction to **input handling** and **data validation**.

**References:**

* Scratch Wiki – Ask and Answer Blocks

**Instructions:**

1. Add these blocks at the beginning of your script:

* `ask "How many sides should the polygon have?" and wait`
* `set [sides] to (answer)`
* `ask "How long should each side be?" and wait`
* `set [length] to (answer)`

1. Test the program by entering different values.

**Expected Outcome:**

The sprite asks for input and draws the requested polygon accordingly.

---

### 3. Create a Custom Block <a name='subparagraph3'></a>

**Concept:**

Creating a **custom block** (My Block) helps encapsulate logic into reusable components — a first step toward **modular programming** and **procedural abstraction**. You’ll make a block named `drawPolygon` that takes parameters and performs the drawing steps.

**References:**

* Scratch Wiki – My Blocks

**Instructions:**

1. Create a new **My Block** named `drawPolygon` with two inputs: `sides` and `length`.
2. Inside the block definition, add:

* `pen down`
* `repeat (sides)`

`move (length) steps`
`turn (360 / sides) degrees`
* `pen up`

1. Replace your main drawing code with a call to `drawPolygon(sides, length)`.

**Expected Outcome:**

The program draws any polygon using a single function call, simplifying your main script.

---

### 4. Handle Invalid Inputs <a name='subparagraph4'></a>

**Concept:**

Robust programs handle incorrect input gracefully. This task introduces **conditional validation**, ensuring that user input makes logical sense — a step toward **defensive programming**.

**References:**

* Scratch Wiki – If Else Block

**Instructions:**

1. Before calling `drawPolygon`, add a check:

* `if <(sides) > 2 and (sides) < 20> then`

`call drawPolygon (sides) (length)`
* `else`

`say "Please enter a number between 3 and 19" for 2 seconds`

1. Test by entering invalid values like 1, 50, or text.

**Expected Outcome:**

The program accepts only valid numeric input and provides feedback for incorrect entries.

---

### 5. Draw Nested Polygons <a name='subparagraph5'></a>

**Concept:**

This challenge extends your logic with **iteration and transformation** — drawing multiple polygons with gradually changing parameters, a common idea in art-based programming and generative design.

**References:**

* Scratch Wiki – Change Variable By (Block)

**Instructions:**

1. Wrap your polygon drawing call inside a new loop:

* `repeat 10`

`call drawPolygon (sides) (length)`
`change [length] by -10`

1. Test with `sides = 6` and `length = 100`.

**Expected Outcome:**

The sprite draws a series of progressively smaller polygons, creating a spiral or flower-like pattern.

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

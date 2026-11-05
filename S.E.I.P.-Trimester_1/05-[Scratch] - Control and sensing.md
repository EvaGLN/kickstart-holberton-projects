<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# [Scratch] - Control and sensing

## Table of Contents :

  - [0. Set Up the Game Scene](#subparagraph0)
  - [1. Make the Sprite Follow the Mouse Pointer](#subparagraph1)
  - [2. Prevent the Sprite from Getting Stuck](#subparagraph2)
  - [3. Add a Reaction When Close to the Mouse](#subparagraph3)
  - [4. Add Randomized Behavior](#subparagraph4)
  - [5. Add a Second Sprite That Escapes](#subparagraph5)
  - [6. Validate your knowledge](#subparagraph6)
### Introduction and Context

This project introduces the concept of **interactive control and sensing** in programming.
You will create a sprite that “chases” the mouse pointer across the stage, demonstrating how programs can **react dynamically to user input**.

This activity develops the learner’s understanding of **real-time event handling**, **conditional logic**, and **coordinate-based motion** — all essential principles for creating games, simulations, or intelligent behaviors in later projects.

---

### Learning Objectives

By the end of this project, learners will be able to:

1. Use **sensing blocks** to detect the mouse pointer and other sprites.
2. Apply **directional motion** and **turning** to follow a moving target.
3. Implement simple **conditional logic** with `if` and `touching` blocks.
4. Add sound or visual feedback when specific conditions are met.
5. Develop intuition for **continuous loops** and **real-time control** in games.

---

### Resources

* [Scratch Wiki – Sensing Blocks](/rltoken/OPSKXv0ric1ixtu612O50w)
* [Scratch Wiki – Motion Blocks](/rltoken/2dAYmn1c7PsQKS0NxFf-Cw)
* [Scratch Wiki – Operators (Conditions)](/rltoken/rxG7e6MZbdxi1FccL-mX-g)
* [Scratch Wiki – Direction and Point Towards](/rltoken/raNx3Lzb8X5Qg5O-JbBm-Q)


## Task
### 0. Set Up the Game Scene <a name='subparagraph0'></a>

**Concept:**

Every interactive program needs a controlled environment. In this task, you’ll create the “chaser” and a simple background for testing. This helps establish a clear spatial context before introducing motion and sensing.

**References:**

* Scratch Wiki – Stage
* Scratch Wiki – Sprite Management

**Instructions:**

1. Open a new Scratch project and rename it `Scratch_02_Chasing_The_Mouse`.
2. Keep the default sprite and rename it `Cat_Chaser`.
3. Choose or design a background (e.g., “Playing Field” or “Plain backdrop”).
4. Save your project.

**Expected Outcome:**

A project with one main sprite and a neutral background, ready for scripting motion and sensing logic.

---

### 1. Make the Sprite Follow the Mouse Pointer <a name='subparagraph1'></a>

**Concept:**

This task introduces **continuous loops** and **directional control**. You’ll use `forever` and `point towards [mouse pointer]` blocks to make your sprite track the cursor — a key idea in AI movement and player-follow mechanics.

**References:**

* Scratch Wiki – Point Towards (Block)
* Scratch Wiki – Forever Loop

**Instructions:**

1. In `Cat_Chaser`, add the following blocks:

* `when green flag clicked`
* `forever`

`point towards [mouse-pointer]`
`move 10 steps`

1. Test your project by moving the mouse around the stage.

**Expected Outcome:**

The sprite continuously turns and moves in the direction of the mouse pointer.

---

### 2. Prevent the Sprite from Getting Stuck <a name='subparagraph2'></a>

**Concept:**

When sprites reach the edge of the stage, they can get “stuck” due to overshooting motion. You’ll use the `if on edge, bounce` block — an introduction to **boundary management**, a key idea in physics simulations and pathfinding.

**References:**

* Scratch Wiki – Edge Detection

**Instructions:**

1. Extend your script inside the `forever` loop with:

* `if on edge, bounce`

1. Experiment with movement speeds (e.g., 5, 10, 15 steps) and observe how the behavior changes.

**Expected Outcome:**

The sprite smoothly follows the mouse without leaving the visible area.

---

### 3. Add a Reaction When Close to the Mouse <a name='subparagraph3'></a>

**Concept:**

This task introduces **conditional statements** using sensing and operators. You’ll make the sprite respond when it gets close to the mouse — similar to **collision detection** used in game logic.

**References:**

* Scratch Wiki – Distance to (Block)
* Scratch Wiki – If Block

**Instructions:**

1. Inside your `forever` loop, add:

* `if <(distance to [mouse-pointer]) < 30> then`

`say "Got you!" for 1 second`
`play sound "pop" until done`

1. Test the behavior by moving the mouse near and away from the sprite.

**Expected Outcome:**

The sprite displays a message and plays a sound when close enough to the mouse pointer.

---

### 4. Add Randomized Behavior <a name='subparagraph4'></a>

**Concept:**

Adding randomness simulates more natural or unpredictable movement, helping introduce **random number generation** and **variability** — important for games, simulations, and AI.

**References:**

* Scratch Wiki – Pick Random (Block)

**Instructions:**

1. Add inside the loop:

* `turn pick random (-15) to (15) degrees` before moving.

1. Adjust the range and speed until you find a natural chasing pattern.

**Expected Outcome:**

The sprite slightly varies its path while following the mouse, making the motion appear more organic.

---

### 5. Add a Second Sprite That Escapes <a name='subparagraph5'></a>

**Concept:**

This challenge introduces **multi-agent interaction**. You’ll apply all previous logic to a new sprite that tries to “escape” the chaser — a core idea in AI games, simulations, and predator-prey mechanics.

**References:**

* Scratch Wiki – Cloning and Multi-Sprite Interaction

**Instructions:**

1. Duplicate your main sprite and rename the clone `Mouse_Escapee`.
2. Replace its logic with:

* `when green flag clicked`
* `forever`

`point away from [Cat_Chaser]`
`move 8 steps`
`if on edge, bounce`

1. Observe how both sprites interact dynamically.

**Expected Outcome:**

A simple game-like behavior where one sprite chases the mouse pointer and another runs away from the chaser.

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

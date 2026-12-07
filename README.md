# Python Fundamentals & Object-Oriented Programming Practice

## Overview
This notebook covers core Python control flow, data structures, input handling, and foundational Object-Oriented Programming (OOP) through practical exercises and mini-tasks[cite: 8].

## Contents & Exercises

### 1. WAEC Grade Checker
- **Concepts:** Conditional statements (`if`, `elif`, `else`), user input (`input()`), type conversion (`int()`).
- **Functionality:** Prompts for a numeric score and maps it to WAEC grade bands (`A1` down to `F9`) or flags invalid scores.

### 2. Task 1: Student Score Evaluator
- **Concepts:** Dictionaries (`dict`), `for` loops, conditionals, arithmetic operators.
- **Functionality:** Iterates over a dictionary of student scores, prints `"Pass"` (score $\ge 70$) or `"Fail"` (score $< 70$) for each student, computes the class average, and identifies the highest-scoring student and score.

### 3. Task 2: Number Categorizer & Filter
- **Concepts:** Lists (`list`), `for` loops, modulo operator (`%`), conditionals.
- **Functionality:** Sorts a list of positive, negative, and zero integers into separate `evens`, `odds`, and `zeros` lists and displays the contents and count of each group.

### 4. Task 3: Interactive Number Guessing Game
- **Concepts:** `while` loops, `input()`, `try`/`except` error handling, conditionals, `break`.
- **Functionality:** Runs a loop prompting the user to guess a target number (`42`), gives `"Too high"` / `"Too low"` hints, handles non-integer inputs via `ValueError`, and reports the total number of attempts upon a correct guess.

### 5. Object-Oriented Programming (Classes & Objects)
- **`Student`:** Initializes `name`, `age`, and `grade`, with an `introduce()` method formatted as an f-string.
- **`Rectangle`:** Initializes `length` and `width`, with a `calculateArea()` method returning the computed area.
- **`Car`:** Initializes `brand`, `color`, and `speed` (starting at `0`), with `accelerate()` (increments speed by `10`) and `showDetails()` methods.

## Tech Stack & Environment
- **Language:** Python 3[cite: 8]
- **Environment:** Google Colab / Jupyter Notebook[cite: 8]

## Getting Started
1. Open the notebook in Google Colab or Jupyter Notebook[cite: 8].
2. Run each cell sequentially—interactive prompts will ask for a WAEC score and guesses for the number guessing game[cite: 8].

## Link to the google colab
https://colab.research.google.com/drive/1EenfS7QVkZa-C10hbXSRhZocGbYKpbOi?usp=sharing

# 🎯 Number Guessing Game – Java

## 📌 Project Overview

This project is a simple **Number Guessing Game** developed using Java.

The application randomly generates a number between 1 and 100, and the player tries to guess the number within a maximum of 10 attempts. After each guess, the application provides a hint indicating whether the guess is too high or too low.

## 🎯 Project Aim

The main aim of this project is to develop an interactive Java game while practicing random number generation, user input, loops, conditional statements, and basic game logic.

## ✨ Features

- 🎲 Random number generation
- 🔢 Number range from 1 to 100
- 🎯 Maximum 10 attempts
- ⬆️ Hint when the guess is too high
- ⬇️ Hint when the guess is too low
- 🏆 Displays success message when the number is guessed
- ❌ Displays the correct number when attempts are exceeded
- 🖥️ Command-line interface

## 🛠️ Technologies Used

- ☕ Java
- 🎲 `Random` class
- ⌨️ `Scanner` class
- 🔄 `while` loop
- 🔀 Conditional statements

## 🔄 Project Workflow

```text
Start Game
      ↓
Generate Random Number
      ↓
Set Maximum Attempts to 10
      ↓
Enter User Guess
      ↓
Compare Guess with Secret Number
      ↓
Too High / Too Low Hint
      ↓
Correct Guess?
   ↙        ↘
 Yes         No
  ↓           ↓
Win Game    Continue Guessing
              ↓
       Maximum Attempts?
              ↓
           Game Over

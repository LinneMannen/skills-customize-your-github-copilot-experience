# 📘 Assignment: Hangman Game

## 🎯 Objective

Build a classic Hangman word-guessing game using Python strings, loops, conditionals, and user input. You will practice updating and displaying game progress.

## 📝 Tasks

### 🛠️ Create the Game Setup

#### Description

Create a predefined list of words and randomly select one word for each game. Set up the hidden-word display and a limited number of incorrect guesses.

#### Requirements

Completed program should:

- Contain at least five words in a predefined list
- Randomly select one word when the game starts
- Display the hidden word using underscores and spaces, such as `_ _ _ _`
- Define a limit for incorrect guesses

### 🛠️ Implement the Guessing Loop

#### Description

Accept one letter guess at a time and update the game based on whether the letter appears in the hidden word. Continue until the player wins or runs out of guesses.

#### Requirements

Completed program should:

- Accept a letter from the player for each guess
- Reveal correctly guessed letters in the hidden-word display
- Track and display the number of incorrect guesses remaining
- End with a clear win message when every letter is guessed
- End with a clear lose message and reveal the word when the guess limit is reached

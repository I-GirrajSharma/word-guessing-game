# Word Guessing Game

A responsive, browser-based Hangman-style word guessing game created for CSP0103. The game is implemented in a single HTML file with plain HTML, CSS, and JavaScript.

## Play

1. Open `index.html` in a modern web browser.
2. Read the hint and enter one letter from A to Z.
3. Select **Guess Letter** or press **Enter** to submit.
4. A correct guess reveals every occurrence of that letter. A wrong guess uses one of the six attempts.
5. Guess all letters before attempts run out, or select **New Game** to start over with another word.

Repeated guesses are reported and do not use an attempt. The **Letters Revealed** counter counts visible letter positions, including repeated letters.

## Features

- Random word and matching hint for each game.
- Six attempts per round, with guessed letters shown as correct or incorrect.
- Keyboard submission with Enter and a New Game control.
- Accessible name for the letter input and live announcements for game feedback.
- Responsive layout for smaller screens.

## Run locally

No installation, build step, server, or external dependencies are required. Download or clone this repository, then open `index.html` in your browser.

## Project file

- `index.html` — page structure, styles, word list, and game logic.

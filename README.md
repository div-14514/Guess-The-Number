Guess The Number

A simple C program where the computer picks a random number between 1 and 100, and you try to guess it.
After each guess, the program tells you whether the secret number is higher or lower until you guess it correctly.

How to Run

Using VS Code + Code Runner Extension

Open guess_the_number.c in Visual Studio Code.

Make sure the Code Runner extension is installed.

Press Ctrl + Alt + N or choose Run Code.

Enter guesses in the terminal until you get the correct number.

OR

Using the Command Line

gcc guess_the_number.c -o guess

./guess       # (Linux/macOS)

guess.exe     # (Windows)

Features

Generates a new random number every time

Gives “Higher” or “Lower” hints





Validate input so letters or symbols don’t crash the program

Add a “Play again” option

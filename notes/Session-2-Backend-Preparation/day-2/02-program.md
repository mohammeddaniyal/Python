# Day 09 – Python Modules
# Practical Application: Python Arcade

## Project Overview

**Python Arcade** is a simple terminal-based game hub where users can play different mini-games, view their scores and get random jokes.

### Features

1. Number Guessing Game
2. Rock Paper Scissors
3. Dice Battle
4. Random Joke Generator
5. Scoreboard
6. Exit

### Modules Used

| Module | Purpose |
|---|---|
| random | Random numbers, dice and computer choices |
| datetime | Display current date and time |
| pyjokes | Generate random jokes |
| Custom modules | Organize our own game functions |

## 1. Project Structure

Create a folder named `python_arcade`.

Inside it, create these four Python files:

```text
python_arcade/
│
├── main.py
├── games.py
├── scoreboard.py
└── utilities.py
```

Install the external library before running the application:

```bash
pip install pyjokes
```

---

## 2. File: games.py

This file contains all our game functions.

```python
import random


# Number Guessing Game
def number_guessing():

    secret_number = random.randint(1, 20)
    attempts = 0

    print("\n--- NUMBER GUESSING GAME ---")
    print("Guess a number between 1 and 20")

    while True:

        guess = int(input("Enter your guess: "))
        attempts += 1

        if guess == secret_number:

            print("Congratulations! You guessed it!")
            print("Attempts:", attempts)

            return attempts

        elif guess < secret_number:

            print("Too low! Try again.")

        else:

            print("Too high! Try again.")


# Rock Paper Scissors
def rock_paper_scissors():

    choices = ["rock", "paper", "scissors"]

    print("\n--- ROCK PAPER SCISSORS ---")

    user = input("Choose rock, paper or scissors: ").lower()

    if user not in choices:
        print("Invalid choice!")
        return 0

    computer = random.choice(choices)

    print("Computer chose:", computer)

    if user == computer:

        print("It's a draw!")
        return 0

    elif (
        (user == "rock" and computer == "scissors") or
        (user == "paper" and computer == "rock") or
        (user == "scissors" and computer == "paper")
    ):

        print("You win!")
        return 1

    else:

        print("Computer wins!")
        return 0


# Dice Battle
def dice_battle():

    print("\n--- DICE BATTLE ---")

    user_dice = random.randint(1, 6)
    computer_dice = random.randint(1, 6)

    print("Your dice:", user_dice)
    print("Computer dice:", computer_dice)

    if user_dice > computer_dice:

        print("You won the battle!")
        return 1

    elif user_dice < computer_dice:

        print("Computer won the battle!")
        return 0

    else:

        print("It's a draw!")
        return 0
```

---

## 3. File: scoreboard.py

This file manages the player's scores.

```python
# Store scores during the current program execution
scores = []


def add_score(name, game, points):

    record = {
        "name": name,
        "game": game,
        "points": points
    }

    scores.append(record)


def show_scoreboard():

    print("\n========== SCOREBOARD ==========")

    if len(scores) == 0:

        print("No scores available yet.")

    else:

        for record in scores:

            print("Player:", record["name"])
            print("Game:", record["game"])
            print("Points:", record["points"])
            print("------------------------------")

    print("================================")
```

---

## 4. File: utilities.py

This file contains some useful helper functions.

```python
import datetime
import pyjokes


def welcome_message(name):

    print("\nWelcome to Python Arcade,", name)
    print("Enjoy playing!")


def show_date():

    now = datetime.datetime.now()

    print("Current Date and Time:", now.strftime("%d-%m-%Y %I:%M %p"))


def show_joke():

    print("\n--- RANDOM JOKE ---")

    joke = pyjokes.get_joke()

    print(joke)
```

---

## 5. File: main.py

This is the main file. It imports our custom modules and connects everything.

```python
import games
import scoreboard
import utilities


# Main Application

print("================================")
print("       PYTHON ARCADE")
print("================================")

name = input("Enter your player name: ")

utilities.welcome_message(name)
utilities.show_date()


while True:

    print("\n========== MAIN MENU ==========")

    print("1. Number Guessing Game")
    print("2. Rock Paper Scissors")
    print("3. Dice Battle")
    print("4. Random Joke")
    print("5. View Scoreboard")
    print("6. Exit")

    print("================================")

    choice = input("Enter your choice: ")


    if choice == "1":

        points = games.number_guessing()

        scoreboard.add_score(
            name,
            "Number Guessing",
            points
        )


    elif choice == "2":

        points = games.rock_paper_scissors()

        scoreboard.add_score(
            name,
            "Rock Paper Scissors",
            points
        )


    elif choice == "3":

        points = games.dice_battle()

        scoreboard.add_score(
            name,
            "Dice Battle",
            points
        )


    elif choice == "4":

        utilities.show_joke()


    elif choice == "5":

        scoreboard.show_scoreboard()


    elif choice == "6":

        print("\nThanks for playing,", name)
        print("See you again!")

        break


    else:

        print("Invalid choice! Please try again.")
```

---

## 6. How the Application Works

When the user runs `main.py`:

1. The main file imports our three custom modules.
2. The welcome message and current date are displayed.
3. The user selects a game from the menu.
4. The relevant game function is called from `games.py`.
5. The game returns points.
6. The scoreboard stores the player's game result.
7. The user can view the scoreboard or play another game.

## 7. Important Learning Points

After completing the application, students should be able to explain:

- Why we divided the application into four files.
- How `import games` allows us to call `games.number_guessing()`.
- How functions from custom modules can be reused.
- How built-in modules like `random` and `datetime` save development time.
- How pip installs external libraries.
- How `pyjokes` provides functionality without us implementing the joke logic.
- How different modules work together to form one application.

## 8. Practice Improvements

After completing the application, try these improvements:

1. Add a new game called Number Multiplication Challenge.
2. Add a player score total to the scoreboard.
3. Add a welcome message with a random joke.
4. Add another custom module named `player.py` to manage player information.
5. Add a feature to count how many games the player has played.

## Important Notes

- The scoreboard stores data in a Python list, so scores disappear when the program closes. We will learn how to preserve data when we study File Handling.
- This application uses a terminal interface, not a graphical interface.
- `pyjokes` is an external joke library, not an AI model.
- This application uses functions, loops, conditions, dictionaries, lists and modules together.

**Final Challenge:** Try adding a new game without modifying the existing game functions in `games.py`. Create a separate module and import it into `main.py`.
---

# 🎮 Python Arcade CLI

A modular command-line Arcade application built with Python.
Play multiple mini-games from a single interactive menu with a personalized player experience.

---

## 🚀 Features

* 🎮 Interactive Arcade Menu
* 👤 Personalized player name via CLI argument
* 🧩 Modular game structure (each game in its own file)
* 🔁 Replay functionality
* ✅ Input validation
* 🧠 Closure-based game execution
* 🚪 Graceful exit handling

---

## 🏗 Project Structure

```
arcade/
│
├── arcade.py
├── rps.py
├── guess_game.py
└── README.md
```

---

## 🧠 How It Works

The main `play_game()` function:

* Displays an interactive game menu
* Accepts player input
* Launches the selected game module
* Returns to the menu after game completion
* Handles invalid inputs
* Allows clean program exit

Each game module returns a function, allowing execution like this:

```python
rock_paper_scissors = rps(player_name)
rock_paper_scissors()
```

This structure demonstrates Python functions as first-class objects and closure-based state handling.

---

## 🛠 Installation & Usage

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/python-arcade.git
cd python-arcade
```

### 2️⃣ Run the Arcade

```bash
python arcade.py -n Victor
```

Or:

```bash
python arcade.py --name Victor
```

---

## 🎮 Game Menu

```
1 = Rock Paper Scissors
2 = Guess My Number
x = Exit
```

---

## 🧩 Technical Concepts Used

* Functions as first-class objects
* Closures
* `nonlocal` keyword
* CLI argument parsing (`argparse`)
* Modular architecture
* Game state management

---

## 🔮 Future Improvements

* Persistent score tracking
* Leaderboard system
* Additional mini-games
* Class-based refactor
* Terminal UI enhancements
* Package as an installable CLI tool

---

## 👤 Author

Victor Adeniyi
Senior Flutter Developer | AI Engineer

---

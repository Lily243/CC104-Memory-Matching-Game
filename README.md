# 🎮 Memory Matching Game

## 📌 Project Description

The **Memory Matching Game** is a simple and interactive card game developed using HTML, CSS, JavaScript, and jQuery.

The objective of the game is to find and match all six pairs of identical cards. Players must remember the positions of the cards to complete the game with as few moves as possible.

## 🎯 Project Objectives

- To develop an interactive memory matching game.
- To understand and apply JavaScript concepts such as arrays, functions, and conditional statements.
- To use jQuery for handling user interactions.
- To improve problem-solving and memory skills.
- To practice teamwork and collaboration using GitHub.

## 🕹️ How to Play

1. Open the Memory Matching Game.
2. Click any card to reveal its symbol.
3. Click another card to find its matching pair.
4. If the two cards match, they will remain visible.
5. If they do not match, they will be hidden again after one second.
6. Continue until all six pairs are matched.
7. Click **Restart Game** if you want to start a new game.

## ✨ Game Features

- 12 memory cards representing 6 matching pairs.
- Random card shuffling.
- Interactive card-flipping animations.
- Automatic matching detection.
- Moves counter.
- Matches counter.
- Congratulations message when all pairs are matched.
- Restart Game button.
- Responsive layout for smaller screens.

## 🛠️ Technologies Used

- **HTML** – Provides the structure of the game.
- **CSS** – Handles the design, colors, layout, and animations.
- **JavaScript** – Controls the game logic, card shuffling, and matching system.
- **jQuery** – Handles card click events and updates game counters.
- **GitHub** – Used for version control and group collaboration.

## 🧠 Data Structures Used

- **Array (`cardValues`)** – Stores the 12 card values, consisting of six pairs of identical symbols.
- **Array (`shuffledCards`)** – Stores a shuffled copy of the card values before displaying them on the game board.
- **DOM Elements** – Represents the cards and game counters that JavaScript updates during gameplay.

## ⚙️ Algorithms Used

1. **Fisher–Yates Shuffle Algorithm** – Randomly rearranges the card values to create a different card arrangement each time the game starts or restarts.
2. **Array Traversal** – Uses a loop to go through the cards and assign their values to the game board.
3. **Matching Algorithm** – Compares the values of two revealed cards. If they are identical, they remain visible. Otherwise, they are hidden again after one second.
4. **Game Completion Checking** – Checks whether all six pairs have been matched to determine when the player wins.

## 🔑 Key Functions

| Function | Description |
|---|---|
| `shuffleCards(array)` | Randomly rearranges the card values using the Fisher–Yates algorithm. |
| `displayCards()` | Displays the shuffled cards face down on the game board. |
| `flipCard()` | Reveals a selected card and handles the player's card selection. |
| `checkMatch()` | Compares two selected cards and determines whether they match. |
| `resetBoard()` | Resets the selected cards and unlocks the board for the next turn. |
| `restartGame()` | Resets the counters and starts a new shuffled game. |

## 👥 Group Members and Contributions

| Group Member | Assigned Contribution |
|---|---|
| ASICO_JIMUEL | HTML structure and card layout |
| DE_VERA_ANDREI | CSS design and Bootstrap |
| RAMOS_JR | JavaScript, arrays, shuffling, and matching algorithm |
| CALUB_CYBELLE_HYACINTH | jQuery interactions, testing, GitHub, and documentation |

## 🚀 How to Run the Game

1. Clone or download this repository.
2. Open the project folder.
3. Open `index.html` using a web browser.
4. Start playing the Memory Matching Game.

**Note:** No internet connection is required because the project includes local copies of jQuery and Bootstrap.

## 📂 Project Structure

```text
CC104-Memory-Matching-Game/
│
├── README.md
├── index.html
│
├── assets/
│   ├── bootstrap.bundle.min.js
│   ├── bootstrap.min.css
│   ├── jquery.min.js
│   ├── backgrounds/
│   ├── cards/
│   ├── icons/
│   └── screenshots/
│       ├── game-initial-screen.png
│       ├── matching-pair.png
│       └── victory-screen.png
│
├── css/
│   └── style.css
│
└── js/
    └── game.js
```

## 📸 Game Screenshots

### Initial Screen

![Initial Screen](assets/screenshots/game-initial-screen.png)

### Matching Pair

![Matching Pair](assets/screenshots/matching-pair.png)

### Victory Screen

![Victory Screen](assets/screenshots/victory-screen.png)

## 📌 Repository

GitHub Repository: https://github.com/Lily243/CC104-Memory-Matching-Game

---

**Developed as a group project for CC104.**
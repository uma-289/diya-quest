<p align="center">
  <img src="assets/banner.svg" alt="Diya Quest: The Lost Light" width="100%">
</p>

<p align="center">
  <a href="https://uma-289.github.io/diya-quest/"><b>🎮 Play the game</b></a> ·
  <a href="#-how-to-play">How to play</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-run-on-your-computer">Run it</a>
</p>

---

## 🪔 About the game

Darkness has covered a village on Diwali. You bring the light back by turning mirrors and guiding a flame to the lantern. Each solved puzzle lights up one more place, and the last one starts the fireworks.

**Objective:** make a festival puzzle game that is easy to learn and gets harder with each level.

**Why Diwali:** it is the festival of lights, so restoring light is both the story and the puzzle.

## ✨ Features

| Feature | What it does |
|---|---|
| 🎲 Random puzzles | A new puzzle is made each time you open a level |
| 🎭 Trap mirrors | Some mirrors are not needed, so you must find the true path |
| 🧱 Walls | Walls stop the light |
| 🗺️ Village map | Five places open one by one |
| ⭐ Stars and score | Fewer moves give a better result |
| 🔊 Sounds | A tap for each turn and bells for a win |
| 💾 Saved progress | Unlocked levels and scores stay after a refresh |
| 🎆 Grand finale | Fireworks and your total score |

## 🎯 How to play

1. Press **Start Adventure**.
2. Choose a place with **Previous** and **Next** (or the arrow keys), then press **Play level**.
3. Tap a mirror to turn it.
4. Guide the flame 🔥 to the lantern 🏮.
5. Press **Retry Level** to start the same puzzle again.

### Levels

| Level | Place | Mirrors on the path | Trap mirrors | Walls |
|:---:|---|:---:|:---:|:---:|
| 1 | Village Gate | 3 | 1 | 3 |
| 2 | Lantern Bazaar | 4 | 2 | 4 |
| 3 | Rangoli Courtyard | 5 | 3 | 5 |
| 4 | Temple Steps | 6 | 4 | 6 |
| 5 | Festival Square | 7 | 5 | 7 |

**Score:** level number × 100, minus 10 for each extra move (at least 10).

## 📸 Screenshots

### Main menu
![Main menu](screenshots/menu.png)

### Village map
![Village map](screenshots/village.png)

### Puzzle
![Puzzle](screenshots/puzzle.png)

## 🛠️ Technology used

| Tool | Used for |
|---|---|
| HTML and CSS | Screens and design |
| JavaScript | Game logic |
| SVG | Village artwork |
| Canvas | Fireworks |
| Web Audio API | Sounds |
| localStorage | Saving progress |
| GitHub Pages | Hosting |

## 🧩 How it works

```mermaid
flowchart LR
  A[Choose a level] --> B[Create a random light path]
  B --> C[Add mirrors, traps and walls]
  C --> D[Player turns a mirror]
  D --> E{Lantern reached?}
  E -- No --> D
  E -- Yes --> F[Stars, score and unlock]
```

The correct path is built first, so every puzzle can be solved. Walls and trap mirrors are placed only on cells outside that path.

## 📁 Project structure

```
diya-quest/
├── index.html      # screens, design and game logic
├── assets/         # README banner
├── screenshots/    # game pictures
├── README.md
└── LICENSE
```

## 🚀 Run on your computer

No installation is needed.

```bash
git clone https://github.com/uma-289/diya-quest.git
cd diya-quest
```

Then open `index.html` in a web browser.

## 🙏 Credits

- Developed by **Uma Danaboyina**
- Icons are system emoji
- Village art is drawn with SVG, and sounds are made with code
- AI tools were used during development

## 📄 License

See the [LICENSE](LICENSE) file.

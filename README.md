# 🎮 Platformer Game (JavaScript)

A simple but fully functional **platformer game** built using **HTML, CSS, and vanilla JavaScript**. It features multiple levels, a player character, animated obstacles (lava), collectibles (coins), and win/loss conditions. No external game engines are used — everything is created from scratch using the DOM and basic OOP principles.

## 📦 Features

- 🧍 Player movement with arrow keys (left, right, jump)
- 🪙 Coins to collect across levels
- 🔥 Lava (both static and moving) as obstacles
- 🎯 Win by collecting all coins in a level
- 💀 Lose when touching lava
- ➕ Smooth level transitions
- 🖥 Custom level rendering using the DOM

## 🧪 Controls

| Key       | Action        |
|-----------|----------------|
| ⬅️ Left    | Move Left      |
| ➡️ Right   | Move Right     |
| ⬆️ Up      | Jump           |

## 🗂 File Structure

```
Platformer-Game/
├── index.html       # Game entry point
├── script.js        # Main game logic, rendering, physics
├── style.css        # Game visual styles (walls, player, coins, lava)
```

## 🛠 Technologies Used

- **HTML5** for structure
- **CSS3** for visuals and game aesthetics
- **JavaScript (ES5)** for logic, rendering, and animations

## 🚀 How to Run

1. Clone or download the repo.
2. Open `index.html` in any modern browser.
3. Start playing!

> No dependencies required — runs 100% in the browser.

## 🎯 Game Logic Highlights

- Custom `Level`, `Player`, `Lava`, and `Coin` classes
- DOM-based rendering (no canvas/WebGL)
- Scrollable game window following the player
- Procedural level parsing and actor instantiation
- Win/loss logic built into the animation loop

## 🙋 Author

Created as a learning exercise or demo project using plain JavaScript for game development.

## 📜 License

This project is open source under the MIT License.
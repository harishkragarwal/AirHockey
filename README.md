# 🏒 Air Hockey

A fast, colourful, self-contained **Air Hockey** game that runs entirely in the browser — no build step, no dependencies, no server. Just open `index.html` and play.

Play **1‑player against the CPU** or grab a friend for **2‑player** action on the same device. Works with keyboard **or** touch/drag, so it plays great on both desktop and mobile.

![Air Hockey](https://img.shields.io/badge/game-Air%20Hockey-e74c8a) ![No dependencies](https://img.shields.io/badge/dependencies-none-16a34a) ![Single file](https://img.shields.io/badge/build-single%20HTML%20file-0078d4)

---

## ✨ Features

- **Smooth physics** — momentum-based puck and paddle collisions with friction, speed caps, and a subtle motion trail.
- **1P vs CPU or 2P local** — toggle between an AI opponent (Easy / Medium / Hard) and a second human player.
- **Cross-input controls** — play with the keyboard or by touch/drag; full multi-touch support for two players on a touchscreen.
- **Multiple game modes**
  - First to **5**
  - First to **10**
  - **3‑minute** timed match
  - **5‑minute** timed match
- **Power-ups** (toggleable) that spawn mid-rink:
  - ➕ **Grow** — enlarges your paddle
  - ➖ **Shrink** — shrinks your opponent's paddle
  - » **Fast** — supercharges the puck's speed
- **Persistent scorecard** — match history and all-time stats (games, total goals, top player, wins) are saved in `localStorage` and survive across sessions.
- **Juicy game feel** — goal flashes, particle bursts, screen shake, scoring streaks (🔥), a 3‑2‑1 countdown, and Web Audio sound effects.
- **Pause / Resume** — press <kbd>Space</kbd> or the button at any time.
- **Rematch** in one click, plus a **Share Result** button that copies a formatted scoreline to your clipboard.
- **Mute toggle** with the preference remembered across sessions.
- **Light & dark theme** — automatically follows your system preference.

---

## 🎮 Controls

| | Player 1 (bottom) | Player 2 (top) |
|---|---|---|
| **Keyboard** | <kbd>↑</kbd> <kbd>↓</kbd> <kbd>←</kbd> <kbd>→</kbd> | <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> |
| **Touch / Mouse** | Drag in the bottom half | Drag in the top half |

- <kbd>Space</kbd> — pause / resume
- By default, Player 2 is **CPU-controlled**. Click **Switch to 2‑Player** to let a second person take over the top paddle.

---

## 🚀 Getting Started

No installation or build tools required.

1. Clone or download this repository:
   ```bash
   git clone https://github.com/harishkragarwal/AirHockey.git
   ```
2. Open the game:
   ```bash
   cd AirHockey
   # then simply open index.html in your browser
   ```
   Or double-click `index.html`.

That's it — everything (HTML, CSS, JavaScript, sound, and art) lives in a single file.

---

## 🕹️ How to Play

1. (Optional) Enter player names, pick a **Game Mode**, and choose an **AI Difficulty**.
2. Click **New Game** and wait for the **3‑2‑1** countdown.
3. Hit the puck into your opponent's goal:
   - The **bottom** goal is defended by Player 1.
   - The **top** goal is defended by Player 2 / CPU.
4. In score modes, first to the target wins. In timed modes, the highest score when the clock hits zero wins (ties are shown as a draw).
5. Grab **power-ups** as they appear to swing the momentum your way.
6. Review your **all-time stats** and **match history** below the rink, and hit **Rematch** to run it back.

---

## 🛠️ Tech & Design

- **Vanilla JavaScript** rendered on an HTML5 **Canvas** — zero external libraries.
- **Web Audio API** for procedurally generated sound effects (no audio files).
- **localStorage** for persistent match history, stats, and settings.
- Themed with CSS custom properties for consistent light/dark styling.

### Security

User-provided values (player names) and any data read back from `localStorage` are **HTML-escaped** before rendering, and numeric values are coerced, to guard against stored-XSS / DOM-injection. The theme URL parameter is whitelisted.

---

## 📁 Project Structure

```
AirHockey/
├── index.html   # The entire game: markup, styles, and logic
└── README.md
```

---

## 📄 License

Released under the [MIT License](LICENSE).

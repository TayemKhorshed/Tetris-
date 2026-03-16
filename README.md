# 🎮 TETRIS

A fully interactive, neon-styled Tetris game built with pure HTML, CSS, and JavaScript — no frameworks, no dependencies.

![Game Status](https://img.shields.io/badge/status-complete-brightgreen)
![Made With](https://img.shields.io/badge/made%20with-HTML%20%7C%20CSS%20%7C%20JS-00f5ff)
![License](https://img.shields.io/badge/license-MIT-ff2d78)

---

## 🕹️ Play the Game

> **Live Demo:** [https://tayemkhorshed.github.io/Tetris-/](https://tayemkhorshed.github.io/Tetris-/)

Or clone the repo and open `index.html` in any browser — no server needed.

---

## ✨ Features

- 🟦 All 7 official Tetrominoes (I, O, T, S, Z, J, L)
- 👻 Ghost piece — shows where the piece will land
- 🔄 Smooth rotation with wall kick correction
- 📦 Hold piece mechanic (C / Shift)
- 🎲 7-Bag randomizer for fair piece distribution
- ⚡ Hard drop & soft drop
- 🏆 Hi-Score saved in `localStorage` (persists across sessions)
- 📈 Level system — speed increases every 10 lines
- 💥 Line clear flash animation
- ⏸️ Pause / Resume
- 🖤 Neon cyberpunk visual design with scanline effects

---

## 🎯 Controls

| Key | Action |
|-----|--------|
| `← →` | Move left / right |
| `↑` or `Z` | Rotate piece |
| `↓` | Soft drop |
| `Space` | Hard drop (instant) |
| `C` or `Shift` | Hold piece |
| `P` or `Escape` | Pause / Resume |

---

## 🏗️ Project Checkpoints

The game was built across 12 structured checkpoints:

| # | Checkpoint | Description |
|---|-----------|-------------|
| 1 | Board Setup | 10×20 canvas grid with neon grid lines |
| 2 | Tetromino Definitions | All 7 pieces with unique neon colors |
| 3 | Game State | Score, level, lines, hi-score tracking |
| 4 | Bag Randomizer | Fair 7-bag piece shuffling system |
| 5 | Collision Detection | Walls, floor, and locked pieces |
| 6 | Rotation + Wall Kicks | Smooth SRS-style rotation with kick offsets |
| 7 | Line Clearing + Scoring | Flash animation, multi-line bonuses × level |
| 8 | Ghost Piece | Transparent drop-position preview |
| 9 | Hard Drop + Hold | Instant drop and piece swap mechanic |
| 10 | Game Loop | `requestAnimationFrame` with level-based speed scaling |
| 11 | Game Over / Pause / Restart | Full screen overlays with smooth transitions |
| 12 | Keyboard Input | Full keyboard mapping with event handling |

---

## 📊 Scoring

| Lines Cleared | Base Points |
|---------------|-------------|
| 1 (Single) | 100 × level |
| 2 (Double) | 300 × level |
| 3 (Triple) | 500 × level |
| 4 (Tetris!) | 800 × level |
| Soft drop | +1 per cell |
| Hard drop | +2 per cell |

---

## 🚀 Getting Started

### Option 1 — Play directly in browser
```bash
git clone https://github.com/TayemKhorshed/Tetris-.git
cd Tetris-
# Open index.html in your browser
```

### Option 2 — GitHub Pages (already deployed)
Visit the live link above — no setup needed.

---

## 🗂️ Project Structure

```
Tetris-/
│
├── index.html      # Complete game (HTML + CSS + JS in one file)
└── README.md       # This file
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------| 
| Markup | HTML5 |
| Styling | CSS3 (custom properties, animations, canvas) |
| Logic | Vanilla JavaScript (ES6+) |
| Rendering | HTML5 Canvas API |
| Fonts | Google Fonts — Press Start 2P, Share Tech Mono |
| Storage | localStorage (hi-score persistence) |

---

## 📸 Visual Design

The game uses a **neon cyberpunk** aesthetic:

- Dark `#05060d` background with animated scanline overlay
- Glowing neon blocks: cyan, magenta, yellow, green, blue, orange, purple
- `Press Start 2P` pixel font for headings and scores
- Radial gradient atmospheric lighting
- Block bevel highlights and neon glow shadows on the canvas

---

## 🤝 Contributing

Pull requests are welcome! If you'd like to add features like:

- 📱 Mobile touch controls
- 🔊 Sound effects
- 🌐 Online leaderboard
- 🎨 Theme switcher

Feel free to fork the repo and open a PR.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

> Built by [@TayemKhorshed](https://github.com/TayemKhorshed)

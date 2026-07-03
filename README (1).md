# 👻 Ghost Fighter — Championship Edition

A browser-based 2D fighting game built entirely in a single HTML file — no frameworks, no build step, no dependencies. Inspired by classic arcade fighters like Tekken 3.

**🎮 [Play it live](https://harsh-8104.github.io/Fight-game/)**

![Type](https://img.shields.io/badge/type-browser%20game-c9a84c)
![Stack](https://img.shields.io/badge/stack-vanilla%20JS%20%2B%20Canvas-111)
![No dependencies](https://img.shields.io/badge/dependencies-none-2ecc71)

---

## Overview

Ghost Fighter is a fast-paced local fighting game rendered on an HTML5 Canvas, featuring 8 unique characters, a responsive AI opponent, procedurally generated sound effects (no audio files), and a persistent stats system. Built as a portfolio project to demonstrate game-loop architecture, canvas rendering, and AI behavior design from scratch.

## Features

- **8 playable fighters**, each with distinct speed, power, jump height, and a unique special move
- **2-Player Local** mode or **VS Computer** with a 3-tier reactive AI (approach / retreat / attack / special based on distance and HP)
- **Combo system** with a finisher mechanic — every 3rd hit in a chain lands as a bonus-damage finisher
- **Touch controls** — auto-detected on-screen D-pad and attack buttons for mobile/tablet play
- **Persistent match stats** — win/loss record per character and win streaks, saved via `localStorage`
- **Configurable settings** — round timer (30/60/90s), match format (Bo1/Bo3/Bo5), mute toggle, touch control override
- **Procedural audio** — every hit, block, jump, and KO sound is synthesized live with the Web Audio API
- **3 rotating arenas** with parallax buildings, animated skylines, and floor grids
- Particle effects, screen shake, hit-flash, and knockdown physics

## Controls

| Action | Player 1 | Player 2 |
|---|---|---|
| Move | `WASD` | Arrow Keys |
| Punch | `G` | `1` |
| Kick | `H` | `2` |
| Special | `J` | `3` |
| Block | `S` | `↓` |

Touch controls appear automatically on touch-capable devices — no setup needed.

## Tech Stack

- Vanilla JavaScript (ES6 classes, `requestAnimationFrame` game loop)
- HTML5 Canvas 2D rendering
- Web Audio API for procedural sound
- `localStorage` for settings and match statistics
- Zero external libraries or build tooling — everything lives in one `index.html`

## Running Locally

No installation required — it's a static file.

```bash
git clone https://github.com/Harsh-8104/Fight-game.git
cd Fight-game
```

Then just open `index.html` in any modern browser.

## Project Structure

```
Fight-game/
└── index.html   # entire game — markup, styles, and logic
```

## Roadmap / Ideas

- Online multiplayer via WebRTC
- Additional characters and arenas
- Gamepad support
- Key remapping in settings

## Author

Built by **Ghost** (Harsh Chauhan) — [GitHub](https://github.com/Harsh-8104)

---

*Part of an ongoing full-stack portfolio build. Check out my other projects on my [GitHub profile](https://github.com/Harsh-8104).*

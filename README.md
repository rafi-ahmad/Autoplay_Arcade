# Autoplay Arcade

A collection of classic browser games, each with a built-in AI bot that can play the game on its own. Every game is a single self-contained HTML file — no build step, no dependencies. Just open it in a browser.

Toggle **AI ON** in any game to watch the bot play, or turn it **OFF** and play yourself.

---

## Games

### 🐍 Snake — `snake-ai.html`
Classic grid Snake with a pathfinding bot.
- **AI approach:** BFS pathfinding to the food; falls back to a flood-fill "safest move" (most open space) when chasing food would trap the snake.
- **Controls:** Arrow keys / WASD to move, Space to toggle AI.
- **Extras:** score + persisted best score, adjustable speed.

### 🏓 Pong — `pong-ai.html`
Two-paddle Pong, playable solo against a CPU, or bot vs. bot.
- **AI approach:** the right paddle is always CPU-controlled with human-like imperfect tracking; toggle the left paddle to AI for a predictive bot that simulates the ball's trajectory (including wall bounces) to meet it.
- **Controls:** Mouse or Arrow Up/Down / W-S for the left paddle.
- **Extras:** first to 7 wins, adjustable ball speed, rally counter.

### 🐤 Flappy Bird — `flappy-ai.html`
Endless pipe-dodging with an autopilot mode.
- **AI approach:** simulates the bird's fall each frame and flaps just in time to stay centered in the next pipe gap.
- **Controls:** Click or Space to flap.
- **Extras:** score + persisted best score.

### 🧱 Tetris — `tetris-ai.html`
Full Tetris with 7-bag randomization and a planning AI.
- **AI approach:** for the active piece, simulates every rotation × column placement and scores each resulting board using a classic heuristic (aggregate height, lines cleared, holes, bumpiness), then executes the best plan move-by-move.
- **Controls:** Arrow keys / WASD to move & rotate, Down to soft drop, Space to hard drop.
- **Extras:** ghost piece, next-piece preview, scoring, level-based speed-up.

### 💣 Minesweeper — `minesweeper-ai.html`
Classic minesweeper with a logic-based solver.
- **AI approach:** constraint deduction over revealed numbers (flags certain mines, reveals certain safe cells); when no certain move exists, estimates mine probability per hidden cell from overlapping constraints and picks the lowest-risk guess.
- **Controls:** Left-click to reveal, right-click to flag.
- **Extras:** Beginner / Intermediate / Expert difficulty presets.

---

## Running the games

No installation required.

1. Clone or download this repo.
2. Open any `.html` file directly in your browser (double-click it, or drag it into a browser window).

Each game runs entirely client-side.

## Tech

- Vanilla HTML / CSS / JavaScript, one file per game
- HTML5 `<canvas>` for rendering (Minesweeper uses a DOM grid)
- No frameworks, no build tools, no external dependencies

## Repo structure

```
.
├── snake-ai.html
├── pong-ai.html
├── flappy-ai.html
├── tetris-ai.html
├── minesweeper-ai.html
└── README.md
```

## Suggested repo name

`autoplay-arcade` (alternatives: `ai-classic-games`, `bot-arcade`)

## License

MIT — do whatever you'd like with it.

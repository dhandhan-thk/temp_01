# temp_01

A small collection of single-page HTML toys, plus a tiny local server for running them.

## Projects

- **[doodle-toy](doodle-toy/index.html)** — a kaleidoscope-style drawing canvas with adjustable symmetry, brush thickness, color, and a rainbow mode. Draw with mouse or touch; save your drawing as a PNG.
- **[productivity-timer](productivity-timer/index.html)** — a Pomodoro timer with work/short break/long break modes and a simple to-do list (saved to `localStorage`).
- **[snake-game](snake-game/index.html)** — a classic snake game playable with arrow keys, WASD, or on-screen buttons, with a saved high score.

Each project is a single self-contained `index.html` file — no build step or dependencies required.

## Running locally

Open any project's `index.html` directly in a browser, or serve the whole folder with the included script:

```powershell
./serve.ps1
```

This starts a local server at `http://localhost:8878/`.

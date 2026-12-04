# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free repository containing **Sky Fighter**, a Raiden-style vertical shoot-'em-up played in the browser on an HTML5 canvas.

- `index.html` — the entire game: markup, CSS (in a `<style>` block), and JavaScript (in a single IIFE `<script>` block starting around line 422). No build step, no bundler, no framework.
- `README.md` — minimal title-only readme.

There is no `package.json`, no test suite, no linter config, and no CI in the repo.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, e.g.:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

Nothing needs to be installed. For a quick smoke test, load the page, start a run, and confirm the canvas renders and the HUD updates.

## Code structure (inside `index.html`)

The script is one IIFE. Key areas, roughly in file order:

- **DOM refs and constants** — element lookups (`getElementById`) and `STORAGE_*` localStorage keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
- **Tuning tables** — `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs with HP multipliers).
- **Audio** — lazily created `AudioContext` via `ensureAudio()`, with `beep`/`noiseBurst` helpers and a `sfx` map. Audio is muted through the `muted` flag and persisted.
- **Rendering** — `drawPlane`, `drawBossShip`, and other draw routines on the 2D context. A `quality` level (0–2) is adjusted by `trackPerf` based on frame times.
- **Layout** — fixed logical canvas size `BASE_W × BASE_H` (480×720), scaled by `resize()` (capped at 1.6×).
- **Input** — keyboard (`keys` map keyed by `e.code`), mouse steering/firing on the canvas, and touch joystick + fire/bomb buttons.
- **Game state** — module-level `let`s (`player`, `bullets`, `enemies`, `boss`, `score`, `lives`, `bombCount`, `stage`, `multiplier`, …) reset by `resetGame()`.
- **Main loop** — `requestAnimationFrame`-driven update/draw with a delta-time `dt`.

When changing gameplay, most tuning happens in the constant tables above; prefer editing those over hardcoding new numbers in the loop.

## Conventions

- Keep the game a **single self-contained file** unless the user asks for a split. Do not introduce a build system, package manager, or external dependencies without asking.
- Match the existing style: 2-space indentation, `const`/`let`, single quotes in JS, and section-level comments in the style already used.
- Persisted player state goes through the existing `STORAGE_*` keys; wrap new localStorage access so the game still works when storage is unavailable (private mode, blocked site data).
- Respect the reduced-motion setting (`reducedMotion`) for any new screen shake, flash, or pulse effects.
- Keep the layout working on phones: the page uses `touch-action: none`, `viewport-fit=cover`, and safe-area insets. Don't add page scrolling.
- Use the `announce()` helper / `srLive` live region for new player-facing status messages that should be read by screen readers.

## Controls (for reference when testing)

- Mouse: move to steer, click to fire.
- Keyboard: arrows or WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
- Touch: drag left side to fly, tap FIRE, tap BOMB.

## Git workflow

- Development branch for this repo: `claude/gifted-tesla-jmpab9`. Commit and push there; do not push to other branches without explicit permission.
- Do not open pull requests unless the user explicitly asks for one.

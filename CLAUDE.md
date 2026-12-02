# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a single `<canvas>`.

- `index.html` (~1,670 lines): the whole game. Inline `<style>`, markup, and one inline `<script>`. No build step, no bundler, no dependencies.
- `README.md`: a one-line placeholder title.
- Git remote: `https://github.com/ubban/Google_4`.

There is no package.json, test suite, linter, or CI configuration in the repo.

## Running the game

No build is needed. Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

Verify changes by playing them in a browser (desktop keyboard/mouse and, if relevant, touch emulation). Nothing in the repo runs automatically.

## Code layout inside `index.html`

The script is a single IIFE (`(function () { 'use strict'; ... })();`) starting at line 423. Rough map of its sections, in file order:

- **DOM references**: `const xxxEl = document.getElementById(...)` near the top of the script.
- **Storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`. These are the only persisted state (all via `localStorage`, prefixed `skyfighter.`).
- **Adaptive quality**: `quality` (0 full, 1 medium, 2 low) is driven by `trackPerf()` frame-time sampling.
- **Tuning tables**: `DIFFICULTIES` (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, cycled by stage).
- **Audio**: Web Audio helpers `beep`, `noiseBurst`, and the `sfx` table. Audio is created lazily in `ensureAudio()`, which must run from a user gesture.
- **Input**: keyboard (`keys[]`, listeners near line 769), touch joystick plus FIRE/BOMB buttons, and mouse steering/firing on the canvas.
- **Game state and loop**: `resetGame()`, `update(dt)`, `draw()`, and `loop(now)`. Weapons are in `fireWeapon()` and `applyPowerUp()`. Boss attack patterns are the `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, and `fireDoubleRing` helpers, driven by `updateBoss()`.
- **Lifecycle**: `loseLife()`, `endGame()`, `togglePause()`, `killBoss()`.
- **Canvas sizing**: `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas to fit the window, capped at 1.6x.

Keep the game's logic-to-draw separation intact: state changes belong in `update()`/event handlers, rendering in `draw()`.

## Controls (keep the in-game hint in sync)

The on-screen hint lives in `#controlsHint`. If you change a control, update that text too.

- Mouse: move to steer, click to fire.
- Keyboard: arrows/WASD to move, Space to fire, X or Shift to drop a bomb, P or Esc to pause.
- Touch: drag left side to fly, FIRE and BOMB buttons on the right.

## Conventions

- **Single file**: keep the game self-contained in `index.html` unless the user asks for a split. Do not add external script or stylesheet dependencies without being asked.
- **Vanilla JS and Canvas 2D**: match the existing style (`const`/`let`, plain functions, no framework).
- **Accessibility and preferences**: respect `prefers-reduced-motion` and the in-game reduced-motion toggle (`body.reduced-motion` styles exist). Announcements for screen readers go through `announce()` into `#srLive`. Mute and reduced-motion choices persist via `localStorage`.
- **Mobile-first layout**: the page uses `touch-action: none`, safe-area insets, and a `viewport` meta with scaling disabled. Check layout at phone width and avoid horizontal scroll.
- **Persistence**: wrap `localStorage` reads and writes so the game still works when storage is unavailable (private windows, blocked site data).
- **Tuning changes**: adjust numbers in the tables above rather than hard-coding values in the update loop.

## Git and workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-4bhvtd`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should be short and imperative, describing the gameplay or code change (see existing history, e.g. "Add Sky Fighter: Raiden-style vertical shoot-em-up game").

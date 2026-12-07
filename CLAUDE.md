# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in an IIFE). About 1,700 lines. |
| `README.md` | Minimal placeholder. Keep it accurate if you add real project docs. |

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Do not add tooling unless the user asks for it.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

Game controls (for manual testing):

- Move: arrow keys / WASD, mouse (steer by pointer), or the on-screen joystick on touch devices.
- Fire: Space or hold the mouse button (or the fire button on touch devices).
- Smart bomb: `X` or Shift (or the bomb button).
- Pause: `P` or Escape.

## Code structure (`index.html`)

The script is one IIFE with `'use strict'`. Major sections, roughly in file order:

- **DOM refs and constants**: element lookups, `STORAGE_*` localStorage keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
- **Persistence**: best score, mute, difficulty, and reduced-motion preference are stored in `localStorage` under the `skyfighter.*` keys.
- **Adaptive performance**: `trackPerf` samples frame time and steps a `quality` level (0 full, 1 medium, 2 low) up or down.
- **Audio**: Web Audio helpers (`beep`, `noiseBurst`, `panFor`). Audio is created lazily in `ensureAudio()` on the first user gesture.
- **Input**: keyboard handlers, joystick, and pointer/touch handling.
- **Game state and update**: `resetGame`, `update(dt)`, weapons (`fireWeapon`), power-ups (`applyPowerUp`), bombs (`useBomb`), kill-chain scoring (`addScore`, `breakChain`), and lives (`loseLife`, `endGame`).
- **Bosses**: `BOSS_PATTERNS` are bullet-pattern functions (radial, spread, spiral, cross, homing, and so on). `updateBoss` and `killBoss` drive them.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`. Drawing is canvas 2D only.
- **Main loop**: `loop(now)` clamps `dt` to 50 ms, then calls `update` and `draw` while the game is running and not paused.

Keep new code in the matching section rather than adding a new top-level global.

## Conventions

- **Single file**: keep the game in `index.html` unless the user asks to split it. Do not introduce a framework or external dependencies. The page currently loads nothing from the network.
- **Plain JavaScript (ES2015+)**: no transpilation. Use `const`/`let`, arrow functions, and template literals as the existing code does.
- **Tuning lives in constants**: difficulty numbers belong in `DIFFICULTIES`, enemy stats in `ENEMY_TYPES`, boss stats in `BOSSES`, and stage palettes in `THEMES`. Prefer editing those over hard-coding magic numbers in update logic.
- **Base resolution**: the logical canvas is `BASE_W = 480` by `BASE_H = 720`. `resize()` scales it to the viewport. Coordinates in game logic use these base units.
- **Mobile-first**: the UI must work at phone width with touch controls. Keep `touch-action: none` on the game surface and respect the `safe-area-inset` padding already in use.
- **Accessibility**: respect `prefers-reduced-motion` (the `reducedMotion` flag gates screen shake and similar effects). Announce important state changes through the existing `announce()` live region.
- **Dark theme**: the page is dark-only (`color-scheme: dark`). Keep new UI consistent with the existing palette and the `#0b1d3a` theme color.

## Making changes

- Read the surrounding section before editing. The file is large, so use targeted reads and searches rather than dumping the whole thing.
- Keep changes minimal and focused. Do not refactor unrelated code while fixing a bug or adding a feature.
- After editing, verify in a real browser when possible (for example, with the Playwright setup in this environment). Check at least: the game starts, the player moves and fires, enemies spawn and die, the HUD updates, and pause works. Also check a narrow (phone-sized) viewport for layout breakage.
- Check the browser console for errors after your changes. Syntax errors in the single inline script will stop the whole game.
- Do not add a `package.json`, test framework, or build step unless the user asks for one.

## Git

- Development branch for this repository: `claude/gifted-tesla-0b7c77`. Commit and push there. Do not push to other branches without explicit permission.
- Do not create a pull request unless the user explicitly asks for one.
- Commit messages: use a short imperative summary line, then a body that explains the why when it is not obvious.
- Do not commit secrets or local environment files.

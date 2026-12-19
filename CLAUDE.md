# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

Google_4 is a small, dependency-free static web project. Its only application is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single HTML5 canvas page.

- `index.html` (~1.7k lines): the entire game. Markup, CSS (`<style>` block, lines 10–359), canvas element, and one inline `<script>` IIFE (roughly lines 422–1668).
- `README.md`: a one-line title. Keep it short; if you expand it, keep it accurate to the code.
- No build step, no package manager, no test suite, no CI config is present.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server` from the repo root).
- There are no automated tests or linters configured. Verify changes by playing the game in a browser: start, fire, bomb, pause, lose a life, reach a stage boss, and game over.
- Do not add a build system, framework, or npm dependency unless the user asks for it. The project is intentionally a single file with no external network requests.

## Architecture of `index.html`

Everything lives in one IIFE. Key sections, in file order:

1. **DOM references**: `const` lookups for HUD, overlay, touch controls, and boss bar elements.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. These are read and written via `localStorage`. Any change to a key's meaning needs a migration note.
3. **Adaptive performance** (`trackPerf`): a rolling 45-frame average drops the `quality` level (0 full, 1 medium, 2 low) when frames are slow and raises it when they are fast.
4. **Tuning tables**:
   - `DIFFICULTIES` (easy / normal / hard): spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed to advance stage.
   - `THEMES`: six sky palettes, cycled by stage.
   - `ENEMY_TYPES`: grunt, interceptor (weaves), tank (4 HP, from stage 2).
   - `BOSSES`: six bosses, selected in order, each with its own colors and `hpMul`.
   - `BOSS_PATTERNS`: bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring).
5. **Audio**: Web Audio synthesis only (`ensureAudio`, `beep`, `noiseBurst`). No audio files are loaded. Audio is created lazily on the first user gesture.
6. **Layout and input**: `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) logical canvas to the viewport. Input comes from keyboard, mouse, and touch (virtual joystick plus FIRE and BOMB buttons).
7. **Game state**: `resetGame()`, `update(dt)`, `applyPowerUp`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
8. **Rendering**: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`. Rendering is pure canvas 2D. `loop(now)` drives both, with `dt` clamped to 50 ms.

### Controls (keep the in-game hint in sync)

- Move: Arrow keys or WASD, or drag the mouse / left-side touch zone.
- Fire: Space (held), or click and hold the mouse, or the FIRE button.
- Bomb: X or Shift, or the BOMB button. Bombs are limited per difficulty.
- Pause: P or Escape.
- The on-screen text is in the `#controlsHint` element near line 417. Update it if controls change.

## Conventions

- **Single file, plain JavaScript.** Use ES2015+ syntax already in use (`const`/`let`, arrow functions, template literals). Keep the `'use strict'` IIFE; do not leak globals.
- **Keep the style of the file.** Two-space indentation, single quotes in JS, semicolons, short helper functions with a comment banner (`// ---------- Name ----------`) for major sections.
- **Tuning values belong in the tables** at the top of the script, not hard-coded deep in update or draw logic, where practical.
- **Accessibility is part of the feature.** Preserve the `prefers-reduced-motion` handling (`reducedMotion`, the `reduced-motion` body class), the `srLive` live region used by `announce()`, and keyboard reachability of the overlay buttons.
- **Persistence** uses `localStorage` only, always inside a guard-friendly pattern. The game must still run if storage is unavailable or throws (private mode, blocked storage). Wrap new storage reads and writes in try/catch if you add them.
- **No external resources.** Do not add remote scripts, fonts, or images. The favicon is an inline SVG data URI; keep it that way.

## Git and delivery

- Default development branch for this session: `claude/gifted-tesla-ig8sme`. Commit and push there with `git push -u origin <branch>`.
- Do not open a pull request unless the user explicitly asks for one.
- Keep commits focused. The existing history uses a descriptive subject line followed by a bulleted body. Match that style for non-trivial changes.

## Working on this repo

- Read the relevant section of `index.html` before editing; the file is large, so search for the function or constant name rather than reading it top to bottom.
- Prefer small, targeted edits over rewrites. Match existing naming (`update`, `draw`, `spawn*`, `fire*`, `drawX`).
- After any gameplay change, re-check the difficulty tables, the HUD text, and the on-screen control hint for consistency.
- Do not commit secrets or generated files. The repo currently contains only `README.md` and `index.html`.

# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a
single-page HTML5 canvas game. The whole game lives in `index.html`: inline CSS in
`<style>`, markup, and one IIFE-wrapped inline `<script>`. There are no other source
files, no bundler, no package manager, and no test suite.

`README.md` is a stub and contains no project documentation.

## Repository layout

| Path         | Purpose                                              |
|--------------|------------------------------------------------------|
| `index.html` | The entire game (about 1,670 lines)                  |
| `README.md`  | Placeholder heading only                             |
| `CLAUDE.md`  | This file                                            |

## Running the game

No build step is needed. Open `index.html` directly in a browser, or serve the
directory with any static server. Do not add a build system, framework, or
dependencies unless the user asks for one.

## Structure of `index.html`

Within the main script, the code is organized roughly as follows:

- **Config tables**: `DIFFICULTIES` (easy / normal / hard), `THEMES` (six
  stage-based sky palettes), `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE` (18).
- **Persistence**: `localStorage` keys prefixed `skyfighter.` for best score,
  mute, difficulty, and reduced motion.
- **Audio**: Web Audio helpers (`beep`, `noiseBurst`, `ensureAudio`). Audio starts
  only after a user gesture.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, and the main `draw()`.
  Parallax clouds, sun glow, and HUD pills are drawn on the canvas or in the DOM overlay.
- **Simulation**: `update(dt)` drives the player, enemies, bullets, power-ups,
  collisions, and stage progression. `updateBoss` and `BOSS_PATTERNS` define the
  boss bullet patterns.
- **Game flow**: `resetGame`, `loseLife`, `endGame`, `togglePause`, and the
  `loop(now)` requestAnimationFrame loop.
- **Input**: keyboard (`keys[e.code]`), a touch joystick plus fire and bomb
  buttons, and mouse or touch pointer dragging on the canvas.
- **Layout**: `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) logical
  canvas to the viewport.

## Controls

- Move: arrow keys or WASD, touch joystick, or drag on the canvas
- Fire: hold Space, or hold the fire button
- Bomb: `X` or either Shift key, or the bomb button (limited per difficulty)
- Pause: `P` or Escape
- Mute and motion toggles are in the UI

## Gameplay conventions

- Difficulty sets spawn rate, enemy speed, enemy fire chance, starting lives,
  bombs, and boss HP multiplier. Change these values in `DIFFICULTIES`, not in
  scattered code.
- Stages advance every `KILLS_PER_STAGE` kills, each with a theme from `THEMES`,
  and end in a boss from `BOSSES`.
- Score uses a kill-chain multiplier that resets via `breakChain()`.

## Working conventions

- Keep the game as one self-contained HTML file unless the user asks for a split.
  Make edits with targeted changes, not full rewrites.
- Preserve the `skyfighter.*` localStorage key names so saved data still loads.
- Check changes by opening the page in a browser. There is no automated test or
  lint setup to run, so say so when reporting results rather than implying they
  were tested automatically.
- Keep the code style already used in the file: 2-space indentation, `const` and
  `let`, arrow functions for callbacks, and short helper functions.
- Do not add analytics, network calls, or external assets without asking.

## Git

- Development branch for automated work: `claude/gifted-tesla-zqi9pb`.
- Commit messages follow the existing style: a short imperative summary line,
  followed by a body with bullets when the change is substantial.

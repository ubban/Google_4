# CLAUDE.md

Guidance for Claude Code working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up, delivered as a single self-contained page:

- `index.html` — the entire game: markup, CSS (in `<style>`), and JavaScript (in one inline `<script>` IIFE). No external libraries, assets, or network calls.
- `README.md` — minimal project stub.

There is no build step, package manager, test suite, or linter. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- Verify changes by playing them in a browser. Check both desktop (keyboard) and touch (mobile) layouts when touching input, HUD, or overlay code.
- There are no automated tests. State in your summary what you actually ran and observed.

## Code map (`index.html`)

Approximate locations; they shift as the file changes, so search rather than trust line numbers.

| Area | What it holds |
| --- | --- |
| CSS | HUD pill layout, overlay card, touch controls, vignette/flash, animations, `.reduced-motion` overrides |
| Persistence keys | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all `skyfighter.*`) |
| Config tables | `DIFFICULTIES`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS` |
| Audio | `ensureAudio`, `beep`, `noiseBurst` — Web Audio synthesis, no sound files |
| Input | `keydown`/`keyup` handlers, joystick and fire/bomb touch handlers, mouse on the fire button |
| Simulation | `update(dt)`, `fireWeapon`, `useBomb`, `applyPowerUp`, `updateBoss`, `loseLife`, `endGame` |
| Rendering | `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`, `resize()` |
| Loop | `loop(now)` driven by `requestAnimationFrame`; `trackPerf` adapts a `quality` level (0–2) to frame time |

## Game rules as implemented

- **Canvas:** logical size 480×720, scaled to fit the window (max 1.6×).
- **Controls:** arrows or WASD to move; Space or hold the fire button to shoot; X or Shift to drop a bomb; P or Esc to pause. Touch uses a joystick, fire, and bomb buttons.
- **Difficulty (`DIFFICULTIES`):** easy / normal / hard change spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier. Normal is the default.
- **Stages:** 18 kills per stage (`KILLS_PER_STAGE`). Each stage ends in a boss; `BOSSES` has six, and stage themes cycle through `THEMES`.
- **Enemies:** grunt, interceptor (weaves), tank (4 HP, from stage 2).
- **Weapons:** Vulcan (HUD label `VULCAN`) and Laser (`LASER`), each with a power level (`player.level`), upgraded by weapon power-ups.
- **Power-ups:** `life`, `bomb`, `weapon`. Dropped by `maybeSpawnPowerUp`.
- **Scoring:** base points per enemy type, multiplied by a kill-chain multiplier (`1 + min(9, floor(chain / 5))`, so up to 10×). The chain resets to zero after about 2.2 s without a kill (`chainTimer`), or immediately via `breakChain`.
- **Persistence:** best score is saved on game over (`endGame`). Mute, difficulty, and reduced-motion preferences are saved on change. Reduced motion defaults to the OS `prefers-reduced-motion` setting until the user chooses.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a framework, bundler, or CDN dependency.
- Keep the game loop allocation-light. Avoid per-frame object churn in `update` and `draw` beyond what already exists.
- Config values (difficulty, enemy stats, boss stats, theme colors) belong in the config tables near the top of the script, not hard-coded in logic.
- Respect the existing `reducedMotion` and `quality` settings when adding visual effects: gate heavy effects (screen shake, particles, cloud layers) on them.
- Persistent state uses `localStorage` with the `skyfighter.` prefix. Wrap new storage reads and writes in the same defensive pattern if the game must still run when storage is blocked.
- Accessibility: announcements for screen readers go through `announce()` into the `srLive` region.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let`, semicolons at statement ends.

## Git

- Development branch for automated work: `claude/gifted-tesla-8f749k`. Push there only.
- Commit messages are short imperative summaries with a body when the change is non-trivial.
- Do not open pull requests unless explicitly asked.

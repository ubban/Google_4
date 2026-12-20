# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

Files:

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), canvas element, and all game logic (one inline `<script>` IIFE starting ~line 422).
- `README.md` — one-line project title. Keep it minimal unless asked otherwise.

There is no build step, package manager, test suite, or linter configured. Do not add one unless asked.

## Running locally

Open `index.html` directly in a browser, or serve the directory with any static server, e.g. `python3 -m http.server 8000` and visit `http://localhost:8000/`.

## Architecture of `index.html`

Everything lives inside a single IIFE with `'use strict'`. Sections in the script, in order:

1. **DOM references** — `getElementById` lookups at the top. IDs are part of the contract between markup and logic; renaming an element means updating its lookup.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`. Changing a key silently resets that user setting, so treat them as stable.
3. **Adaptive performance** — `trackPerf` samples frame times and steps a `quality` level (0 full / 1 medium / 2 low) up or down.
4. **Tuning tables** — `DIFFICULTIES` (spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses cycled by stage). Prefer changing balance in these tables rather than in logic.
5. **Audio** — a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`). No audio files. Audio is created lazily on the first user gesture; keep it that way for autoplay policies.
6. **Input** — keyboard (`keys` map), touch joystick + fire/bomb buttons, and mouse over the canvas.
7. **Game state and logic** — `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`, `applyPowerUp`, `loseLife`, `endGame`, `togglePause`.
8. **Boss patterns** — `BOSS_PATTERNS` is an array of bullet-pattern functions (radial, aimed spread, spiral, homing, etc.) that `updateBoss` cycles through.
9. **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Drawn on a fixed logical canvas of `BASE_W × BASE_H` (480 × 720), scaled to fit by `resize()`.
10. **Main loop** — `loop(now)` runs via `requestAnimationFrame`; `dt` is clamped and fed to `update` and `draw`.

### Conventions

- Game logic is in plain functions that mutate module-level `let` state. Keep new code consistent with this rather than introducing classes or frameworks.
- Coordinates and sizes are in logical canvas units (480 × 720), not CSS pixels.
- Respect the reduced-motion setting: effects like `screenShake`, `flashHit`, and `flashBomb` already early-return or dampen when `reducedMotion` is true. New visual shake/flash effects must do the same.
- Announce state changes for screen readers through `announce()` (writes to the `srLive` live region).
- Keep the game a single file unless the user asks to split it. Do not introduce a bundler, npm dependencies, or external CDN scripts.

## Controls (for reference when editing input)

| Action | Keyboard | Touch |
|---|---|---|
| Move | Arrow keys or WASD | Left-side joystick |
| Fire | Space (held) | Fire button (held) |
| Bomb | X or Shift | Bomb button |
| Pause | P or Esc | Pause button |
| Mute | Mute button | — |

## Editing guidelines

- Read the relevant section of `index.html` before editing; the file is large (~58 KB), so use targeted reads.
- Make minimal, focused diffs. Do not reformat unrelated code.
- After changes, verify by opening the page in a browser (or with the `run` skill) and playing through at least one stage, a boss fight, and a game over. Logic-only changes can be sanity-checked by reading the surrounding code.
- Development branch for this repo: `claude/gifted-tesla-wnjxk8`. Push there with `git push -u origin claude/gifted-tesla-wnjxk8`.

## Git

- Commit messages: short imperative summary line, optional body explaining the why.
- Do not create pull requests unless explicitly asked.

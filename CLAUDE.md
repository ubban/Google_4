# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser.

- The entire game is a single file: `index.html` (~1,670 lines). It holds the HTML, an inline `<style>` block (lines ~10–359), the markup (canvas, HUD, overlays, touch controls), and one inline `<script>` IIFE (lines ~422–1667).
- `README.md` is a placeholder and has no setup instructions.
- There is **no build step, no package manager, no dependencies, and no test suite**. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters. Verify changes by playing the game in a browser and checking the console for errors. For a mobile layout check, use a narrow or touch-emulated viewport.

## Architecture

Everything lives in the one IIFE. Key pieces, in roughly file order:

- **Config tables** (~line 485–530): `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes that cycle by stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, cycled per stage).
- **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`. Keep the `skyfighter.` prefix for any new key.
- **Adaptive quality** (`trackPerf`): averages the last 45 frame times and steps a `quality` level (0–2) up or down to hold frame rate.
- **Audio** (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` object): synthesized with the Web Audio API, with no audio files. Audio is created lazily on the first user gesture.
- **Input**: keyboard, mouse, and touch. Touch uses a virtual joystick (`joystickStart/Move/End`) plus fire and bomb buttons.
- **Game state**: module-level `let` variables set in `resetGame()`. The main loop is `update(dt)` (logic), then `draw()` (rendering), driven by `loop(now)`.
- **Combat**: `spawnEnemy`, `spawnBoss`, `fireWeapon` (vulcan and laser, each with 3 power levels), `useBomb` (clears the screen and damages bosses), and `applyPowerUp` (life, bomb, weapon).
- **Bosses**: `BOSS_PATTERNS` is a list of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, and others). `updateBoss` and `killBoss` drive them. Boss HP is scaled by `hpMul` times the difficulty `bossHpMul`.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`. Use canvas 2D only.
- **Accessibility**: `announce()` writes to a live region. Reduced motion (`reducedMotion`) disables screen shake and similar effects.

### Controls (for reference when changing input code)

| Action | Keyboard | Mouse | Touch |
|---|---|---|---|
| Move | Arrow keys or WASD | Move pointer over the canvas | Virtual joystick (drag left) |
| Fire | Hold Space | Hold click | Fire button |
| Smart bomb | X or Shift | — | Bomb button |
| Pause | P or Esc | — | HUD |

## Conventions

- **Keep it single-file.** Do not add a build tool, a bundler, or external dependencies unless the user explicitly asks. Keep any CSS and JS inline in `index.html`.
- **Keep the existing style.** Use 2-space indentation, single quotes in JS, `const` and `let` (no `var`), and the IIFE wrapper. Keep the section comments (`// ---------- Name ----------`).
- **Tune gameplay through the config tables**, not by hard-coding numbers in the update logic.
- **Guard storage access.** Current `localStorage` reads fall back to defaults (`|| 0`, `|| 'normal'`), but they are not wrapped in `try/catch`. Writes and reads can throw in private or restricted browsing modes, so wrap any new storage calls in `try/catch`.
- **No external network calls** from the game.

## Common changes

- **Add a boss**: append an entry to `BOSSES` and, if it needs new attacks, add a function to `BOSS_PATTERNS`.
- **Add an enemy**: add an entry to `ENEMY_TYPES` with `minStage`, then handle it in `spawnEnemy` and its movement logic in `update`.
- **Add a stage theme**: append to `THEMES`. The palette needs a readable contrast against the HUD.
- **Change difficulty**: edit the `DIFFICULTIES` table only.

## Git

- Develop on the branch the session specifies (currently `claude/gifted-tesla-m726h5`). Do not push to other branches without permission.
- Do not open pull requests unless asked.

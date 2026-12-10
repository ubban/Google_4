# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project containing **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on a 2D canvas. There is no build step, no package manager, no test suite, and no server-side component.

Files:

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (one inline `<script>` block, roughly lines 422–1667).
- `README.md` — a one-line title only.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). Nothing needs to be installed.

## Verifying changes

There are no tests or linters configured. To check JavaScript syntax after editing, extract the inline script and run Node's syntax check:

```bash
sed -n '/^<script>$/,/^<\/script>$/p' index.html | sed '1d;$d' > /tmp/game.js && node --check /tmp/game.js
```

For behavioral changes, load `index.html` in a browser and play through the affected path. Gameplay tuning is easiest to verify in the browser, since the game has no headless test harness.

## Code layout (inside `index.html`)

The script is a single `'use strict'` IIFE, so nothing is exposed on `window`. Its main parts, in roughly this order:

- **DOM references and storage keys** — `STORAGE_*` constants for `localStorage` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
- **Tuning tables** — `DIFFICULTIES` (easy / normal / hard: spawn rates, enemy speed, shot chance, starting lives and bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six background palettes cycled by stage), `ENEMY_TYPES` (grunt, interceptor, tank, with `minStage` gating), and `BOSSES` (six boss designs cycled by stage, HP scaled by stage).
- **Audio** — a lazily created Web Audio context (`ensureAudio`) and procedural sound effects (`beep`, `noiseBurst`, the `sfx` table). Audio is only started after a user gesture.
- **Rendering** — `drawPlane`, `drawBossShip`, cloud and background drawing, and `draw()`. `resize()` scales a 480×720 logical canvas to fit the window (capped at 1.6×).
- **Input** — keyboard (`keys` map keyed by `KeyboardEvent.code`), touch joystick plus fire/bomb buttons, and mouse control on the canvas.
- **Game state and logic** — `spawnEnemy`, `spawnBoss`, `spawnExplosion`, `useBomb`, `update(dt)`, `updateBoss(dt)`, pause handling (`togglePause`), and game-over / stage-clear flow.
- **Main loop** — `loop(now)` drives `update` and `draw` via `requestAnimationFrame`. Frame timing is tracked by `trackPerf`, which lowers a `quality` level (0 full, 1 medium, 2 low) when frame times are poor.

### Controls

- Move: arrow keys or WASD, touch joystick, or mouse on the canvas.
- Fire: held fire (`firing` flag), Space, or the on-screen fire button.
- Bomb: `X` or Shift, or the on-screen bomb button.
- Pause: `P` or Escape.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files. The project is deliberately dependency-free.
- Do not add external script or stylesheet dependencies (CDN links, frameworks) without asking first; the current game loads nothing external.
- Preserve the existing style: `const`/`let`, two-space indentation, single quotes in JavaScript, and small helper functions near the code that uses them.
- Game tuning lives in the constant tables near the top of the script. Prefer adjusting those tables over hard-coding numbers in logic.
- Respect the accessibility features already present: the reduced-motion setting (`body.reduced-motion` and the `skyfighter.reducedMotion` preference), the `aria-live` announcer (`announce()`), and the touch-friendly controls. New visual effects should honor reduced motion.
- Any new persisted setting should use a `skyfighter.*` localStorage key and be wrapped so the game still works if storage is unavailable.
- Keep the layout working on phones (the viewport disables pinch zoom and uses `viewport-fit=cover`); check touch controls when changing the HUD or control layout.

## Git

- Default development branch for this session: `claude/gifted-tesla-hramqq`. Do not push to other branches without explicit permission.
- Commit only when asked. Do not create pull requests unless explicitly requested.

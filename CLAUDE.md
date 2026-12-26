# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, browser-based vertical shoot-'em-up (Raiden-style). There is no build system, no package manager, and no test suite.

- `index.html` — the entire game: markup, CSS (`<style>`, starts around line 10), and JavaScript (`<script>`, starts around line 422). The game logic lives in one IIFE.
- `README.md` — minimal project readme.

Open `index.html` directly in a browser to play. There is nothing to install or compile.

## Repository layout

```
.
├── index.html   # Full game (HTML + CSS + JS, ~1,670 lines)
└── README.md
```

Keep the game self-contained in `index.html` unless the user asks for a restructure. Do not introduce a bundler, framework, or npm dependencies without an explicit request.

## Code structure inside `index.html`

The script is one `(function () { 'use strict'; ... })();` block. Rough map of sections, in source order:

- **DOM references and constants** — element lookups (`canvas`, HUD elements, touch controls, overlay) and `STORAGE_*` localStorage keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
- **Config tables** — `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six stage backdrops, cycled per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, cycled), `BOSS_PATTERNS` (bullet-pattern functions).
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, `panFor`. Audio is synthesized with the Web Audio API; no audio files. Mute state persists.
- **Adaptive quality** — `trackPerf` samples frame time over 45 frames and steps `quality` (0 full / 1 medium / 2 low) to keep the frame rate up. Drawing code checks `quality` and `glow`.
- **Input** — keyboard (`keys` map on `e.code`), mouse/pointer steering and click-to-fire (`canvasPointFromEvent`), and touch joystick plus FIRE/BOMB buttons (`joystickStart/Move/End`).
- **Game state and logic** — `resetGame`, `update(dt)` (player, enemies, bullets, collisions, power-ups, stage progression), `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `loseLife`, `killBoss`, `endGame`, `togglePause`.
- **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`), drawn to a canvas scaled to `BASE_W × BASE_H` (480 × 720) by `resize()`.
- **Main loop** — `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, and only updates/draws while `running && !paused`.

Accessibility hooks: an `aria-live` region (`#srLive`) fed by `announce()`, and a reduced-motion toggle that disables screen shake, flashes, and pulses. The initial value comes from `prefers-reduced-motion` unless the user has set it.

## Gameplay facts (for reference when changing balance)

- Controls: mouse moves the ship and click fires; arrows/WASD move; Space fires; X or Shift uses a bomb; P or Esc pauses. Touch uses a left-side drag joystick, FIRE, and BOMB.
- Lives, bombs, and difficulty are set per difficulty in `DIFFICULTIES`.
- Power-ups: `life`, `bomb`, and `weapon` (toggles between `vulcan` and `laser`).
- Score multiplier builds through a kill chain (`addScore`, `breakChain`).
- Best score is saved to localStorage on game over.

## Conventions

- Keep the code style consistent with the existing file: 2-space indent, single quotes in JS, `const`/`let` only, semicolons at statement ends.
- Prefer small, targeted edits over rewrites. Preserve the IIFE and `'use strict'`.
- Preserve the localStorage keys listed above; changing them would reset players' saved best score, mute, difficulty, and motion settings.
- Any new user-facing state change should be announced through `announce()` if it matters to screen-reader users.
- Respect the `reducedMotion` flag for any new screen shake, flash, or pulse effect.
- Keep draw calls guarded by `quality` where they are expensive (shadows/glow, many particles).

## Verification

There are no automated tests or linters configured. To verify a change:

1. Open `index.html` in a browser (or serve the directory with any static server).
2. Check the browser console for errors.
3. Play through: start, fire, collect a power-up, take a hit, use a bomb, reach a boss, pause/resume, and game over. Confirm the best score persists after a reload.
4. For touch changes, test with device emulation or a touch-enabled browser.

If you add tooling later (tests, lint, a build), update this section with the exact commands.

## Git

- Default branch work happens on feature branches; do not commit directly to the default branch.
- Write clear commit messages describing the gameplay or code change.

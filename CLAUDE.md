# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-file browser game, **Sky Fighter** — a Raiden-style vertical shoot-'em-up. There is no build step, no package manager, no test suite, and no external dependencies.

Files:

- `index.html` (~1,670 lines) — the entire game: inline `<style>`, HTML overlay/HUD markup, a `<canvas id="gameCanvas">`, and one inline `<script>` wrapped in an IIFE with `'use strict'`.
- `README.md` — a stub title. It currently contains a timestamp line, not real docs.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by playing the game in a browser (desktop keyboard and, if relevant, touch emulation) and checking the console for errors.
- Keep it dependency-free: do not add frameworks, bundlers, or CDN scripts unless the user asks.

## Code layout (inside the `<script>` in `index.html`)

The script is organized by `// ---------- Section ----------` comments. Roughly in order:

1. **DOM refs and constants** — element lookups, `STORAGE_*` localStorage keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
2. **Adaptive performance** — `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) to shed effects when frames are slow.
3. **Tuning tables** — `DIFFICULTIES` (spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `THEMES` (six sky palettes that cycle by stage), `ENEMY_TYPES` (grunt, interceptor, tank; `minStage` gates when they appear), `BOSSES` (six bosses: VANGUARD → TITAN, each with an `hpMul`), `KILLS_PER_STAGE = 18`.
4. **Audio** — a lazily created `AudioContext` (`ensureAudio`), with `beep` / `noiseBurst` helpers and a named `sfx` set. Mute state persists.
5. **HUD and feedback** — hearts/bombs rendering, hit/bomb flashes, combo pop text, stage banner, screen shake, and an `aria-live` region (`announce`) for screen readers.
6. **Input** — keyboard (`keys[e.code]`), touch joystick plus fire/bomb buttons, and mouse/pointer aiming on the canvas.
7. **Game state and spawning** — `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, scoring (`addScore`, combo chain via `breakChain`).
8. **Weapons and bombs** — `fireWeapon` (vulcan / laser, levels 1–3), `useBomb`, and `applyPowerUp` (life, bomb, weapon upgrade).
9. **Update** — `update(dt)` advances the simulation each frame.
10. **Boss attacks** — `BOSS_PATTERNS` is an array of per-boss arrays of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). `updateBoss`, `killBoss`, `loseLife`, `endGame`.
11. **Pause** — `togglePause` (also bound to the pause button).
12. **Render** — `draw()` with `drawPlane`, `drawBossShip`, `drawClouds`, and related helpers.
13. **Main loop** — `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, and only updates/draws when `running && !paused`. The start button wires up `resetGame`.

## Gameplay facts (for reference when changing balance)

- Controls: move with arrow keys or WASD; fire with Space (or hold the fire button / mouse); bomb with X or Shift; pause with P or Escape.
- Lives and bombs depend on difficulty (easy 4 lives / 3 bombs; normal 3 / 2; hard 3 / 2).
- Stage progression: every 18 kills advances the stage (`KILLS_PER_STAGE`), which changes the theme and eventually triggers a boss.
- Power-up drop chances (from `maybeSpawnPowerUp`): life 6%, bomb 8%, weapon 20%.
- Weapon upgrades cycle level 1 → 2 → 3, then switch between vulcan and laser.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Preserve the IIFE and `'use strict'`.
- Prefer named tuning constants in the existing tables over magic numbers.
- Persisted state goes through the `skyfighter.*` localStorage keys. Wrap new storage access in the same simple pattern used today.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or other motion effects.
- Preserve accessibility hooks (`srLive` announcements, `aria` labels on controls) when touching the HUD or overlay.
- Keep the layout working at phone width and with touch controls, since the game ships touch joystick and fire/bomb buttons.

## Git

- Development branch for this repo: `claude/gifted-tesla-4c0341`. Commit and push there; do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.

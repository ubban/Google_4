# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Google_4** is a single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game (markup, CSS, and JavaScript) lives in one file: `index.html`. There is no build step, no package manager, no bundler, and no test suite.

Files:

- `index.html` — the complete game (~58 KB).
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static file server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by playing the game in a browser, including the mobile/touch layout when touching controls or the HUD.

## Code layout inside `index.html`

The file has three sections, in order:

1. **`<style>`** (around lines 10–361): dark color scheme, full-viewport flex container, pill-style HUD (`#hud`, `.stat`), heart/bomb icons, vignette and flash overlays, touch controls, and the glassmorphic start/pause overlay card.
2. **Markup** (around lines 362–421): `#container` holding the `<canvas id="gameCanvas">`, HUD elements, boss health bar, combo and stage banners, top-bar buttons (mute, reduced motion, pause), touch controls (joystick, FIRE, BOMB), and the `#overlay` start card with difficulty buttons.
3. **`<script>`** (starts around line 422): one IIFE wrapping all game logic. Nothing is exposed on `window`.

Major sections of the script, in rough order:

- DOM references and `STORAGE_*` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
- Adaptive performance (`trackPerf`): steps a `quality` level (0–2) based on average frame time.
- Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses with hull colors and HP multipliers).
- Audio: a lazily created `AudioContext` (`ensureAudio`) with `beep`, `noiseBurst`, and a named `sfx` set. Respects the mute flag.
- Input: keyboard (`keys` map), mouse on the canvas, touch joystick (`joystickStart/Move/End`), and touch FIRE/BOMB buttons.
- Entity spawning and update: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `update(dt)`, `updateBoss(dt)`.
- Weapons and bombs: `fireWeapon`, `useBomb`, boss attack patterns in `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring).
- Game state: `resetGame`, `loseLife`, `killBoss`, `endGame`, `togglePause`.
- Rendering: `drawPlane`, `drawBossShip`, `drawClouds` (parallax), and `draw()`.
- Main loop: `loop(now)`, driven by `requestAnimationFrame`, with a clamped `dt`.

## Gameplay rules (reference for changes)

- **Difficulty** (`DIFFICULTIES`): Easy, Normal (default), Hard. Each sets spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages**: 18 kills per stage (`KILLS_PER_STAGE`). After the threshold a boss warning appears and `spawnBoss()` runs. The boss is picked from `BOSSES` by `(stage - 1) % BOSSES.length`, and the background theme from `THEMES` the same way. Boss HP is `70 + stage * 35`, scaled by the difficulty multiplier and the boss's `hpMul`.
- **Weapons**: two weapon types, `vulcan` and `laser`, each with power levels 1–3. The `weapon` power-up raises the level; at level 3 it switches weapon type and resets the level to 1.
- **Power-ups**: `life` (heart, capped at `maxLives`), `bomb` (capped at `maxBombs`), and `weapon`.
- **Bombs**: limited count. A bomb clears enemy bullets and all on-screen enemies (each gives 5 points) and deals 24 damage to the boss.
- **Score**: base points per enemy type, multiplied by a kill-chain combo (`addScore`, `breakChain`).
- **Persistence**: best score is stored in `localStorage`. Mute, difficulty, and reduced-motion preferences are stored too. Reduced motion defaults to the `prefers-reduced-motion` media query when no preference is saved.

## Controls

- Keyboard: arrows or WASD to move, Space to fire, X or Shift to bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build step, framework, or external dependency without an explicit request.
- Keep the existing style: ES2015+ JavaScript inside the IIFE, `'use strict'`, `const`/`let`, semicolons at statement ends, two-space indentation.
- Keep the game's global-free structure. New state belongs in the IIFE scope.
- Preserve accessibility hooks when changing UI: `aria-live` announcements via `announce()`, `title` attributes on icon buttons, and the reduced-motion class (`body.reduced-motion`).
- Preserve storage key names. Changing them silently resets players' saved best score and settings.
- Keep touch and keyboard controls working together. Any new input should be wired for both.
- Check the game on a narrow (mobile) viewport after HUD or layout changes, since the HUD wraps and touch controls overlay the canvas.

## Git

- Active development branch: `claude/gifted-tesla-0uqrfy`. Commit and push there unless told otherwise.
- Commit messages should be short and imperative, with a body when the change is non-trivial.
- Do not open pull requests unless explicitly asked.

# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up built as a single HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~58 KB). |
| `README.md` | Minimal project readme (title only). |

There is no build step, no package manager, no bundler, and no test suite.

## Running it

- Open `index.html` directly in a browser, or serve the folder with any static server
  (for example `python3 -m http.server` from the repo root, then visit
  `http://localhost:8000`).
- Browser-based verification (Playwright, Chromium) is the practical way to check
  changes end to end. Take screenshots at `deviceScaleFactor: 2` when reviewing visuals.

## Code layout inside `index.html`

- **`<style>`** (lines 10–359): HUD pills, glassmorphic overlay card, touch
  controls, and reduced-motion/animation rules (`body.reduced-motion`).
- **Markup** (around lines 362–421): `#container`, canvas `#gameCanvas`, HUD (`#hud`),
  boss bar, combo/stage banners, top-right buttons (`#muteBtn`, `#motionBtn`,
  `#pauseBtn`), touch controls, and the start overlay (`#overlay`, `#startBtn`,
  `#diffRow`).
- **`<script>`** (starts around line 422): one IIFE with `'use strict'`. Sections, in
  order:
  - DOM lookups and constants. Storage keys use the `skyfighter.*` prefix.
  - Adaptive performance (`trackPerf`): drops visual quality when frame time is high.
  - Audio (`ensureAudio`, `beep`, `noiseBurst`), built on the Web Audio API.
  - HUD and feedback helpers (hearts, bombs, combo pops, stage banners, screen shake).
  - Difficulty presets (`DIFFICULTIES`), stage themes (`THEMES`), enemy and boss
    definitions (`ENEMY_TYPES`, `BOSSES`).
  - Input: keyboard, mouse, pointer, and touch joystick/buttons.
  - Game state: `resetGame`, `update(dt)`, `draw()`, `loop(now)`.
  - Weapons and power-ups: `fireWeapon`, `applyPowerUp`, `useBomb`.
  - Bosses: `BOSS_PATTERNS` (radial, spread, spiral, cross, homing, double-ring), `updateBoss`,
    `killBoss`.
  - Lifecycle: `loseLife`, `endGame`, `togglePause`.

## Gameplay and controls (keep docs in sync when changing these)

- Desktop: mouse to steer and click to fire; Arrows/WASD to move; Space to fire;
  X or Shift for a bomb; P or Esc to pause.
- Mobile: drag the left zone to fly, tap FIRE, tap BOMB.
- Difficulty (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, shoot chance,
  starting lives and bombs, and boss HP multiplier.
- Progression: each stage needs `KILLS_PER_STAGE` kills. Reaching that quota spawns the
  stage's boss (`spawnBoss`). Each stage uses a theme from `THEMES`.
- Persistence: best score, mute, difficulty, and reduced-motion preference are stored
  in `localStorage`. Don't rename the `skyfighter.*` keys without a migration, or
  players lose saved data.

## Conventions

- Keep the game a single self-contained file unless there is a clear reason to split it.
  Don't add external dependencies, CDNs, or a build step without asking first.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let`,
  arrow functions for callbacks, and section headers in the form
  `// ---------- Name ----------`.
- Game-logic constants belong in the existing tables (`DIFFICULTIES`, `THEMES`,
  `ENEMY_TYPES`, `BOSSES`) rather than as magic numbers in functions.
- Preserve accessibility hooks: `aria-live` announcements (`announce`), the reduced-motion
  toggle, and the `title` attributes on icon buttons.
- Keep input handling working on both keyboard/mouse and touch devices. Test both when
  changing controls.

## Git

- Development branch for this work: `claude/gifted-tesla-he5oez`.
- Commit messages: short imperative summary line, then a body describing the why.
- Don't open pull requests unless asked.

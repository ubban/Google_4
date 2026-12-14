# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`). No build step, no dependencies.
- `README.md` — minimal repo readme (title only).

There is no `package.json`, bundler, test suite, linter, or CI config in the repo.

## Running the game

Open `index.html` directly in a browser, or serve the folder with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Code layout (`index.html`)

- **`<style>`** — dark theme via `:root { color-scheme: dark; }`. HUD is a pill-style flex row at the top; the overlay is a glassmorphic card; touch controls sit over the canvas on mobile.
- **`<canvas id="gameCanvas">`** — the only drawing surface. Fixed logical size `BASE_W = 480`, `BASE_H = 720`, scaled to fit the viewport in `resize()`.
- **`<script>`** — wrapped in one IIFE with `'use strict'`. Main sections, roughly in file order:
  - DOM references and `STORAGE_*` keys
  - Adaptive performance (`trackPerf`, `quality` 0–2) that lowers effect detail when frame time is high
  - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`
  - Audio: `ensureAudio`, `beep`, `noiseBurst` (Web Audio, created lazily on first user gesture)
  - HUD and effects helpers: `renderHearts`, `renderBombs`, `flashHit`, `screenShake`, `showStageBanner`, etc.
  - Input: keyboard (`keys`, `keydown`/`keyup`), mouse on the canvas, virtual joystick and buttons for touch
  - Game state and logic: `resetGame`, `spawnEnemy`, `spawnBoss`, `update(dt)`, `fireWeapon`, `useBomb`, `applyPowerUp`, `loseLife`, `endGame`, `togglePause`
  - Boss attack patterns: `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring)
  - Rendering: `draw()` and the `draw*` helpers. `loop(now)` drives the frame.

## Game rules worth knowing

- Difficulty (`easy` / `normal` / `hard`) sets lives, bombs, spawn rate, enemy shoot chance, and boss HP multiplier.
- Progression: after `KILLS_PER_STAGE` (18) kills in a stage, a boss spawns (`spawnBoss`). Defeating it (`killBoss`) increments `stage`. Each stage's sky comes from `THEMES[(stage - 1) % THEMES.length]`, and bosses rotate through `BOSSES`.
- Weapons: Vulcan (default) and Laser. Power levels are granted by power-ups; the Laser uses a faster fire delay.
- Score uses a kill-chain multiplier: `addScore` raises the multiplier by 1 every 5 chained kills, capped at 10×. The chain resets via `breakChain` when its timer runs out.
- Best score is persisted in `localStorage`.

## Persisted state

All browser storage keys are namespaced `skyfighter.*`:

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Best score (number) |
| `skyfighter.muted` | `'1'` when audio is muted |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard` |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; defaults to the OS `prefers-reduced-motion` setting when unset |

If you rename or add a key, keep the namespace and think about existing players' saved values.

## Controls (for reference when testing)

- **Desktop:** mouse to steer, click to fire; Arrows/WASD to move; Space to fire; X or Shift for a bomb; P or Esc to pause.
- **Touch:** drag in the left zone to fly, tap FIRE, tap BOMB.

## Conventions

- Keep the game as a single HTML file unless the user asks for a restructure. Don't add a build step or dependencies for small changes.
- Follow the existing style: `const`/`let`, two-space indentation, section comments using `// ---------- Name ----------`.
- Game logic is frame-based through `update(dt)` and `draw()`. Put new per-frame effects in those paths and keep them cheap, since `quality` exists to shed work on slow devices.
- Respect `reducedMotion` for any new screen shake, flashing, or heavy animation.
- Keep touch and keyboard/mouse input working together. Keyboard and joystick input take priority when active.
- Any `localStorage` access should go through the existing `STORAGE_*` constants.

## Verifying changes

There are no automated tests. To check a change:

1. Load `index.html` in a browser and confirm the console is free of errors.
2. Play through at least one stage transition and one boss fight.
3. Check pause, mute, difficulty switching, and game over → restart.
4. For UI or layout changes, check both a desktop viewport and a phone-sized viewport.

## Git

- Default development branch for automated work: `claude/gifted-tesla-9lrxjb`.
- Commit messages should describe the gameplay or code change in the imperative mood.

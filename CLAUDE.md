# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up written as a single-page HTML5 canvas game in `index.html` (~1,670 lines, no external dependencies).

- `README.md` — placeholder title only.
- `index.html` — the whole game: inline CSS, markup, and JavaScript.

There is no build system, package manager, bundler, test suite, linter, or CI configuration in the repo. Do not invent commands for these. If you add one, document it here.

## Running the game

Open `index.html` directly in a browser. No server or install step is needed. For a quick local server, any static file server works (for example `python3 -m http.server` from the repo root).

## Code layout (`index.html`)

- **`<style>`** — layout and theme. Uses a full-viewport `#container` centering a `#gameCanvas`, a pill-style `#hud`, and a glassmorphic overlay card for the title/game-over screens. Mobile safe-area insets are respected via `env(safe-area-inset-*)`.
- **`<body>`** — the canvas, HUD elements (score, best, multiplier, weapon name/level, hearts, bombs, combo pop, stage banner, vignette), the start/pause/game-over overlay, the mute and motion toggles, difficulty buttons, and on-screen mobile controls (joystick zone, FIRE, BOMB).
- **`<script>`** — one IIFE-style block containing:
  - **Config tables**: `DIFFICULTIES` (easy/normal/hard: spawn timing, enemy speed and fire chance, starting lives and bombs, boss HP multiplier) and `KILLS_PER_STAGE`.
  - **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Every access should tolerate storage being unavailable.
  - **Audio**: a lazily created `AudioContext` (`ensureAudio`), with `beep`/`noiseBurst` synth helpers and an `sfx` object. Audio starts only after a user gesture.
  - **Input**: keyboard (`keys` map by `e.code`), mouse (steer and click-to-fire on canvas), and touch (joystick, fire and bomb buttons).
  - **State and flow**: `resetGame`, `update(dt)`, `draw()`, `loop(now)` driven by `requestAnimationFrame`, plus `endGame`, `loseLife`, `togglePause`, `killBoss`.
  - **Gameplay**: `spawnEnemy`, `spawnBoss`, power-ups (`maybeSpawnPowerUp`, `applyPowerUp`), weapons (`fireWeapon` with 3 levels), bombs (`useBomb`), and boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
  - **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, `spawnExplosion`, `screenShake`, `flashHit`, `flashBomb`.

### Gameplay rules worth knowing

- Stages advance after `KILLS_PER_STAGE` (18) kills, then a boss wave runs. Boss patterns and HP scale with stage and difficulty.
- Score uses a kill-chain multiplier (`addScore`, `breakChain`).
- Lives and bombs come from the selected difficulty. Power-ups can add weapon level, bombs, or an extra life (capped at `maxLives`).
- Best score is saved only when beaten at game over.

## Conventions

- Keep the game as a **single self-contained HTML file** unless the user asks for a split. Do not add npm dependencies or a build step to change that.
- Match the existing style: 2-space indentation, `const`/`let`, single quotes in JS, and named helper functions grouped by concern.
- Tune gameplay through the `DIFFICULTIES` table and the named constants rather than hard-coding magic numbers in new code.
- Keep rendering and logic separate: `update` mutates state, `draw` only reads it.
- Respect the `reducedMotion` setting for any new screen shake, flashes, or particle-heavy effects.
- Anything new that touches input must work for keyboard, mouse, and touch, since the game targets phones too.
- Keep `resize()` in mind: canvas size is recalculated on `resize` and `orientationchange`.

## Testing and verification

There is no automated test suite. Verify changes by opening `index.html` in a browser and checking:

1. Start, pause (P/Esc), and game over all work, and the best score persists across reloads.
2. Each difficulty plays correctly, and the setting persists.
3. Mute and reduced-motion toggles persist and take effect.
4. Touch controls work at phone width (joystick, FIRE, BOMB) with no page scroll.
5. A full stage to boss transition completes without errors in the console.

For UI or visual changes, take a screenshot in a real browser when possible and check both the desktop and a narrow mobile viewport.

## Git

- Development branch for this session: `claude/gifted-tesla-fxephu`. Do not push to other branches without explicit permission.
- Do not create pull requests unless the user asks.
- Commit messages should be short and imperative in the subject, with a body that explains the why when it isn't obvious from the diff.

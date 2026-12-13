# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small, single-file web game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: markup, CSS (in a `<style>` block), and JavaScript (in a `<script>` block). No build step, no dependencies, no package manager.
- `README.md` — minimal project title only.

There is no test suite, linter, or bundler configured. To check changes, open `index.html` in a browser (or serve the directory with any static server) and play.

## Architecture of `index.html`

Layout, top to bottom:

1. **`<head>`** — viewport meta (`user-scalable=no`, `viewport-fit=cover`), theme color, an inline SVG favicon, and the CSS.
2. **CSS** — dark color scheme (`color-scheme: dark`). Key pieces: `#gameCanvas`, the `#hud` pill row (score, best, multiplier, weapon, hearts, bombs), `#vignette`/`#flash` overlays for hit and bomb feedback, `#bossBarWrap`, `#comboPop`, `#stageBanner`, `#touchControls` (joystick + FIRE/BOMB), and `#overlay`/`#overlayCard` for the title, pause, and game-over screens. `body.reduced-motion` disables shake, flashes, and pulses.
3. **Markup** — a single `<canvas id="gameCanvas">`, HUD elements, top-bar icon buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls, and the overlay card with difficulty buttons (`.diffBtn`, `data-diff`) and `#startBtn`.
4. **Script** — one IIFE (`'use strict'`) containing all game logic. Sections, roughly in file order:
   - DOM references and `STORAGE_*` keys.
   - `announce()` — writes to the `aria-live` region for screen readers.
   - Adaptive quality: `trackPerf()` samples frame times and steps `quality` (0 full / 1 medium / 2 low) up or down.
   - **Config tables:** `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes that cycle per stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, one per stage cycle, each with its own colors and `hpMul`).
   - Audio: a lazily created `AudioContext` with `beep()` and `noiseBurst()` helpers. Audio starts only after a user gesture via `ensureAudio()`.
   - Input: keyboard state in `keys[]`, mouse/touch steering via `canvasPointFromEvent`, and a virtual joystick (`joystickStart/Move/End`).
   - Game state and flow: `resetGame()`, `update(dt)` (the per-frame simulation), `draw()` (rendering), `loop(now)` (the `requestAnimationFrame` driver, with `dt` clamped to 50 ms).
   - Combat: `fireWeapon()` (Vulcan or Laser, three power levels), `useBomb()` (clears the screen and damages bosses), `spawnEnemy()`, `spawnBoss()`, `updateBoss()`, `killBoss()`, and boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
   - Power-ups: `maybeSpawnPowerUp()` and `applyPowerUp()` — types `life`, `bomb`, and `weapon`.
   - Scoring: `addScore()` with a kill-chain multiplier, reset by `breakChain()`.
   - Lifecycle: `loseLife()`, `endGame()`, `togglePause()`.

Game flow: title overlay → difficulty pick → `startBtn` → `resetGame()` → `update`/`draw` each frame → `loseLife()` until lives run out → `endGame()` (saves best score) → overlay. Stages advance after `KILLS_PER_STAGE` kills, ending in a boss fight.

## Persistence

Stored in `localStorage` under these keys (all wrapped in plain `localStorage` calls — no try/catch today):

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Best score (number) |
| `skyfighter.muted` | `'1'` when muted |
| `skyfighter.difficulty` | `easy` / `normal` / `hard` |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; if unset, defaults to the `prefers-reduced-motion` media query |

If you change a key name, plan a migration or accept that existing players lose their saved values.

## Controls (for reference when testing)

- Desktop: mouse to steer and click to fire; Arrows/WASD to move; Space to fire; X or Shift for bomb; P or Esc to pause.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Conventions for changes

- Keep the game as a single self-contained `index.html` unless the user asks to split it. Do not add a build step or external dependencies without asking.
- Keep all game tuning in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `KILLS_PER_STAGE`) rather than hard-coding numbers in logic.
- Respect the reduced-motion path: any new screen shake, flash, or pulse should be gated by `reducedMotion` and have a matching `body.reduced-motion` CSS rule.
- Any new interactive control needs a keyboard path, a touch path if it matters during play, and an accessible label or `title`.
- Keep the layout working at phone width; the canvas is sized by `resize()` and the page does not scroll (`overflow: hidden`).

## Git

- Development branch for automated work: `claude/gifted-tesla-9hw7p6`. Do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks.

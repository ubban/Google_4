# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` — the entire game: inline `<style>` (lines ~10–421), markup including the `#gameCanvas` element and HUD/overlay (~363–421), and one inline `<script>` IIFE (~422–1667).
- `README.md` — minimal project readme.

There is no build step, no package manager, no test suite, and no external dependencies. Do not introduce any unless the user asks.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing: check the title overlay, start, firing, bombs, weapon power-ups, bosses, pause, game over, and mute.
- Keep the page working on both desktop and phone-sized viewports (see the touch and layout notes below).

## Code architecture (inside `index.html`)

- **Canvas sizing:** logical resolution is `BASE_W = 480`, `BASE_H = 720`; the canvas is scaled to fit the window (`resize` logic around line ~753).
- **Game loop:** `update(dt)` → `draw()` driven by `loop(now)` via `requestAnimationFrame`.
- **Input:** `keys[e.code]` map populated by `keydown`/`keyup`.
  - Move: Arrow keys or WASD. Fire: Space (held). Bomb: `X` or Shift. Pause: `P` or Escape.
  - Touch controls for mobile: a move zone, a fire button, and a bomb button (~line 778 onward, shown when `isTouchDevice`). Mouse input works on the fire button.
- **Difficulty:** `DIFFICULTIES` table (~line 485), selected by the `difficulty` variable; read it through `DIFFICULTIES[difficulty]`.
- **Bosses:** `BOSSES` design table (~line 508), `BOSS_PATTERNS` (~line 1372), `updateBoss(dt)` (~line 1411). Boss design is chosen by `(stage - 1) % BOSSES.length`.
- **Persistence:** `localStorage` keys, all prefixed `skyfighter.`:
  - `skyfighter.bestScore`
  - `skyfighter.muted`
  - `skyfighter.difficulty`
  - `skyfighter.reducedMotion`
  - Every access should tolerate storage being unavailable (private mode, blocked storage).
- **Audio:** Web Audio API `AudioContext`, created lazily on first user gesture via `ensureAudio()` (~line 548). Respect the mute setting.
- **Rendering:** all drawing is done with the 2D context in `draw()`; helpers such as `drawPlane`, `drawBossShip`, `drawClouds` are defined alongside it.

## Conventions

- Keep the game a **single self-contained HTML file** unless the user asks for a split. Keep CSS in `<style>` and JS in the single IIFE.
- Keep the `'use strict'` IIFE wrapper; do not leak globals.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let` (no `var`), and section comments where helpful.
- Preserve the `reducedMotion` option when adding screen shake, flashes, or other motion effects.
- The page is dark-only (`color-scheme: dark`); keep new UI colors consistent with the existing navy/blue palette.
- Any new user-facing setting should follow the existing pattern: a `skyfighter.*` localStorage key with a safe default, plus a toggle in the overlay.

## Git workflow

- Develop on the branch designated for this session (currently `claude/gifted-tesla-sjut3f`). Do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks.
- Commit messages: imperative subject line, optional bullet-point body describing the change.

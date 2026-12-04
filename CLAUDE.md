# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single-file HTML5 canvas game.

- `index.html` — the entire game: inline `<style>`, markup, and one inline `<script>` (an IIFE). No build step, no bundler, no dependencies.
- `README.md` — a stub; no real setup docs yet.

There is no package manager, test suite, linter, or CI config in the repo.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, e.g.:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Code layout (inside `index.html`)

- **CSS (~lines 10–360):** HUD pills, heart lives, bomb counters, glassmorphic overlay card, boss health bar, stage banner, touch controls, and `body.reduced-motion` overrides. Colors and styles are inline; keep new styles here.
- **Markup (~lines 361–421):** `#gameCanvas`, HUD, overlay, touch controls (`#touchControls`, joystick, fire and bomb buttons), and a visually hidden `#srLive` region for screen-reader announcements.
- **Script (~lines 422–end):** one IIFE containing:
  - Config constants: `STORAGE_*` keys, `DIFFICULTIES` (easy/normal/hard tuning), `KILLS_PER_STAGE`, `ENEMY_TYPES`, `BOSSES`, `THEMES`.
  - Audio: a lazily created `AudioContext` plus a `sfx` object built from `beep` and `noiseBurst`. Audio starts only after a user gesture (`ensureAudio`).
  - Game state and loop: `resetGame`, `update(dt)`, `draw()`, and `loop(now)` driven by `requestAnimationFrame`.
  - Weapons and bosses: `fireWeapon`, `applyPowerUp`, the `fire*` bullet-pattern helpers, `updateBoss`, `killBoss`.
  - Input and UI: keyboard handlers, a virtual joystick for touch, `resize`, pause, and the overlay.

## Gameplay and controls

- Move: Arrow keys or WASD (keyboard) / joystick (touch).
- Fire: Space (keyboard) / Fire button (touch).
- Bomb: X or Shift (keyboard) / Bomb button (touch). Bombs clear the screen and damage bosses.
- Pause: P or Escape.
- Difficulty (`easy` / `normal` / `hard`) sets spawn rates, enemy speed and fire chance, starting lives and bombs, and boss HP multiplier.
- Each stage ends with a boss after `KILLS_PER_STAGE` kills. Stages cycle through `BOSSES` and `THEMES`.

## Persistence

The game uses `localStorage` with these keys:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Any change to stored data must keep existing keys readable. Reads and writes should tolerate missing or invalid values.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. If you split it, update this file.
- Use the existing `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `THEMES` tables for tuning rather than hard-coding numbers in logic.
- Respect `reducedMotion` for new visual effects (screen shake, flashes, pulses). Use `announce()` for significant state changes so screen readers get them.
- Touch support is detected at runtime (`isTouchDevice`). Keep new controls working on both keyboard and touch.
- Canvas drawing is done in `draw()`. Keep update logic in `update(dt)` and avoid mixing the two.
- Preserve the `touch-action: none` and `preventDefault` on Space so the page does not scroll during play.

## Git

- Development branch for this session: `claude/gifted-tesla-sj7v6g`.
- Commit messages should be short and descriptive. Do not create pull requests unless explicitly asked.

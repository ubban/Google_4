# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-page HTML5 canvas game, **Sky Fighter** — a Raiden-style vertical shoot-em-up.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), canvas element, and one inline `<script>` IIFE (~lines 422 onward) containing all game logic, rendering, audio, and input.
- `README.md` — minimal stub; no setup or build instructions exist yet.

There is **no build step, no package manager, no bundler, and no test suite**. Open `index.html` in a browser to run it. Keep it that way unless the user asks otherwise.

## Working on the code

- Keep the game as a single self-contained file. Do not introduce external dependencies, CDNs, or a build pipeline without asking.
- The game logic lives inside one IIFE with `'use strict'`. Add new helpers inside that scope; do not leak globals.
- Follow the existing section style: `// ---------- Section name ----------` comment banners and `const UPPER_SNAKE` tables for tuning data (`DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`).
- Tuning values (spawn rates, enemy speeds, boss HP multipliers, lives/bombs per difficulty, kills per stage) are data tables at the top of the script. Prefer changing those over hard-coding numbers in logic.
- Preserve the adaptive quality tiers (`quality` 0/1/2). Any new particle or glow effect should respect them (scale counts, gate `shadowBlur` on `quality === 0`).
- Preserve accessibility behavior: the reduced-motion toggle (`body.reduced-motion`), the `aria-live` region (`#srLive`) announcements via `announce()`, and the mute/pause controls.
- Persisted state uses `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Keep that prefix for any new key.

## Controls (for reference when changing input)

- Move: Arrow keys or WASD; mouse hover over the canvas steers the plane (capped at 1.7× speed); touch joystick on mobile.
- Fire: Space or hold mouse button; on-screen fire button on touch.
- Bomb: X or Shift, or the bomb button. Bombs clear the screen and damage bosses.
- Pause: P or Escape.

## Testing

No automated test suite exists. Verify changes by running the game in a headless browser (Playwright with Chromium) and checking for console errors. Past verification covered: firing, collisions, weapon pickups, all enemy types, all boss patterns and stage transitions, each difficulty, mute, reduced-motion, bomb, and pause. For gameplay changes, exercise the affected path this way and report the result.

## Git

- Develop on the branch specified by the session; do not push to other branches without permission.
- Commit messages are imperative and descriptive. Keep the body focused on what changed and how it was verified.

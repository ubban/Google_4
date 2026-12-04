# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–420) and JavaScript (`<script>`, ~line 422 to end). There is no build step, no bundler, and no package manager.
- `README.md` — minimal project readme.

There are no tests, linters, or dependencies. Verify changes by opening `index.html` in a browser (or serving the directory with any static server) and playing.

## Working conventions

- Keep the game as a **single self-contained HTML file** unless the user asks for a restructure. Do not introduce npm, a bundler, or external CDN assets without asking.
- Keep all JavaScript inside the existing IIFE in the `<script>` block. Avoid leaking globals.
- Match the existing style: 2-space indentation, `const`/`let`, single quotes in JS, and grouped config objects (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) for tunable values.
- Prefer tuning numbers in the config objects over hard-coding magic values in update/draw logic.
- Game logic runs in `update(dt)` and rendering in `draw()`, driven by `loop(now)` via `requestAnimationFrame`. `dt` is clamped to 0.05s; keep new logic frame-rate independent by multiplying by `dt`.
- Keep the UI responsive: the layout must work on phone-sized screens (the canvas scales via `resize()` with a `BASE_W = 480`, `BASE_H = 720` design size) and with touch controls (`#touchControls`, joystick + fire/bomb buttons).

## Key game systems (for orientation)

| Area | Where to look |
|---|---|
| Difficulty settings (lives, bombs, spawn rate, enemy fire chance, boss HP multiplier) | `DIFFICULTIES` |
| Enemy types (grunt, interceptor, tank) and the stage they first appear in | `ENEMY_TYPES`, `spawnEnemy()` |
| Boss roster and HP multipliers | `BOSSES`, `spawnBoss()`, `updateBoss()` |
| Stage backgrounds and names | `THEMES`; a stage ends with a boss once `KILLS_PER_STAGE` (18) kills are reached (see `update()`) |
| Weapons (Vulcan/Laser, 3 levels) and firing | `fireWeapon()` |
| Smart bombs (clear screen, damage bosses) | `useBomb()` |
| Score multiplier (kill chain) | HUD `#multStat` and the combo logic in `update()` |
| Rendering | `draw()`, `drawPlane()`, `drawBossShip()`, `drawClouds()` |
| Audio (Web Audio, lazily created) | `ensureAudio()`, `beep()`, `noiseBurst()`, `sfx` |
| Pause | `togglePause()` (P or Escape) |
| Reset / new run | `resetGame()` |

## Controls

- Move: Arrow keys or WASD. Fire: Space (hold). Bomb: X or Shift. Pause: P or Escape.
- Touch: on-screen joystick (left), fire and bomb buttons (right).

## Persistence

The game stores these keys in `localStorage`. Preserve the names so existing players keep their settings:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Accessing `localStorage` can throw in private or restricted browsing modes; keep reads and writes defensive if you add new ones.

## Accessibility

- Respect `prefers-reduced-motion`. The reduced-motion toggle (`#motionBtn`) dampens screen shake (`screenShake()`), skips hit/bomb flashes (`flashHit()`, `flashBomb()`), and applies `body.reduced-motion` CSS. New visual effects that shake, flash, or pulse should honor this setting.
- Announce important state changes through the existing `announce()` helper (the `#srLive` live region).

## Git

- Develop on the branch assigned for the session. Do not push to other branches without explicit permission.
- Do not create pull requests unless the user asks for one.

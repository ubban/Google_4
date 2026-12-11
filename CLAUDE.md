# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` is the entire game: markup, CSS (in a `<style>` block), and JavaScript (one IIFE in a `<script>` block at the end of `<body>`).
- `README.md` is a stub and has no setup instructions.
- There is no `package.json`, bundler, framework, test suite, linter, or CI config. Do not add tooling unless asked.

## Running and verifying

- Open `index.html` directly in a browser. No server or install step is needed.
- Verify changes by playing them in a browser, not only by reading the code. Check desktop (keyboard and mouse) and, for input or layout changes, touch controls.
- Keep the game loop responsive. Per-frame work should stay cheap, since `trackPerf` adjusts a `quality` level when frame times drift.

## Code layout inside `index.html`

The script is organized into commented sections. Keep new code in the matching section.

| Section (comment) | Contents |
| --- | --- |
| Adaptive performance | `quality` level (0–2) driven by frame-time sampling |
| Constants | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES` |
| Audio | `ensureAudio`, `beep`, `noiseBurst`, `EXPLODE_SFX`. Web Audio is created lazily on first user gesture. |
| HUD / feedback | `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake` |
| Input | Keyboard (`keys` map), virtual joystick and buttons for touch, mouse steering and click-to-fire |
| Game state | `resetGame`, `update(dt)`, spawning, power-ups, weapons (`fireWeapon`), bombs (`useBomb`), scoring and kill chain |
| Bosses | `BOSS_PATTERNS` (bullet-pattern functions), `updateBoss`, `killBoss` |
| Rendering | `drawPlane`, `drawBossShip`, `drawClouds`, `draw()` |
| Loop | `loop(now)` uses `requestAnimationFrame` and caps `dt` at 0.05 s |

Key conventions already in use:

- Game state lives in top-level `let` variables inside the IIFE. There are no globals; the file runs in `'use strict'`.
- Difficulty is a named preset in `DIFFICULTIES`. Read tuning values from the active preset rather than hard-coding them.
- Stage progression is driven by `KILLS_PER_STAGE`, and the theme cycles through `THEMES`.
- Enemy and boss data are declarative objects. Add new enemy or boss types there and wire behavior in `update`, `spawnEnemy`, or `BOSS_PATTERNS`.

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

- `skyfighter.bestScore`: high score
- `skyfighter.muted`: mute flag (`'1'` or `'0'`)
- `skyfighter.difficulty`: difficulty name
- `skyfighter.reducedMotion`: reduced-motion override. If absent, it falls back to `prefers-reduced-motion`.

Wrap any new storage access in a guard. Private browsing or disabled storage can make `localStorage` throw.

## Accessibility and UX

- Respect reduced motion: the `reduced-motion` body class and `reducedMotion` flag gate screen shake and similar effects.
- Announce important state changes through the `srLive` live region (`announce()`).
- Keep the on-screen control hint (`#controlsHint`) in sync with any change to controls.

## Controls (for reference when editing input code)

- Move: mouse (steer), touch drag on the left zone, Arrow keys or WASD
- Fire: Space (hold), click or hold the FIRE button
- Bomb: `X`, `Shift`, or the BOMB button
- Pause: `P` or `Esc`
- Mute and reduced-motion toggles are in the HUD.

## Working conventions

- Make minimal, focused edits to `index.html`. Do not reformat unrelated code.
- Keep the file self-contained: no external scripts or stylesheets beyond what is already there.
- Don't add dependencies, build steps, or new files unless the task calls for them.
- Commit on the branch the session was given. Do not open a pull request unless asked.

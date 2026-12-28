# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The whole game lives in one self-contained file, `index.html` (inline `<style>` and one inline `<script>`, no build step, no dependencies). `README.md` is a placeholder.

There is no package manager, test suite, or bundler. To run the game, open `index.html` in a browser, or serve the directory with any static server.

## Repository layout

- `index.html` — the entire game: markup (canvas, HUD, overlays, touch controls), CSS, and JavaScript.
- `README.md` — minimal placeholder.
- `CLAUDE.md` — this file.

## Architecture of `index.html`

The script is wrapped in an IIFE and organized by section comments. Key parts, roughly in file order:

- **Config tables** — `DIFFICULTIES` (spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six stage bosses, cycled).
- **Persistence** — `localStorage` keys prefixed `skyfighter.` for best score, mute, difficulty, and reduced motion.
- **Audio** — Web Audio synthesis (`ensureAudio`, `beep`, `noiseBurst`); no audio files. Audio is created lazily on the first user gesture.
- **HUD helpers** — hearts, bombs, combo pop, stage banner, screen shake, hit/bomb flashes, and a screen-reader live region (`announce`).
- **Layout** — a fixed logical canvas of `BASE_W × BASE_H` (480 × 720) scaled by `resize()`.
- **Input** — keyboard (`keys` map keyed by `e.code`), mouse/pointer steering and firing via `canvasPointFromEvent`, and touch controls (virtual joystick, FIRE, BOMB).
- **Game state** — `resetGame()` initializes state; `update(dt)` advances the simulation; `draw()` renders each frame; `loop(now)` drives both via `requestAnimationFrame`, clamping `dt` to 0.05 s.
- **Weapons and power-ups** — `fireWeapon()`, `applyPowerUp()`, with weapon level shown by `weaponLabel()`.
- **Bosses** — `BOSS_PATTERNS` is a list of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring) chosen by `updateBoss(dt)`. `killBoss()` advances the stage.
- **Game flow** — `loseLife()`, `endGame()`, `togglePause()`, and the start button handler.

## Controls (from the in-game hint)

- Mouse: move to steer, click to fire.
- Arrow keys / WASD: move. Space: fire. X or Shift: smart bomb. P or Esc: pause.
- Touch: drag on the left to fly, tap FIRE, tap BOMB.

## Conventions

- Keep the game in a single file unless the user asks for a split. Do not introduce a build step or external dependencies without asking.
- Preserve the section-comment structure and the existing naming style (camelCase functions, UPPER_CASE config constants, `STORAGE_*` localStorage keys prefixed `skyfighter.`).
- Game balance lives in the config tables at the top of the script. Prefer tuning those over changing logic.
- Keep accessibility hooks intact: the `srLive` announcements, reduced-motion handling, and the touch controls.
- Animation and timing are `dt`-based (seconds); do not reintroduce frame-count timing.

## Working on this repo

- No automated tests or linters exist. Verify changes by loading `index.html` in a browser and playing through the affected path (start, fire, bomb, pause, boss, game over).
- Branch for this work: `claude/gifted-tesla-t1qrz8`. Do not push to other branches without permission.

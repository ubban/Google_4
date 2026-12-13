# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas app. The entire game lives in one file, `index.html` (inline CSS, inline JavaScript, no external dependencies). `README.md` is a placeholder.

There is no build step, package manager, bundler, or test suite. To run the game, open `index.html` in a browser (or serve the directory with any static file server).

## Repository layout

- `index.html` — the whole game: markup (`#container`, `#hud`, `#touchControls`, `#overlay`), styles (inline `<style>`), and the game script (one IIFE inside `<script>`, starting near line 422).
- `README.md` — placeholder.
- `CLAUDE.md` — this file.

## Code structure (inside `index.html`)

The game script is a single IIFE. Key pieces, roughly in file order:

- **DOM references** — `const` lookups of every element by id, at the top of the script.
- **Persistence keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all prefixed `skyfighter.` in `localStorage`.
- **Tuning tables**
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed and fire chance, starting `lives`, starting `bombs`, `bossHpMul`.
  - `KILLS_PER_STAGE` (18) — kills needed to advance a stage and trigger the boss.
  - `THEMES` — six sky palettes, indexed by `(stage - 1) % THEMES.length`.
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaves), `tank` (4 HP, minimum stage 2).
  - `BOSSES` — six bosses, indexed by `(stage - 1) % BOSSES.length`, each with its own colors and `hpMul`.
- **Audio** — a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` primitives and a `sfx` object of named effects. Audio is gated by the mute toggle.
- **Input** — `keys` map from `e.code`; mouse steering and firing on the canvas; a touch joystick (`moveZone`) with FIRE and BOMB buttons.
- **Layout** — `BASE_W = 480`, `BASE_H = 720` logical canvas size; `resize()` scales the canvas to fit the window (capped at 1.6x).
- **Game state and loop** — `update(dt)` advances entities, collisions, and scoring; `draw()` renders; `loop(now)` drives both via `requestAnimationFrame`. `trackPerf` keeps a rolling frame-time average.
- **Power-ups** — `maybeSpawnPowerUp` / `applyPowerUp`: `weapon` upgrades Vulcan level 1 → 2 → 3, then toggles to Laser (level 1) and back; `bomb` adds a smart bomb up to the max; `life` adds a heart up to the max.
- **Bosses** — `spawnBoss` / `updateBoss` / `drawBossShip`, with a health bar (`#bossBarWrap`).

## Controls (as implemented)

- Keyboard: arrows or WASD to move, Space to fire, X or Shift to drop a smart bomb, P or Escape to pause.
- Mouse: move to steer, click to fire.
- Touch: drag left side to fly, tap FIRE, tap BOMB.

## Conventions

- **Single file.** Keep the game self-contained in `index.html`. Do not add a build system, framework, or external CDN dependency unless the user asks for it.
- **Logical resolution.** Gameplay coordinates are in the 480x720 logical space. Scale only through `resize()`; do not hard-code pixel sizes for the canvas.
- **Time-based updates.** Movement and timers use the `dt` passed to `update(dt)`. Keep new mechanics frame-rate independent.
- **Persist via the existing keys.** New saved settings should use the `skyfighter.` prefix and be read/written with `localStorage` inside a try/catch-tolerant pattern, as the existing code does. Storage can be unavailable (private browsing), so the game must still run without it.
- **Accessibility.** Respect `prefers-reduced-motion` (the `reducedMotion` flag gates screen shake, flashes, and pulses). Keep the `#srLive` aria-live region updated for important announcements via `announce(text)`.
- **Touch and desktop parity.** Any new control must work with both keyboard and touch input, and the controls hint in `#controlsHint` should stay accurate.
- **Match existing style.** 2-space indentation, single quotes in JS, `const`/`let`, and terse helper functions as in the surrounding code.

## Working on this repo

- Verify changes by opening `index.html` in a browser and playing through at least one stage, including a boss fight, at each affected difficulty when balance is touched.
- Balance changes belong in the tuning tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`) rather than being scattered through the logic.
- Branch for development is `claude/gifted-tesla-l56mpm`. Do not push to `main` without explicit permission.

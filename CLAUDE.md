# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- The entire app is one file: `index.html` (inline `<style>` and one inline `<script>`, roughly 1,670 lines).
- `README.md` is a placeholder and contains no setup instructions.
- There is no build system, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running it

Open `index.html` in a browser. No server or install step is needed. For a quick local check you can also run `python3 -m http.server` from the repo root and visit the page.

## Code layout (inside `index.html`)

- **Markup:** `#container` holds the `#gameCanvas` canvas, the `#hud` (score, best, multiplier, weapon, hearts, bombs), the `#bossBarWrap` boss health bar, `#stageBanner`, `#topBar` (mute, reduced-motion, pause), `#touchControls` (joystick, FIRE, BOMB), and `#overlay` (title card, difficulty buttons, Start button).
- **Script:** one IIFE with `'use strict'`. Nothing is exported or attached to `window`.
- **Config constants** near the top of the script:
  - `DIFFICULTIES`: easy / normal / hard. Each sets spawn timing, enemy speed, enemy shot chance, starting `lives`, starting `bombs`, and `bossHpMul`.
  - `KILLS_PER_STAGE` (18): kills needed before a stage boss appears.
  - `THEMES`: six sky palettes, cycled by stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor`, `tank`, with `minStage` gating.
  - `BOSSES`: six boss designs, cycled by stage, with HP multipliers. Boss attack patterns are in `BOSS_PATTERNS` and the `fire*` helpers.
- **Game loop:** `update(dt)` handles simulation, `draw()` renders, and `loop(now)` drives both through `requestAnimationFrame`. `trackPerf` adapts a `quality` level (0 to 2) when frame times slip.
- **Audio:** a Web Audio synth (`beep`, `noiseBurst`, `sfx.*`). It is created lazily by `ensureAudio()`, which must run from a user gesture.
- **Persistence:** `localStorage` keys, all prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every access must be safe to fail, so keep reads and writes behind a try/catch or a fallback default when you touch them.

## Controls (keep the in-game hint in sync)

- Keyboard: arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Escape to pause.
- Mouse: move to steer, click to fire.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.
- The control hint lives in `#controlsHint`. Update it whenever a binding changes.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. If you split it, update this file.
- Plain ES2017+ JavaScript, no dependencies, no transpilation.
- Use `const` and `let`, and keep the `'use strict'` IIFE structure.
- Preserve the existing naming style: `camelCase` for functions and variables, `UPPER_SNAKE` for config constants, `STORAGE_*` for storage keys.
- Keep the layout working at phone width. Touch-only controls must stay usable.
- Respect the reduced-motion setting when adding screen shake, flashes, or pulsing. Guard those effects with the `reducedMotion` flag.
- Announce important state changes through `announce()` so screen readers get them through `#srLive`.

## Verification

There is no automated test suite. For gameplay or UI changes, open the page in a browser and check the affected flow: start, a stage transition, a boss fight, a bomb, pause, and game over. Also check the layout at a narrow viewport.

## Git

- Development branch: `claude/gifted-tesla-8v8hyf`. Commit and push there. Do not push to other branches without explicit permission.
- Do not open a pull request unless asked.

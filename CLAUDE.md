# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is one static file, `index.html` (~1,670 lines: inline CSS, markup, and a single IIFE-wrapped `<script>`). `README.md` is a placeholder and has no build or run instructions.

There is no package manager, bundler, test suite, linter, or backend. Nothing needs to be installed.

## Running and testing

- **Run:** open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server` and visit `/index.html`).
- **Verify changes:** there are no automated tests. Load the page, click **Start Game**, and exercise the change. Check desktop (mouse/keyboard) and, when touch-related code changes, a mobile viewport.
- Use the browser tooling (Playwright, if available) for screenshots or scripted checks. Use `deviceScaleFactor: 2` for screenshots a person will look at.

## Code layout (`index.html`)

| Area | Where (approx. lines) | Notes |
|---|---|---|
| `<head>` / CSS | 1–359 | Dark theme, HUD, overlay card, touch controls, `.reduced-motion` class. Inline SVG favicon. |
| Markup | 360–421 | `#container` holds the `<canvas id="gameCanvas">`, HUD, boss bar, top-bar buttons, touch controls, and the start/pause `#overlay`. |
| Config constants | 422–528 | `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`. |
| Audio | ~545–678 | Lazy `AudioContext` via `ensureAudio()`; `beep()` and `noiseBurst()` synthesize all sound effects (no audio files). |
| HUD helpers / effects | ~680–752 | Hearts and bombs rendering, flashes, combo pop, stage banner, screen shake, difficulty switching. |
| Input | ~753–870 | `resize()` scales a fixed 480×720 logical canvas to fit the window (max 1.6×). Joystick, pointer, and keyboard handlers. |
| Game state | ~867–912 | `resetGame()` initializes all state. |
| Spawning / weapons | ~913–1148 | `drawPlane`, `drawBossShip`, `spawnEnemy`, `spawnBoss`, power-ups, explosions, scoring, chain/multiplier, bombs, `fireWeapon`. |
| Update | ~1148–1303 | `update(dt)`: movement, collisions, enemy and bullet updates, stage progression. |
| Power-ups | ~1304–1323 | `applyPowerUp()`. |
| Boss patterns | ~1324–1411 | `fire*` bullet-pattern helpers and the `BOSS_PATTERNS` array; `updateBoss()`. |
| Lifecycle | ~1441–1506 | `killBoss`, `loseLife`, `endGame`, `togglePause`. |
| Render | ~1507–1639 | `draw()` and `drawClouds()`. |
| Main loop | ~1640–1667 | `loop(now)` with a `dt` clamp of 50 ms, then `requestAnimationFrame`. |

Everything is inside one IIFE with `'use strict'`. Helpers are function declarations in that scope and are not exported. Don't add globals.

## Gameplay model (for reference when changing logic)

- **Stages:** a stage ends after `KILLS_PER_STAGE` (18) kills. The next boss then spawns about 1.2 s later. Killing a boss advances the stage, and the stage index selects the background from `THEMES` (cycled).
- **Enemies:** `grunt` (min stage 1), `interceptor` (min stage 1, weaves), `tank` (min stage 2, 4 HP). Spawn rate is driven by `DIFFICULTIES[difficulty].spawnBase`/`spawnMin`.
- **Bosses:** six entries in `BOSSES`, each with its own `hpMul` and colors. Each boss's attacks come from `BOSS_PATTERNS`.
- **Player:** starts with `lives` and `bombs` set by difficulty (easy 4/3, normal 3/2, hard 3/2). Weapons are upgraded by power-ups (`player.weapon`, `player.level`). Invulnerability frames follow a hit.
- **Scoring:** base points per enemy type, multiplied by a chain/combo multiplier. The multiplier resets via `breakChain()`.
- **Adaptive quality:** `trackPerf()` lowers the `quality` level (0–2) when frame time runs high. Use it when adding expensive effects.
- **Reduced motion:** a user toggle (`reducedMotion`) that also follows `prefers-reduced-motion` until the user chooses. It disables shake, flash, and pulse effects. Respect it for any new motion effect.

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

- `skyfighter.bestScore`: best score, written on game over.
- `skyfighter.muted`: `'1'` or `'0'`.
- `skyfighter.difficulty`: `easy` | `normal` | `hard`.
- `skyfighter.reducedMotion`: `'1'` or `'0'`, absent means "follow the OS setting".

Keep these names stable. Changing one silently resets a player's saved state.

## Controls (keep the start-screen hint in sync)

- **Keyboard:** Arrows/WASD move, Space fires, X or Shift drops a bomb, P or Escape pauses.
- **Mouse / pointer:** move to steer, click to fire.
- **Touch:** drag on the left zone for the virtual joystick, tap FIRE, tap BOMB.

The on-screen hint is `#controlsHint`. If you change a binding, update that text too.

## Conventions

- Plain HTML, CSS, and JavaScript (ES2017+ syntax is already in use: arrow functions, `const`/`let`, template strings). Do not add frameworks or a build step without asking.
- Keep the single-file structure unless the user asks for a split. If you do split it, update this file.
- Use the existing synthesized audio helpers rather than adding audio assets.
- Accessibility: announcements go through `announce()` into `#srLive`. Keep buttons labelled (`title`/text) and keep the overlay usable from the keyboard.
- Match the surrounding style: two-space indentation, single quotes in JS, short helper functions, and section comments such as `// ---------- Name ----------`.
- Keep visual changes in line with the existing palette. Each theme's sky gradient is defined in `THEMES`.

## Git and branches

- Development branch for this repo: `claude/gifted-tesla-rwdkij`. Push there unless told otherwise.
- Commit messages are imperative and short (see existing history, e.g. "Add Sky Fighter: Raiden-style vertical shoot-em-up game").
- Do not open pull requests unless explicitly asked.

## Known gaps

- No automated tests, linting, or CI.
- `README.md` contains only a title and a stray timestamp line. It could be replaced with real run instructions.
- The game is a single large file, so search for the section names above rather than scrolling.

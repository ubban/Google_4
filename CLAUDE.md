# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser on a single HTML5 canvas. It features weapon power-ups, smart bombs, stage progression with themed skies, and multi-phase boss fights. Touch and keyboard/mouse controls are both supported.

## Repository layout

| Path        | Purpose                                                        |
|-------------|----------------------------------------------------------------|
| `index.html`| The entire game: markup, CSS (`<style>`), and JS (`<script>`). |
| `README.md` | Minimal project readme.                                        |
| `CLAUDE.md` | This file.                                                     |

There is no package manager, build step, bundler, test suite, or linter. Do not add one unless the user asks. Keep the game as a self-contained file with no external runtime dependencies.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static file server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

Verify changes by actually playing them in a browser (or with Playwright, if you need automation). Syntax-checking alone is not enough for gameplay changes.

## Code architecture (`index.html`)

- **Structure.** The script is one IIFE (`(function () { 'use strict'; ... })();`). Keep new code inside it. Do not leak globals.
- **Canvas.** Fixed logical resolution `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the canvas CSS size to fit the window, capped at 1.6x. All game coordinates use the logical 480x720 space.
- **Main loop.** `loop(now)` computes `dt` in seconds and clamps it to `0.05` so a backgrounded tab does not cause a huge jump. It then calls `trackPerf(dt)`, `update(dt)`, and `draw()`, but only while `running && !paused`.
- **Adaptive quality.** `quality` (0 full, 1 medium, 2 low) is stepped up or down based on a 45-frame rolling average of `dt`. Respect it when adding expensive effects, such as particles or glow.
- **Update/draw split.** `update(dt)` mutates game state (entities, score, timers). `draw()` is read-only with respect to game state. Keep this separation.
- **Entities.** Enemies are defined in `ENEMY_TYPES`, bosses in `BOSSES`, and boss attack patterns in `BOSS_PATTERNS` (functions such as `fireRadial`, `fireAimedSpread`, `fireCross`). Stage themes are in `THEMES`. Add new content by extending these tables rather than duplicating logic.
- **Difficulty.** `DIFFICULTIES` holds `easy`, `normal`, and `hard` tuning (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier). Tune balance there.
- **Stages.** Each stage needs `KILLS_PER_STAGE` kills (currently 18). Reaching it spawns that stage's boss (about 1.2 s later). The stage counter increments when the boss is killed (`killBoss()`).
- **Power-ups.** `applyPowerUp(type)` handles `life`, `bomb`, and `weapon`. Weapons are `vulcan` and `laser`, each with levels 1 to 3. Cycling past level 3 swaps weapon type.
- **Audio.** `sfx` is a set of procedural Web Audio helpers (`beep`, `noiseBurst`). `ensureAudio()` must run from a user gesture before audio plays. Respect the `muted` flag.
- **Input.** Keyboard (`keys[e.code]`, Space fire, X/Shift bomb, P/Esc pause), mouse on the canvas, and touch joystick plus FIRE/BOMB buttons. Touch controls are shown only on touch devices (`isTouchDevice`).
- **Accessibility.** `reducedMotion` disables screen shake, flashes, and pulses. Its default follows `prefers-reduced-motion`. Announce important state changes through `announce()`, which writes to the `#srLive` live region.

## Persistence

`localStorage` keys, all prefixed with `skyfighter.`:

| Key                         | Meaning                              |
|-----------------------------|--------------------------------------|
| `skyfighter.bestScore`      | Highest score achieved               |
| `skyfighter.muted`          | `'1'` if audio is muted              |
| `skyfighter.difficulty`     | `easy`, `normal`, or `hard`          |
| `skyfighter.reducedMotion`  | `'1'` or `'0'`; unset means follow OS |

Wrap any new storage access in a way that tolerates unavailable storage (private mode, disabled cookies). Do not change the existing key names without a migration plan, because they hold players' saved data.

## Conventions

- Match the existing style: two-space indentation, single quotes in JS, `const`/`let` (no `var`), arrow functions for callbacks, and short section banners like `// ---------- Input ----------`.
- Prefer editing existing tables and functions over adding parallel code paths.
- Keep the file dependency-free and working when opened from `file://`.
- Keep UI text and the `<title>` in sync with the game's name, "Sky Fighter".
- Do not add a user-facing feature, dependency, or file layout change unless the user asks for it.

## Git workflow

- Develop on the branch assigned for this session (currently `claude/gifted-tesla-4o4keg`). Do not push to other branches without explicit permission.
- Do not create a pull request unless the user explicitly asks for one.
- Commit messages should be short, imperative, and describe the gameplay or code change.

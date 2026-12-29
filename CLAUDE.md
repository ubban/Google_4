# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, dependency-free static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up implemented as a single self-contained HTML5 canvas page.

## Layout

| Path        | Purpose                                                                                     |
|-------------|---------------------------------------------------------------------------------------------|
| `index.html` | The entire game: markup (~lines 1–421), CSS (inline `<style>`, ~lines 10–361), and JS (inline `<script>`, ~lines 422–1668). |
| `README.md`  | Placeholder. Currently contains only the repo name and a stray timestamp line.              |
| `CLAUDE.md`  | This file.                                                                                  |

There is no build step, no package manager, no test suite, and no linter configured. Do not add any of these unless asked.

## Running it

Open `index.html` in a browser, or serve the directory with any static server (for example `python3 -m http.server`). Nothing needs to be installed.

## Architecture of `index.html`

- **Single IIFE.** All game code lives in one `(function () { 'use strict'; ... })();` block. Nothing is exported to `window`. Keep new logic inside that closure.
- **Rendering.** A single `<canvas id="gameCanvas">` drawn with the 2D context in a `loop(now)` driven by `requestAnimationFrame`. The logical play field is `BASE_W = 480` by `BASE_H = 720`, scaled to fit the viewport by `resize()`.
- **Update/draw split.** `update(dt)` advances game state; `draw()` renders it. `loop` calls both each frame.
- **Adaptive quality.** `trackPerf()` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) to keep frame rate up on slow devices.
- **Audio.** Web Audio synthesis only (`beep`, `noiseBurst`, and a `sfx` object). No audio files. `ensureAudio()` must run from a user gesture before sound plays.
- **Input.** Keyboard (`keys[e.code]`), mouse (`canvasPointFromEvent`), and touch (joystick on the left, FIRE and BOMB buttons on the right). Touch UI is shown only when `isTouchDevice` is true.
- **Accessibility.** Live-region announcements go through `announce()` into `#srLive`. Reduced motion is honored from `prefers-reduced-motion` and can be toggled; it gates screen shake and similar effects.

## Tunable game data

Most balance values are plain objects near the top of the script. Edit these rather than hard-coding numbers elsewhere:

- `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn timing, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- `KILLS_PER_STAGE` (18): kills needed to advance a stage and trigger a boss.
- `THEMES`: six sky palettes that cycle by stage.
- `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), and `tank` (4 HP, minimum stage 2).
- `BOSSES`: six bosses in order (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN), each with colors and an `hpMul`.
- `BOSS_PATTERNS`: bullet patterns that bosses cycle through (radial, aimed spread, columns, spiral, cross, homing, double ring).

Power-up drop odds are in `maybeSpawnPowerUp()`: life 6%, bomb 8%, weapon 20%. Weapon power-ups raise the level from 1 to 3, then switch between `vulcan` and `laser`.

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Keep these names stable. Changing them silently resets players' saved settings and best score.

## Controls (for reference when editing the HUD or hint text)

- Keyboard: arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag left to fly, tap FIRE, tap BOMB.

The on-screen text in `#controlsHint` must match these bindings whenever they change.

## Conventions

- Keep the project as one HTML file with inline CSS and JS unless the user asks for a split. This is a deliberate constraint.
- Do not introduce frameworks, bundlers, or external network dependencies.
- Preserve the existing 2-space indentation and the style of section comments (`// ---------- Name ----------`).
- Prefer small, targeted edits. The file is large, so read the relevant section before editing it.

## Git

- Default branch: `main`. Development branch for automated work: `claude/gifted-tesla-8v8vac`.
- Commit messages in this repo use a short imperative subject followed by an optional bulleted body.
- Do not create pull requests unless the user explicitly asks.

## Known gaps

- `README.md` is a placeholder. It should describe the game and how to run it if the user wants it filled in.
- No automated tests or checks exist. Verify game changes by loading the page in a browser.

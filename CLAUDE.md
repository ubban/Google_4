# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small, dependency-free web game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game is a single self-contained file, `index.html` (inline CSS, inline JavaScript, HTML5 `<canvas>`). `README.md` is a placeholder.

## Layout

- `index.html` — the whole game (~1,670 lines). Sections, in order:
  - `<style>`: dark color scheme, HUD pills, overlays, vignette, animations.
  - `<body>`: canvas (`#gameCanvas`), HUD, overlays, touch controls (joystick, fire and bomb buttons).
  - `<script>`: one IIFE containing all game logic. Major areas, in file order: config constants (`DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`), audio (`beep`, `noiseBurst`), HUD helpers, input handling, `resetGame`, drawing helpers (`drawPlane`, `drawBossShip`), spawning, `update(dt)`, power-ups, boss attack patterns, `draw()`, and the `loop(now)` game loop.
- `README.md` — placeholder title only.

There is no build step, package manager, test suite, linter, or CI configuration.

## Running and verifying

- Run it by opening `index.html` in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it.
- No install step is needed.
- There are no automated tests. Verify changes by playing the game in a browser, and check both desktop (keyboard) and touch layouts when changing input, HUD, or layout code.
- Keep the file dependency-free. Do not add external scripts or stylesheets unless the user asks for them.

## Game mechanics to keep in mind

- **Controls:** move with arrow keys or WASD; hold Space to fire (or the on-screen fire button); bomb with X or Shift (or the bomb button); pause with P or Escape.
- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn rate, enemy speed, enemy shooting chance, starting lives, starting bombs, and a boss HP multiplier.
- **Stages:** every `KILLS_PER_STAGE` (18) kills triggers a boss (`spawnBoss`, cycling through `BOSSES`). Defeating the boss (`killBoss`) advances the stage number, which selects the sky palette from `THEMES` (`(stage - 1) % THEMES.length`). Enemy types unlock by `minStage`.
- **Weapons:** Vulcan and Laser, each with 3 power levels, upgraded through power-ups.
- **Score:** kill-chain multiplier (`addScore`, `breakChain`).
- **Persistence:** `localStorage` keys are `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`. Keep these names stable, because changing them resets players' saved state. Every access should tolerate storage being unavailable.
- **Accessibility:** a reduced-motion toggle, initialized from `prefers-reduced-motion` unless the user has chosen otherwise. When on, screen shake is cut to 15% strength and capped at 0.1s, and hit flashes are suppressed. Keep this honored when adding new motion effects. Screen-reader announcements go through `announce()`.
- **Adaptive quality:** `trackPerf` steps a `quality` level (0–2) based on frame time. Heavy effects should respect it.

## Conventions

- Keep the game in one file unless the user asks for a split. Match the existing style: `const` for constants, `let` for state, ES2015+ syntax, no modules, no frameworks.
- Keep the game's internal state and frame loop in the single IIFE. Do not add globals.
- Tune gameplay through the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) rather than hard-coding numbers in logic.
- Preserve phone-width layout: the canvas scales with `resize()` using a `BASE_W × BASE_H` (480 × 720) logical size, and touch controls must remain usable.
- Use `file_path:line` references when discussing code in responses.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-jyaoey`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Write commit messages in the imperative mood, summarizing the change in the first line, with detail in the body when the change is non-trivial.

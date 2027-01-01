# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-file HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up with weapons, smart bombs, stage waves and boss battles.

- Everything lives in `index.html`: markup, CSS (inline `<style>`), and game logic (one IIFE inside an inline `<script>`, starting around line 422).
- `README.md` is a placeholder. There is no build step, package manager, test runner, or dependency list.
- No external assets. Sound is synthesized with the Web Audio API and graphics are drawn on a `<canvas id="gameCanvas">`.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser. Headless Playwright runs work well for this (use the pre-installed Chromium; see the environment notes).
- Check the browser console for errors after any change. A clean run with no console errors is the bar.

## Code map (in `index.html`)

- **Storage keys** (~line 463): `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key orphans saved player data, so treat them as a stable contract.
- **Performance tiers** (~line 474): `quality` (0 full, 1 medium, 2 low) is stepped by a rolling frame-time monitor. Particle counts and `shadowBlur` glow depend on it.
- **Difficulty** (`DIFFICULTIES`, ~line 485): `easy`, `normal`, `hard`. Each sets spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- **Stage themes** (`THEMES`, ~line 493): six backgrounds that cycle by stage, `(stage - 1) % THEMES.length`.
- **Boss roster** (`BOSSES`, ~line 508): six designs (Vanguard, Behemoth, Specter, Dreadnought, Wraith, Titan), cycling by stage. Each has colors and an `hpMul`.
- **Boss attack patterns** (`BOSS_PATTERNS`, ~line 1372): radial, aimed spread, columns, spiral, cross, homing, and similar. Each pattern is telegraphed before it fires.
- **Stage progression**: `KILLS_PER_STAGE` (18) kills per stage, then a boss.
- **Controls**: keyboard in the `keydown`/`keyup` handlers (~line 769). Arrows/WASD move, Space fires, X or Shift bombs, P or Escape pauses. Mouse steering and click-to-fire are on the canvas. Touch uses the joystick and the FIRE/BOMB buttons. Keyboard and touch input take priority over mouse steering.
- **Game state**: top-level `let` variables around line 865 (`score`, `lives`, `maxLives`, `running`, `paused`, `gameOver`). `resetGame()` initializes a run.
- **Accessibility**: `#srLive` is an `aria-live` region for announcements (`announce()`). Reduced-motion (`reducedMotion`) dampens screen shake and disables flash and pulse effects.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a restructure. Do not add a build step or dependencies without asking.
- Keep changes small and targeted. Match the existing style: 2-space indentation, single quotes in JS, and `const`/`let` inside the IIFE.
- When adding a new stage theme or boss, add it to the existing arrays so cycling keeps working.
- Any new user-facing state that should persist belongs under the `skyfighter.` storage prefix.
- Do not change the storage keys, difficulty numbers, or boss HP multipliers as a side effect of other work. Call them out if a change needs them.

## Git

- Development branch for this repo: `claude/gifted-tesla-wka40q`. Push there unless told otherwise.
- Commit messages should be short imperative summaries, with a body when the change needs explanation.

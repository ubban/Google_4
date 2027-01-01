# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, dependency-free static project. Its only app is **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single self-contained HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (in a `<style>` block), and JavaScript (one IIFE in a `<script>` block). |
| `README.md` | Minimal placeholder. |

There is no build step, no package manager, no bundler, no test suite, and no linter configuration. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- No automated tests exist. Verify gameplay changes by playing in a browser, and check the console for errors. For headless checks, Playwright with the pre-installed Chromium works.
- Keep the page working as a single file. Everything the game needs must stay inline.

## Code layout inside `index.html`

The script is wrapped in `(function () { ... })()`; nothing is exposed on `window`. Roughly in order:

1. **DOM references**: `const xxxEl = document.getElementById(...)`.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key's name resets players' saved values, so do it deliberately.
3. **Game data tables**: `DIFFICULTIES`, `THEMES` (sky palettes per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (one design per stage, cycling with `(stage - 1) % BOSSES.length`).
4. **Audio**: lazily created `AudioContext` via `ensureAudio()`; `beep()` and `noiseBurst()` are the primitives; `sfx` holds named sound effects.
5. **HUD and feedback**: hearts, bombs, combo pop, stage banner, screen shake, flash and vignette.
6. **Canvas sizing**: fixed logical size `BASE_W × BASE_H` = 480 × 720, scaled to fit the window (max scale 1.6). Game coordinates always use the logical size.
7. **Input**: keyboard (`keys` map keyed by `e.code`), mouse steering and fire, touch joystick plus FIRE and BOMB buttons.
8. **Game state and loop**: `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, plus `stage`, `kills`, `chain`, `multiplier`. Update and draw run from a `requestAnimationFrame` loop with a `dt` clamp.

## Game rules worth knowing

- **Stages**: a stage lasts `KILLS_PER_STAGE` (18) kills, then a boss spawns. HP scales as `70 + stage * 35`, multiplied by the boss's `hpMul` and the difficulty's `bossHpMul`.
- **Enemies**: `grunt` and `interceptor` appear from stage 1; `tank` from stage 2. Enemy choice filters on `minStage`.
- **Score multiplier**: built from the kill chain, `1 + min(9, floor(chain / 5))`; resets when the chain times out.
- **Weapons**: `vulcan` (default) and `laser`, each with levels. The weapon power-up toggles between them and raises level.
- **Power-ups**: `life`, `bomb`, `weapon`. Spawned by `maybeSpawnPowerUp`.
- **Bombs**: a limited starting count (from `DIFFICULTIES`); bombs clear the screen and damage bosses.
- **Difficulty** (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, enemy fire chance, lives, bombs, and boss HP.

## Controls (keep the in-game hint in sync)

The hint text is the `#controlsHint` element in the overlay. If you change a control, update that text too.

- Mouse: move to steer, click to fire.
- Arrows / WASD: move. Space: fire.
- X or Shift: bomb. P or Esc: pause.
- Touch: drag left to fly, FIRE and BOMB buttons.

Space is `preventDefault`-ed to avoid page scroll. Keep that behavior.

## Conventions

- **Single file**: add CSS to the `<style>` block and JS to the existing IIFE. Do not split into extra files or add external dependencies or CDN links unless the user asks.
- **Accessibility**: honor `prefers-reduced-motion` (the `reducedMotion` flag and the `reduced-motion` body class). Keep the `srLive` live region updated through `announce()` for important state changes.
- **Persistence**: use the `STORAGE_*` constants. Storage is currently read and written directly through `localStorage`; if you add more access, guard it so the game still runs when storage is unavailable or throws.
- **Audio**: create the `AudioContext` only after a user gesture (`ensureAudio()`), and respect the mute flag.
- **Performance**: `trackPerf()` monitors frame times. Avoid per-frame allocations in hot paths (bullets, particles, draw calls).
- **Style**: match the existing code style: 2-space indent, single quotes in JS, `const`/`let`, small named helper functions, and comments that explain intent.

## Git

- Development for this work happens on `claude/gifted-tesla-alj0ge`.
- Write commit messages in the imperative mood with a short summary line, followed by a body describing the change when it is not trivial.
- Do not commit generated or editor files. The repo currently contains only `README.md`, `index.html`, and this file.

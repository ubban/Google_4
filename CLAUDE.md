# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up rendered on an HTML `<canvas>`. There is no build step, no package manager, and no test suite.

Files:

- `index.html` (~1,670 lines) — the entire game: markup, CSS (`<style>`, starts ~line 10), and JavaScript (`<script>`, starts ~line 422). Open it directly in a browser to play.
- `README.md` — minimal placeholder; not a source of truth for behavior.

## Running and verifying

- Run: open `index.html` in a browser (or serve the directory with any static server, e.g. `python3 -m http.server`).
- There are no automated tests, linters, or build commands. Verify changes by playing the game in a browser, including the affected difficulty, stage, and input method.
- Keep the file self-contained: do not introduce external dependencies, bundlers, or a second source file unless the user asks for it.

## Code architecture (inside `index.html`)

All game logic lives in one IIFE (`(function () { 'use strict'; ... })();`) in the inline `<script>`. Major sections, in source order:

- **DOM refs and storage keys** — cached element lookups; `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
- **Adaptive performance** — `trackPerf` samples frame time and steps a `quality` level (0 full, 1 medium, 2 low) to keep the frame rate up.
- **Config tables** — `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses cycled by stage), `BOSS_PATTERNS`.
- **Audio** — Web Audio synthesis only (`ensureAudio`, `beep`, `noiseBurst`, `sfx` helpers). No audio files. Respect the mute toggle.
- **HUD and feedback** — hearts/bombs rendering, combo pop, stage banner, screen shake, hit/bomb flashes, screen-reader announcements via `announce()` (`srLive` region).
- **Input** — keyboard (`keys` map), touch joystick and FIRE/BOMB buttons, mouse steering and click-to-fire on the canvas.
- **Game state** — `resetGame`, `update(dt)` (movement, firing, collisions, spawning, scoring), `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`, `applyPowerUp`, `useBomb`, `fireWeapon`.
- **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`), all drawn on the 2D context.
- **Loop** — `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, and only updates/draws while `running && !paused`.

Canvas logical size is `BASE_W × BASE_H` = 480 × 720; `resize()` scales it to the viewport.

## Gameplay facts to keep consistent

- Controls: arrows/WASD move, Space fires, X or Shift drops a bomb, P or Esc pauses. Mobile uses a left-side drag joystick plus FIRE and BOMB buttons.
- Difficulty is chosen from the menu and persisted to `localStorage`. The difficulty buttons are ignored while a game is running and not paused (`if (running && !paused) return;`).
- Each stage needs `KILLS_PER_STAGE` (18) kills. Reaching that spawns a boss (`spawnBoss`); defeating it (`killBoss`) increments `stage` and advances the theme. Bosses are picked by `(stage - 1) % BOSSES.length`; themes by `(stage - 1) % THEMES.length`.
- Tanks (`minStage: 2`) appear from stage 2; grunts and interceptors from stage 1.
- Scoring uses a combo multiplier (`multiplier`, shown in the `mult` HUD element) that resets to 1 via `breakChain()`.

If you change any of these numbers or rules, update this section too.

## Conventions

- Match the existing style: 2-space indentation, `const`/`let`, single quotes in JS, small named functions, comments as `// ---------- Section ----------` dividers.
- Keep config values in the existing tables rather than hard-coding magic numbers in logic.
- Preserve accessibility hooks: `aria-live` announcements, the `reduced-motion` body class and its toggle, and keyboard-reachable controls.
- Preserve `localStorage` key names; changing them silently resets players' saved best score and settings.
- Keep the game working on both desktop and touch input when touching input code.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-5w0khy`). Do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks for one.
- Commit messages should be short, imperative, and describe the gameplay or code change.

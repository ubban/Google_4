# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is a single self-contained file, `index.html`, with inline CSS and an inline `<script>` that draws everything on a `<canvas id="gameCanvas">`. `README.md` is a placeholder and has no setup instructions.

## Repository layout

- `index.html` (~1,670 lines) — the whole game:
  - Lines ~10–360: inline `<style>` (HUD, overlays, touch controls, reduced-motion rules).
  - Lines ~363–420: markup for the canvas, HUD stats, overlays, touch controls, and the screen-reader live region.
  - Lines ~422–1669: one IIFE (`'use strict'`) containing all game logic, audio, rendering, and input.
- `README.md` — placeholder.

There is no build step, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static file server. No install step is needed.

## Code structure inside the script

The script is organized by section comments (for example `// ---------- Canvas sizing ----------`). Keep new code in the matching section.

- **Config tables**
  - `DIFFICULTIES` (around line 485): per-difficulty `spawnBase`, `spawnMin`, `enemySpeed`, `enemyShootChance`, `lives`, `bombs`, `bossHpMul`. Values: easy / normal / hard.
  - `BOSSES` (around line 508): boss designs. The boss for a stage is `BOSSES[(stage - 1) % BOSSES.length]`.
  - `BOSS_PATTERNS` (around line 1372): bullet patterns indexed by boss design index.
  - `BASE_W = 480`, `BASE_H = 720`: logical play-field size; the canvas is scaled from these.
- **Persistence** (`localStorage`, all keys prefixed `skyfighter.`):
  - `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
  - Every access should tolerate missing or unavailable storage the same way the existing code does.
- **Game state**: module-level `let`s around lines 867–870 (`spawnTimer`, `frame`, `kills`, `stage`, `stageKills`, `bossWarned`). `resetGame()` (around line 875) resets them. Stage advances in `killBoss()` (`stage++`).
- **Main loop**: `update(dt)` for simulation, `draw()` for rendering, `loop(now)` at the bottom drives both via `requestAnimationFrame`. `dt` is clamped to 0.05 s.
- **Adaptive quality**: `trackPerf(dt)` watches a rolling 45-frame average and steps `quality` (0–2) down or up to keep frame rate near 40–56 FPS.
- **Audio**: a small Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object). Audio is created lazily on the first user gesture, and `muted` silences it.
- **Power-ups**: spawned by `maybeSpawnPowerUp` with types `life`, `bomb`, and `weapon`. `weapon` toggles between `vulcan` and `laser` in `applyPowerUp`.

## Controls (keep in sync with the on-screen hint)

- Mouse: move to steer, click to fire.
- Keyboard: arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Esc to pause.
- Touch: drag the left zone to fly (joystick), tap FIRE, tap BOMB.
- Device motion is supported through the motion toggle (`motionBtn`).

If you change a control, update the `#controlsHint` text, the `overlaySub` copy if relevant, and the `keydown` and touch handlers together.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. If you split it, update this file.
- **Plain JavaScript, no dependencies.** Do not introduce libraries or a build toolchain without asking.
- **Match the existing style:** 2-space indentation, single quotes, `const`/`let`, arrow functions for callbacks, and named `function` declarations for game helpers.
- **Tuning changes** belong in the config tables (`DIFFICULTIES`, `BOSSES`, `BOSS_PATTERNS`) rather than as magic numbers scattered through the update loop, where practical.
- **Accessibility.** Preserve the `aria-live` announcements (`announce()` / `srLive`), the `sr-only` text, and the `prefers-reduced-motion` handling (`body.reduced-motion` rules and `reducedMotion` flag). New animations should respect reduced motion.
- **Mobile.** Keep the layout working at phone width. Touch handlers use `{ passive: false }` where they call `preventDefault()`.

## Verification

There are no automated tests. After changing gameplay or rendering code, check it manually in a browser: start a game, fire, take a hit, use a bomb, collect a power-up, reach a boss, pause and resume, and test the difficulty and mute toggles. Also check the layout at a narrow (phone) viewport.

## Git

- Development branch for this work: `claude/gifted-tesla-qepit0`.
- Commit messages should be short and describe the change in the imperative mood.

# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static project. It currently contains one game:

- **Sky Fighter** (`index.html`): a Raiden-style vertical shoot-'em-up written as a single-file HTML5 canvas app. HTML, CSS and JavaScript are all inline in `index.html` (about 1,670 lines; `<style>` at ~line 10, `<body>` at ~line 361, `<script>` at ~line 422).
- `README.md`: a one-line title only.

There is no build step, no package manager (no `package.json`), no bundler, no framework, and no test suite. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser. That is the whole run process.
- To check the inline JavaScript parses, extract the script block and run `node --check` on it, for example:
  `sed -n '/<script>/,/<\/script>/p' index.html | sed '1d;$d' > sky-check.js && node --check sky-check.js && rm sky-check.js`
  (Write the temporary file outside the repo, or delete it afterwards, so it is not committed.)
- For behavioural changes, load the page in a browser and play through at least one stage, including a boss if the change touches combat, bombs, or stage progression. Check mobile layout as well as desktop when touching HUD, overlay, or touch-control code.

## Code layout inside `index.html`

The script is one IIFE-style block with no modules. Major sections, in order:

1. **DOM references**: `document.getElementById` lookups for HUD, overlay, touch controls, and buttons.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all via `localStorage`).
3. **Tuning tables**: `DIFFICULTIES` (easy / normal / hard: spawn rate, enemy speed, shot chance, starting lives and bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six stage sky palettes, cycled by stage), `ENEMY_TYPES` (grunt, interceptor, tank, with `minStage` gating), and `BOSSES` (six bosses, each with an `hpMul`).
4. **Audio**: a lazily created `AudioContext` (`ensureAudio`) and synthesised sound effects (`beep`, `noiseBurst`, the `sfx` table). No audio files are loaded.
5. **HUD and feedback**: hearts, bombs, combo pop-ups, stage banner, screen shake, hit and bomb flashes, and an `announce()` helper that writes to the `aria-live` region.
6. **Input**: keyboard (`keys` map), mouse (steer and fire on the canvas), and touch (virtual joystick in `moveZone`, FIRE and BOMB buttons).
7. **Canvas sizing**: fixed logical size `BASE_W = 480` x `BASE_H = 720`, scaled to fit the window (capped at 1.6x) in `resize()`.
8. **Performance**: `trackPerf()` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) when frames are slow.
9. **Game state and entities**: module-level `let` variables for player, bullets, enemies, enemy bullets, particles, power-ups and boss, plus score, lives, bombs, stage, kill count and combo chain.
10. **Spawning and combat**: `spawnEnemy`, `spawnBoss`, `spawnExplosion`, `useBomb`.
11. **Simulation**: `update(dt)`, `endGame()`.
12. **Rendering**: `draw()`.
13. **Main loop**: `loop(now)`, driven by `requestAnimationFrame`.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. Do not add a build step or dependencies for a change that can be made inline.
- Keep tuning values in the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- Respect the reduced-motion setting: any new screen shake, flash, or pulse must go through the existing `screenShake` / flash helpers or check `reducedMotion`.
- Respect mute: new sound effects should go through `beep` / `noiseBurst` / `sfx` so the mute toggle applies.
- Any new persisted setting should use a `skyfighter.*` localStorage key and be read back defensively, following the existing pattern.
- Keep the HUD and overlay usable at phone width; the game is designed to work with touch controls.
- Accessibility: announce important state changes via `announce()`, and keep buttons labelled (existing `title` attributes are the pattern).

## Git

- Development branch: `claude/gifted-tesla-y7dkjm`. Commit and push there; do not push to `main`.
- Do not open a pull request unless explicitly asked.
- Commit messages in this repo are short imperative subjects with a descriptive body, as in the existing `Add Sky Fighter: ...` commit.

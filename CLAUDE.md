# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html`, with inline CSS and an inline `<script>` (no build step, no dependencies, no package manager).

Other files:

- `README.md`: a minimal placeholder.
- `CLAUDE.md`: this file.

## Running and testing

- No build, install, or test tooling exists. To run the game, open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There is no automated test suite. Verify changes by playing the game in a browser. Check at least: a new game starts, shooting and bombs work, a stage transition and boss fight run, game over shows the score and best score, and the pause and mute controls work.
- Keep the file dependency-free. Do not add npm packages, bundlers, or external CDN scripts without an explicit request.

## Code layout (`index.html`)

- **CSS** (`<style>`, roughly lines 10–362): layout, HUD, overlays, touch controls, and the reduced-motion and mobile styles.
- **Markup** (roughly lines 363–421): the `<canvas id="gameCanvas">`, HUD elements, overlay, difficulty buttons, and touch controls. Element IDs are looked up by the script, so keep them in sync.
- **Script** (`<script>` starting around line 422): one IIFE (`'use strict'`) containing all game logic. Major sections, in order:
  - DOM references and `STORAGE_*` localStorage keys
  - Adaptive quality (`trackPerf`, `quality` 0–2) that reduces effects when frame times run long
  - Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`
  - Audio: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx`), with mute persisted
  - HUD helpers and effects (hearts, bombs, combo pop, stage banner, screen shake)
  - Input: keyboard, mouse, and touch joystick and buttons
  - Game state and logic: `resetGame`, `update(dt)`, spawning, collisions, weapons (`fireWeapon`, `fireRadial`, `fireAimedSpread`), power-ups (`applyPowerUp`), and bombs (`useBomb`)
  - Rendering: `draw()` and the sprite helpers `drawPlane`, `drawBossShip`
  - Main loop: `loop(now)` calls `update` and `draw` only while `running && !paused`, with `dt` capped at 0.05 s

## Game design reference

- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn rate, enemy speed, enemy fire chance, lives, bombs, and boss HP multiplier.
- **Enemies**: `grunt` (1 HP), `interceptor` (fast, weaving, 1 HP, from stage 1), `tank` (4 HP, from stage 2).
- **Stages**: after `KILLS_PER_STAGE` (18) kills, a boss warning fires and the boss spawns. Defeating the boss advances `stage`. Each stage uses `THEMES[(stage-1) % 6]` for its palette and `BOSSES[(stage-1) % 6]` for its boss, with boss HP scaled by `hpMul` and the difficulty multiplier.
- **Scoring**: base points per enemy, with a combo multiplier that `breakChain()` resets. Best score persists in `localStorage`.
- **Weapons**: `vulcan` and `laser`, each with levels 1–3. A weapon power-up upgrades the level; at level 3 it switches weapon and resets to level 1.
- **Power-ups**: `life`, `bomb`, `weapon`.
- **Controls**: mouse move to steer and click to fire; Arrows/WASD to move; Space to fire; X or Shift for a bomb; P or Esc to pause. Touch devices get a left-side drag joystick, a FIRE button, and a BOMB button.

## Persistence keys

All stored in `localStorage` under the `skyfighter.` prefix: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Changing a key's name or format resets existing players' saved data, so treat renames as a breaking change.

## Conventions

- Keep the single-file structure. Put new CSS in `<style>`, new markup next to related markup, and new logic inside the existing IIFE.
- Use `const` and `let`, and keep `'use strict'` compliant.
- Use the existing helpers (`announce` for screen-reader text, `screenShake`, `spawnExplosion`, `sfx.*`, `addScore`) rather than writing parallel versions.
- Respect the reduced-motion setting: effects that shake or flash should check `reducedMotion` and the `reduced-motion` body class.
- Accessibility matters here: keep the `srLive` announcements, labelled buttons, and keyboard controls working when you change the UI.
- Keep changes focused. Avoid unrelated reformatting of the large single file, since it makes diffs hard to review.

## Git

- Development branch for this repo: `claude/gifted-tesla-o6pztk`. Push there unless told otherwise.
- Do not open a pull request unless explicitly asked.
- Commit messages should be short and describe the gameplay or code change.

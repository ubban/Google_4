# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Sky Fighter is a Raiden-style vertical shoot-em-up that runs entirely in the browser. The whole game is a single self-contained file, `index.html` (~1,670 lines): inline CSS in `<style>`, markup with a `<canvas id="gameCanvas">`, and one inline `<script>` block. There is no build step, no bundler, no package manager, and no test suite.

Files in the repo:

- `index.html` — the entire game (markup, styles, logic).
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by playing the game in a browser: check keyboard, mouse, and touch controls; difficulty switching; stage and boss progression; pause; mute; and reduced-motion mode.
- When changing gameplay numbers, also check the HUD (`score`, `best`, `mult`, weapon, hearts, bombs, boss bar) still updates correctly.

## Code layout inside `index.html`

The script is one IIFE-style block that grabs DOM elements up front, then defines state, audio, input, entities, drawing, and the main loop. Roughly in file order:

1. **DOM references** (`const canvas`, `const overlay`, HUD elements, touch controls, etc.). Look elements up here rather than re-querying.
2. **Storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`. All persisted settings use `localStorage` with the `skyfighter.*` prefix.
3. **Adaptive quality** — `trackPerf(dt)` watches frame times and steps `quality` (0 full, 1 medium, 2 low). Particle counts and glow effects scale with it.
4. **Tuning tables** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES` (per-boss colors and `hpMul`).
5. **Audio** — Web Audio API. `ensureAudio()` lazily creates the context on first user gesture; `beep()` and `noiseBurst()` are the primitives; `sfx` and `EXPLODE_SFX` map game events to sounds.
6. **UI feedback** — HUD renderers (`renderHearts`, `renderBombs`), `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, and `announce()` for screen-reader text (`srLive`).
7. **Difficulty and responsive scaling** — `setDifficulty()`; `resize()` scales a fixed `BASE_W × BASE_H` (480×720) canvas to fit the window, capped at 1.6×.
8. **Input** — `keys` map for keyboard (`keydown`/`keyup` on `e.code`), virtual joystick and fire/bomb buttons for touch, and mouse-follow on the canvas (`mouseTarget`). Keys: arrows/WASD to move, Space to fire, X or Shift to bomb, P or Escape to pause.
9. **Game state** — `resetGame()` initializes all mutable state (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, score, lives, bombs, stage, chain/multiplier).
10. **Entity drawing** — `drawPlane`, `drawBossShip`.
11. **Spawning** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`.
12. **Scoring and combat** — `addScore`, `breakChain`, `useBomb`, `fireWeapon`, `applyPowerUp`, `loseLife`, `endGame`, `killBoss`.
13. **Boss attacks** — bullet pattern helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) composed into `BOSS_PATTERNS`, indexed by boss design. `updateBoss(dt)` cycles through them.
14. **Update and draw** — `update(dt)` advances simulation; `draw()` renders the frame (sky gradient, clouds, sun, entities, particles, HUD effects).
15. **Main loop** — `loop(now)` computes `dt` and calls `update` then `draw`.

When adding a feature, follow this structure: put new tuning constants in the existing tables, new entity spawners next to the other spawners, and new draw code inside `draw()` or a helper next to it.

## Gameplay mechanics to keep in mind

- **Stages:** Each stage ends after `KILLS_PER_STAGE` (18) kills, which triggers a boss ~1.2s later. Killing the boss advances `stage`, and `THEMES[(stage - 1) % THEMES.length]` changes the palette. Bosses cycle through `BOSSES` the same way.
- **Enemy unlocks:** Enemy types gate on `minStage` (`tank` appears from stage 2).
- **Difficulty** scales spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier. Change difficulty numbers only in `DIFFICULTIES`.
- **Scoring:** `addScore` applies the chain multiplier; `breakChain` resets it. Best score is persisted in `localStorage`.
- **Weapons and power-ups:** `player.weapon` and `player.level` control the fire pattern in `fireWeapon()`. Power-up types are `life`, `bomb`, and weapon upgrades, applied in `applyPowerUp`.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build step, framework, or external dependency without an explicit request.
- Keep the file dependency-free: no CDN scripts or fonts in the current version.
- Match the existing style: 2-space indentation, `const`/`let`, single quotes in JS, short helper functions, and comments only where the logic is non-obvious.
- Gameplay values live in the tuning tables near the top of the script, not scattered as magic numbers. Prefer adding to those tables over hard-coding.
- Accessibility matters here: respect `prefers-reduced-motion` (the `reducedMotion` flag), keep screen-reader announcements flowing through `announce()`, and keep the touch controls usable on phones.
- Persisted settings must go through the `STORAGE_*` keys and be read with a fallback default, since `localStorage` may be unavailable or hold stale values.

## Git

- Development branch for this session: `claude/gifted-tesla-e4366x`. Commit and push there; do not push to other branches without permission.
- Do not open a pull request unless explicitly asked.
- Commit messages should be short and imperative (existing history: "Add Sky Fighter: Raiden-style vertical shoot-em-up game").

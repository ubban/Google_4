# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-em-up played in the browser. The entire game is a single self-contained file, `index.html`, with inline CSS and JavaScript and no build step, bundler, or external dependencies. `README.md` is a placeholder and contains no project documentation.

Git history:
- `4efdad1` Initial commit
- `c4dc8f6` Add Sky Fighter (weapons, bombs, bosses, stages, persistence, mobile controls, audio, pause, difficulty)

## Repository layout

```
index.html   # The whole game: CSS (<style>, ~lines 10-360), HTML markup (<body>, ~361-421), JS (<script>, ~422-end)
README.md    # Placeholder
```

Within `index.html`:
- **Markup**: `#container` holds the `#gameCanvas` canvas, the `#vignette` and `#flash` overlays, the `#hud` (hearts, bombs, score), the boss bar (`#bossBarWrap`), combo and stage banners, `#topBar`, the screen-reader live region (`#srLive`), touch controls (`#touchControls`: joystick and action zone), and `#overlay` / `#overlayCard` for the title, pause, and game-over screens.
- **Config tables** (top of the script): `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `EXPLODE_SFX`.
- **Game systems**: `resetGame`, `spawnEnemy` / `spawnBoss`, `maybeSpawnPowerUp` / `applyPowerUp`, `fireWeapon` plus the firing patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), `useBomb`, `addScore` / `breakChain` (kill-chain multiplier), `updateBoss` / `killBoss`, `loseLife` / `endGame`, `togglePause`.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, `draw`.
- **Audio**: Web Audio synthesis in `ensureAudio`, `beep`, `noiseBurst`, with stereo panning via `panFor`. No audio files.
- **Loop**: `update()` advances the simulation each frame, `draw()` renders it, and `loop()` drives them with `requestAnimationFrame`.
- **Input**: keyboard handlers (`keydown` / `keyup`, storing into `keys[e.code]`), mouse/pointer via `canvasPointFromEvent`, and touch joystick functions (`joystickStart` / `joystickMove` / `joystickEnd`).

## Running and testing

- There is no package manager, build, lint, or test suite. Do not invent commands for these.
- To run the game, open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it.
- Verify changes by loading the page and playing it. Check the console for errors, and check both desktop (keyboard) and touch-sized viewports, since the layout is responsive (`resize`, `BASE_W`).
- If you add tooling later (tests, a linter, a build), document the exact commands here.

## Conventions

- **Keep it a single file.** Add new CSS, markup, and JS to `index.html` unless the user asks for a split. Don't introduce frameworks, CDNs, or build steps without asking.
- **Match the existing style**: 2-space indentation, `const` for tuned constants and config objects, `let` for mutable game state, and `function` declarations for systems.
- **Tune through the config tables** rather than hard-coding magic numbers in systems (difficulty, stage length, theme colors, boss patterns).
- **Persistence** uses `localStorage` with the `skyfighter.*` keys (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Reuse those keys; if you add a new one, prefix it with `skyfighter.` and read it defensively, since storage may be unavailable.
- **Accessibility**: respect `prefers-reduced-motion` (see `reducedMotion`, which the player can toggle) when adding screen shake, flashes, or other motion. Announce important state changes through `announce()` / `#srLive`. Keep keyboard controls working alongside touch controls.
- **Audio** must stay behind user interaction (`ensureAudio` creates the context lazily), since browsers block autoplay.
- Preserve the existing controls: arrows/WASD move, Space fires, X or Shift uses a bomb, P or Escape pauses. Mouse steers and click fires; touch uses the left-side drag joystick plus FIRE and BOMB buttons (these are listed in `#controlsHint`).

## Git workflow

- Develop on the branch the session specifies (currently `claude/gifted-tesla-fgnw00`). Do not push to other branches without explicit permission.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short body when the change is non-trivial.
- Do not open a pull request unless the user asks for one.

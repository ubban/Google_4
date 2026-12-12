# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

Sky Fighter, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is one self-contained file, `index.html`: inline CSS, markup, and a single IIFE `<script>` that draws everything on a 2D canvas and synthesizes all sound with the WebAudio API. There are no external assets, no frameworks, and no build step.

Other files:
- `README.md`: a placeholder title only.
- `.git/`: the repository. The working branch for this task is `claude/gifted-tesla-rh2w8d`.

## Running and verifying

- No install, build, lint, or test tooling exists. There is no `package.json`.
- To run the game, open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it.
- Verify changes by playing them in a browser. Check at least: desktop (mouse and keyboard), and a touch-sized viewport (joystick, FIRE, BOMB buttons). Check the console for errors.
- Playwright with the pre-installed Chromium is available for scripted checks. Keep scripts outside the repo.

## Code layout inside `index.html`

- **`<style>`**: all CSS. The HUD is a pill-based flex row at the top. The overlay is the title and game-over card. Mobile touch controls are positioned in `#touchControls`.
- **`<body>` markup**: `#gameCanvas`, the HUD (`#hud`), boss bar, combo and stage banners, top-bar buttons (mute, reduced motion, pause), the screen-reader live region `#srLive`, touch controls, and the `#overlay` start/game-over card.
- **Script sections**, in the order they appear:
  1. DOM lookups and `STORAGE_*` keys.
  2. Adaptive performance (`trackPerf`, `quality`).
  3. Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
  4. Persisted settings (best score, mute, difficulty, reduced motion).
  5. Audio: `ensureAudio`, `beep`, `noiseBurst`, and the named `sfx` table.
  6. HUD and feedback helpers: hearts, bombs, flashes, combo pop, stage banner, screen shake.
  7. Canvas sizing (`resize`, fixed logical size `BASE_W` x `BASE_H` = 480 x 720, scaled to fit).
  8. Input: keyboard, joystick, touch buttons, and mouse steering.
  9. Game state and logic: `resetGame`, `spawnEnemy`, `spawnBoss`, `update`, `applyPowerUp`, boss attack patterns (`fire*` functions), `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
  10. Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, `draw`.
  11. `loop(now)` driven by `requestAnimationFrame`, with `dt` clamped to 50 ms, plus the start button handler.

## Game rules worth knowing before editing

- Difficulty (`easy` / `normal` / `hard`) changes spawn rates, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- Each stage needs `KILLS_PER_STAGE` (18) kills, then a boss spawns after a short delay. Stage themes cycle through `THEMES`; bosses cycle through `BOSSES`.
- Enemy types: `grunt`, `interceptor` (weaving), and `tank` (4 HP, appears from stage 2).
- Power-ups: `life`, `bomb`, and `weapon`. Weapon power-ups raise the weapon level 1 to 3, then switch between `vulcan` and `laser`.
- Kill chains raise the score multiplier (1x up to 10x). Taking a hit breaks the chain and grants 1.5 s of invulnerability.
- Settings and best score persist in `localStorage` under `skyfighter.*` keys. The existing calls are unguarded; wrap any new `localStorage` access in try/catch, since storage can be blocked.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split. Do not add a build system, bundler, or npm dependencies without the user asking.
- No external network requests and no external assets. Sound and art are generated in code.
- Keep the existing style: 2-space indentation, `const` and `let`, a single IIFE scope, and `camelCase` names. Constants use `UPPER_SNAKE_CASE`.
- Gameplay numbers live in the config tables at the top of the script. Prefer changing those over hard-coding new magic numbers.
- Keep mobile and reduced-motion support working. Any new screen shake, flash, or pulse must honor the `reducedMotion` flag. New interactive controls need keyboard, touch, and screen-reader considerations (`aria-label` or `title`, and `announce()` for state changes).
- Keep `user-select: none` and `touch-action: none` behavior intact unless a change needs otherwise.

## Git

- Develop on `claude/gifted-tesla-rh2w8d` and push there with `git push -u origin claude/gifted-tesla-rh2w8d`.
- Do not open a pull request unless the user asks for one.
- Commit messages should describe the change in the imperative mood, with a short subject and a body when the change is non-trivial.

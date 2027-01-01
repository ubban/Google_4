# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

- `index.html` (~1,670 lines): the entire game. Markup, CSS (`<style>`, lines ~10–359) and JavaScript (`<script>`, lines ~422–1667) are all inline.
- `README.md`: a one-line title stub. It has no setup or usage docs.
- No `package.json`, build step, bundler, test suite, linter, or CI config exists. Do not invent them. If you add one, document it here.

## Running and verifying

- Open `index.html` directly in a browser. No server or install is needed.
- There are no automated tests. Verify changes by loading the page and playing: start a game, move, fire, use a bomb, pause, change difficulty, and reach a boss (after 18 kills in stage 1).
- Browser-based checks (e.g., Playwright) are possible for this page. Check for console errors after any change to the script.
- Keep the file a single self-contained HTML document unless the user asks for a restructure.

## Code layout inside `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Main sections, in file order:

| Area | What it holds |
| --- | --- |
| DOM refs | `const` lookups for HUD, overlay, touch controls, buttons |
| Storage keys | `skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion` |
| Adaptive performance | `trackPerf` drops/raises a `quality` level (0–2) from average frame time; it scales particle counts |
| Config tables | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES` |
| Audio | Lazy `AudioContext` (`ensureAudio`), `beep()` / `noiseBurst()` helpers, and the `sfx` table |
| UI helpers | HUD render (`renderHearts`, `renderBombs`), flashes, combo pop, stage banner, screen shake |
| Input | Keyboard (`keys[e.code]`), mouse steering and click-to-fire, virtual joystick and buttons for touch |
| Game state | `score`, `lives`, `bombCount`, `stage`, `stageKills`, `chain`/`multiplier`, `player`, and entity arrays |
| Spawning | `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp` |
| Weapons | `fireWeapon` (Vulcan spread or Laser lanes, levels 1–3), `useBomb`, boss bullet patterns (`fire*` helpers, `BOSS_PATTERNS`) |
| Update / draw | `update(dt)` (collisions, scoring, boss AI), `draw()` (parallax clouds, planes, bosses, bullets, particles) |
| Game flow | `resetGame`, `loseLife`, `endGame`, `killBoss`, `togglePause`, `loop(now)` |

Key gameplay facts, so you don't have to re-derive them:

- **Stages:** each stage needs `KILLS_PER_STAGE` (18) kills, then a boss spawns ~1.2 s later with a warning banner. Stage *n* uses `BOSSES[(n-1) % 6]`, and boss HP is `(70 + 35·n) × difficulty.bossHpMul × boss.hpMul`.
- **Enemies:** `grunt` (stage 1+), `interceptor` (weaves, stage 1+), `tank` (4 HP, stage 2+).
- **Scoring:** `addScore` multiplies base points by a chain multiplier of `1 + min(9, floor(chain / 5))`. The chain resets when its 2.2 s timer runs out without a new kill (`breakChain`).
- **Power-ups:** `life` (6%), `bomb` (8%), `weapon` (20%). Weapon pickups raise the level to 3, then toggle Vulcan ↔ Laser.
- **Difficulty:** `easy`, `normal` (default), `hard` change spawn rate, enemy speed, shoot chance, starting lives and bombs, and boss HP.
- **Controls:** mouse steers and clicks to fire; arrows/WASD move; Space fires; X or Shift bombs; P or Esc pauses. Touch uses a left drag zone plus FIRE and BOMB buttons.

## Conventions

- Keep everything in `index.html` and use plain JavaScript and Canvas 2D. Do not add frameworks, CDNs, or external fonts or images without asking, since the game is meant to be a single file that works offline.
- Follow the existing style: two-space indentation, `const`/`let`, single quotes, and section comments in the form `// ---------- Name ----------`.
- Tuning values live in the config tables at the top of the script. Prefer changing those over hard-coding numbers in logic.
- Persist user settings only through the `skyfighter.*` localStorage keys. Keep new keys under the same prefix.
- Respect accessibility settings: the reduced-motion toggle (`reducedMotion`) shortens and weakens screen shake and skips hit/bomb flashes. It defaults to the OS `prefers-reduced-motion` setting until the user toggles it. Any new motion effect should honor it. Keep the `aria-live` announcer (`announce()`) up to date for important state changes.
- Sound is optional and starts only after a user gesture (`ensureAudio`). Keep it muted-aware (`muted`).

## Git workflow

- Develop on the branch specified by the session. Do not push to other branches without permission.
- Do not open a pull request unless the user asks for one.
- Commit messages: short imperative summary, then a body explaining the why when it is not obvious.
- Do not commit secrets or local environment files.

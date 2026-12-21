# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free web game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in a single file, `index.html` (HTML, inline CSS, and one inline `<script>` IIFE on HTML5 `<canvas>` 2D). There is no build step, no package manager, no bundler, and no test suite.

Files:

- `index.html` — the whole game (~1,670 lines).
- `README.md` — a one-line title only.
- `CLAUDE.md` — this file.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). Nothing needs to be installed.

## Code layout inside `index.html`

- **`<style>`** (top of file): dark color scheme, full-viewport canvas container, HUD pills, overlay card, boss bar, touch controls, vignette/flash effects, and keyframe animations.
- **Markup** (`<body>`): `#container` wraps `<canvas id="gameCanvas">`, the HUD (`#hud`, score/best/multiplier/weapon/hearts/bombs), `#overlay` (title, difficulty buttons `.diffBtn`, start button, stats row), `#touchControls` (joystick `#moveZone`, `#fireBtn`, `#bombBtn`), pause/mute/motion buttons, `#bossBarWrap`, and an `aria-live` region `#srLive`.
- **Script** (`<script>` IIFE, starts around line 422):
  - DOM handles are grabbed up front (`canvas`, `ctx`, HUD elements, etc.).
  - **Constants**: `STORAGE_*` localStorage keys, `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes, cycled per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`, with `minStage` gating), `BOSSES` (six designs, cycled by stage).
  - **Audio**: a lazily created Web Audio context (`ensureAudio`) with `beep`, `noiseBurst`, and a `sfx` table. Sound is muted via a persisted flag.
  - **Input**: keyboard (`keys[e.code]`), touch joystick and buttons, and mouse/pointer aim on the canvas. `P`/`Esc` pause, `X`/`Shift` drop a bomb, `Space` fires.
  - **Game state and logic**: `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `addScore` / `breakChain` (kill-chain multiplier), `update(dt)`.
  - **Rendering**: `draw()` and helpers `drawPlane`, `drawBossShip`, explosions, parallax clouds, sun glow, and screen shake.
  - **Main loop**: `loop(now)` scheduled with `requestAnimationFrame`. A rolling frame-time tracker (`trackPerf`) lowers the `quality` level (0 full, 1 medium, 2 low) when frames are slow, which reduces shadow blur and particle counts.
  - **Canvas sizing**: fixed logical size `BASE_W × BASE_H` = 480 × 720, scaled to fit the window (`resize`, max scale 1.6).

## Persistence

All persistence uses `localStorage`, under keys prefixed `skyfighter.`:

- `skyfighter.bestScore` — best score.
- `skyfighter.muted` — `'1'` when muted.
- `skyfighter.difficulty` — `easy` | `normal` | `hard` (default `normal`).
- `skyfighter.reducedMotion` — `'1'`/`'0'`; if unset, falls back to `prefers-reduced-motion`.

Storage access is currently not wrapped in try/catch. If you add new persisted state, consider guarding it, since private browsing or blocked storage can throw.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a restructure. Do not add dependencies or a build step without being asked.
- Use the existing style: `const`/`let`, 2-space indentation, and the `STORAGE_` / `UPPER_CASE` constant naming already in the file.
- Game-balance numbers live in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, power-up spawn chances in `maybeSpawnPowerUp`). Prefer changing those over hard-coding new magic numbers in logic.
- Preserve the mobile/touch support and the accessibility hooks (`aria-live` announcements via `announce`, reduced-motion handling). Changes to the HUD or overlay should keep the phone-width layout working (`touch-action: none`, `viewport-fit=cover`, safe-area insets).
- Any new visual effect should respect `quality` and `reducedMotion` so low-end devices and motion-sensitive users are not penalized.

## Verifying changes

There are no automated tests or linters. To verify a change:

1. Open `index.html` in a browser (desktop and, ideally, a phone-sized viewport).
2. Start a run on each difficulty, check that the HUD updates (score, multiplier, hearts, bombs, weapon level), and that stage transitions and the boss fight (health bar, telegraphs) still work.
3. Check pause (`P`/`Esc`), mute, reduced-motion toggle, and the best-score persistence across reloads.
4. Check the touch controls if you touched input or layout code.

Browser console errors are the main signal available, so keep the console clean.

## Git

- Default development branch for this session: `claude/gifted-tesla-reo7am`.
- Commit messages should be short, imperative, and describe the gameplay or code change.
- Do not open pull requests unless the user explicitly asks.

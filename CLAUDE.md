# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single-page HTML5 canvas app.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in an IIFE).
- `README.md` — minimal placeholder; no setup instructions yet.

There is no build step, no package manager, no bundler, and no test suite. Nothing needs to be installed to run the game.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, e.g.:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Code layout inside `index.html`

- **Head / CSS** (~lines 1–420): viewport and theme-color meta, an inline SVG favicon, and styles for the canvas, HUD (pill-style, heart lives, bomb count), overlays (glassmorphic cards), touch controls, and animations.
- **Markup** (~lines 360–420): the `#gameCanvas` element plus HUD, overlay, and mobile control elements.
- **Script** (starts ~line 422): one IIFE containing all logic. Major sections, in rough order:
  - Storage keys (`skyfighter.*`) and persisted settings: best score, mute, difficulty, reduced motion.
  - Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`.
  - Audio: a small WebAudio synth (`beep`, `noiseBurst`, `sfx.*`), lazily initialized by `ensureAudio()` on user gesture.
  - Input: keyboard (`keys[e.code]`), virtual joystick and fire/bomb buttons for touch, mouse on the canvas, and optional device motion.
  - Game state and loop: `resetGame`, `update(dt)`, `draw()`, `loop(now)`. Fixed logical resolution `BASE_W × BASE_H` (480×720), scaled by `resize()`.
  - Weapons and bombs: `fireWeapon`, `useBomb`, `applyPowerUp`, plus bullet pattern helpers (`fireRadial`, `fireAimedSpread`, `fireCross`, `fireHomingSeeded`, etc.).
  - Enemies and bosses: `spawnEnemy`, `spawnBoss`, `updateBoss`, `killBoss`, `drawBossShip`.
  - Scoring: `addScore`, kill-chain combo (`breakChain`).
  - Lifecycle: `loseLife`, `endGame`, `togglePause`.

## Conventions

- **Keep it a single file.** The game is intentionally self-contained so it can be opened or hosted without a build. Do not introduce a bundler, framework, or external dependencies unless the user explicitly asks.
- **No external network requests.** The page loads no remote scripts, fonts, or stylesheets. Keep it that way.
- **Preserve the IIFE.** Game code lives inside the existing `(function () { ... })()` wrapper; avoid leaking globals.
- **Use the existing config tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `THEMES`) for tuning values rather than hard-coding numbers in logic.
- **Persisted keys are namespaced** with the `skyfighter.` prefix. Wrap any new `localStorage` access in try/catch, since storage can be unavailable (private windows, blocked site data).
- **Time-based updates** use the `dt` passed into `update(dt)`; do not tie movement to frame count.
- **Respect reduced motion.** Screen shake, flashes, and similar effects should check the `reducedMotion` setting.
- **Mobile first.** Controls must work with touch: `touch-action: none` is set on the canvas and controls, and the layout scales via `resize()`.

## Working in this repo

- Make changes directly in `index.html` unless a new file is clearly warranted.
- Verify gameplay changes by loading the page in a browser and checking the affected behavior (start, shoot, bomb, pause, game over). There are no automated tests to run.
- Keep the git history readable: one logical change per commit with a clear message.
- Develop on the branch specified for the session; do not push to other branches without permission.

# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. It is a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS, and JavaScript in one file (~59 KB).
- `README.md` — a minimal title-only README.

There is no build step, no bundler, no package manager, no framework, and no test suite. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

There are no install, build, lint, or test commands defined in this repo. Verify changes by loading the page and playing it.

## File layout of `index.html`

1. `<head>` — viewport meta (no user scaling), theme color, and an inline SVG favicon.
2. `<style>` (starts ~line 10) — dark color scheme, HUD pills, overlay card, touch controls, and keyframe animations.
3. Markup — canvas `#gameCanvas`, HUD (`#score`, `#best`, `#hearts`, `#bombs`, `#weaponStat`, `#multStat`), boss bar (`#bossBarWrap`), overlay (`#overlay`, `#startBtn`, `#diffRow`), touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and an ARIA live region (`#srLive`).
4. `<script>` (starts ~line 422) — one IIFE containing all game logic.

Inside the script, the major sections are:

- **Persistence:** `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
- **Config tables:** `DIFFICULTIES` (easy/normal/hard), `THEMES` (six stage skies), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs), `KILLS_PER_STAGE` (18).
- **Adaptive quality:** `trackPerf` lowers or raises a `quality` level (0–2) from a rolling frame-time average.
- **Audio:** Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`), created lazily on first user gesture.
- **Input:** keyboard listeners, a virtual joystick for touch, fire and bomb buttons, and mouse/touch on the canvas.
- **Game logic:** `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `useBomb`, `fireWeapon`, `update(dt)`, and the draw functions (`drawPlane`, `drawBossShip`, and others).

## Controls (for reference when testing)

- Move: arrow keys / WASD, or the mouse on the canvas, or the touch joystick.
- Fire: hold Space, or the fire button on touch devices.
- Bomb: `X` or Shift, or the bomb button.
- Pause: `P` or Escape.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a split. Do not introduce external dependencies or CDN links without asking.
- Keep new code inside the existing IIFE. Do not add globals.
- Tuning values live in the config tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer changing those over hard-coding numbers in logic.
- Preserve the `localStorage` key names. Changing them would silently reset players' saved best score, mute, difficulty, and motion settings.
- Keep the layout working at phone width and in landscape. The game uses `touch-action: none` and `overflow: hidden` on purpose; do not add page scrolling.
- Respect `prefers-reduced-motion`. The existing `reducedMotion` flag gates screen shake and similar effects; new motion effects should honor it too.
- Keep accessibility hooks intact: announcements go through `announce()` into `#srLive`.

## Verifying changes

Since there are no automated tests:

1. Check that the inline script still parses. For example, extract the `<script>` block to a temp file and run `node --check` on it.
2. Load the page in a browser and confirm there are no console errors.
3. Play through at least one stage, a boss fight, a bomb, a pause/resume, and a game over. Check that the best score persists across reloads.
4. Check the layout at a narrow phone-sized viewport and in landscape.

## Git

- Default development branch for this work: `claude/gifted-tesla-zjdlnj`.
- Commit messages in this repo are short imperative summaries, with a bulleted body for larger changes.

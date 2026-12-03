# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up with weapon power-ups, smart bombs, stage bosses, and touch/keyboard/mouse controls.

## Repository layout

| Path        | Purpose                                                              |
|-------------|----------------------------------------------------------------------|
| `index.html`| The entire game: inline CSS, markup, and JavaScript (no external assets). |
| `README.md` | Minimal project title.                                               |

There is no build step, package manager, bundler, or test suite. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, e.g.:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Code structure of `index.html`

- **`<head>`**: meta tags (viewport, theme color), an inline SVG favicon, and a `<style>` block. Colors and layout are defined inline; keep them there.
- **`<body>`**: a `#container` holding the `<canvas id="gameCanvas">`, the HUD (`#hud`), boss bar (`#bossBarWrap`), top buttons (`#topBar`: mute, reduced-motion, pause), touch controls (`#touchControls`), and the start/game-over `#overlay`.
- **`<script>`**: one IIFE (`(function () { ... })()`) containing all game logic. Key sections, roughly in order:
  - Storage keys (`skyfighter.*` in `localStorage`): best score, mute, difficulty, reduced motion.
  - Audio: a lazily created `AudioContext` via `ensureAudio()`, with `beep()` and `noiseBurst()` helpers.
  - Config tables: `DIFFICULTIES` (easy/normal/hard), `THEMES` (stage backgrounds, cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses), `KILLS_PER_STAGE`.
  - Input: keyboard (`keys`), touch joystick and fire/bomb buttons, and mouse on the canvas.
  - Game state: `resetGame()`, `update(dt)`, spawn functions (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapon firing (`fireWeapon`, plus boss patterns such as `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`), `applyPowerUp`, and `useBomb`.
  - Rendering: `drawPlane`, `drawBossShip`, and the draw helpers that paint onto the canvas.

When changing game balance, edit the config tables near the top of the script rather than hard-coding numbers in logic.

## Conventions

- **Keep it a single file.** Styles, markup, and script stay in `index.html` unless the user asks for a split.
- **Vanilla JS only.** No frameworks or external CDNs. Use `const`/`let`, arrow functions, and the existing IIFE scope; do not leak globals.
- **Match the existing style:** 2-space indentation, single quotes in JS, semicolons, and short helper functions.
- **Accessibility and motion:** respect the reduced-motion toggle (`reducedMotion`) for screen shake, flashes, and pulses. Announce important state changes through the `#srLive` live region (`announce()`).
- **Responsive and touch:** the canvas scales to the viewport via `resize()` against a `480x720` base. Keep touch controls working; the page uses `touch-action: none`, so test layout at phone width.
- **Persistence:** wrap new `localStorage` use under a `skyfighter.`-prefixed key constant, as the existing keys do.

## Verifying changes

Since there are no automated tests:

1. Open `index.html` in a browser (or use the pre-installed Playwright Chromium) and confirm the game loads with no console errors.
2. Exercise the path you changed: start a game, fire, drop a bomb, reach a boss, switch difficulty, toggle mute and reduced motion, pause and resume.
3. Check the layout at a phone-sized viewport as well as desktop.

State in your final report which of these you ran and which you could not.

## Git workflow

- Develop on the branch assigned for this session; do not push to other branches without permission.
- Commit only when asked, and do not open a pull request unless the user explicitly requests one.
- Do not commit secrets or local environment files.

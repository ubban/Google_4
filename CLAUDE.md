# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on an HTML canvas.

- `index.html` — the entire game: markup, CSS, and JavaScript in one file (~1,670 lines).
- `README.md` — minimal placeholder (title only).
- No `package.json`, build step, bundler, test suite, or linter exists.

## Running the game

There is nothing to install or compile. Open the file directly:

```bash
xdg-open index.html        # Linux desktop
# or serve it statically, e.g.
python3 -m http.server 8000  # then visit http://localhost:8000
```

Use a static server when testing anything that depends on `localStorage` or touch input behaving like it does over HTTP.

## Code layout inside `index.html`

- **`<style>`** (about lines 10–362): dark color scheme, fullscreen `#container`, centered `#gameCanvas`, HUD and overlay styles, touch controls, and a `.reduced-motion` body class.
- **`<body>` markup** (about lines 363–421): canvas, HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar), overlay with start/pause/game-over content, touch joystick and fire/bomb buttons, a hidden `#srLive` region for screen-reader announcements.
- **`<script>`** (from about line 422): a single IIFE with `'use strict'`. Nothing is exported to `window`; keep it that way unless there is a reason.

Major sections of the script, in order:

| Area | Key identifiers |
|---|---|
| Storage keys | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (`skyfighter.*` in `localStorage`) |
| Adaptive quality | `quality`, `trackPerf()` — drops render quality when frame time is high |
| Tuning data | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES` |
| Audio | `ensureAudio()`, `beep()`, `noiseBurst()`, `sfx` — Web Audio synthesis, no audio files |
| HUD helpers | `renderHearts()`, `renderBombs()`, `flashHit()`, `showComboPop()`, `showStageBanner()`, `screenShake()` |
| Layout/input | `BASE_W = 480`, `BASE_H = 720`, `resize()`, joystick handlers, mouse/touch/keyboard listeners |
| Game state | `resetGame()`, `update(dt)`, `applyPowerUp()`, `useBomb()`, `fireWeapon()`, `loseLife()`, `endGame()`, `togglePause()` |
| Bosses | `BOSS_PATTERNS` (bullet pattern functions such as `fireRadial`, `fireCross`, `fireHomingSeeded`), `updateBoss()`, `killBoss()` |
| Rendering | `drawPlane()`, `drawBossShip()`, `drawClouds()`, `draw()` |
| Main loop | `loop(now)` — `dt` clamped to 50 ms, updates only when `running && !paused` |

## Game mechanics reference

- **Difficulties** (`easy` / `normal` / `hard`) set spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- **Enemies:** `grunt`, `interceptor` (weaving), `tank` (4 HP, appears from stage 2).
- **Bosses:** six in `BOSSES`, cycled by stage.
- **Power-ups:** `life`, `bomb`, and `weapon` (weapon level up to 3). Weapons are `vulcan` and `laser`.
- **Controls:** arrow keys or WASD move (`keys[e.code]`), Space or the on-screen fire button fires (`wantsFire = keys['Space'] || firing`), `X` / Shift triggers a smart bomb, `P` / Escape pauses. Touch uses a joystick, fire, and bomb buttons. Mouse movement over the canvas steers the ship via `canvasPointFromEvent()` (`mouseActive`).
- **Persistence:** best score, mute, difficulty, and reduced-motion preference live in `localStorage`. Any new storage access should be wrapped in `try/catch`, since storage can be blocked (private mode, disabled site data).

## Conventions

- Keep the game in the single `index.html` file unless the user asks for a split. Don't add a build system, framework, or dependencies without being asked.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, section comments with `// ---------- Name ----------`.
- Game tuning values (speeds, HP, spawn rates, scores) are inline object literals near the top of the script. Change them there rather than hard-coding numbers in logic.
- Preserve accessibility hooks: keep the `srLive` announcements for stage changes and similar events, and keep honoring `reducedMotion` for screen shake and flashes.
- Preserve mobile support: `viewport-fit=cover`, `touch-action: none`, safe-area insets, and the touch control elements. Test layout at phone width.
- Keep audio synthesized with the Web Audio API. Don't add audio asset files without a reason.

## Verifying changes

There is no automated test suite. For any gameplay or UI change:

1. Open `index.html` in a browser (or serve it) and check the browser console for errors.
2. Start a run, and check the affected behavior: movement, firing, bombs, power-ups, boss patterns, pause, game over, and restart.
3. Check the HUD and overlays at desktop and phone widths.
4. If a headless browser is useful, Playwright is available; point it at the local file or a static server and take screenshots.

Say explicitly in your summary which of these you verified and which you could not.

## Git and workflow

- Develop on the branch named by the session setup, and push there with `git push -u origin <branch>`. Don't push to other branches without permission.
- Write clear, present-tense commit messages describing the gameplay or code change.
- Don't create pull requests unless the user asks for one.
- Don't commit secrets or local settings files.

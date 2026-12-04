# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (~1,670 lines: inline `<style>`, markup, and one IIFE-wrapped `<script>`). `README.md` is a placeholder and contains no setup instructions.

There is no build system, no package manager, no bundler, no test suite, and no linter configuration. Nothing needs to be installed.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, e.g.:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

Verifying a change means loading the page and playing it. There are no automated tests to run.

## File layout

| File | Purpose |
|------|---------|
| `index.html` | Entire game: CSS (lines 10–359), DOM markup (361–421), game script (422–1667) |
| `README.md` | Placeholder title only |
| `CLAUDE.md` | This file |

Keep the game self-contained in `index.html` unless the user asks for a split. Do not introduce a build step, framework, or npm dependency without explicit approval.

## Code architecture (inside the `<script>` IIFE)

The script is wrapped in `(function () { 'use strict'; ... })()`. Nothing is exposed on `window`; keep it that way.

Key sections, roughly in file order:

- **DOM references** — `const xxxEl = document.getElementById(...)` at the top.
- **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Reads/writes to `localStorage` are not wrapped in try/catch; if you add more, consider guarding them (private mode can throw).
- **Config tables** — `DIFFICULTIES` (spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `THEMES` (per-stage sky/cloud/sun palettes, cycled by stage), `ENEMY_TYPES` (grunt / interceptor / tank with `minStage` gating), `BOSSES` (six bosses, cycled per stage), `BOSS_PATTERNS` (bullet-pattern functions), `KILLS_PER_STAGE = 18`.
- **Adaptive quality** — `trackPerf()` samples frame times and steps `quality` 0–2 to reduce effects when the frame rate drops.
- **Audio** — lazily created `AudioContext` via `ensureAudio()`; sound effects are built from `beep()` and `noiseBurst()`. Mute state is persisted.
- **Layout** — `BASE_W = 480`, `BASE_H = 720` logical resolution; `resize()` scales the canvas to fit.
- **Input** — keyboard (`keys[e.code]`), mouse (steer and click-to-fire on canvas), touch (virtual joystick in `#moveZone`, `#fireBtn`, `#bombBtn`). `firing` is set by fire-button press/hold.
- **Game state** — `resetGame()` initializes module-level state (`player`, enemy/bullet/power-up arrays, score, combo chain, stage, lives, bombs). Mutate this state from the update functions; do not add a second source of truth.
- **Update / draw** — `update(dt)` advances simulation; `draw()` renders; `loop(now)` is the `requestAnimationFrame` driver. Keep simulation logic out of `draw()` and rendering out of `update()`.
- **Power-ups** — dropped by `maybeSpawnPowerUp()` with types `life`, `bomb`, `weapon`; applied in `applyPowerUp()`. The weapon toggles between `vulcan` and `laser` with power levels.
- **Bosses** — `spawnBoss()`, `updateBoss()`, `killBoss()`; health bar in `#bossBarWrap`.
- **Game flow** — `loseLife()`, `endGame()`, `togglePause()`, `useBomb()`.

## Controls (for reference when testing)

- Move: Arrow keys or WASD; mouse steers on canvas; touch drags the left joystick zone.
- Fire: Space (held), or hold mouse button / tap FIRE on touch.
- Bomb: `X` or Shift, or tap BOMB.
- Pause: `P` or `Esc`.

## Conventions

- Vanilla JavaScript with no transpilation. Match the syntax already in the file (arrow functions, `const`/`let`, template literals).
- Keep the existing style: 2-space indent, single quotes in JS, `const` by default, section comments as `// ---------- Name ----------`.
- Prefer editing the existing config tables to adding magic numbers inline.
- Respect `reducedMotion` for any new screen-shake, flash, or animation effect. Existing precedent: `flashHit()` and `flashBomb()` return early, and `screenShake()` damps magnitude and duration.
- Preserve mobile support: any new interactive element needs a touch path as well as a mouse/keyboard path, and must work at phone width with `touch-action: none` on the canvas.
- Accessibility: announce important state changes through `announce(text)` (the `#srLive` region) rather than only visually.

## Making changes

- Make changes in `index.html` and verify by playing in a browser, including at least one mobile-sized viewport if the change touches layout or controls.
- When adding a new enemy, boss, or power-up, update the relevant config table and the spawn/draw/update functions together; do not leave a type that spawns but never renders.
- Keep the game playable in all three difficulties after balance changes.

## Git

- Development branch for this repo: `claude/gifted-tesla-hvw9y4`. Push there with `git push -u origin claude/gifted-tesla-hvw9y4`.
- Do not push to other branches without explicit permission.
- Do not open a pull request unless the user explicitly asks.

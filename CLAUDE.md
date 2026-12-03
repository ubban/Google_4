# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up that runs in the browser on a single canvas.

- `index.html` (~1,670 lines): the entire game. Inline `<style>`, markup, and one inline `<script>` wrapped in an IIFE. There are no external assets, build steps, or dependencies.
- `README.md`: a minimal placeholder.

There is no `package.json`, bundler, test suite, linter, or CI config. Do not invent build or test commands. To verify a change, open `index.html` in a browser (or serve the directory with any static server) and play it.

## Running the game

```
# any static server works, for example:
python3 -m http.server 8000   # then open http://localhost:8000/index.html
```

## Code layout inside `index.html`

- **Constants and config** near the top of the script: `STORAGE_*` keys for localStorage (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`), `DIFFICULTIES` (easy / normal / hard tuning: spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BASE_W` / `BASE_H` (logical canvas size, 480x720).
- **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and the `EXPLODE_SFX` map. Audio is created lazily on the first user gesture.
- **Input**: keyboard (`keys` map keyed by `e.code`), mouse/pointer steering and click-to-fire (`canvasPointFromEvent`), and touch (`joystickStart/Move/End`, fire and bomb buttons).
- **Game state and logic**: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `loseLife`, `endGame`, `togglePause`.
- **Boss patterns**: `BOSS_PATTERNS` and the `fire*` helpers (radial, spread, columns, spiral, cross, homing, double ring) driven by `updateBoss`.
- **Rendering**: `draw`, `drawPlane`, `drawBossShip`, `drawClouds`, `spawnExplosion`, plus HUD helpers (`renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`).
- **Main loop**: `loop(now)` clamps `dt` to 0.05 s, calls `update` and `draw` only when running and not paused, then re-queues itself with `requestAnimationFrame`.

Keep the IIFE wrapper. Helpers are intentionally private to it, and nothing is exported to `window`.

## Conventions

- **Plain JavaScript, no frameworks, no dependencies.** Do not add libraries or a build step unless the user asks for one.
- Keep the single-file structure unless the user asks to split it. If a change grows the file substantially, mention it rather than restructuring on your own.
- Use `const` / `let`, arrow functions for callbacks, and the existing two-space indentation.
- Game tuning lives in the config objects (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`). Prefer changing those values over hard-coding numbers in logic.
- Persist user preferences only through the existing `STORAGE_*` keys. Wrap localStorage access so the game still works when storage is blocked or unavailable.
- Respect `prefers-reduced-motion`: the reduced-motion flag controls screen shake and similar effects. Keep new motion effects behind that flag.
- Support both mouse/keyboard and touch. Any new control should have a working touch path and be reflected in `#controlsHint`.

## Controls (for reference when testing)

- Mouse: move to steer, click to fire.
- Keyboard: Arrows or WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
- Touch: drag left side to fly, tap FIRE, tap BOMB.

## Working in this repo

- Work on the branch the session specifies. Do not push to other branches without permission.
- Commit small, focused changes with clear messages describing the gameplay or code effect.
- Before finishing a gameplay change, play through at least one stage on the affected difficulty in a browser, and check the console for errors.
- Do not commit generated or local files (for example, screenshots or server logs) unless asked.
- Do not create pull requests unless the user explicitly asks for one.

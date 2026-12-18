# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

Sky Fighter, a single-file, Raiden-style vertical shoot-'em-up game for the browser.

- The entire game lives in `index.html`: inline `<style>` (around lines 10–362), markup including `<canvas id="gameCanvas">` (line ~363), and one inline `<script>` (line ~422) wrapped in an IIFE.
- No build step, no package manager, no dependencies, no external assets. Open the file in a browser to run it.
- `README.md` is a placeholder and contains no setup instructions.

## Repository layout

```
index.html   # The whole game (HTML + CSS + JS)
README.md    # Placeholder
CLAUDE.md    # This file
```

## Running and testing

- Run: open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There is no test suite, linter, or CI configured. Verify changes by playing the game in a browser, including on a narrow (phone-width) viewport, since the layout and touch joystick are part of the game.
- For automated checks, Playwright is available in the remote environment; drive the page with `file://` or a local static server and inspect the canvas and overlay state.

## Code structure inside the script

All game code is inside a single IIFE. Key areas, roughly in file order:

- **Config constants**: `DIFFICULTIES` (easy/normal/hard spawn rates, enemy speed, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes; one per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (name and colors per stage; boss patterns are in `BOSS_PATTERNS`).
- **Persistence**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read and write is a plain call today; wrap new storage access in try/catch, since storage can be unavailable (private windows, blocked site data).
- **Audio**: Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`, `panFor`). Audio is created lazily on the first user gesture; keep it that way to satisfy browser autoplay rules.
- **Input**: keyboard (`keys` map, `window` keydown/keyup), a touch/pointer joystick (`joystickStart/Move/End`), and canvas pointer mapping (`canvasPointFromEvent`). Key bindings: Arrows or WASD to move, `Space` fire, `KeyX` or `Shift` bomb, `KeyP` or `Escape` pause. Mouse steers and click fires. Mobile uses a drag-left joystick plus FIRE and BOMB buttons.
- **Game state and flow**: `resetGame`, `update(dt)` (per-frame simulation), `draw()` (rendering), `loop(now)` (frame `dt` clamped to a maximum of 0.05 s), `endGame`, `togglePause`, `loseLife`, `killBoss`.
- **Entities and weapons**: enemy spawning (`spawnEnemy`, `spawnBoss`), power-ups (`maybeSpawnPowerUp`, `applyPowerUp`), weapons (`fireWeapon`, `weaponLabel`), bombs (`useBomb`), boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
- **Rendering helpers**: `drawPlane`, `drawBossShip`, `drawClouds`, `screenShake`, HUD (`renderHearts`, `renderBombs`), overlays (`showStageBanner`, `showComboPop`, `flashHit`, `flashBomb`).
- **Scaling**: the canvas uses a fixed logical size `BASE_W = 480`, `BASE_H = 720`, scaled to fit the viewport by `resize()`.

## Conventions

- Keep the game in one file unless the user asks for a split. Do not introduce a build tool, framework, or npm dependency without asking.
- Match the existing style: 2-space indentation, `const` by default, camelCase for functions, UPPER_SNAKE for config constants, and `STORAGE_*` names for `localStorage` keys.
- Tune gameplay through the config constants (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in update/draw logic.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or other motion effects.
- Keep the layout usable at phone width: no horizontal page scroll, and touch controls must keep working.
- Keep time-based logic in terms of `dt` (seconds) so behavior is frame-rate independent.

## Git workflow

- Develop on branch `claude/gifted-tesla-dgsnqp`. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages: short imperative summary, followed by an explanation if needed.

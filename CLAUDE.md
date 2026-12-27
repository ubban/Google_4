# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up that runs in the browser.

The whole game is a single self-contained file, `index.html`, with inline `<style>` and an inline `<script>`. There are no external dependencies, no build step, no package manager, and no test suite. `README.md` is a placeholder.

## Repository layout

- `index.html` — the entire game (~1,670 lines):
  - `<head>`: meta tags, an inline SVG favicon, and the CSS (HUD, overlays, touch controls, vignette/flash effects, keyframes).
  - `<body>`: the canvas (`#gameCanvas`), HUD elements, the start/pause/game-over overlay, touch controls, and the boss health bar.
  - `<script>`: one IIFE containing all game logic.
- `README.md` — placeholder.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static file server. Nothing needs to be installed or compiled.

There is no lint, build, or test command. If you add tooling, document the commands here.

## Architecture of the game script

All code lives inside a single `(function () { ... })()` IIFE. Key sections, in file order:

1. **DOM references and constants** — `getElementById` lookups, `STORAGE_*` localStorage keys (`skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`).
2. **Tuning tables**
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed, shoot chance, starting `lives`, starting `bombs`, and `bossHpMul`.
   - `KILLS_PER_STAGE = 18`.
   - `THEMES` — six stage backgrounds that cycle as stages advance.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), and `tank` (4 HP, unlocks at stage 2).
   - `BOSSES` — six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN), each with its own colours and `hpMul`.
3. **Audio** — a lazily created `AudioContext` (`ensureAudio`) with `beep`, `noiseBurst`, and a named `sfx` map. Audio is muted through the mute button and the saved preference.
4. **Display and feedback** — `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, and `announce` (screen-reader live region).
5. **Scaling** — `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the canvas to fit the window (capped at 1.6×).
6. **Input** — keyboard (`keys[e.code]`), mouse steering and click-to-fire, a touch joystick (`moveZone`), and FIRE/BOMB buttons.
7. **Game state and loop** — `update(dt)`, `draw()`, and `loop(now)` (requestAnimationFrame). `trackPerf` samples frame time.
8. **Entities** — player, bullets (`vulcan` or `laser`), enemies, bosses (`spawnBoss`, `updateBoss`, `drawBossShip`), pickups, and explosions.
9. **Flow** — `togglePause`, `endGame`, and difficulty selection.

## Controls (keep in sync with `#controlsHint` in the HTML)

- Mouse: move to steer, click to fire.
- Arrows / WASD: move. Space: fire.
- X or Shift: smart bomb.
- P or Esc: pause.
- Touch: drag left side to fly, tap FIRE, tap BOMB.

## Game rules worth knowing

- Weapon pickups upgrade the current weapon up to level 3; a further pickup toggles between `vulcan` and `laser` and resets the level to 1.
- Extra lives and bombs come from pickups, capped at the maximum.
- Best score persists in `localStorage`.
- Reduced motion defaults to the OS `prefers-reduced-motion` setting until the user toggles it.

## Conventions

- Keep the game in one file unless the user asks for a restructure. Changes should go in the appropriate section of the existing IIFE.
- Use the existing tuning tables for balance changes rather than hard-coding numbers in the update loop.
- Any new user-facing control must be added to both the input handlers and `#controlsHint`.
- New persistent settings should use a `skyfighter.*` localStorage key and follow the pattern of the existing `STORAGE_*` constants.
- Preserve accessibility hooks: the `srLive` live region via `announce()`, `prefers-reduced-motion` handling, and the touch controls.
- Do not add external CDNs, fonts, or scripts without asking; the game is designed to work offline from a single file.

## Verifying changes

Because there is no test harness, verify gameplay changes by loading `index.html` in a browser and playing through at least one stage, a boss fight, a pause/resume, and a game over. Check the browser console for errors. For touch changes, test with device emulation.

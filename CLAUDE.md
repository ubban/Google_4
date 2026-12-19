# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser. The whole game is a single self-contained file, `index.html` (inline CSS, inline JavaScript, HTML5 `<canvas>`). There is no build step, no package manager, no bundler, and no external dependencies.

Repository layout:

- `index.html` — the entire game (markup, styles, and game logic).
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

## Running the game

No build is needed. Open `index.html` directly in a browser, or serve the directory with any static file server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

## Architecture of `index.html`

The file is organized into three blocks:

1. **`<style>`** — dark-theme styling (`color-scheme: dark`), a centered full-viewport `#container`, the `#gameCanvas` element, the pill-style HUD (`#hud`, hearts for lives, bomb counters), the glassmorphic overlay card for title/pause/game-over screens, and the combo/stage-banner/hit-flash effects.
2. **Markup** — the canvas, HUD elements, overlay screens, difficulty buttons (`.diffBtn`, `data-diff`), and on-screen mobile controls (joystick and fire/bomb buttons).
3. **`<script>`** — a single IIFE-style script with all game state and logic. Key sections, in rough order:
   - Storage keys (`STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`) and persisted settings loading.
   - `DIFFICULTIES` table — per-difficulty tuning (spawn rates, enemy speed, enemy fire chance, starting lives and bombs, boss HP multiplier).
   - Audio — Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`) with stereo panning via `panFor`. Audio is created lazily on the first user gesture.
   - Input — `keys` state map fed by `keydown`/`keyup`, plus joystick and pointer/touch handling (`joystickStart`/`joystickMove`/`joystickEnd`, `canvasPointFromEvent`).
   - Game state and lifecycle — `resetGame`, `update(dt)`, `loseLife`, `endGame`, `togglePause`, `killBoss`.
   - Entities and spawning — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `spawnExplosion`.
   - Weapons and bombs — `fireWeapon` (Vulcan/Laser, 3 power levels), `useBomb` (clears the screen, damages bosses).
   - Boss patterns — `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`, driven by `updateBoss`.
   - Scoring — `addScore` and the kill-chain multiplier (`breakChain`).
   - Rendering — `draw()`, `drawPlane`, `drawBossShip`, `drawClouds` (parallax layers), `resize()`.
   - Main loop — `loop(now)` via `requestAnimationFrame`, with `trackPerf(dt)` for timing.

### Game rules worth knowing

- **Controls:** move with arrow keys or `WASD`; fire with `Space`; bomb with `KeyX` or either `Shift` key; pause with `KeyP` or `Escape`. Touch devices use the on-screen joystick and buttons.
- **Difficulties** (`easy`, `normal`, `hard`) are defined in `DIFFICULTIES`. Lives and bombs per difficulty: easy 4/3, normal 3/2, hard 3/2.
- **Stages:** play is organized into stage-based waves that end in a multi-pattern boss battle with a health bar.
- **Persistence:** best score, mute state, difficulty, and reduced-motion preference are stored in `localStorage` under the `skyfighter.*` keys. Keep these keys stable — changing them silently resets players' saved data.
- **Accessibility:** a reduced-motion setting exists and should be respected by any new visual effect (screen shake, flashes, pulses).

## Conventions

- **Keep it one file.** The project is intentionally a single self-contained HTML file. Do not split out modules, add a build system, or add npm dependencies unless the user explicitly asks for that change.
- **No external network dependencies** at runtime. Assets are generated in code (canvas drawing, Web Audio synthesis) or inlined as `data:` URIs (the favicon is an inline SVG).
- **Match the existing style:** 2-space indentation, `const`/`let`, arrow callbacks for event handlers, small named functions for each game concern, and plain DOM APIs (no frameworks).
- **Time-based updates:** game logic is driven by the `dt` passed to `update(dt)`. Keep new movement and timers frame-rate independent.
- **Mobile-first input:** any new control must work with both keyboard and the touch joystick/buttons. Keep `touch-action: none` on interactive surfaces.
- **Performance:** the loop runs every frame. Avoid allocating large arrays or creating new `AudioContext`/gradient objects per frame; reuse them where practical.

## Testing and verification

There is no automated test suite or linter in the repository. Verify changes by:

1. Opening `index.html` in a browser (or via a local static server) and checking the console for errors.
2. Playing through: title screen → difficulty selection → gameplay → pause/resume → a boss fight → game over → restart.
3. Checking the key paths you touched on a narrow (phone-width) viewport, since the game supports touch controls.
4. For changes to persistence, confirming that the `skyfighter.*` values still round-trip after a reload.

If you add tests in the future, document the command here.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-2e4rzn`). Do not push to `main` without explicit permission.
- Write commit messages in the imperative mood, with a short summary line followed by a body that explains the why when it isn't obvious.
- Do not create pull requests unless the user explicitly asks for one.

## Notes for Claude

- Prefer editing the existing code over introducing new abstractions; the file is large but flat, and that is intentional.
- When you change gameplay numbers, update the `DIFFICULTIES` table or the relevant constant rather than hard-coding a new value inline.
- When a change affects controls, the HUD, or the difficulty/persistence behavior, update this file so it stays accurate.

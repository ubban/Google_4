# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file:

- `index.html` — inline CSS, markup, and one `<script>` block. Canvas 2D rendering, Web Audio sound effects, no build step, no dependencies.
- `README.md` — minimal project readme.

There is no package manager, bundler, test suite, or linter configured. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Architecture of `index.html`

Everything lives in one IIFE-style `<script>` block. Key pieces, in source order:

- **Persistence keys** (`STORAGE_*`): `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. All `localStorage` access should stay wrapped so the game still works when storage is unavailable.
- **Adaptive performance** (`trackPerf`): a `quality` level (0 full, 1 medium, 2 low) is stepped based on the average frame time over 45 frames.
- **Audio** (`ensureAudio`, `beep`, `noiseBurst`): synthesized with the Web Audio API. Audio is initialized lazily on the first user gesture.
- **Difficulty** (`DIFFICULTIES`): `easy`, `normal`, `hard`. Each sets spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages** (`KILLS_PER_STAGE = 18`, `THEMES`, `BOSSES`): each stage ends in a boss fight. `THEMES` supplies the sky gradients and cloud/sun colors per stage.
- **Input** (`keys`, joystick, touch buttons, pointer): keyboard uses `keydown`/`keyup` on `e.code`. Touch uses a virtual joystick plus fire and bomb buttons.
- **Game loop**: `update(dt)` advances state, `draw()` renders, and `loop(now)` drives them via `requestAnimationFrame`.
- **Weapons and bosses**: `fireWeapon`, `applyPowerUp`, and the `fire*` pattern helpers (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`, etc.). Boss attack patterns are listed in `BOSS_PATTERNS`.

### Controls

- Move: arrow keys or WASD, or the on-screen joystick on touch devices. Mouse steers by dragging the canvas.
- Fire: hold `Space`, hold the mouse button on the fire button, hold the touch FIRE button, or click the canvas (`firing` flag; the loop reads `keys['Space'] || firing`).
- Bomb: `X` or Shift, or the touch BOMB button.
- Pause: `P` or `Escape`.

## Conventions

- Keep the game as a single file unless the user explicitly asks for a split. New code goes into the existing `<script>` block, near related functions.
- Use the existing naming style: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for constants and config tables.
- Preserve accessibility hooks when editing UI: the `srLive` live region is used by `announce()`, and the reduced-motion setting should gate screen shake and other heavy motion.
- Preserve mobile behavior: the layout uses `viewport-fit=cover`, safe-area insets, and `touch-action: none`. Test touch changes at phone width.
- Keep frame-rate independence: game logic takes `dt`, so new timers and movement should use it.
- Do not introduce external network requests, CDN scripts, or third-party assets without asking.

## Verification

There are no automated tests. For changes to gameplay or rendering:

1. Open the page in a browser (or use a headless Chromium with Playwright) and confirm there are no console errors.
2. Play through at least one stage to a boss on `normal`, and check the affected behavior directly.
3. Check the mobile layout at a phone-sized viewport if the HUD, overlay, or touch controls changed.
4. Confirm `localStorage` values still round-trip (best score, mute, difficulty, reduced motion).

## Git

- Develop on the branch assigned for this work (currently `claude/gifted-tesla-uuvjfk`). Do not push to `main` without explicit permission.
- Write commit messages in the imperative mood with a short summary line, followed by a body explaining the change where useful.
- Do not open pull requests unless the user asks for one.

# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, self-contained browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up with weapon switching, smart bombs, stage bosses, and difficulty settings.

The entire game lives in a single file, `index.html`, which contains inline `<style>` and `<script>` blocks. There is no framework, bundler, package manager, or external dependency.

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: markup, CSS, canvas rendering, game loop, audio, input, and HUD |
| `README.md` | Project title only |

## Running the game

No build step is needed. Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/index.html`.

## Architecture notes

The game script is one IIFE (`(function () { ... })()`) inside `index.html`. Its main parts, roughly in file order:

- **Config constants:** `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, and `BOSSES`. Balance changes usually belong here.
- **Persistence:** `localStorage` keys prefixed `skyfighter.` store the best score, mute state, difficulty, and reduced-motion preference. Every access should stay wrapped so the game still works if storage is unavailable.
- **Audio:** Web Audio helpers (`beep`, `noiseBurst`, `ensureAudio`). Audio is created lazily on the first user gesture, which browsers require.
- **Input:** keyboard (`keydown` / `keyup`), mouse on the canvas, and touch controls (a virtual joystick in `moveZone`, plus fire and bomb buttons).
- **Layout:** the canvas uses a fixed logical size (`BASE_W` × `BASE_H`, 480 × 720) and is scaled by `resize()` to fit the viewport.
- **Simulation:** `update(dt)` advances the game each frame and is driven by `requestAnimationFrame`. Weapon firing is in `fireWeapon`, bombs in `useBomb`, power-ups in `applyPowerUp`, and boss attack patterns in `fireRadial`, `fireAimedSpread`, `fireColumns`, and `fireSpiralBurst`.
- **Rendering:** `drawPlane` and `drawBossShip` draw ships on the canvas. Effects include screen shake, flashes, combo pops, and stage banners. The reduced-motion setting should suppress or soften these.
- **HUD:** hearts, bombs, score, and weapon label are updated through DOM helpers such as `renderHearts` and `renderBombs`.

## Conventions

- **Keep it a single file** unless the user asks for a split. Do not add a build system, package manager, or CDN dependencies without asking.
- **Preserve the existing style:** 2-space indentation, single quotes in JavaScript, `const`/`let` only, and arrow functions for callbacks.
- **Respect the reduced-motion and mute settings** when adding new visual or audio effects.
- **Support both desktop and touch input** for any new control. The game uses `touch-action: none` and fixed-position controls, so test on a narrow viewport.
- **Keep the layout phone-friendly:** the HUD uses `env(safe-area-inset-*)`, and the page should not scroll.

## Testing and verification

There is no automated test suite, linter, or CI configuration in this repository. Verify changes by:

1. Loading `index.html` in a browser and confirming there are no console errors.
2. Playing through at least one stage, including a boss, after gameplay changes.
3. Checking keyboard, mouse, and touch controls when input code changes.
4. Checking the HUD and layout at desktop and phone-sized viewports when CSS or markup changes.

For a quick headless check, Playwright with the pre-installed Chromium can load the page and capture console errors.

## Git workflow

- Develop on the branch designated for the session (currently `claude/gifted-tesla-ryhtl1`).
- Do not open a pull request unless the user explicitly asks for one.
- Keep commits focused, and describe the gameplay or code change in the message.

# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one self-contained file, `index.html` (inline `<style>` and `<script>`, no build step, no external assets).

Files:

- `index.html` — the whole game (HTML, CSS, JS, canvas rendering, Web Audio sound effects).
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

## Running it

No build, install, or test tooling exists. Open `index.html` directly in a browser, or serve the folder with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Code layout inside `index.html`

The script is one `(function () { ... })();` wrapper (~lines 422–1667), so declarations are private to the game and nothing is exposed on `window`. Useful landmarks (approximate line numbers):

- **Persistence keys** (`STORAGE_*`, ~line 463): best score, mute, difficulty, reduced motion. Stored in `localStorage` under the `skyfighter.*` prefix. All storage access should be guarded, since it can throw in private windows or with blocked site data.
- **Difficulty table** (`DIFFICULTIES`, ~line 485): `easy`, `normal`, `hard`. Controls spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- **Stages and content** (`KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, ~lines 491–528): stage progression is driven by kills per stage; each boss has its own attack patterns (`BOSS_PATTERNS`, ~line 1372).
- **Audio** (`ensureAudio`, `beep`, `noiseBurst`, ~lines 545–640): all sound is synthesized with the Web Audio API; there are no audio files.
- **Input** (~lines 766–840): keyboard, mouse, and touch. A virtual joystick and fire button are used on touch devices.
- **Game state** (`resetGame`, ~line 875): reset all per-run state here when adding new state.
- **Simulation** (`update(dt)`, ~line 1148): fixed per-frame logic — movement, firing, spawning, collisions, scoring. Power-ups are applied in `applyPowerUp`.
- **Rendering** (`draw()`, ~line 1520; `drawPlane`, `drawBossShip`, `drawClouds`): all drawing is to a single `<canvas id="gameCanvas">`.
- **Main loop** (`loop(now)`, ~line 1640): `requestAnimationFrame` driver.

## Controls (for reference when testing)

- Move: arrow keys or `WASD`; touch joystick on mobile.
- Fire: `Space` (hold), or the on-screen fire button / mouse button.
- Smart bomb: `X` or `Shift`.
- Pause: `P` or `Escape`.

## Conventions

- **Keep it a single file.** Do not introduce a bundler, package.json, or external CDN dependencies unless the user asks for them.
- **Match the existing style:** 2-space indentation, single quotes in JS, `const` by default, and small named helper functions.
- **Canvas coordinates** are based on `BASE_W = 480` × `BASE_H = 720` (~line 753) and scaled by `resize()`. Keep gameplay coordinates in base units, not CSS pixels.
- **Frame-rate independence:** `update(dt)` takes a delta time. Scale movement and timers by `dt` rather than assuming 60 fps.
- **Mobile first:** the viewport disables user scaling and touch is the primary input on small screens. Any new UI must work with touch and respect `safe-area-inset` values.
- **Accessibility:** respect the reduced-motion setting (`STORAGE_REDUCED`, `updateMotionBtn`) for screen shake, flashes, and similar effects. Use `announce()` for screen-reader messages.
- **Audio** must respect the mute setting and must only start after a user gesture (`ensureAudio` is called from input handlers).

## Verifying changes

There is no automated test suite. Before reporting a change as working:

1. Load `index.html` in a browser (or the Playwright setup in the environment) and check the browser console for errors.
2. Exercise the changed path: start a game, play through the affected mechanic, and confirm pause, game over, and restart still work.
3. Check at least one narrow (phone-sized) viewport, since the layout and touch controls are responsive.

If you cannot run the game, say so explicitly and limit your claims to what you verified by reading the code.

## Git

- Develop on the branch the session specifies. Do not push to other branches without permission.
- Do not open a pull request unless explicitly asked.

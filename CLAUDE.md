# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in a single file, `index.html` (about 1,670 lines), with inline CSS in `<style>` and inline JavaScript in `<script>`.

`README.md` is only a title stub. Treat `index.html` as the source of truth.

## Repository layout

```
.
├── index.html   # Entire game: markup, CSS, and JS (canvas renderer + game loop)
├── README.md    # Title only
└── CLAUDE.md    # This file
```

There is no `package.json`, build step, bundler, linter, or test suite. Do not introduce one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example `python3 -m http.server` from the repo root. No install step is required.

## Architecture of `index.html`

Everything in the script sits inside one IIFE with `'use strict'`. Keep new code inside that scope and avoid leaking globals.

Major sections, in file order:

- **DOM references**: `const` lookups by element id (`gameCanvas`, `overlay`, `hud` items, touch controls, boss bar). Element ids are load-bearing; renaming one means updating its lookup too.
- **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Persisted through `localStorage`. Changing a key silently resets that player setting, so do not rename them casually.
- **Accessibility helpers**: `announce()` writes to the `srLive` live region. Use it for important state changes (stage cleared, boss appears, game over) so screen-reader users get them.
- **Adaptive quality**: `trackPerf()` averages the last 45 frame times and steps `quality` between 0 and 2 to shed load on slow devices.
- **Tuning tables**: `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `THEMES` (per-stage sky palettes; one per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, cycled by stage), `BOSS_PATTERNS` (per-boss bullet patterns), and `KILLS_PER_STAGE` (18).
- **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx`). No audio files. Audio is created lazily on first user gesture, which browsers require.
- **HUD**: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`.
- **Input**: keyboard (`keys` map keyed by `event.code`), touch joystick plus fire and bomb buttons, and pointer input on the canvas. Keys: arrows or WASD move, Space fires, X or Shift drops a bomb, P or Escape pauses.
- **Game state and logic**: `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `update(dt)`, `applyPowerUp`, the boss fire helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`. Everything is drawn to a 2D canvas each frame.
- **Main loop**: `loop(now)` clamps `dt` to 50 ms, runs `trackPerf`, then `update` and `draw` only while `running && !paused`.

### Conventions

- **Time-based motion**: movement and timers use `dt` (seconds). Do not tie speeds to frame count.
- **Entities** (bullets, enemies, explosions, power-ups) are plain objects in arrays that get filtered each frame. Collisions use `rectsOverlap`.
- **Reduced motion**: respect `reducedMotion` for screen shake, flashes, and similar effects. It defaults to the OS `prefers-reduced-motion` setting until the player overrides it.
- **Mute**: all sound goes through the `sfx` helpers, which check `muted`. Do not call `AudioContext` directly.
- **Game-over flow**: update `bestScore` and persist it only when a run beats the stored value, then show the overlay with the final score, best, and stage.
- **Touch and desktop**: keep both input paths working. Touch controls appear only when `isTouchDevice` is true.
- **Mobile layout**: `touch-action: none` and `user-select: none` are set on the page on purpose. Do not remove them. The layout must stay usable at phone widths and respect `safe-area-inset`.

## Making changes

- Keep the single-file structure unless the user asks for a split. Do not add frameworks, bundlers, or CDN dependencies.
- Preserve the current code style: two-space indentation, single quotes in JS, `const` by default, and small named functions.
- When tuning balance, change the tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) rather than hard-coding numbers in logic.
- Keep the HUD readable on small screens. The HUD wraps with `flex-wrap`; test narrow widths after layout edits.
- Do not add `localStorage` keys without a `skyfighter.`-prefixed constant next to the existing ones.

## Verifying changes

There are no automated tests. Verify by:

1. Opening `index.html` in a browser (a headless browser is fine) and checking the browser console for errors.
2. Playing through the affected path: start, move, fire, switch weapons (power-up), use a bomb, pause and resume, lose a life, reach a stage clear and boss, and reach game over.
3. For layout or CSS changes, checking both a desktop viewport and a phone-sized viewport.
4. For audio changes, confirming sound plays after the first click or key press and that mute silences it.

Report what you actually ran. If you could only verify by reading the code, say so.

## Git and delivery

- Default branch work goes to the branch the session names. Do not push to other branches without permission.
- Commit messages should be short, imperative, and describe the gameplay or code change.
- Do not create a pull request unless the user asks for one.

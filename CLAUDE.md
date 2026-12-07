# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser. The whole game is one self-contained file, `index.html`, with inline CSS, an inline `<script>`, and an HTML5 `<canvas>`. There are no dependencies, no bundler, and no build step.

`README.md` is a stub and does not describe the game. Treat `index.html` as the source of truth.

## Repository layout

```
index.html   # The entire game: markup (#container, #hud, #touchControls, #overlay), CSS, and JS
README.md    # Stub
```

There is no `package.json`, test suite, linter, or CI configuration. Do not add tooling unless the user asks for it.

## Running and verifying

- **Run:** open `index.html` directly in a browser. No server is required.
- **Verify:** there are no automated tests. Check changes by playing the game in a browser, on desktop and in a mobile-sized viewport. If you have a headless browser available, you can use it for smoke tests, but do not add test infrastructure to the repo without a request.
- **Syntax check (optional):** the script is one IIFE, so `node --check` will not parse the HTML directly. Extract the `<script>` block to a temp file first if you need a syntax check.

## Architecture of the inline script

The script is wrapped in `(function () { ... })();`, so nothing is exposed on `window`. Keep new code inside that wrapper.

Major sections, in file order (search for the comment headers and function names):

- **Storage keys:** `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`. These use the `skyfighter.*` prefix in `localStorage`.
- **Adaptive performance:** `trackPerf` moves a `quality` level (0 full, 1 medium, 2 low) based on a 45-frame moving average.
- **Config tables:** `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, and `BOSSES`. Balance changes usually belong here, not in the update logic.
- **Audio:** `ensureAudio`, `beep`, `noiseBurst`, and `EXPLODE_SFX`. Audio is created lazily on the first user gesture, which browsers require.
- **HUD and feedback:** `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, and `announce` (which writes to the `#srLive` live region).
- **Input:** keyboard handlers on `window`, touch joystick and buttons, and mouse handlers on the canvas. See the controls table below.
- **Layout:** `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the logical canvas to fit the viewport.
- **Game state:** `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `addScore`, `breakChain` (the kill-chain multiplier), `useBomb`, and `fireWeapon`.
- **Boss patterns:** `BOSS_PATTERNS` and the `fire*` helpers. `updateBoss`, `killBoss`.
- **Lifecycle:** `loseLife`, `endGame`, `togglePause`.
- **Rendering:** `drawPlane`, `drawBossShip`, `drawClouds`, `draw`.
- **Main loop:** `update(dt)`, `draw()`, and `loop(now)` at the bottom, driven by `requestAnimationFrame`.

Every frame runs `update(dt)` and then `draw()`. Keep rendering free of game-state mutations.

## Controls

| Input | Action |
| --- | --- |
| Mouse move | Steer |
| Mouse press and hold (canvas) | Fire while held |
| Arrow keys / WASD | Move |
| Space | Fire |
| X or Shift | Smart bomb |
| P or Esc | Pause |
| Touch drag on the left (`#moveZone`) | Virtual joystick |
| FIRE / BOMB buttons | Touch fire and bomb |

The on-screen hint in `#controlsHint` must stay in sync with these bindings.

## Persistence

All persistence uses `localStorage` through the `STORAGE_*` constants. Reads are not wrapped in try/catch today, so be cautious about adding new storage calls. If you add one, guard it, because storage can be blocked in private or embedded contexts.

## Conventions

- **Stay vanilla.** Use plain JavaScript, CSS, and DOM APIs. Do not add frameworks, CDN scripts, or build steps unless asked.
- **Keep it a single file** unless the user asks for a split. Keep the existing section comment style (`// ---------- Name ----------`).
- **Mobile is a first-class target.** The page uses `touch-action: none`, safe-area insets, and a responsive HUD. Check any UI change at phone width, and keep touch controls working.
- **Respect reduced motion.** Screen shake, flashes, and pulses go through `reducedMotion` and the `reduced-motion` body class. New visual effects should honor this flag.
- **Accessibility.** Announce important state changes through `announce()`. Keep the `aria-*` attributes and the `sr-only` live region intact.
- **Preserve input defaults.** The keydown handler calls `preventDefault` on Space to stop page scrolling. Do not remove this.
- **Balance lives in config.** Adjust `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `KILLS_PER_STAGE` rather than hardcoding numbers in update logic.

## Git

- Development branch for this work: `claude/gifted-tesla-y7nsdi`. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages in this repo are imperative and descriptive, with a summary line followed by a bullet-point body (see `git log`).

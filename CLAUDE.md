# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html`: markup, CSS, and JavaScript are all inline. There is no build step, no bundler, no package manager, and no test suite.

Files:

- `index.html` — the entire game (~1,700 lines). Everything below refers to this file.
- `README.md` — a stub with only the project title.
- `CLAUDE.md` — this file.

## Running the game

No build is required. Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Layout of `index.html`

- **`<head>`**: meta tags (viewport locked for mobile, dark `theme-color`), an inline SVG favicon, and a single `<style>` block.
- **`<body>` markup**: `#container` holds the `#gameCanvas` plus overlays — `#hud` (score, best, multiplier, weapon, hearts, bombs), `#bossBarWrap`, `#comboPop`, `#stageBanner`, `#topBar` (mute, motion, pause buttons), `#srLive` (screen-reader live region), `#touchControls` (joystick and fire/bomb buttons, shown only on touch devices), and `#overlay` (title, start, and game-over card with difficulty buttons `.diffBtn`).
- **Single `<script>`**: one IIFE (`'use strict'`) containing all game logic. Sections, roughly in order:
  1. DOM references and `STORAGE_*` localStorage keys.
  2. Adaptive performance (`trackPerf`) — drops `quality` (0 full, 1 medium, 2 low) when frame time is high.
  3. Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
  4. Audio — `ensureAudio`, `beep`, `noiseBurst`, and a `sfx` object built on the Web Audio API.
  5. HUD helpers — `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`.
  6. Layout and input — `resize` (fixed `BASE_W = 480`, `BASE_H = 720` logical canvas), joystick handlers, pointer mapping, keyboard and touch listeners.
  7. Game state — `resetGame`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), collisions (`rectsOverlap`), scoring (`addScore`, `breakChain`), bombs (`useBomb`), and weapons (`fireWeapon`).
  8. Power-ups — `applyPowerUp`.
  9. Bosses — `BOSS_PATTERNS` (bullet-pattern functions such as `fireRadial`, `fireAimedSpread`, `fireSpiralBurst`), `updateBoss`, `killBoss`.
  10. Rendering — `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
  11. Main loop — `loop(now)` with `dt` clamped to 50 ms, then the start-button handler and the initial `requestAnimationFrame(loop)`.

## Game rules and tuning (where to change them)

- **Difficulties** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn timing, enemy speed, enemy shot chance, starting lives, starting bombs, and a boss HP multiplier.
- **Enemies** (`ENEMY_TYPES`): `grunt` (stage 1+), `interceptor` (stage 1+, weaves), `tank` (stage 2+, 4 HP).
- **Bosses** (`BOSSES`): six bosses in order — VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN — each with a colour scheme and `hpMul`. Attack patterns live in `BOSS_PATTERNS`.
- **Stages**: advance after `KILLS_PER_STAGE` (18) kills. Each stage picks a background from `THEMES`.
- **Power-ups**: `life` (red), `bomb` (amber), and `weapon` (green). A weapon pickup raises the weapon level up to 3, then toggles between `vulcan` and `laser` and resets the level to 1.
- **Weapons**: `vulcan` fires a spread whose width grows with level; `laser` fires lanes that pierce (2 hits at level 3). Fire delay is 0.15 s for vulcan and 0.10 s for laser.
- **Score multiplier**: `1 + min(9, floor(chain / 5))`, so it rises every 5 kills in a chain, up to 10×. Scoring is in `addScore`; the chain resets in `breakChain`.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Left-side joystick |
| Fire (hold) | Space | Fire button (hold) |
| Bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button |
| Mute | — | Mute button |

Keyboard `keydown` also calls `ensureAudio()`, because browsers require a user gesture before audio can start.

## Persistence

Values are stored in `localStorage` under the `skyfighter.*` prefix:

- `skyfighter.bestScore` — high score (written when a run ends).
- `skyfighter.muted` — `'1'` or `'0'`.
- `skyfighter.difficulty` — `easy`, `normal`, or `hard`.
- `skyfighter.reducedMotion` — `'1'` or `'0'`. If unset, it defaults to the `prefers-reduced-motion` media query. Reduced motion lowers screen shake and similar effects.

Keep these keys stable; changing them silently resets players' saved data.

## Conventions and guidance for edits

- **Keep it one file.** The project is deliberately dependency-free and single-file. Do not add a build step, framework, or external asset without a clear reason and a discussion with the user.
- **Stay inside the IIFE.** Game code lives in the `(function () { 'use strict'; ... })();` block. Do not add top-level globals; expose nothing on `window` unless required.
- **Use the existing config tables** when tuning difficulty, enemies, bosses, or themes instead of hard-coding numbers in logic.
- **Respect the logical resolution.** Game coordinates use the fixed `480 × 720` base size; `resize()` scales the canvas. Position new entities in these coordinates.
- **Honour `reducedMotion` and `quality`.** New visual effects, particles, or screen shake should check these settings and scale down accordingly.
- **Accessibility.** Announce important state changes through `announce()` (the `#srLive` region). Keep ARIA attributes on overlay and buttons intact.
- **Touch parity.** Any new keyboard action needs a touch equivalent on the `#touchControls` layer.
- **Audio after gestures.** Call `ensureAudio()` from user-input handlers before playing sound.

## Testing and verification

There are no automated tests or linters in the repository. Verify changes by:

1. Opening `index.html` in a desktop browser and playing through at least one full stage, including a boss fight.
2. Checking each difficulty, the pause and mute toggles, and the bomb.
3. Checking touch controls in a mobile or touch-emulated viewport (devtools device mode), since `#touchControls` appears only on touch-capable devices.
4. Confirming the best score and settings persist after a page reload.
5. Watching the browser console for errors during play.

For visual or gameplay changes, a headless Playwright run with a screenshot is a useful check.

## Git

- Development branch for this work: `claude/gifted-tesla-7vqvbc`.
- Commit messages should be short and imperative, in the style of the existing history (for example, `Add Sky Fighter: Raiden-style vertical shoot-em-up game`).
- Do not open pull requests unless the user asks for one.

# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html`, with inline `<style>` and `<script>` blocks. There is no build step, no bundler, no package manager, and no external dependencies.

Repository contents:

- `index.html` — the entire game (markup, CSS, and JavaScript, about 1,670 lines).
- `README.md` — minimal project stub.
- `CLAUDE.md` — this file.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```
python3 -m http.server 8000
```

then visit `http://localhost:8000/`.

There is no test suite, linter, or build command in the repo. Verify changes by playing the game in a browser.

## Code layout (`index.html`)

- **Markup** (~lines 360–420): `#container` holds the `<canvas id="gameCanvas">`, the HUD (`#hud`), boss bar (`#bossBarWrap`), top-right icon buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls (`#touchControls`), and the start/pause overlay (`#overlay`).
- **Styles** (~lines 10–360): inline CSS, including the HUD, overlays, touch controls, and a `.reduced-motion` class.
- **Script** (~lines 422 onward): one IIFE (`'use strict'`) containing all game logic. Major sections, in order:
  - Config tables: `DIFFICULTIES`, `THEMES` (stage backgrounds), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `KILLS_PER_STAGE`.
  - Audio: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object. Audio is synthesized with the Web Audio API; no audio files.
  - Input: `keydown`/`keyup` handlers, joystick and touch handling, and mouse steering on the canvas.
  - Game state and loop: `resetGame`, `update(dt)`, `draw()`, and `loop(now)` (requestAnimationFrame).
  - Entities and spawning: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, and the boss attack patterns (`fire*` helpers).
  - Adaptive quality: `trackPerf` lowers the `quality` level when frame time is high.

## Gameplay reference

- **Controls:** mouse moves and clicks to fire; Arrows/WASD move; Space fires; X or Shift drops a smart bomb; P or Esc pauses. Touch uses a left-side joystick plus FIRE and BOMB buttons.
- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn rate, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages:** 18 kills advance a stage (`KILLS_PER_STAGE`). Each stage has a background theme and a boss. There are six bosses (`BOSSES`), in order: VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN.
- **Enemies:** `grunt` (stage 1+), `interceptor` (stage 1+, weaves), `tank` (stage 2+, 4 HP).
- **Power-ups:** `life`, `bomb`, and `weapon`. A weapon power-up raises the level to 3, then switches between VULCAN and LASER.

## Persistence

`localStorage` keys (all prefixed `skyfighter.`):

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Best score |
| `skyfighter.muted` | `'1'` when muted |
| `skyfighter.difficulty` | `easy` / `normal` / `hard` |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; defaults to the `prefers-reduced-motion` media query when unset |

Keep these keys stable. Changing a key name silently resets player data.

## Conventions

- **Keep it one file.** Do not split `index.html` into modules or add a build step unless the user asks for it.
- **No external dependencies or CDN links** unless the user explicitly requests them. The game must work offline from a single file.
- **Keep the IIFE and `'use strict'`.** Game state lives inside the IIFE; do not add new globals.
- **Match the existing style:** 2-space indentation, `const`/`let`, arrow functions for callbacks, and short section comments with `// ---------- Name ----------`.
- **Accessibility:** new visual effects that flash or shake should respect `reducedMotion` (see `updateMotionBtn` and `screenShake`). Announce important state changes through `announce()` so screen readers receive them via `#srLive`.
- **Audio** must stay gated behind `ensureAudio()`, which is called on the first user gesture, because browsers block audio before a gesture.
- **Performance:** `trackPerf` drops quality when frame time runs high (it aims for roughly 40–56 fps). Avoid per-frame allocations in `update`/`draw` where practical, and check `quality` before adding expensive effects.

## Making changes

1. Read the relevant section of `index.html` before editing; line numbers above are approximate.
2. Make the smallest change that does the job.
3. Test in a browser at both desktop and mobile widths, on all three difficulties if gameplay values changed. Check the console for errors.
4. Commit on the working branch with a clear message describing the gameplay or code change.

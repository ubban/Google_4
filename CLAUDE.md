# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser on a `<canvas>`. The whole game is one static file, `index.html`. There is no build step, no package manager, no dependencies, and no test suite.

Files:

- `index.html` (about 1,670 lines): all markup, CSS, and JavaScript.
- `README.md`: a stub with a title and a timestamp. It has no setup or usage instructions yet.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters. Verify changes by playing in a browser: start a run, check the affected behavior, and check both desktop and narrow/touch layouts.
- Keep the game working offline. Do not add CDN scripts or external assets unless the user asks for them.

## Layout of `index.html`

| Region | Approximate lines | Contents |
| --- | --- | --- |
| `<head>` and CSS | 1–360 | Meta tags (viewport locks zoom), styles for HUD, overlays, touch controls, and the `reduced-motion` class |
| Body markup | 361–421 | `#gameCanvas`, HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar), start/pause overlay, mute/motion/pause buttons, touch joystick and fire/bomb buttons, `#srLive` live region |
| Script | 422–end | One IIFE containing all game logic |

Notable sections inside the script (search for these names):

- **Config tables**: `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (6 sky palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (6 designs), `BOSS_PATTERNS` (attack patterns per boss).
- **Persistence**: `STORAGE_*` keys in `localStorage`: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
- **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` table. Audio is created lazily on the first user gesture.
- **Rendering**: `drawPlane`, `drawBossShip`, `draw()`, `drawClouds`. The fixed logical resolution is 480×720 (`BASE_W` × `BASE_H`), scaled by `resize()` up to 1.6×.
- **Simulation**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `update(dt)`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
- **Loop**: `loop(now)` drives updates and drawing with `requestAnimationFrame`. `trackPerf` watches a rolling 45-frame average. If it is slow (under 40 fps), `quality` steps up (0 full → 1 medium → 2 low), and it steps back down when it is comfortably fast (over 56 fps). Particle and glow costs depend on this level.
- **Input**: keyboard `keydown`/`keyup` handlers, mouse-target tracking via `canvasPointFromEvent`, and touch joystick plus fire/bomb buttons.

## Game rules to keep consistent

- **Difficulty** (`easy`, `normal`, `hard`) changes spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages**: each stage ends after 18 kills and spawns a boss. Stage themes and boss designs cycle through their arrays with `% length`.
- **Enemies**: `tank` appears from stage 2 (`minStage`). Other types are available from stage 1.
- **Power-ups**: `life` (restores a heart up to max), `bomb` (adds a bomb up to max), `weapon` (raises weapon level 1→3, then toggles between `vulcan` and `laser`).
- **Scoring**: points are multiplied by a chain/combo multiplier. Chains break via `breakChain()`.
- **Controls**: arrows or A/D move, Space fires, X or either Shift drops a bomb, P or Esc pauses. Touch uses the on-screen joystick and buttons.

## Accessibility and UX

- Reduced motion defaults to the OS `prefers-reduced-motion` setting. Once the player toggles the motion button, that choice is stored in `skyfighter.reducedMotion` and takes precedence.
- Announce important state changes through `announce()`, which writes to the `#srLive` region.
- Preserve the touch experience: keep touch targets large, keep `touch-action: none` on the play surface and controls and the `preventDefault` calls on the touch buttons, and keep the layout usable at phone widths.
- Audio must stay mutable through the mute button and the `skyfighter.muted` setting.

## Conventions

- Edit in place in `index.html` and keep the single-file structure unless the user asks for a split.
- Match the existing style: 2-space indentation, `const`/`let`, short helper functions, and comments only where the logic is not obvious.
- Tune gameplay through the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) rather than hard-coding numbers in the update loop.
- Any new `localStorage` key should use the `skyfighter.` prefix and be wrapped so the game still runs if storage is unavailable.

## Git workflow

- Develop on the branch `claude/gifted-tesla-ip7yez`. Do not push to other branches without permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should describe the change in the imperative mood and end with the attribution lines the session asks for.

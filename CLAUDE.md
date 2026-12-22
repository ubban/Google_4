# CLAUDE.md — Google_4 (Sky Fighter)

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a single-page, Raiden-style vertical shoot-'em-up built with HTML5 Canvas and vanilla JavaScript. It has no build step, no dependencies, and no external assets.

Repository layout:

```
index.html   # the entire game: markup, CSS (<style>), and logic (<script>)
README.md    # minimal project title
CLAUDE.md    # this file
```

To run it, open `index.html` in a browser. There is nothing to install or compile.

## Golden rules

- **Keep it a single file.** Markup, styles, and script all live in `index.html`. Do not add a bundler, package.json, or external CDN scripts/fonts unless the user explicitly asks for it.
- **No external assets.** Sprites are drawn with canvas primitives and sound is synthesized with the WebAudio API (`ensureAudio`, `beep`, `noiseBurst`). Do not introduce image or audio files without asking.
- **Vanilla JS only.** No frameworks. Code lives in one IIFE (`(function () { 'use strict'; ... })();`); keep new helpers inside it so nothing leaks to `window`.
- **Preserve the existing style.** Two-space indentation, single quotes in JS, `const`/`let` (no `var`), and short descriptive function names. Section headers use `// ---------- Name ----------` comments.
- **Don't break mobile.** The layout must keep working on phone widths: the canvas scales via `resize()`, touch controls are shown only on touch devices (`touchControls.classList.add('enabled')`), and `touch-action: none` is set on the page.

## Code map (inside `index.html`)

Roughly in file order:

| Area | Notes |
| --- | --- |
| DOM refs (`const canvas = …`) | All `getElementById` lookups are grabbed once at the top of the IIFE. |
| Storage keys | `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key orphans saved player data. |
| `announce()` | Writes to the `#srLive` ARIA live region. Use it for important state changes (lives, stage, pause). |
| `trackPerf()` | Frame-timing helper. |
| `DIFFICULTIES` | Per-difficulty tuning: spawn timing, enemy speed, enemy fire chance, starting lives, starting bombs, boss HP multiplier. |
| `KILLS_PER_STAGE` | Kills needed to trigger a stage boss (currently 18). |
| `THEMES` | Sky gradient/cloud/sun palettes, cycled per stage. |
| `ENEMY_TYPES` | `grunt`, `interceptor` (weaving), `tank` (4 HP). `minStage` gates when each type appears. |
| `BOSSES` | Six boss designs (VANGUARD → TITAN), each with its own colors and `hpMul`. |
| Audio | WebAudio synth. Respects the `muted` flag. Audio is created lazily on first user gesture (`ensureAudio`). |
| Visual effects | `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`. Shake/flash/pulse are suppressed when reduced motion is on. |
| Input | Keyboard (`keys[e.code]`), mouse (`canvas` mousemove/mousedown), touch joystick + FIRE/BOMB buttons. |
| `resetGame()` | Resets all mutable state for a new run. Add new per-run state here. |
| Draw helpers | `drawPlane`, `drawBossShip`, and similar canvas drawing functions. |
| Spawning | `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`. |
| `update(dt)` | Main per-frame simulation: movement, collisions (`rectsOverlap`), scoring, stage progression. |
| Weapons | `fireWeapon` (Vulcan/Laser, 3 power levels each) and the boss bullet patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). |
| Bosses | `updateBoss`, `killBoss`. |
| Player state | `loseLife`, `endGame`, `togglePause`, `useBomb`, `applyPowerUp`. |

## Gameplay reference

- **Lives and bombs** come from `DIFFICULTIES`. Normal: 3 lives, 2 bombs. Easy: 4 lives, 3 bombs. Hard: 3 lives, 2 bombs.
- **Stages** advance after `KILLS_PER_STAGE` kills, which triggers a boss. Each stage shows `STAGE n` in a banner.
- **Score multiplier** comes from the kill chain (`addScore`, `breakChain`). Taking damage or missing a chain resets it.
- **Power-ups** include weapon level, bomb, and extra life (`applyPowerUp`). Extra life is capped at `maxLives`.
- **Controls:** mouse to steer and click to fire; arrows/WASD to move; Space to fire; X or Shift for a bomb; P or Esc to pause. On touch, drag left to fly, tap FIRE, tap BOMB.

## Making changes

1. **Read the relevant section first.** Most changes touch one area in the table above. Use `grep -n` to find the function you need instead of reading the whole file.
2. **Tuning values belong in the constant tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than being hard-coded in logic.
3. **Keep `resetGame()` complete.** Any new state that should reset between runs must be initialized there.
4. **Persist data only through the existing `skyfighter.*` keys.** The current code calls `localStorage` directly without `try/catch`, so new reads and writes should be wrapped so the game still works in private windows or when storage is blocked.
5. **Respect accessibility.** Any new flash, shake, or pulse must check `reducedMotion`. Important state changes should call `announce()`.
6. **Verify before committing.** There is no test suite. At minimum:
   - Check the script parses: extract the `<script>` block and run `node --check` on it.
   - Open the page in a browser (the sandbox has a pre-installed Playwright Chromium; do not reinstall it) and confirm it starts, moves, fires, and reaches a game-over screen with no console errors.
   - For layout changes, check both a desktop viewport and a phone-sized viewport.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-rca8fg`). Do not push to `main` without explicit permission.
- Commit messages should be short and imperative, with a body that explains the why when it isn't obvious.
- Do not open a pull request unless the user asks for one.

## Known gaps (good first tasks)

- No automated tests.
- No README beyond the project title; `README.md` could describe how to play and run the game.
- Score data is local to each browser (`localStorage`); there is no leaderboard.

# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser. The whole game is a single self-contained file:

- `index.html` — markup, CSS (inline `<style>`), and game logic (inline `<script>`, wrapped in an IIFE with `'use strict'`). About 1,670 lines.
- `README.md` — placeholder; currently just the title.

There is no build step, no package manager, no bundler, no test suite, and no external dependencies. The sound effects are synthesized with the Web Audio API, and all graphics are drawn on a 2D canvas.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static file server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Code layout (inside `index.html`)

The script is organized into commented sections. Keep new code in the matching section.

| Section | Contents |
| --- | --- |
| DOM refs | `const` handles to every element by id (`canvas`, `hud` stats, overlay, touch buttons, etc.) |
| Storage keys | `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` |
| Config tables | `DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `KILLS_PER_STAGE` |
| Audio | `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object |
| HUD / feedback | `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb` |
| Settings UI | mute, reduced-motion, and difficulty toggles |
| Layout | `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas to fit the window (max 1.6×) |
| Input | keyboard (`keys`), virtual joystick and FIRE/BOMB buttons for touch, mouse steering and click-to-fire on the canvas |
| Game state | `resetGame()` initializes `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, score, chain and multiplier |
| Entities | `drawPlane`, `drawBossShip`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion` |
| Scoring | `addScore`, chain and multiplier logic (`multiplier` caps at 10) |
| Weapons | `fireWeapon` (vulcan spread or laser lanes, by level), `useBomb` |
| Update / draw | `update(dt)`, `draw()`, `loop(now)` driven by `requestAnimationFrame` |
| Bosses | `BOSS_PATTERNS` (one pattern set per boss), `updateBoss`, `killBoss`, helpers such as `fireRadial` and `fireHomingSeeded` |
| Lifecycle | `loseLife`, `endGame`, `togglePause`, start button handler |

## Game rules to keep in mind

- **Difficulty** (`DIFFICULTIES`) controls spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier. Easy, Normal and Hard are the choices.
- **Stages**: a stage ends after `KILLS_PER_STAGE` (18) kills, which triggers a boss. The stage number selects the theme (`THEMES`, cycled) and the boss (`BOSSES`, cycled).
- **Enemies**: `grunt` (1 HP), `interceptor` (weaves), and `tank` (4 HP, appears from stage 2).
- **Power-ups**: `life`, `bomb`, and `weapon`. Weapon pickups raise the weapon level up to 3, then toggle between `vulcan` and `laser`.
- **Persistence**: best score, mute, difficulty, and reduced-motion preference are stored in `localStorage` under the `skyfighter.*` keys. Every access should tolerate storage being unavailable.
- **Reduced motion** (`reducedMotion`) shortens or disables screen shake, flashes, and pulses. Respect it in any new visual effect.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not introduce a build step, framework, or npm dependencies without asking.
- **Vanilla JS, ES2015+.** Use `const`/`let`, arrow functions, and `addEventListener`. Match the existing style: two-space indent, single quotes, semicolons.
- **Tune with the config tables.** Balance changes belong in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS`, not hard-coded in update logic.
- **Coordinates** are in base canvas units (480×720), not CSS pixels. Scaling is handled by `resize()`.
- **Accessibility.** Announcements go through `announce()` into the `#srLive` live region. Buttons carry `title` attributes. Keep these when adding controls.
- **Touch and desktop.** Any new control needs both keyboard/mouse and touch paths. Touch controls are shown only on touch devices.
- **Keep the controls hint accurate.** If you change a key binding, update `#controlsHint` in the overlay.

## Verification

There are no automated tests or linters. To verify a change:

1. Load `index.html` in a browser and check the browser console for errors.
2. Play through at least one stage and one boss on each affected difficulty.
3. Check the HUD, pause (P/Esc), game-over screen, and best-score persistence.
4. For layout changes, check both a desktop viewport and a phone-sized viewport (touch controls appear).

## Git

- Development happens on the branch named in the session instructions; do not push to other branches without permission.
- Keep commits focused. Describe the gameplay or UI effect in the commit message.

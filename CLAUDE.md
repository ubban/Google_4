# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: markup, CSS, and one inline `<script>` IIFE. No build step, no dependencies, no package manager.
- `README.md` — placeholder; currently contains no project documentation.

There is no test suite, linter, or bundler. Verify changes by opening `index.html` in a browser (or serving the folder with any static server) and playing.

## Running locally

```bash
# Any static server works, or just open the file directly:
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

## Code layout (`index.html`)

| Section | What it holds |
|---|---|
| `<style>` (~line 10–362) | All CSS, including `body.reduced-motion` overrides and the mobile layout. |
| `<body>` markup (~line 363+) | `#gameCanvas`, HUD (`#score`, `#best`, `#mult`, `#weaponName`, `#weaponLvl`, `#hearts`, `#bombs`), overlay/menu, touch controls, boss bar. |
| `<script>` IIFE (~line 422+) | All game logic, wrapped in `(function () { 'use strict'; ... })()`. |

Key parts of the script, in order of appearance:

- **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key name resets saved player settings.
- **Adaptive performance** — `trackPerf` samples frame times and steps a `quality` level (0–2) up or down.
- **Config tables** — `DIFFICULTIES` (spawn rates, lives, bombs, boss HP multiplier), `THEMES` (background palettes, cycled per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, cycled by stage), `BOSS_PATTERNS` (bullet patterns).
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and a `sfx` object. Audio is created lazily on first user gesture.
- **Input** — keyboard (`keys[]`), mouse (`canvasPointFromEvent`), and touch joystick/fire/bomb buttons.
- **Game state** — `resetGame()` initializes `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`.
- **Simulation** — `update(dt)` advances everything per frame; `updateBoss(dt)` handles boss phases; `loop` drives `requestAnimationFrame`.
- **Rendering** — `drawPlane`, `drawBossShip`, and the draw code inside `loop`.

## Gameplay reference

**Controls**

- Move: arrow keys / WASD, mouse, or touch joystick.
- Fire: Space (hold), or the fire button on touch.
- Bomb: `X` or Shift, or the bomb button.
- Pause: `P` or Escape.
- Mute and reduced-motion toggles live in the HUD.

**Weapons** — two families, `vulcan` (spread) and `laser` (piercing). Weapon power-ups raise `player.level` from 1 to 3; past level 3, the next pickup switches family and resets to level 1.

**Power-ups** — `life` (6%), `bomb` (8%), `weapon` (20%), rolled by `maybeSpawnPowerUp` each time an enemy is destroyed.

**Progression** — `KILLS_PER_STAGE` (18) kills advance the stage. Tanks appear from stage 2 (`minStage`). Reaching the kill quota sets `bossWarned` and spawns the stage boss after a 1.2 s delay. Themes and bosses both cycle with `(stage - 1) % length`.

**Score** — `addScore` applies a chain multiplier (`multiplier`). `breakChain()` resets it to 1 when the chain timer runs out and whenever the player loses a life (`loseLife`).

## Conventions

- **Keep it one file.** The game is intentionally a single self-contained `index.html`. Don't split out modules, bundle, or add a build step unless the user asks for it.
- **Inline everything.** No external CDNs, fonts, or assets, so the game keeps working offline.
- **Keep gameplay tuning in the config tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hardcoding numbers into `update()`.
- **Preserve accessibility hooks.** Keep the `srLive` announcements, the `reduced-motion` class path, and `prefers-reduced-motion` detection working when changing HUD or effects.
- **Preserve the touch path.** Any input change must still work with `touchControls` on mobile widths.
- **Use `dt`-based movement.** Speeds are per-second values multiplied by `dt` in `update()`.
- **Respect the 'use strict' IIFE.** Don't leak globals; the script currently exposes nothing on `window`.

## Making changes

1. Read the relevant section before editing; `index.html` is large (~1,670 lines), so search with `grep -n` for function names.
2. Test in a browser across all three difficulties, and check touch controls at a phone-sized viewport.
3. Confirm pause, mute, and reduced-motion still toggle correctly if you touched the HUD.
4. Keep commits focused. The current branch for development is `claude/gifted-tesla-bkfowz`.

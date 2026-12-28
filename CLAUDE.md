# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up that runs in the browser.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: inline `<style>`, markup, and one inline `<script>` (IIFE, `'use strict'`). About 1,670 lines. |
| `README.md` | Project title only. |

There is no build step, no package manager, no test suite, and no dependencies. Open `index.html` directly in a browser, or serve the directory with any static server, to play.

## Architecture of `index.html`

- **Markup:** a `#container` holds a single `<canvas id="gameCanvas">` (logical size 480×720, scaled to fit), a HUD (`#hud`), a boss bar (`#bossBarWrap`), transient popups (`#comboPop`, `#stageBanner`), a top bar with mute / reduced-motion / pause buttons, touch controls (`#touchControls`), and an overlay menu (`#overlay`) with difficulty buttons (`.diffBtn`) and `#startBtn`.
- **Script:** everything lives in one IIFE. Key sections, in file order:
  - DOM lookups and `STORAGE_*` keys
  - Config constants: `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (six stage skies), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses)
  - Audio (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` table)
  - Input (keyboard, touch joystick, fire and bomb buttons, mouse steering)
  - Game state and loop: `resetGame`, `update(dt)`, draw helpers (`drawPlane`, `drawBossShip`), spawning, power-ups, bombs, weapons
- **Game loop:** `update(dt)` is driven by `requestAnimationFrame`. Keep per-frame work in `update` and drawing in the draw helpers.

## Persistence

Stored in `localStorage` under these keys. Changing a key breaks saved data for existing players, so avoid renames.

- `skyfighter.bestScore`: best score
- `skyfighter.muted`: `'1'` when muted
- `skyfighter.difficulty`: `easy` | `normal` | `hard`
- `skyfighter.reducedMotion`: `'1'` or `'0'`. If unset, it defaults to the `prefers-reduced-motion` media query.

## Gameplay reference

- **Difficulty** (`DIFFICULTIES`): sets spawn timing, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- **Stages:** the stage advances every `KILLS_PER_STAGE` kills. Each stage has a theme from `THEMES`, cycling through the list. Boss fights use `BOSSES`.
- **Weapons:** two weapon types, `vulcan` (default) and `laser`, each with levels 1–3. A weapon power-up raises the level. At level 3, the next weapon power-up switches the weapon type and resets the level to 1 (`applyPowerUp`).
- **Power-ups:** `life` (up to max lives), `bomb` (up to max bombs), `weapon`.
- **Scoring:** a combo multiplier builds through chained kills and resets with `breakChain()`.

## Controls (for manual testing)

- Desktop: mouse to steer and click to fire. Arrows or WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
- Touch: drag the left zone to fly, tap FIRE, tap BOMB.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks to split it. Don't add a build step or dependencies without asking.
- Preserve the `'use strict'` IIFE. Avoid new globals.
- Use the existing `announce()` helper for screen-reader updates on important game events.
- Respect reduced motion: new screen shake, flashes, or pulses should check `reducedMotion` and `body.reduced-motion`.
- Keep the mobile layout working. Touch handlers use `{ passive: false }` where they call `preventDefault`.
- Use `localStorage` only through the `STORAGE_*` keys above.

## Verifying changes

There are no automated tests. After a change, open `index.html` in a browser, start a game, and check the affected behaviour (fire, bomb, power-ups, stage transitions, boss fight, pause, mute). For UI or layout changes, also check a narrow mobile viewport.

## Git

- Development branch for this session: `claude/gifted-tesla-ol7g2c`.
- Commit messages should describe the change in plain words.

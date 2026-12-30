# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one self-contained file, `index.html` (inline `<style>` and one inline `<script>`, drawn on a `<canvas>`). There is no build step, package manager, bundler, or test suite.

Other files:

- `README.md` — a one-line title placeholder.
- `CLAUDE.md` — this file.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No install step is required.

## Code layout (`index.html`)

- **Markup (lines ~1–360 / 363–420):** `#container` holds the `<canvas id="gameCanvas">`, HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs), boss bar (`#bossBarWrap`), combo/stage popups, top buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls (`#touchControls`: joystick zone, FIRE, BOMB), and the start/game-over overlay (`#overlay`, difficulty buttons `.diffBtn`, `#startBtn`).
- **Script:** a single IIFE with `'use strict'`. Sections, roughly in order:
  - DOM references and `STORAGE_*` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
  - Config tables: `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes cycled per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, cycled by stage).
  - Settings and persistence: reduced-motion, mute, difficulty; best score in `localStorage`.
  - Audio: lazily created `AudioContext` (`ensureAudio`), `beep` / `noiseBurst` helpers, and an `sfx` object. Audio starts only after a user gesture.
  - HUD and effects: `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region).
  - Input: keyboard (`keys`), touch joystick, FIRE/BOMB buttons, and mouse steering/firing on the canvas.
  - Game state: `resetGame()`, `update(dt)`, `draw()`, and the `loop(now)` rAF loop. Fixed logical size `BASE_W × BASE_H` = 480×720, scaled by `resize()`.
  - Weapons: `player.weapon` is `vulcan` or `laser`; `player.level` 1–3 controls spread/width. `fireWeapon()` and the helper set of projectile emitters.
  - Power-ups: dropped by enemies via `maybeSpawnPowerUp`; types `life`, `bomb`, `weapon` (applied in `applyPowerUp`).
  - Bosses: `spawnBoss`, `updateBoss`, `killBoss`, and `BOSS_PATTERNS` (attack patterns per boss).
  - Flow: `loseLife`, `endGame`, `togglePause`, `useBomb`, plus the combo/chain multiplier (`addScore`, `breakChain`).
  - Performance: `trackPerf(dt)` steps a `quality` level (0 full, 1 medium, 2 low) when frame time is poor.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split. If you do split, update this file.
- Vanilla JS only. Do not add frameworks, bundlers, or CDN dependencies without asking.
- Keep the IIFE and `'use strict'`; do not leak globals.
- Game tuning lives in the config tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `BOSS_PATTERNS`). Prefer changing those over hard-coding numbers in logic.
- Preserve accessibility hooks when changing UI: the `srLive` announcements, `aria-*`/`title` labels on buttons, and the reduced-motion setting (it gates screen shake, flash, and pulse effects).
- Preserve mobile support: touch controls must keep working alongside mouse and keyboard.
- Use `localStorage` keys with the `skyfighter.` prefix for any new persisted setting.

## Verification

No automated tests exist. To check a change:

1. Load `index.html` in a browser and confirm there are no console errors.
2. Play through a stage: movement, firing, weapon power-ups, a bomb, and a boss fight.
3. Check the difficulty buttons, mute, reduced-motion toggle, pause, and game over (best-score update).
4. For layout or input changes, test at a phone-sized viewport with touch controls, and at desktop size.

If you add a test harness, document how to run it here.

## Git

- Development branch for automated work: `claude/gifted-tesla-01pko5`. Do not push to other branches without permission.
- Do not open pull requests unless explicitly asked.

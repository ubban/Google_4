# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a single-file, browser-based, Raiden-style vertical shoot-'em-up.

- Everything lives in `index.html`: markup, CSS (`<style>`), and game logic (one IIFE in a `<script>` block, roughly lines 422–1669).
- No build step, no package manager, no dependencies, no tests. Open the file in a browser to play.
- `README.md` is a stub (title only).
- Rendering is a 2D `<canvas id="gameCanvas">` with a logical base resolution of `480 x 720` (`BASE_W`, `BASE_H`), scaled to fit the viewport by `resize()`.

## Repository layout

```
index.html   # The entire game: HTML, CSS, JS
README.md    # Title stub
CLAUDE.md    # This file
```

## Running and verifying changes

- Run: open `index.html` directly in a modern browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There is no automated test suite or linter. Verify changes by playing the game in a browser, checking the console for errors, and exercising the paths you touched (difficulty select, pause, bombs, weapon upgrades, boss fights, game over, mute/reduced-motion toggles, touch controls on a mobile-sized viewport).

## Architecture notes

Key sections inside the main IIFE in `index.html`:

| Area | Where to look | Notes |
| --- | --- | --- |
| DOM refs & storage keys | top of script | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all `skyfighter.*` in `localStorage`) |
| Adaptive quality | `trackPerf`, `quality` | Samples frame time over 45 frames and steps quality 0–2 |
| Difficulty | `DIFFICULTIES`, `setDifficulty` | `easy` / `normal` (default) / `hard` tune spawn rate, enemy speed, enemy fire chance, lives, bombs, and boss HP multiplier |
| Stages & themes | `KILLS_PER_STAGE` (18), `THEMES`, `BOSSES` | A stage ends after 18 kills, then a boss fight; themes and bosses cycle with `(stage - 1) % length` |
| Enemies | `ENEMY_TYPES`, `spawnEnemy` | `grunt`, `interceptor` (weaves), `tank` (4 HP, unlocks at stage 2) |
| Bosses | `BOSSES`, `spawnBoss`, `BOSS_PATTERNS`, `updateBoss`, `killBoss` | Boss HP = `(70 + stage * 35) * difficulty.bossHpMul * design.hpMul` |
| Weapons | `fireWeapon`, `applyPowerUp` | `vulcan` (spread) and `laser` (pierce); weapon power-up raises level 1→3, then toggles weapon type |
| Power-ups | `maybeSpawnPowerUp` | Drop chances: life 6%, bomb 8%, weapon 20% |
| Smart bomb | `useBomb` | Clears enemy bullets and enemies, deals 24 damage to the boss. Bombs: `KeyX` or Shift |
| Damage & lives | `loseLife`, `endGame` | Brief invulnerability (`player.invuln = 1.5`) after a hit; chain/combo broken on hit |
| Update / draw | `update(dt)`, `draw()`, `loop(now)` | Delta-time update each frame, then render |
| Audio | `ensureAudio`, `beep`, `noiseBurst`, `sfx` | Web Audio, synthesized; respects mute |
| Accessibility | `announce()`, `#srLive`, reduced-motion toggle | Screen-reader announcements for lives, stage changes, and game over |

## Controls

- **Move:** Arrow keys or WASD. Mouse/pointer moves the ship when over the canvas. On touch, a joystick in the left zone.
- **Fire:** Hold Space, or hold the mouse button on canvas, or the on-screen fire button.
- **Bomb:** `X` or Shift, or the on-screen bomb button.
- **Pause:** `P` or `Escape`, or the pause button.
- **Mute** and **reduced-motion** toggles are in the HUD and persist via `localStorage`.

## Conventions

- Keep the game self-contained in `index.html` unless the user asks for a split. Do not add a build system, bundler, or framework without being asked.
- Follow the existing style: 2-space indentation, `const`/`let`, plain functions inside the IIFE, and small helpers (`rectsOverlap`, `spawnExplosion`, etc.) rather than new abstractions.
- Tuning values (speeds, spawn rates, HP, drop chances) are inline constants; change them in place and keep the difficulty table consistent across `easy` / `normal` / `hard`.
- Preserve accessibility hooks: keep `announce()` calls for significant state changes and keep the reduced-motion path working.
- Keep `localStorage` keys under the `skyfighter.` prefix.
- Use `prefers-reduced-motion` as the default for reduced motion unless the user has set a preference.

## Git

- Development branch for this repo's Claude work: `claude/gifted-tesla-aumm9z`.
- Commit messages should be short and imperative; describe the gameplay or code change, not the file mechanics.

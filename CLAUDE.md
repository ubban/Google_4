# CLAUDE.md

Guidance for Claude Code working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game.

- The entire game lives in one file: `index.html` (~1,670 lines: inline `<style>`, markup, and one inline `<script>` IIFE).
- There is no build step, no bundler, no package manager, no framework, and no external dependencies.
- `README.md` is a stub and does not describe the project; this file is the authoritative project guide.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There is no automated test suite or linter configured. Verify changes by playing the game in a browser (desktop and, if touch code is affected, a mobile-sized viewport).
- Browser-based checks are the main verification path. A Playwright-driven smoke test (load page, click `#startBtn`, confirm the canvas animates and no console errors occur) is a reasonable way to check changes.

## Code layout (`index.html`)

- **Markup:** `#container` wraps `#gameCanvas` (base resolution 480×720, scaled to fit). Overlay, HUD (`#hud`, `#hearts`, `#bombs`, `#weaponStat`, `#multStat`), touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and the `#srLive` aria-live region are all static DOM.
- **Config constants** (top of the script, ~lines 460–515):
  - `STORAGE_*` keys (persistence, see below).
  - `DIFFICULTIES` — `easy` / `normal` / `hard`, controlling spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE` — kills needed to trigger a boss.
  - `THEMES` — six sky palettes cycled by stage (`(stage - 1) % THEMES.length`).
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP); each has size, HP, speed multiplier, colors, score, and `minStage`.
  - `BOSSES` — six bosses (VANGUARD → TITAN) with colors and `hpMul`. Boss attacks are defined in `BOSS_PATTERNS` (~line 1372) and fired by helpers such as `fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`.
- **Core loop:** `update(dt)` (~line 1148) handles movement, firing, collisions, spawns, and scoring; `draw()` (~line 1520) renders; `loop(now)` (~line 1640) drives `requestAnimationFrame`.
- **State lifecycle:** `resetGame()` initializes per-run state; `loseLife()`, `killBoss()`, `endGame()`, and `togglePause()` handle transitions. `startBtn` starts a run.
- **Audio:** a Web Audio `sfx` object built on `beep()` and `noiseBurst()`. Audio is created lazily via `ensureAudio()`, which must be called from a user gesture.
- **Adaptive quality:** `trackPerf()` lowers render quality (`quality` 0–2) when frame time is consistently high.

## Controls

- **Keyboard:** Arrows / WASD move; Space fires; X or Shift drops a bomb; P or Esc pauses.
- **Mouse:** move to steer; hold click to fire.
- **Touch:** drag in the left zone to fly (joystick); FIRE and BOMB buttons on the right.
- Input is tracked in `keys` (keyed by `e.code`) plus `firing`, `mouseActive`, and `joyVec`. Keep all three input paths working when changing controls.

## Game systems to keep consistent

- **Weapons:** `player.weapon` is `vulcan` or `laser`, with `player.level` 1–3. Weapon power-ups raise the level, then switch weapon and reset to level 1.
- **Power-ups:** `life`, `bomb`, `weapon` (see `applyPowerUp`). Lives and bombs are capped by `maxLives` and `maxBombs`.
- **Bombs:** `useBomb()` clears all enemy bullets and enemies on screen (5 points each) and deals 24 damage to the boss.
- **Kill chain:** `addScore`, `breakChain`, and the `mult` multiplier. Breaking the chain resets the multiplier to 1.
- **Stages:** each stage is a wave of enemies (`KILLS_PER_STAGE` kills), then a boss. Stage number controls enemy-type unlocks (`minStage`), boss HP (`70 + stage × 35`, scaled by the boss's `hpMul` and the difficulty's `bossHpMul`), and spawn-rate ramp. The sky theme cycles by stage.
- **Hit feedback:** `flashHit`, `flashBomb`, `screenShake`, and the low-health `vignette` pulse. All of these respect the reduced-motion setting.

## Persistence (localStorage)

Keys are namespaced `skyfighter.*`:

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Highest score |
| `skyfighter.muted` | `'1'` when muted |
| `skyfighter.difficulty` | `easy` / `normal` / `hard` |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; defaults to the `prefers-reduced-motion` media query when unset |

Storage access is currently unguarded (no try/catch). If you add new persisted state, keep the same `skyfighter.` prefix and consider wrapping reads and writes in try/catch, since storage can be blocked in private windows.

## Accessibility

- Screen-reader announcements go through `announce(text)`, which writes to the `#srLive` aria-live region. Use it for meaningful state changes (stage start, boss defeated, game over, lives lost, toggles).
- Interactive controls should keep `title` text and visible labels. Preserve `prefers-reduced-motion` handling when adding visual effects.

## Conventions

- Keep the project as a single self-contained HTML file unless the user asks for a restructure. Do not add a build system or dependencies without a clear reason.
- Match the existing style: `const` / `let`, 2-space indentation, arrow functions for callbacks, and the section comment banners (`// ---------- Name ----------`).
- Tune gameplay through the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hardcoding magic numbers in update logic.
- Keep the game loop frame-rate independent: use the `dt` passed to `update`, and avoid per-frame allocations in hot paths where practical.
- Visual changes should be checked at the 480×720 base size and at phone widths (the canvas scales with `resize()`).

## Git

- Development branch for this work: `claude/gifted-tesla-fheibj`. Push there with `git push -u origin <branch>`; do not push to other branches without explicit permission.
- Commit only when asked. Write clear commit messages describing the gameplay or UI change.
- Do not open a pull request unless the user explicitly asks for one.

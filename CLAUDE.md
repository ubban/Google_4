# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up built as a single-page HTML5 canvas game. There is no build step, no bundler, no package manager, and no test suite.

## Repository layout

| Path        | Purpose                                                              |
|-------------|----------------------------------------------------------------------|
| `index.html` | The entire game: inline `<style>`, markup, and one IIFE `<script>`. |
| `README.md`  | Minimal project readme.                                             |
| `CLAUDE.md`  | This file.                                                           |

Everything lives in `index.html`. Do not split it into modules or add a build step unless the user asks for it.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by playing the game in a browser, including the touch controls if the change touches input or layout.
- For headless checks, Playwright with the pre-installed Chromium works; do not install a new Playwright browser.

## Code structure inside `index.html`

The script is one IIFE with `'use strict'`. Major sections, in source order:

1. **DOM references and constants**: element lookups, `STORAGE_*` localStorage keys.
2. **Adaptive performance** (`trackPerf`): steps a `quality` level (0–2) based on average frame time.
3. **Tuning tables**:
   - `DIFFICULTIES` — spawn rates, enemy speed and shoot chance, starting `lives`/`bombs`, `bossHpMul`.
   - `KILLS_PER_STAGE` — kills needed to advance a stage.
   - `THEMES` — sky gradients, cloud and sun tints; cycled per stage.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaves), `tank` (4 HP, stage 2+).
   - `BOSSES` — six bosses (VANGUARD → TITAN), with colors and `hpMul`.
4. **Audio** (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`): WebAudio synthesis only, no audio files. Respects the mute setting.
5. **HUD and effects**: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`.
6. **Input**: keyboard (`keys` map), touch joystick and buttons, mouse on the canvas.
7. **Game state and flow**: `resetGame`, `update(dt)`, `loseLife`, `endGame`, `togglePause`.
8. **Weapons and power-ups**: `fireWeapon` (Vulcan / Laser, levels 1–3), `applyPowerUp` (`life`, `bomb`, `weapon`), `useBomb`.
9. **Bosses**: `spawnBoss`, `BOSS_PATTERNS` (three attack functions per boss, cycled), `updateBoss`, `killBoss`.
10. **Rendering**: `draw()` plus `drawPlane`, `drawBossShip`, `drawClouds`.
11. **Main loop**: `loop(now)` drives `update` and `draw` via `requestAnimationFrame`.

Keep new code within the matching section and reuse the existing helpers (`rectsOverlap`, `spawnExplosion`, `addScore`, `announce`) rather than duplicating them.

## Behavior to preserve

- **Persistence**: best score, mute, difficulty, and reduced-motion are stored in `localStorage` under the `skyfighter.*` keys. Renaming a key silently resets players' saved values, so only change them deliberately.
- **Reduced motion**: the default comes from `prefers-reduced-motion`; the user can override it with the motion button. The hit and bomb flashes check `reducedMotion`; new screen-shake, flash, or particle effects should too.
- **Accessibility**: status changes are announced through the `#srLive` live region via `announce()`.
- **Controls**:
  - Keyboard: arrows or WASD to move, Space to fire, X / Shift to bomb, P / Escape to pause.
  - Touch: left-side joystick, right-side fire and bomb buttons.
  - Mouse: move over the canvas to steer; hold to fire.
- **Fixed logical resolution**: the canvas is `BASE_W × BASE_H` (480 × 720) and is scaled by `resize()`. Game coordinates should stay in these units.
- **Frame-rate independence**: `update(dt)` takes a delta time; keep movement and timers scaled by `dt`.
- **Power-up and enemy drops**: `maybeSpawnPowerUp` is the only place drops are created. Weapon power-ups cycle level 1→3, then swap Vulcan↔Laser.

## Conventions

- Plain ES2015+ JavaScript, no frameworks, no dependencies. Do not add libraries without the user's approval.
- Match the existing style: two-space indentation, single quotes in JS, `const` by default, section headers as `// ---------- Name ----------`.
- Keep the CSS and JS inline in `index.html` to preserve the single-file deliverable.
- Keep the page self-contained: no network requests at runtime, and icons stay as inline SVG data URIs.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-ikajkd`). Do not push to `main` without explicit permission.
- Do not open pull requests unless the user asks for one.
- Commit messages should be short imperative summaries, with a body when the change is non-trivial.

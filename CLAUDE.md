# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a
single-page HTML5 canvas game. The entire game (markup, CSS, and JavaScript) lives in
one file: `index.html`. `README.md` is a placeholder.

There is no build step, package manager, bundler, test suite, or linter. Do not add
one unless the user asks for it.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server,
for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## File layout of `index.html`

- **Lines ~1–9:** `<head>`, meta tags (viewport locked for mobile, theme color), `<title>`.
- **Lines ~10–362:** `<style>`. Pill-style HUD, glassmorphic overlay card, boss health bar,
  touch controls, reduced-motion and low-health vignette styles.
- **Lines ~363–421:** Markup: `#gameCanvas`, HUD elements, overlay (title/difficulty/start),
  touch controls (joystick zone, FIRE and BOMB buttons), `#srLive` live region.
- **Lines ~422–1665:** A single IIFE (`(function () { 'use strict'; ... })();`) containing
  all game logic. Key sections, in order:
  - DOM references and `STORAGE_*` keys
  - Adaptive performance (`trackPerf`, `quality` 0–2)
  - Config tables: `DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`
  - Audio (`ensureAudio`, `beep`, `noiseBurst`, explosion SFX)
  - HUD helpers (hearts, bombs, combo pop, stage banner, screen shake)
  - Resize and canvas scaling (`BASE_W = 480`, `BASE_H = 720`)
  - Input (keyboard, mouse, virtual joystick, touch buttons)
  - Game state (`resetGame`), drawing (`drawPlane`, `drawBossShip`, `draw`)
  - Spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`) and collision
  - Weapons (`fireWeapon`) and power-ups (`applyPowerUp`)
  - Boss attack patterns (`BOSS_PATTERNS`: radial, aimed spread, columns, spiral, cross,
    seeded homing, double ring) and `updateBoss` / `killBoss`
  - Lifecycle (`loseLife`, `endGame`, `togglePause`)
  - `update(dt)`, `draw()`, and the `loop(now)` requestAnimationFrame driver

## Game mechanics reference

- **Controls:** mouse steers and click fires; Arrow keys or WASD move; Space fires;
  X or Shift drops a bomb; P or Esc pauses. Touch: drag left side to fly, tap FIRE and BOMB.
- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn rate,
  enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages:** each stage lasts `KILLS_PER_STAGE` (18) kills, then a boss fight. There are
  six `BOSSES` and six `THEMES`, which cycle by stage.
- **Enemies:** `grunt` (minStage 1), `interceptor` (minStage 1, weaves), `tank` (minStage 2, 4 HP).
- **Scoring:** a kill-chain multiplier (`addScore`, `breakChain`) rewards consecutive kills.
- **Weapons:** Vulcan and Laser, each with 3 power levels.

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Best score (number) |
| `skyfighter.muted` | `'1'` when muted |
| `skyfighter.difficulty` | `easy` / `normal` / `hard` |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; defaults to the `prefers-reduced-motion` media query when unset |

Changing a key's name or format breaks existing players' saved data. Keep these stable, or
add migration code when you change them.

## Conventions

- **Single file.** Keep all markup, styles, and script in `index.html`. Do not split the
  game into modules or add a bundler unless asked.
- **Keep the IIFE.** New code goes inside the existing `(function () { ... })()` wrapper.
  Do not leak globals.
- **Plain ES2015+ JavaScript.** No frameworks, no external dependencies or CDN links.
  Use `const`/`let`, arrow functions, and template literals to match the existing style.
- **Time-based updates.** `update(dt)` takes a delta time. Scale movement and timers by
  `dt` so the game runs the same at any frame rate.
- **Respect accessibility settings.** Reduced motion must keep working (`reducedMotion`,
  `body.reduced-motion`). Announce important state changes through `announce()`, which
  feeds the `#srLive` region.
- **Mobile first.** Keep the viewport lock and touch controls working. Test any input change
  with both keyboard and touch in mind.
- **Performance.** Respect the adaptive `quality` level when adding particles or effects.
  The game targets 60 FPS and steps down on slow devices.
- **Audio.** Create `AudioContext` lazily through `ensureAudio()`. Browsers block audio until
  a user gesture, so keep it that way.

## Verifying changes

There are no automated tests. Before reporting a change as working:

1. Open the game in a browser (or use the `run` skill / Playwright if available) and check
   the console for errors.
2. Play through at least one stage transition and one boss fight if your change touches
   spawning, scoring, weapons, or bosses.
3. Check pause (P / Esc), mute, difficulty switching, and game over → restart.
4. For UI changes, check both a desktop viewport and a narrow mobile viewport.

State clearly in your summary which of these you actually ran.

## Git

- Development branch for this session: `claude/gifted-tesla-kf3xft`.
- Write clear commit messages that describe the change in game terms (for example,
  "Add Vulcan level 3 spread" rather than "update file").
- Do not open pull requests unless the user asks for one.

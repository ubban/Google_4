# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup, CSS, and one inline `<script>` IIFE. No build step, no dependencies, no bundler, no external assets.
- `README.md` — minimal placeholder.

There is no package manager, test suite, or linter configured. To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Layout of `index.html`

Roughly in file order:

1. **`<head>`** — viewport meta (locked, `viewport-fit=cover`), theme color, an inline SVG favicon, and all CSS in a `<style>` block. Colors are hard-coded hex values; the page is dark-scheme (`color-scheme: dark`).
2. **`<body>`** — `#container` wrapping `#gameCanvas` (480×720 base size, scaled by `resize()`), the `#hud` pill row (hearts, bombs, score, weapon, multiplier, stage), overlays/title card, pause/mute/motion buttons, and `#touchControls` (joystick zone, fire and bomb buttons, shown only on touch devices).
3. **Script IIFE** (starts around line 423):
   - **Persistence keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`.
   - **Config tables** — `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed, fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss hulls, cycled per stage) and `BOSS_PATTERNS` (bullet-pattern functions).
   - **Audio** — a lazily created WebAudio context (`ensureAudio`) with `beep`/`noiseBurst` helpers and an `sfx` object. Audio is created only after a user gesture.
   - **Input** — keyboard (`keydown`/`keyup` into a `keys` map keyed by `e.code`), mouse (canvas move/drag), and touch (joystick + fire/bomb buttons). Keys: arrows/WASD to move, Space to fire, X or Shift to use a bomb, P or Escape to pause.
   - **Game state** — `resetGame()` builds `player`, score, lives, bombs and stage state from the chosen difficulty.
   - **Update / draw** — `update(dt)` handles movement, firing, collisions, spawning, power-ups, boss phases and game-over; `draw()` renders everything onto the canvas. `loop(now)` drives both via `requestAnimationFrame`, with `dt` clamped to 50 ms.
   - **Game flow** — `loseLife()`, `endGame()` (updates best score), `togglePause()`, `killBoss()`, and stage progression.

## Game mechanics (for orientation)

- **Weapons:** `vulcan` and `laser` (`player.weapon`), with a `player.level` (1–3) that the weapon power-up raises. The weapon power-up toggles the weapon type (`applyPowerUp`).
- **Power-ups:** `life`, `bomb`, and `weapon`. Their colors are set in the draw loop.
- **Bombs:** limited per run (depends on difficulty); `useBomb()` clears the screen and damages bosses.
- **Scoring:** `addScore()` applies a kill-chain multiplier; `breakChain()` resets the chain.
- **Stages:** after `KILLS_PER_STAGE` (18) kills, a boss is spawned from `BOSSES` (with a health bar) and cycles through `BOSS_PATTERNS`. Defeating it (`killBoss()`) increments `stage`, which selects the next theme and boss.
- **Accessibility:** the reduced-motion toggle is persisted; when on, screen shake is shortened and the hit/bomb flashes are skipped. `announce()` writes to the `#srLive` live region for screen readers.

## Working conventions

- **Keep it a single file** unless the user asks to split it. Don't introduce a build system, frameworks, or npm dependencies without being asked.
- **Preserve the dependency-free, offline-playable nature.** Don't add CDN scripts or fonts.
- **Keep tuning in the config tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `BOSS_PATTERNS`) rather than hard-coding numbers in the update loop.
- **Mobile matters.** The page locks scrolling and zoom and has touch controls. Test any input or layout change at phone width and with touch events in mind; avoid `hover`-only interactions.
- **Respect the `dt` model.** Movement and timers use seconds from `loop()`; don't reintroduce per-frame constants for motion.
- **Audio starts on user gesture.** Call `ensureAudio()` from input handlers, never at load time.
- **Persistence is per-browser** via `localStorage`, and every read should tolerate missing or invalid values (as the current code does with `|| default`).
- **Don't change the visual identity** (palette, HUD style, overlay card) unless the task asks for a visual change.

## Verifying changes

There are no automated tests. For any gameplay or rendering change:

1. Open `index.html` in a desktop browser and play through at least one stage transition and one boss fight.
2. Check pause (P/Esc), bomb (X/Shift), and mute/motion toggles.
3. Check a narrow viewport (phone width) and touch controls, if the change touches input or layout.
4. Check the browser console for errors.

If a headless browser is needed, Playwright with the system Chromium works for loading the page and capturing screenshots.

## Git

- Default development branch for this session: `claude/gifted-tesla-l6f9rx`.
- Commit messages: imperative subject line, a short body explaining *why* when it isn't obvious.
- Don't create pull requests unless explicitly asked.

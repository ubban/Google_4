# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS, and JavaScript in one file (~1,700 lines). |
| `README.md` | Minimal project README (title only). |
| `CLAUDE.md` | This file. |

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Code layout inside `index.html`

- **`<style>`** (about lines 10–360): all CSS. Dark color scheme, pill-style HUD, overlay card, touch controls, and a `.reduced-motion` body class that disables shake, flash, and pulse effects.
- **`<body>`** (about lines 362–420): DOM for the canvas, HUD, boss bar, touch controls, the start/pause overlay card, and a `#srLive` region for screen-reader announcements.
- **`<script>`** (about line 422 onward): one IIFE containing the whole game. Key sections, in file order:
  - Config constants: `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
  - Audio: a lazily created Web Audio context (`ensureAudio`), `beep`, and `noiseBurst`. All sound is synthesized; there are no audio files.
  - Input: keyboard (`keys`), touch joystick and buttons, and mouse (`canvasPointFromEvent`).
  - Game state and flow: `resetGame`, `togglePause`, `update(dt)`, and `useBomb`.
  - Weapons and power-ups: `fireWeapon`, `applyPowerUp`, `maybeSpawnPowerUp`.
  - Bosses: `spawnBoss`, `updateBoss`, and the `BOSS_PATTERNS` array of bullet patterns.
  - Rendering: `drawPlane`, `drawBossShip`, and related draw helpers.
  - Adaptive quality: `trackPerf` lowers effect quality when frame time is high.

## Persisted state

The game uses `localStorage` with these keys. Keep the names stable, because they hold player data.

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | High score |
| `skyfighter.muted` | `'1'` when audio is muted |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard` |
| `skyfighter.reducedMotion` | `'1'` or `'0'`. If unset, falls back to `prefers-reduced-motion` |

All reads and writes should tolerate storage being unavailable (private mode, blocked storage). Wrap them in `try/catch` if you add new ones.

## Controls (for reference when changing input)

- **Desktop:** mouse to steer and click to fire; arrows or WASD to move; Space to fire; X or Shift for a bomb; P or Esc to pause.
- **Mobile/touch:** drag on the left to fly, tap FIRE, tap BOMB.

Keep the `controlsHint` text in the overlay in sync when controls change.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not introduce frameworks or external dependencies. The page loads no external resources; the favicon is an inline SVG data URI.
- **Match the existing style.** Two-space indentation, single quotes in JavaScript, `const` by default, and small named functions grouped by the sections above.
- **Frame-rate independence.** Game logic runs in `update(dt)`. Use `dt` for movement and timers rather than per-frame constants.
- **Respect reduced motion.** Any new screen shake, flash, or pulse effect must check `reducedMotion` and go through the existing helpers (`screenShake`, `flashHit`, and so on).
- **Accessibility.** Announce important state changes (pause, stage start, game over) through `announce()`, which writes to `#srLive`.
- **Touch first.** Every new control needs a touch path. Keep `touch-action: none` on interactive elements.
- **Pause correctness.** Game-logic updates must be skipped while `paused` or `gameOver`, as the existing code does.
- **Difficulty.** Tune new balance values through the `DIFFICULTIES` table, not with hard-coded numbers in gameplay code, when they vary by difficulty.

## Verifying changes

There is no automated test suite. To check a change:

1. Load `index.html` in a browser and open the developer console. Confirm there are no errors.
2. Start a game and play through at least one stage boss on each difficulty you touched.
3. Check pause (P/Esc and the pause button), mute, difficulty switching, and reduced-motion toggling.
4. Test touch controls with browser device emulation, and confirm the layout still fits a phone-sized viewport with no page scrolling.
5. Confirm the best score persists across a page reload.

For a headless check, a Playwright script can load the page and assert that no console errors occur. Keep any such script outside the repository unless the user asks to add it.

## Git workflow

- Develop on the branch the environment assigns (currently `claude/gifted-tesla-nydhrs`). Do not push to `main` without explicit permission.
- Write commit messages in the imperative mood with a short summary line, then a body that explains the why when it is not obvious.
- Do not open a pull request unless the user asks for one.
- Keep `CLAUDE.md` current: when you change controls, storage keys, difficulty tables, file layout, or conventions, update the matching section in the same commit.

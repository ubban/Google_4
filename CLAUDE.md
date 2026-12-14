# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free front-end project. Its only substantive content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

The repository is intentionally minimal:

| Path        | Purpose                                                                 |
|-------------|-------------------------------------------------------------------------|
| `index.html`| The entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one self-contained file (~1,670 lines). |
| `README.md` | One-line stub title.                                                    |
| `CLAUDE.md` | This file.                                                              |

There is no build step, package manager, test suite, linter, or server-side code. Do not introduce any of these without a clear reason and the user's agreement.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, e.g.:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Code layout inside `index.html`

- **`<head>`**: viewport meta tuned for mobile (no user scaling, `viewport-fit=cover`), theme colour `#0b1d3a`, and an inline SVG favicon. No external resources are loaded.
- **`<style>`** (about lines 10–421): all styling, including the HUD (pill-style with heart lives and bomb counts), the glassmorphic overlay card, combo popups, screen-shake and hit-flash effects, and the low-health vignette. Respects reduced motion.
- **Body markup** (about lines 363–421): the `#gameCanvas` canvas, HUD elements, overlay (title, stats row, Start button), touch controls (joystick, fire and bomb buttons), and icon buttons (mute, motion, pause).
- **`<script>`** (about lines 422–1669): a single IIFE (`'use strict'`) that holds all game state and logic. Key sections, in rough order:
  1. DOM references and persistence keys (`STORAGE_*`).
  2. Audio: a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers. Audio starts only after a user gesture.
  3. Tuning constants: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`.
  4. Input: keyboard (`keys[e.code]`), touch joystick and buttons, and mouse on the canvas.
  5. Layout: `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) logical canvas to the viewport.
  6. Game state and entities: `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`.
  7. Combat: weapons (`fireWeapon`, 3 power levels), bombs (`useBomb`), boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireCross`, `fireHomingSeeded`, etc.), and scoring with a kill-chain multiplier (`addScore`, `breakChain`).
  8. Main update and draw: `update(dt)`, `draw()`, and `loop(now)` driven by `requestAnimationFrame`.
  9. Lifecycle: `loseLife`, `endGame`, `killBoss`, `togglePause`.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not add a bundler or framework.
- **Vanilla JS only.** No npm dependencies, no frameworks, no CDN links. Keep it runnable by opening the file.
- **Keep the IIFE.** Game code lives inside `(function () { 'use strict'; ... })();`. Do not leak new globals; expose nothing on `window` unless required.
- **Tuning lives in constants.** Put balance values (spawn rates, speeds, HP multipliers, lives, bombs) in the existing config objects (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`) rather than hard-coding them into logic.
- **Frame-rate independence.** Update logic takes a `dt` argument. Scale per-frame movement by `dt` and keep the fixed logical resolution (`BASE_W`/`BASE_H`) when adding visuals or hitboxes.
- **Persistence keys.** `localStorage` keys are namespaced `skyfighter.*`. Wrap storage access so the game still works if storage is unavailable (private mode, blocked site data), as the current code's defaults do. Reuse the existing keys rather than inventing new ones unless a migration is intended.
- **Accessibility and input parity.** Every action should work with keyboard (WASD/arrows, Space fire, X or Shift bomb, P or Esc pause), touch, and mouse. Preserve `aria-live` announcements (`announce`) and the reduced-motion option.
- **Mobile first.** Changes to layout or controls must work at phone width, with no horizontal scroll and touch targets large enough to use with a thumb.
- **Match the existing style.** Two-space indentation, single quotes in JS, `const`/`let` (no `var`), descriptive camelCase names, and short comments only where the logic is not obvious.

## Testing and verification

There is no automated test suite. Verify changes by:

1. Opening `index.html` in a browser (or via the static server above) and checking the browser console for errors.
2. Playing through the affected path: starting a game, firing, collecting power-ups, using a bomb, reaching a boss, pausing, and game over.
3. Checking the affected difficulty level and, for layout changes, a narrow (phone-width) viewport.
4. For balance changes, confirming the change in the relevant config object only.

When a change can be exercised with a headless browser, prefer that over reasoning about the code alone, and say in the summary which checks were actually run.

## Git and workflow

- The default branch is `main`. Feature work for this session goes on the branch named in the session instructions (currently `claude/gifted-tesla-3sl3up`).
- Write commit messages in the imperative mood with a short summary line, followed by a body that explains the why for non-trivial changes. The existing history uses this style, e.g. `Add Sky Fighter: Raiden-style vertical shoot-em-up game`.
- Do not create pull requests unless the user explicitly asks for one.
- Do not commit secrets or local settings (`.env`, `.claude/settings.local.json`, credentials).

## Keeping this file up to date

Update this `CLAUDE.md` when the structure changes in a way that would mislead a future session: new files, a split of `index.html`, a build or test setup, a new run command, or a change to the controls or persistence keys. Keep it concise and factual. Do not record transient task details here.

# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, self-contained browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single HTML5 canvas page.

- The entire game lives in `index.html` (inline `<style>`, markup, and one IIFE `<script>`).
- `README.md` is a placeholder with no setup instructions.
- There is no build step, package manager, dependency list, bundler, or test suite. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser. No server or install step is required. Playwright and Chromium are available in the cloud environment if you need to drive the game for a check.

## Code layout (`index.html`)

- **Markup and CSS** (roughly lines 1–420): HUD pills, overlay card, touch controls, vignette and flash effects, responsive canvas sizing.
- **Script** (from roughly line 422): one `(function () { 'use strict'; ... })()` block. Key sections, in order:
  - DOM references and `STORAGE_*` keys (`skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`).
  - Adaptive quality: `trackPerf` steps a quality level based on average frame time.
  - Config tables: `DIFFICULTIES`, `THEMES` (stage backgrounds), `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`.
  - Audio: `ensureAudio`, `beep`, `noiseBurst`. Audio is created lazily on the first user gesture.
  - Input: keyboard handlers, a virtual joystick and buttons for touch, and mouse or pointer input through `canvasPointFromEvent`.
  - Game state: `resetGame`, `update(dt)`, `draw()`, and the `loop(now)` game loop.
  - Combat: `fireWeapon`, enemy and boss spawning, `BOSS_PATTERNS` bullet patterns, `useBomb`, and power-ups (`applyPowerUp`).

Keep changes inside this single file unless the user asks for a split. Preserve the single-IIFE structure, which keeps globals out of the page.

## Controls (for reference when testing)

- Move: arrow keys or WASD. Touch uses the left-side joystick.
- Fire: Space or the on-screen fire button.
- Smart bomb: X, Shift, or the bomb button.
- Pause: P or Escape.
- Difficulty (easy, normal, hard), mute, and reduced-motion toggles are in the UI and persist to `localStorage`.

## Conventions

- Plain ES2015+ JavaScript and CSS. No frameworks, and no new external dependencies or CDN links without a reason.
- Use `const` and `let`, and keep the existing naming: `camelCase` for functions and variables, `UPPER_SNAKE` for constants and tables.
- Gameplay tuning belongs in the config tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer editing those over hard-coding numbers in logic.
- Guard `localStorage` access. Reads and writes can fail in private windows or with blocked storage, so keep the game working without them.
- Keep the page usable on phones: the viewport meta, touch controls, and `touch-action: none` are intentional.
- Respect `prefers-reduced-motion` for any new screen-shake or flashing effect.

## Verifying changes

There is no automated test suite. To check a change:

1. Open `index.html` in a browser and play through at least one stage, including a boss fight.
2. Check the difficulty buttons, pause, bomb, and game over, and confirm the best score persists across reloads.
3. For layout changes, check a narrow phone-sized viewport as well as desktop.
4. For visual or interactive checks in the cloud environment, use headless Chromium through Playwright.

Describe what you tested and what you could not test in your final message.

## Git

- Development branch for this session: `claude/gifted-tesla-eei1et`. Commit and push there. Do not push to `main` without explicit permission.
- Write short, imperative commit subjects that describe the gameplay or code change.
- Do not open a pull request unless the user asks for one.

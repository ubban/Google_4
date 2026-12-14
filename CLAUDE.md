# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a single HTML5 `<canvas>`.

## Repository layout

```
README.md    Minimal project readme (title only)
index.html   The entire game: inline <style>, markup, and one inline <script>
CLAUDE.md    This file
```

There is no build system, package manager, test suite, or linter configured. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it. No install step is required.

## Architecture of `index.html`

- **Single file.** CSS lives in the `<style>` block in `<head>`; the game is an IIFE (`(function () { 'use strict'; ... })();`) in one `<script>` block at the end of `<body>`. Keep it that way unless the user asks for a split.
- **Fixed logical resolution.** `BASE_W = 480`, `BASE_H = 720`. The canvas is scaled to fit the viewport in `resize()`. Game coordinates always use the base size.
- **Main loop.** `update(dt)` advances state, `draw()` renders it, and `loop(now)` drives both via `requestAnimationFrame`.
- **Adaptive quality.** `trackPerf()` watches frame times and steps `quality` (0 full, 1 medium, 2 low) to reduce effects when the frame rate drops.
- **Difficulty.** `DIFFICULTIES` (easy / normal / hard) sets spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- **Content tables.** Enemy types (`ENEMY_TYPES`), bosses (`BOSSES`, with pattern functions in `BOSS_PATTERNS`), and background `THEMES` (one per stage) are plain data objects. Add new content there rather than hard-coding it in logic.
- **Stages.** Reaching `KILLS_PER_STAGE` kills triggers a boss warning, then `spawnBoss()` brings in the stage boss.
- **Audio.** Web Audio API, created lazily in `ensureAudio()`. Sound effects are generated procedurally (`beep`, `noiseBurst`); there are no audio files.
- **Accessibility.** An `aria-live` region (`srLive`) is updated through `announce()`. A reduced-motion mode softens screen shake and skips hit/bomb flashes; it defaults to the OS `prefers-reduced-motion` setting until the user toggles it.

## Input

- **Keyboard:** arrow keys / WASD move, Space fires, `X` / Shift drops a smart bomb, `P` / Escape pauses. Key state is tracked in `keys[e.code]`.
- **Touch:** a virtual joystick (`moveZone`), plus on-screen fire and bomb buttons. The page sets `touch-action: none`; keep touch targets usable on phones.
- **Mouse/pointer:** `canvasPointFromEvent()` converts pointer coordinates into game space.

## Persistence

Settings and the high score use `localStorage` with the `skyfighter.` prefix:

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Best score |
| `skyfighter.muted` | `'1'` when audio is muted |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard` |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; absent means follow the OS setting |

Reads and writes currently are not wrapped in try/catch. If you touch these lines, consider guarding them, since storage can throw in private windows or with blocked site data.

## Conventions

- Plain ES2015+ JavaScript and CSS. No frameworks, no bundler, no npm dependencies.
- Keep the game self-contained in `index.html`; do not add external script or stylesheet URLs without a reason.
- Match the existing style: 2-space indentation, `const`/`let`, single quotes in JS, named helper functions, and section comments such as `// ---------- Section ----------`.
- Layout must work on phones (`viewport-fit=cover`, safe-area insets are already used in the HUD). Check touch and small-screen behavior after UI changes.
- Keep the visual theme consistent: dark page background (`#05122b`), HUD values in gold (`#ffd54f`), and the blue sky gradients from `THEMES`.

## Verifying changes

There are no automated tests. To verify a change:

1. Open `index.html` in a browser (or serve the directory) and check the console for errors.
2. Play through at least one full stage and a boss fight on each difficulty you touched.
3. Check pause/resume, bomb use, life loss, game over, and the best-score update.
4. For UI changes, check both desktop and a narrow phone-sized viewport, and test touch controls where possible.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-e3ezlz`). Do not push to other branches without permission.
- Do not open pull requests unless the user explicitly asks.
- Commit messages should be short and imperative, describing the change (existing example: `Add Sky Fighter: Raiden-style vertical shoot-em-up game`).

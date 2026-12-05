# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only game, **Sky Fighter**, is a Raiden-style vertical shoot-'em-up that runs in the browser on an HTML `<canvas>`.

- `index.html` (~1,670 lines): the entire game. HTML, CSS, and JavaScript live in one file.
- `README.md`: a one-line title. Keep it minimal unless the user asks for more.

There is no build step, no package manager, no bundler, and no test suite. Do not add any of these without asking.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server. No install step is needed.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not add external `<script>` or `<link>` dependencies. The page uses no CDN assets, and the favicon is an inline SVG data URI.
- **Mobile first.** The viewport is locked (`user-scalable=no`, `touch-action: none`). Touch controls (joystick, fire, bomb) sit alongside keyboard input. Any change to input or layout must work at phone width.
- **Persistence goes through `localStorage` with the `skyfighter.` prefix.** Current keys:
  - `skyfighter.bestScore`
  - `skyfighter.muted`
  - `skyfighter.difficulty`
  - `skyfighter.reducedMotion`

  Wrap new reads and writes in `try/catch` if they may run in private or restricted contexts, because storage access can throw there.
- **Audio is lazy.** The Web Audio context is created by `ensureAudio()` on a user gesture, not at page load. Preserve this, since browsers block autoplay audio.
- **Accessibility.** Respect `prefers-reduced-motion` (a `body.reduced-motion` class and a user toggle). Announce status changes through the existing `announce()` helper and the `srLive` live region.
- **Performance.** `trackPerf()` monitors frame time and sets a `quality` level (0 full, 1 medium, 2 low). New visual effects should scale down with this level.

## Game structure (for orientation)

The main script block starts around `index.html:426`. Key definitions:

- `DIFFICULTIES`: difficulty presets, selected via `.diffBtn` buttons.
- `KILLS_PER_STAGE` (18): kills needed to advance a stage.
- `THEMES`: per-stage visual themes.
- `ENEMY_TYPES`: enemy definitions.
- `BOSSES`: stage boss definitions. The boss bar (`#bossBarWrap`) shows while a boss is active.
- `sfx` and `beep()` / `noiseBurst()`: procedural sound effects. No audio files are used.

HUD elements (score, multiplier, weapon, hearts, bombs) are plain DOM nodes updated from the game loop. Keep them in sync with the game state when changing those systems.

## Making changes

- Read the relevant section of `index.html` before editing. The file is large, so search for the function or constant you need.
- Keep edits small and local. Do not restructure the file or rename existing globals without a reason.
- Verify changes in a browser, not just by reading the code. For gameplay, check start, scoring, stage transitions, boss fights, and game over. For layout, check a narrow phone-sized viewport as well as desktop.
- There are no automated tests. State in your summary that verification was manual, or describe exactly what you ran.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-awm8e0`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.

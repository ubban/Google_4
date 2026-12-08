# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is a single self-contained file:

- `index.html` — HTML, inline CSS, and inline JavaScript (one `<script>` block). No build step, no bundler, no external libraries, no network requests.
- `README.md` — currently a placeholder stub.

There is no package manager, no test suite, and no linter configured. Verify changes by opening `index.html` in a browser (or serving the directory with any static server) and playing the game.

## Repository layout and conventions

- Keep the game self-contained in `index.html`. Do not add frameworks, CDN scripts, or a build system unless the user asks for one.
- Keep the existing code style: 2-space indentation, single quotes in JS, and `const`/`let` (no `var`).
- Game tuning lives in constants near the top of the script. Prefer changing those over hard-coding new numbers in the update loop.

## Code map (`index.html`)

The script is wrapped in an IIFE. Roughly in order of appearance:

- **DOM references and storage keys** (~line 426–466): `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` are all `skyfighter.*` keys in `localStorage`.
- **Performance scaling** (`trackPerf`, `quality` 0/1/2): lowers effect quality when frame times degrade.
- **Difficulty table** (`DIFFICULTIES`, ~line 485): `easy`, `normal`, `hard` — controls spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- **Stage content**: `KILLS_PER_STAGE` (18), `THEMES` (six background palettes cycled by stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`, with `minStage` gating), and `BOSSES` (six bosses: VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN, each with an `hpMul`).
- **Audio**: a lazily created `AudioContext` (`ensureAudio`) with synthesized sound via `beep`, `noiseBurst`, and the `sfx` object. Audio is only started after a user gesture.
- **Input**: keyboard, touch joystick plus FIRE/BOMB buttons, and mouse drag on the canvas.
- **Rendering**: a fixed logical canvas of `BASE_W` × `BASE_H` (480 × 720), scaled to fit the window by `resize()` (capped at 1.6×).
- **Game loop**: player movement, weapons, enemy/boss AI, collisions, scoring with combo multiplier, stage progression, and HUD updates.

### Controls

| Action | Keyboard | Touch / mouse |
| --- | --- | --- |
| Move | Arrow keys or WASD | Virtual joystick / mouse move over canvas |
| Fire | Space (hold) | FIRE button / hold mouse on canvas |
| Smart bomb | X or Shift | BOMB button |
| Pause | P or Esc | Pause button (top bar) |
| Mute | — | Mute button (top bar) |
| Reduced motion | — | Motion button (top bar) |

Weapons toggle between `vulcan` and `laser` (`player.weapon`), with fire delay 0.15 s (vulcan) and 0.1 s (laser).

## Behavior that must be preserved

- **Accessibility**: respect `prefers-reduced-motion` on first load, persisted through `skyfighter.reducedMotion`. Keep the `aria-live` status region (`#srLive`) updated through `announce()`.
- **Persistence**: best score and settings are stored in `localStorage` under `skyfighter.*` keys. The current reads and writes are not wrapped in try/catch, so if you add storage use, guard it (private windows and blocked site data can throw) and keep the game playable without it.
- **Mobile layout**: keep `touch-action: none` on the game surface, the safe-area insets on the HUD, and the joystick/button layout usable at phone width.
- **Audio gating**: never start an `AudioContext` before a user gesture.

## Working agreements

- Make small, focused changes to `index.html`. Avoid reformatting unrelated sections, so diffs stay reviewable.
- When changing gameplay numbers (spawn rates, HP, scoring), note the old and new values in the commit message.
- After any gameplay change, play at least one full stage in a desktop browser and one touch-emulated session if the change touches input or layout.
- Do not commit generated files, screenshots, or local caches.

## Git

- Default development branch for this task: `claude/gifted-tesla-csqifx`. Push with `git push -u origin <branch>`.
- Do not create pull requests unless explicitly asked.
- Commit messages: short imperative summary line, then a body explaining the why when it is not obvious.

# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single HTML5 canvas page.

- `index.html` — the entire game: inline `<style>`, markup, and one inline `<script>` (~1,670 lines). No build step, no dependencies, no package manager.
- `README.md` — one-line project title.

There are no tests, no linter, and no CI configuration in the repo.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There is nothing to install or compile. Verify changes by playing the game in a browser; for UI work, check both desktop and phone-width layouts.

## Code layout inside `index.html`

The script is one IIFE-style block with these regions, roughly in order:

- **Storage keys** (`STORAGE_*`, ~line 463): `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Persisted settings live in `localStorage`; every read should tolerate missing or invalid values.
- **Tuning tables** (~lines 485–515): `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky palettes cycled per stage), `ENEMY_TYPES`, and `BOSSES`. Balance changes usually belong here rather than in the update logic.
- **Audio** (~line 548 onward): lazily creates an `AudioContext` via `ensureAudio()`. Browsers require a user gesture first, so only call it from input handlers.
- **Input** (~lines 753–865): keyboard (`keydown`/`keyup` on `e.code`), touch joystick plus FIRE/BOMB buttons, and mouse steering/firing on the canvas. Bombs are bound to `KeyX` and Shift; pause is `KeyP`/Escape.
- **Game state** (~line 865): `resetGame()` initializes score, lives, and flags.
- **Update / draw**: `update(dt)` (~line 1148) advances game state, `updateBoss(dt)` (~line 1411) drives boss patterns (`BOSS_PATTERNS`), and `draw()` (~line 1520) renders. `loop(now)` (~line 1640) runs the `requestAnimationFrame` loop and is the only entry point for per-frame work.
- **Canvas scaling**: the logical play field is `BASE_W` × `BASE_H` = 480 × 720; keep gameplay coordinates in that space and scale only at render time.

## Conventions

- Keep everything in `index.html` unless the user asks to split it. Do not add a build system or external dependencies without a clear reason.
- Preserve the existing style: `const` for tuning tables, camelCase identifiers, short inline comments only where the intent is not obvious.
- Respect `reducedMotion` and `muted` when adding effects or sounds.
- Keep the touch controls working when changing input code; the game is designed to be played on phones.
- Do not commit generated or scratch files to the repository.

## Git

- Development branch for this session: `claude/gifted-tesla-8ynn9f`. Push there with `git push -u origin <branch>`.
- Do not open pull requests unless explicitly asked.

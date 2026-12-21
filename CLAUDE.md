# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game.

- The entire game (HTML, CSS, and JavaScript) lives in `index.html`. There is no build step, bundler, package manager, or test suite.
- `README.md` is a placeholder and carries no project documentation. Treat this file as the primary reference.
- Open `index.html` directly in a browser to run the game.

## Repository layout

```
index.html   # The whole game: markup, <style>, and one inline <script>
README.md    # Placeholder
CLAUDE.md    # This file
```

Inside `index.html`, the script is organized roughly as:

- **DOM refs** (`const canvas`, `const hudEls`, etc.) near the top of the script.
- **Storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all prefixed `skyfighter.`.
- **Tuning tables** — `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, and `KILLS_PER_STAGE`. Most balance changes belong here.
- **Audio** — a lazily created `AudioContext` (`ensureAudio`) with `beep`/`noiseBurst` primitives and a named SFX table.
- **Presentation helpers** — HUD rendering (hearts, bombs), hit flash, combo pop, stage banner, screen shake.
- **Responsive sizing** — `BASE_W = 480`, `BASE_H = 720`, scaled to the viewport (capped at 1.6×) by `resize()`.
- **Game state, update, and render loop** — the canvas game loop, entities, collisions, waves, and bosses.

## Running and verifying changes

There is no automated test or lint setup. To verify a change:

1. Open `index.html` in a browser (or serve the folder with any static server).
2. Play through at least one stage start to finish when touching gameplay, and check the boss fight if you touch bosses or waves.
3. Check the HUD and overlay at a phone-sized viewport as well as desktop, since the game supports touch controls.
4. Confirm the browser console has no errors.

If you have a headless browser available, a quick smoke test (load the page, click start, let it run a few seconds, confirm no exceptions) is a good minimal check.

## Game features to preserve

When editing, keep these behaviors working:

- **Controls**: mouse steers and clicks to fire; Arrow keys/WASD move; Space fires; X or Shift drops a bomb; P or Esc pauses. Touch uses a left-side drag joystick plus FIRE and BOMB buttons.
- **Difficulty**: easy, normal, and hard (`DIFFICULTIES`) set spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier. The choice persists in `localStorage`.
- **Weapons**: Vulcan and Laser, each with 3 power levels, upgraded through power-ups.
- **Smart bombs**: limited supply set by difficulty (`bombs` in `DIFFICULTIES`); they clear the screen and damage bosses.
- **Stages**: progress every `KILLS_PER_STAGE` kills. Each stage has a banner and a themed palette, and ends in a boss fight with a health bar.
- **Scoring**: kill-chain combo multiplier, with a best score persisted to `localStorage`.
- **Persistence**: best score, mute, difficulty, and reduced-motion preference are stored under `skyfighter.*` keys. Every `localStorage` access should stay wrapped so the game still works when storage is unavailable.
- **Accessibility**: respects `prefers-reduced-motion` (with a manual toggle), and uses a live region (`srLive`) for announcements.

## Conventions

- **Single file**: keep everything in `index.html` unless the user explicitly asks to split it. Do not introduce a build tool or framework without being asked.
- **No external dependencies**: the game uses only browser APIs and inline CSS/JS. Do not add CDN scripts or fonts without a request.
- **Balance in tables**: put tunable numbers in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- **Match the existing style**: 2-space indentation, `const`/`let`, camelCase identifiers, and UPPER_SNAKE_CASE for module-level constants and storage keys.
- **Mobile-first layout**: the page uses `touch-action: none`, safe-area insets, and a fixed viewport. Keep these intact.
- **Performance**: the render loop runs every frame. Avoid allocating per-frame objects in hot paths, and reuse the existing frame-timing helper (`trackPerf`) when investigating slowdowns.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-kik61u`). Do not push to other branches without permission.
- Do not open pull requests unless the user explicitly asks.
- Keep commits focused: one logical change per commit, with a short imperative subject line.

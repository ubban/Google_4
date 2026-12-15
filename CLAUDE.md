# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas
page (`index.html`, ~1,670 lines: inline CSS, inline JavaScript, no build step, no
dependencies). `README.md` is a placeholder and contains no setup instructions.

There is no package manager, test runner, bundler, or CI configuration in the repo.

## Repository layout

```
.
├── index.html   # The entire game: markup, <style>, and one IIFE-wrapped <script>
├── README.md    # Title only
└── CLAUDE.md    # This file
```

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server
  (e.g. `python3 -m http.server` and visit `http://localhost:8000`).
- There are no automated tests. Verify changes by playing the game in a browser. For
  headless checks, use the pre-installed Playwright/Chromium (see the environment
  notes) and watch the console for errors.
- Verify across all three difficulties and both input modes (keyboard and touch/mouse)
  when changing gameplay, and check that the page still lays out at phone width.

## Architecture of `index.html`

All game logic lives in one IIFE in the `<script>` block. Key sections, in file order:

- **DOM references and storage keys** (~lines 440–465). Persisted settings use
  `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`,
  `reducedMotion`. Every read and write should tolerate storage being unavailable.
- **Accessibility helpers**: `announce()` writes to an `aria-live` region. Reduced
  motion defaults to `prefers-reduced-motion` and can be toggled in the UI; when it is
  on, screen shake is damped and flash/pulse effects are skipped.
- **Adaptive performance** (`trackPerf`): a rolling 45-frame average steps `quality`
  between 0 (full), 1 (medium), and 2 (low), which trims particles and disables
  shadow-blur glow.
- **Tuning tables**:
  - `DIFFICULTIES` (easy / normal / hard) controls spawn rate, enemy speed, enemy fire
    chance, starting lives, starting bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE` (18) sets how many kills trigger a boss.
  - `THEMES` is six background palettes, selected by `(stage - 1) % THEMES.length`.
  - `ENEMY_TYPES` (grunt, interceptor, tank) and the boss designs (Vanguard, Behemoth,
    Specter, Dreadnought, Wraith, Titan) each have their own bullet-pattern functions
    (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`,
    `fireHomingSeeded`, `fireDoubleRing`).
- **Audio** (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`): a Web Audio synth with a
  master gain, a dynamics compressor, biquad filters, and stereo panning from `panFor(x)`.
  Audio is created lazily on the first user gesture.
- **Input**: keyboard (arrows/WASD to move, Space or hold-fire to shoot, X/Shift for a
  bomb, P/Escape to pause), a touch joystick plus fire and bomb buttons, and mouse
  steering with a reticle. Keyboard and touch take priority over mouse steering.
- **State and loop**: `resetGame()` initializes state, `update(dt)` advances the
  simulation, `draw()` renders, and `loop(now)` drives both. The canvas is a fixed
  `480×720` logical size (`BASE_W`/`BASE_H`) scaled by `resize()`.
- **Game flow**: `startBtn` begins a run, `loseLife()` and `endGame()` handle failure,
  `togglePause()` pauses, `useBomb()` clears the screen and damages bosses, and
  `applyPowerUp()` handles weapon level, bomb, and extra-life pickups.

## Conventions

- Keep the game in a single file unless the user asks for a restructure. The
  no-build, open-in-browser property is intentional.
- Keep new tuning values in the existing tables (`DIFFICULTIES`, `THEMES`,
  `ENEMY_TYPES`, boss designs) rather than scattering magic numbers.
- Any new persisted setting should use the `skyfighter.` key prefix and be wrapped in
  try/catch.
- New visual effects must respect `reducedMotion` and the `quality` tier.
- New interactive controls need a keyboard path, a touch path, and an accessible name.
- Keep the page usable at phone width (the viewport meta disables zoom; the canvas is
  scaled to fit).

## Git

- Development happens on `claude/gifted-tesla-mjgwnl`. Push there with
  `git push -u origin claude/gifted-tesla-mjgwnl`. Do not push to other branches
  without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages are written in the imperative mood and describe the gameplay or
  user-facing change, following the style of the existing history.

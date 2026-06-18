# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A clone of the classic arcade game **Asteroids**, implemented in plain HTML5 Canvas + vanilla ES6 JavaScript. No dependencies, no bundler, no build step — the entire game lives in a single file, `game.js` (~420 lines), loaded directly by `index.html`.

## Commands

There is no build, lint, or test tooling in this repo (no `package.json`). To run the game:

```bash
# Option 1: open directly
open index.html

# Option 2: local server
npx serve .
```

Then visit the printed URL (e.g. `http://localhost:3000`). Reload the page to pick up changes to `game.js` — there is no hot reload.

## Architecture

Everything is in `game.js`, organized top-to-bottom into clearly banner-commented sections (`// ── Section ───`). When making changes, keep new code in the matching section rather than appending to the end of the file.

- **Input** — `keys{}` tracks currently-held keys (used for continuous actions: rotate, thrust). `justPressed{}` / `pressed(code)` provides edge-triggered single-press semantics (used for firing and for restarting after game over), consumed once per check.
- **Utils** — `wrap(v, max)` implements toroidal wraparound (used by every moving entity's `x`/`y` so the play field has no edges); `dist`, `rand`, `randInt` are simple helpers.
- **Entity classes** — `Bullet`, `Asteroid`, `Ship`, `Particle`. Each follows the same shape: constructor sets initial physics state, `update(dt)` advances it and sets `this.dead = true` when it should be removed, `draw()` renders it via the shared module-level `ctx`. Dead entities are pruned each frame with `.filter(e => !e.dead)` in `update()` (the global game loop), not inside the class itself.
- **Asteroid sizing** — three tiers (`size` 1/2/3) drive radius, speed, and score via parallel lookup arrays `RADII`, `SPEEDS`, `POINTS` indexed by size. `Asteroid.split()` spawns two smaller asteroids at the same position when a size-2 or size-3 asteroid dies; size-1 asteroids just disappear.
- **Game state** — module-level mutable variables (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `state`, `deadTimer`) hold all game state; there is no encapsulating class. `state` is a simple string machine: `'playing' | 'dead' | 'gameover'`, branched on at the top of `update(dt)`. `initGame()` resets everything for a new game; `nextLevel()` resets per-level state when `asteroids.length === 0`.
- **Collision detection** — brute-force O(n·m) distance checks (`dist(a, b) < radiusSum`) for bullets-vs-asteroids and ship-vs-asteroids; no spatial partitioning. Fine at this entity count — don't over-engineer if extending.
- **Main loop** — `requestAnimationFrame(loop)` computes `dt` in seconds, clamped to a max of `0.05` to avoid large jumps after tab-switch/throttling, then calls `update(dt)` followed by `draw()`.
- **Canvas size** — fixed at `W = 800`, `H = 600` in `game.js`, matching the `<canvas width height>` attributes in `index.html`. If you change one, change the other.
- **Language** — all in-game UI text (HUD labels, game-over message) and code comments are in Spanish, matching the README. Keep new user-facing strings and comments consistent with that.

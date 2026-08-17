# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Quick Start

No build, no dependencies. Open `index.html` directly in a browser, or run a dev server:

```bash
npx serve .
```

Then open `http://localhost:3000`.

## Architecture

Classic arcade game: single-file (`game.js`) implements a game loop with input, update, and draw phases.

**Entity Classes** (all in game.js):
- **Ship** — player-controlled spacecraft, tracks angle/velocity/invincibility state, collision-dies and respawns
- **Asteroid** — procedurally generated irregular polygons, splits on destruction (size 3→2→1)
- **Bullet** — projectiles with TTL, wraps at canvas edges
- **Particle** — ephemeral explosion debris, fades over time

**Game State** (module-level):
- `state`: 'playing' | 'dead' | 'gameover' (dead = ship destroyed, waiting for respawn timer)
- `level`, `score`, `lives`
- Arrays: `bullets`, `asteroids`, `particles`, `ship`

**Update Loop**:
1. Handle input (arrow keys = rotate + thrust, space = shoot)
2. Update all entities (position, velocity, cooldowns)
3. Collision detection: bullet vs asteroid (splits, score), ship vs asteroid (kills)
4. Level progression: when asteroids empty, spawn next level (asteroid count = 3 + level)

**Coordinate System**:
- Canvas 800×600, toroidal wrapping (off-screen wraps to opposite edge)
- Angle convention: -π/2 = up (standard canvas rotation)

## Testing Strategy

No unit tests. Game is inherently visual—verify via browser:
- Rotation, thrust, wrapping at edges
- Bullet spawning and TTL
- Asteroid splitting (3→2→1 sizes, correct point values)
- Ship respawn invincibility (flashing)
- Level progression and asteroid spawning
- Collision detection (bullet vs rock, ship vs rock)

Run the game and play manually.

## Common Edits

- **Balance tweaks**: `const ROT`, `THRUST`, `DRAG` (ship), `SPEED` (bullets), `SPEEDS`/`RADII` (asteroids)
- **Visual adjustments**: Canvas size (800×600), font, colors (`#fff`, `#000`), line widths
- **Game feel**: Timings (`shootCooldown`, `invincible`, `ttl` values), particle counts
- **New features**: Add new entity class, update `update()` and `draw()`, add collision logic

## Language & Locale

README and in-game text are Spanish (score labels, menu strings). Keep consistent.


# Asteriods: Space's Worst Commute

The universe is mostly empty space. Unfortunately, your route is not.

A tiny Pygame asteroid shooter: steer a triangular ship, blast incoming rocks,
and try not to turn yourself into a very brief astronomy lesson.

## Get started

Requires Python 3.13 or newer.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install pygame==2.6.1
python main.py
```

Run `python main.py` from the repository root. On Windows, activate the virtual
environment with `.venv\Scripts\activate` instead.

## Controls

| Key | Action |
| --- | --- |
| `A` / `D` | Rotate left / right |
| `W` / `S` | Thrust forward / backward |
| `Space` | Fire shots |

## How the rocks work

Asteroids drift in from the edges. Shoot one and larger asteroids split into
smaller, faster problems; the smallest ones disappear when hit. Touching an
asteroid ends the run immediately. There is no score screen yet—only the
quiet judgment of space.

## Under the hood

The player, asteroids, and shots are sprites built on `CircleShape`. Pygame
groups drive updates and drawing, while `AsteroidField` periodically spawns
asteroids beyond the screen edges. Collisions use circular hitboxes, including
for the triangular ship (the triangle has lawyers).

The game writes diagnostic JSON Lines to the working directory:

- `game_state.jsonl` records sampled game state for about 16 seconds.
- `game_events.jsonl` records events such as hits and asteroid splits.

Both log files are ignored by Git. Have fun, pilot—and please keep your
insurance provider out of this.

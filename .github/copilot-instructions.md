# Repository guide

## Build and run

- Requires Python 3.13 or newer; Pygame is pinned to 2.6.1 in `pyproject.toml`.
- Install the project and its dependency with `python -m pip install -e .`.
- Start the game from the repository root with `python main.py`.
- There are no test files or configured test, lint, or build commands. Run the game with `python main.py` for a basic runtime check.

## Architecture

- `main.py` initializes Pygame, owns the window and event loop, and runs the frame cycle: process events, calculate delta time, clear the screen, update and draw the player, then flip the display.
- Entities are Pygame sprites. `CircleShape` (`circleshape.py`) owns common position, velocity, and radius state; `Player` (`player.py`) provides triangle geometry, drawing, and keyboard-driven rotation. Keep shared sprite state in the base class and entity-specific behavior in subclasses.
- `constants.py` is the shared source for display dimensions, player radius, line width, and turn speed.
- `logger.py` writes sampled state and event JSON Lines to paths relative to the process working directory. State logging inspects the caller's local variables, so keep `log_state()` in a frame where the screen and game objects to inspect are local. It serializes sprites using attributes such as `position`, `velocity`, `radius`, and `rotation`; renaming or moving these can affect logged fields.

## Repository-specific conventions

- Sprite subclasses can declare a class-level `containers` tuple of Pygame groups; `CircleShape` registers instances in those groups during initialization when the attribute is present.
- `log_state()` samples once per 60 calls (nominally once per second at 60 FPS) and stops after 16 seconds' worth of frames. `game_state.jsonl` is ignored by Git.

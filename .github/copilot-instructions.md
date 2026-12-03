# Repository guide

## Build and run

- Requires Python 3.13 or newer; Pygame is pinned to 2.6.1 in `pyproject.toml`.
- Install the project and its dependency with `python -m pip install -e .`.
- Start the game from the repository root with `python main.py`.
- There are currently no test files or configured test/lint commands.

## Architecture

- `main.py` is the entry point: it initializes Pygame, owns the window/event loop, and coordinates drawing.
- Game entities are Pygame sprites. `CircleShape` in `circleshape.py` provides shared position, velocity, and radius state; entity subclasses such as `Player` define their own geometry and behavior.
- `constants.py` is the shared source for display dimensions and entity/rendering values.
- `logger.py` records sampled game state and events as JSON Lines in the process working directory. State logging inspects the caller's local variables and serializes sprites by attributes such as `position`, `velocity`, `radius`, and `rotation`; keep that call context and those attribute names in mind when changing game-loop or entity code.

## Repository-specific conventions

- Sprite subclasses can declare a class-level `containers` tuple of Pygame groups; `CircleShape` registers instances in those groups during initialization when the attribute is present.
- Keep shared sprite state in `CircleShape` and entity-specific drawing/update behavior in the entity subclass.
- `log_state()` samples once per second at 60 FPS and stops after 16 seconds. Log files are relative to the current working directory; `game_state.jsonl` is ignored by Git.

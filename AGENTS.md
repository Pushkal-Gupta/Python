# AGENTS.md

## Project

Pure Python programs focused on algorithms and logic. Currently one: `Solitaire.py`, a single-file terminal Klondike Solitaire. The core rule: no external libraries, standard library only, runnable as one file.

## Setup and commands

Python 3, nothing to install.

```bash
python Solitaire.py          # run the game (capital S; the README says solitaire.py)
python -m py_compile Solitaire.py   # quick syntax check
```

No tests, linter config, or build step.

## Layout

- `Solitaire.py`: everything. Classes `Card`, `Deck`, `Tableau`, `StockWaste`, `Foundation`; helpers `printValidCommands()`, `printTable()`, `browniePoints()`; the input loop under `if __name__ == "__main__":`.
- `README.md`: description, run instruction and the list of player commands.
- `LICENSE`: MIT.

## Conventions

- Standard library only; the file imports `random` and nothing else.
- Cards are `Card(value, suit)` with values 1 to 13 and suits `"C"`, `"D"`, `"H"`, `"S"`. Tableau columns are 0-indexed internally and 1-indexed in commands.
- Move methods return `True` on success and `False` on an illegal move; the main loop prints an error on `False`.
- Commands are lower-cased and have spaces stripped before matching (`wt 3` becomes `wt3`).
- Naming is mixed (`isBelow`, `canAttach` alongside `flip_card`, `stock_to_waste`). Match the style of the surrounding code; do not mass-rename.
- 4-space indentation, `%` string formatting in existing code.

## Rules / don't

- Do not add third-party imports or a requirements file.
- Keep the game a single runnable file.
- `bp` is an undocumented command that calls `browniePoints()`. Do not remove it or document it without being asked.
- If you add or change a player command, update `printValidCommands()` and the README Commands list together.
- Do not rename `Solitaire.py`.

## Before you finish

```bash
python -m py_compile Solitaire.py
python Solitaire.py
```

Play through the commands your change touches, including rejected moves and bad input (unknown command, non-numeric or out-of-range column). The deck is unseeded, so play more than one game if the change depends on the deal.

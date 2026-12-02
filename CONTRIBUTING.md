# Contributing to Python Algorithms in Action

This repository holds pure Python programs focused on algorithms and game logic. Right now it contains one program, `Solitaire.py`, a terminal version of Klondike Solitaire built with core Python only.

## What contributions are welcome

- Bug fixes in the game rules or state handling (illegal moves allowed, legal moves rejected, wrong win detection).
- Better handling of bad input, for example a command with a non-numeric column.
- Clearer help text, comments and README fixes.

Open an issue first for:

- New programs. The README says more will be added over time; agree on scope before writing one.
- Changes to the command set or how the game is played.
- Large refactors of the classes in `Solitaire.py`.

## Setup

You only need Python 3. There is nothing to install: no external libraries is the rule for this repository.

```bash
git clone https://github.com/Pushkal-Gupta/Python.git
cd Python
python Solitaire.py
```

Note that the file is `Solitaire.py` with a capital S. The README's `python solitaire.py` only works on case-insensitive file systems.

## Checking a change

There are no automated tests. Check a change by playing it:

1. Run `python Solitaire.py`.
2. Exercise every command your change touches (`mw`, `wf`, `wt #`, `tf #`, `tt #1 #2`, `h`, `q`), including moves that should be rejected.
3. Try bad input too (an unknown command, a column out of range) and make sure the game prints an error instead of crashing.

The deck is shuffled with `random.shuffle` and no fixed seed, so each game is different. Describe the moves you tried in the pull request.

## Making a change

1. Fork the repository and create a branch from `main`.
2. Keep the pull request small and focused on one thing.
3. In the description, say what changed and how you checked it. Link the issue if there is one.

Repository rules:

- Keep the zero-dependency rule. Standard library only (the game uses `random` and nothing else).
- Keep it runnable as a single file with `python Solitaire.py`.
- If you add or change a command, update both `printValidCommands()` and the Commands list in the README.

## Reporting bugs

Open an issue with:

- Your OS and Python version (`python --version`).
- The sequence of commands you typed, and the board printed before the failing move if you have it.
- What happened, what you expected, and the full traceback if it crashed.

## License

By contributing, you agree that your contributions will be licensed under the same license as
this project (see [LICENSE](LICENSE)).

# Python learning exercises

A collection of standalone Python practice scripts covering programming fundamentals, functions, object-oriented programming and small data-handling examples.

## Topics represented in the repository

- Variables, expressions, conditionals and loops
- Functions, parameters, return values and reusable code
- Classes, constructors, inheritance and exceptions
- Strings, dictionaries, lists, matrices and number conversions
- Small examples such as temperature classification and Fibonacci sequences
- Data-visualisation snippets using Matplotlib, NumPy and Seaborn

The repository contains individual exercise files rather than one installable Python package.

## Run an exercise

Use Python 3.10 or later. From the repository root, run a selected script by quoting its filename when it contains spaces:

```bash
python "CWM - Function.py"
python "2d list using matrix.py"
```

Check each script's imports before running it. The visualisation examples in this README use optional third-party packages:

```bash
python -m pip install matplotlib numpy seaborn
```

There is no shared dependency lockfile or automated unit-test suite at present. Treat each file as a separate learning exercise and verify its inputs and expected output before reuse.

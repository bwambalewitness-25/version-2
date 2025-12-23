# SimpleCalc

A small, self-contained Python calculator library and command-line interface (CLI) that parses and evaluates arithmetic expressions safely (no `eval`/`exec`). Supports:

- +, -, *, /, ^ (power)
- Parentheses
- Unary minus (e.g., `-3 + 5`)
- Floats and integers
- REPL or single-expression CLI

Requirements: Python 3.8+

Quickstart:

1. Create a virtual environment and install (optional):
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # macOS/Linux
   .venv\Scripts\activate      # Windows
   pip install -e .
   ```

2. Evaluate a single expression:
   ```bash
   simplecalc "1 + 2 * (3 - 4) / 2"
   # or
   python -m calc.cli "2^3 + 1"
   ```

3. Start interactive REPL:
   ```bash
   simplecalc
   # or
   python -m calc.cli
   ```

Run tests (requires pytest):
```bash
pip install pytest
pytest
```

Design notes:
- Uses a tokenizer + shunting-yard algorithm to convert infix to RPN, then evaluates RPN.
- Unary minus is handled explicitly.
- Division-by-zero and malformed expressions raise clear exceptions.
# Contributing to rl-kuka-arm

Thanks for contributing.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Quick Validation

Run a syntax pass before opening a pull request:

```bash
python -m py_compile code/dqn/kuka_dqn.py code/a2c/test_a2c.py code/sac/kuka_sac_test.py
```

## Guidelines

- Keep pull requests focused to one objective.
- Document algorithm, seed, and environment parameters used for reported results.
- Avoid committing large generated binaries when summaries are sufficient.
- Update `README.md` when entry-point scripts or setup requirements change.

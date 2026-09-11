# Mastering Robotic Arm Manipulation with Deep Reinforcement Learning

This repository studies robotic arm manipulation in PyBullet using four RL
families: A2C, DQN, PPO, and SAC. The objective is to compare sample
efficiency, stability, and task completion behavior in a Kuka grasping
environment.

Project metadata: [CONTRIBUTING.md](CONTRIBUTING.md) · [CITATION.cff](CITATION.cff) · [LICENSE](LICENSE)

![kuka-arm](kuka_grasp.gif)

## Environment Summary

- simulator: PyBullet Kuka diverse object environment
- observations: image-based state (RGB frames)
- action space: arm-motion control actions
- reward signal: sparse grasp/lift objective

## Repository Layout

- `code/dqn/`: DQN implementation and experiments
- `code/a2c/`: A2C implementation and parallel training experiments
- `code/sac/`: SAC implementation and tests
- `code/ppo/`: PPO notebooks and experiments
- `results/`: generated training artifacts
- `_archive/` and `graveyard/`: historical experiments

## Quick Start

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Run one representative training script:

```bash
python code/dqn/kuka_dqn.py
```

Alternative entry points:

```bash
python code/a2c/test_a2c.py
python code/sac/kuka_sac_test.py
```

## Reproducibility Notes

- Results can vary across hardware, CUDA versions, and PyBullet/Gym versions.
- Use a pinned virtual environment and record package versions for comparisons.
- Most PPO/A2C/SAC experiments were also explored in notebooks under `ppo/`,
  `a2c/`, `sac/`, and `_archive/`.

## Research Direction

Ongoing analysis focuses on:

- sample-efficiency tradeoffs across algorithms
- policy stability across random seeds
- robustness to object variation and perturbations
- comparative training cost and convergence behavior

## References

- [Project inspiration](https://github.com/mahyaret/kuka_rl/tree/master)
- [A2C/A3C paper](https://arxiv.org/abs/1602.01783)
- [DQN paper](https://arxiv.org/abs/1312.5602)
- [SAC paper](https://arxiv.org/abs/1801.01290)
- [PPO paper](https://arxiv.org/abs/1707.06347)

# rl-kuka-arm

Deep reinforcement learning for robotic grasping in PyBullet. The repository
compares four algorithm families (A2C, DQN, PPO, SAC) on the PyBullet
`KukaDiverseObjectEnv` grasping task, looking at sample efficiency, training
stability and task completion. The project builds on
[mahyaret/kuka_rl](https://github.com/mahyaret/kuka_rl/tree/master).

![kuka-arm](kuka_grasp.gif)

Environment summary:

- simulator: PyBullet `KukaDiverseObjectEnv` (random objects in a tray)
- observations: RGB camera frames (48 x 48 x 3)
- actions: discrete arm motions (DQN) or a 5-D continuous action (A2C)
- reward: sparse, 1 for a successful grasp and lift, else 0; episodes are 20 steps

## Install

Verified on Linux with Python 3.10, CPU only. `gym==0.21.0` has packaging
metadata that current pip and setuptools reject, so it is installed first
with older build tools:

```bash
python3.10 -m venv .venv
source .venv/bin/activate
pip install "pip==24.0" "setuptools==65.5.0" "wheel==0.38.4"
pip install --no-build-isolation gym==0.21.0
pip install -r requirements.txt
```

`requirements.txt` pins the versions that were tested. It also pins
`setuptools==80.9.0`, because `pybullet_envs` imports `pkg_resources`, which
setuptools 81 removed.

## Minimal run

DQN, three episodes (about 10 seconds on CPU):

```bash
NUM_EPISODES=3 python code/dqn/kuka_dqn.py
```

Expected output ends with `Average Score: ...` and `Elapsed time: ...`.
TensorBoard logs go to `code/dqn/runs/`.

A2C with 8 parallel environments, two training seasons (about 4 minutes on a
4-core CPU):

```bash
SEASONS=2 python code/a2c/test_a2c.py
```

Expected output ends with `Average Score: ...`. A CSV log and a checkpoint are
written to `code/results/a2c/`. The script starts `2 x CPU count` environment
processes.

## Reproducing results

- DQN: `python code/dqn/kuka_dqn.py` trains until the 100-episode success
  rate exceeds 50 percent (the episode cap defaults to 10 million). `SEED`
  sets the random seed (default 0). The best model is saved to
  `code/dqn/models/kuka_policy_dqn.pth`.
- A2C: `python code/a2c/test_a2c.py` trains for up to 1,000,000 seasons or
  until the mean score exceeds 50. The policy network is seeded; the
  environments and action noise are not.
- PPO: notebooks only, in `code/ppo/` and `ppo/`. Not run in this check.
- SAC: `code/sac/kuka_sac_test.py` does not run as written. Its networks are
  MLPs that expect a flat vector, but the environment returns images, and the
  default replay buffer (1M image transitions) needs about 100 GB of RAM.
  The notebooks in `sac/` and `code/sac/pendulum_sac.ipynb` were not run.

Not verified: full-length training runs, GPU runs, the notebooks, and the
saved checkpoints (`*.pt`) in `a2c/`, `dqn/` and `ppo/`. Results can vary
across hardware, CUDA, PyBullet and Gym versions.

## Repository layout

```
code/dqn/     DQN script, notebook and notes (dqn_description.md)
code/a2c/     A2C script with parallel environments, notebook and notes
code/ppo/     PPO notebooks, a saved policy and notes
code/sac/     SAC script (see above), Pendulum SAC notebook and notes
a2c/ dqn/ ppo/ sac/   later notebook versions with their CSV logs and checkpoints
results/      figures
_archive/ graveyard/  earlier experiments (Franka Panda, pick and place, URDFs)
```

## References

- [Project inspiration: mahyaret/kuka_rl](https://github.com/mahyaret/kuka_rl/tree/master)
- [A2C/A3C](https://arxiv.org/abs/1602.01783)
- [DQN](https://arxiv.org/abs/1312.5602)
- [SAC](https://arxiv.org/abs/1801.01290)
- [PPO](https://arxiv.org/abs/1707.06347)

## Citation

See [CITATION.cff](CITATION.cff). Contribution notes are in
[CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).

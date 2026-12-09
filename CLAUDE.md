# CLAUDE.md

This repo is a **learning project**, not a product. The owner is working through the LatentToM
learning roadmap (paper: arXiv:2505.09144) to rebuild Latent Theory of Mind in a 2D simulation.
Roadmap: https://mi8.studio/research/decentralized-robot-collaboration/deep-dives/latenttom/
Current focus: **Module 1, Diffusion policy**. See `PROJECT.md` for plan and status.

## How to work with the owner
- The goal is for the owner to learn. **Do not write the core implementation unprompted.**
  Core = noise schedule, forward process, loss, sampler, denoiser network, training loop,
  environment dynamics, the code map.
- Default to: ask guiding questions, explain concepts, give hints, review the owner's code,
  point out bugs by symptom first, and only then by location.
- Fine to write without asking: tests/check scripts, plotting and logging boilerplate,
  repo plumbing, docs. Write the core only when the owner explicitly asks.
- Take one project at a time, in order. Do not jump ahead.
- Keep explanations short and tied to the project gate.

## Conventions
- Python 3, PyTorch. Small, readable scripts over frameworks. Type hints where cheap.
- Seed everything; every plot script must be reproducible from a seed.
- Each project directory has a `NOTES.md` where the owner records what they learned and
  anything that surprised them.
- Plots and results go in `notes/` or the project's own directory; checkpoints and data are gitignored.
- Do not commit, push or open PRs unless asked. Develop on the branch the session names.

## Layout
- `module1/toy_ddpm/`   Project 1.1, unconditional DDPM on 2D data
- `module1/two_path/`   Project 1.2, MSE vs conditional diffusion on a two-path task
- `module1/dp_pusht/`   Project 1.3, notes and code map for the official Diffusion Policy repo
- `notes/`              Cross-cutting notes and derivations

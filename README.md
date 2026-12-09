# latent-tom-learning

Working through the LatentToM learning roadmap: rebuilding Latent Theory of Mind
([arXiv:2505.09144](https://arxiv.org/abs/2505.09144)) in a 2D simulation, one module at a time.

Roadmap: https://mi8.studio/research/decentralized-robot-collaboration/deep-dives/latenttom/

## Status
Module 1 (Diffusion policy) in progress. See [PROJECT.md](PROJECT.md).

## Layout
| Path | Contents |
|---|---|
| `module1/toy_ddpm/` | 1.1 Toy DDPM on 2D data |
| `module1/two_path/` | 1.2 MSE vs diffusion on a two-path task |
| `module1/dp_pusht/` | 1.3 Official Diffusion Policy on Push-T, plus code map |
| `notes/` | Derivations and cross-cutting notes |

## Setup
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

`CLAUDE.md` describes how Claude Code is used here: as a tutor and reviewer, not an implementer.

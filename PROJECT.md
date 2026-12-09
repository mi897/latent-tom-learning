# Project plan: LatentToM Module 1, Diffusion policy

Source: roadmap page above (about 12 h). Hour counts are the roadmap author's estimates.
Module 1 is independent of Modules 2 and 4; Module 3 needs 1 and 2.

## Gate
Explain why the MSE model drives straight into the obstacle while diffusion commits to one
side, and show it in project 1.2.
Own success criterion (the roadmap gives none for this module, adjust as needed):
diffusion >= 90% success on the two-path task, MSE clearly worse, failure visible in plots.

## Concepts to be able to derive
- [ ] Forward noising: x_k = sqrt(abar_k) x_0 + sqrt(1 - abar_k) eps, and why the closed form matters
- [ ] Noise-prediction loss: E || eps - eps_theta(x_k, k, o) ||^2
- [ ] Sampling (DDPM), then DDIM for fewer steps
- [ ] Conditioning on observation o and noise level k
- [ ] Action chunking: predict a horizon, execute a few, re-plan
- [ ] Why MSE regression averages modes

## Projects
| # | Project | Est. | Status |
|---|---|---|---|
| 1.1 | Toy DDPM on two-moons / swiss-roll. Deliverable: samples plotted over true data | 3 h | not started |
| 1.2 | Conditional action diffusion vs MSE; point agent, central obstacle, demos go left or right half the time. Deliverable: trajectory plots + success rates | 4 h | not started |
| 1.3 | Read and run official Diffusion Policy on Push-T low-dim. Deliverable: one-page code map (`module1/dp_pusht/code_map.md`) | 5 h | not started |

## Open decisions
- Compute for 1.3 (GPU access)?
- Weekly pace (roadmap assumes about 8 h/week)?

## Log
- 2026-12-09: repo scaffolded.

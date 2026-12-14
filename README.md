# Entanglement diagnostics of stochastic-resetting steady states

Data accompanying the paper *Entanglement diagnostics of stochastic-resetting steady states: theory and measurement on superconducting qubits*, by Jakob Murauer, Sabine Tornow, Manas Kulkarni, Eli Barkai, Satya N. Majumdar and Monalisa Singh Roy.

Preprint: [arXiv:2610.40638](https://arxiv.org/abs/2610.40638)

## The paper

Quantum processors can reset all their qubits together to a fixed state in the middle of a circuit. Applied at random times, with a fixed probability p per step, such resets drive the qubits into a nonequilibrium stationary state. On hardware this state is reconstructed from many runs, which differ in the time since their last reset. The paper asks how much entanglement the stationary state retains and what it records about the reset history. It studies the transverse-field Ising model with closed-form results for two qubits, exact calculations for chains of up to 12 qubits, and measurements on the IBM processor ibm_pittsburgh.

- The difference between the entropy of the averaged reduced state and the trajectory-averaged entropy, the Jensen gap, equals the Holevo information that a subsystem holds about the time since the last reset. It is bounded by h(p)/p, the entropy of the reset-age distribution.
- A coherence between two energy levels survives the averaging when their phase difference per step, (E<sub>i</sub> − E<sub>j</sub>)T, is an integer multiple of 2π. The same condition sets resonances in the return times of monitored quantum systems, and the reset state decides which resonances appear.
- On ibm_pittsburgh both entropies follow the noiseless predictions with no fitted parameter, while the concurrence lies below its prediction. A depolarizing model with one fitted strength, 1.56 × 10<sup>−3</sup> per step, captures the difference.
- For a Bell-state reset, the half-chain Jensen gap grows with chain length up to N = 12.
- The reset times are recorded classically, so the trajectory-averaged entropy is obtained without postselection.

## Data

Each folder `data/figure_N` holds the values plotted in Fig. N of the paper as CSV files, with the columns and their units named in the first line. Entropies are in bits.

| Figure | Content |
|---|---|
| 1 | Populations against the number of steps for the product-state reset at α = 3.2 and p = 0.1, with and without resets |
| 2 | Trajectory-averaged entropy, averaged-state entropy and Jensen gap in the (Ω, J) plane for the product-state reset at p = 0.1 |
| 3 | The same three quantities for the Bell reset |
| 4 | Both entropies and the concurrence against α at Ω = 1 for the Bell reset at p = 0.05, 0.35, 0.65 and 0.95: exact curves and ibm_pittsburgh tomography |
| 5 | Half-chain Jensen gap at N = 12 against α for both reset states at p = 0.35 and 0.65 |
| 6 | Half-chain Jensen gap against N from 2 to 12 at α = 0.2 and 2.0 for p = 0.05, 0.1, 0.35 and 0.65 |
| 7 | Concurrence at p = 0.05: noiseless theory, the fitted depolarizing model and the ibm_pittsburgh data |

## Citation

If you use these data, please cite the paper:

```bibtex
@misc{2026_Murauer_entanglement,
  author        = {Murauer, Jakob and Tornow, Sabine and Kulkarni, Manas and Barkai, Eli and Majumdar, Satya N. and Singh Roy, Monalisa},
  title         = {Entanglement diagnostics of stochastic-resetting steady states: theory and measurement on superconducting qubits},
  year          = {2026},
  eprint        = {2610.40638},
  archivePrefix = {arXiv},
  url           = {https://arxiv.org/abs/2610.40638}
}
```

## Licence

The data are released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0).

## Contact

Jakob Murauer, jakob.murauer@unibw.de
Monalisa Singh Roy, monalisasroy@gmail.com

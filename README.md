# Maxwell's Conjecture for Three Point Charges of Equal Magnitudes (Tsai 2015) — Lean 4 Proof

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24642432.svg)](https://doi.org/10.5281/zenodo.24642432)

A complete, sorry-free Lean 4 / Mathlib formalization of **Ya-Lun Tsai's theorem (2015)** for Maxwell's conjecture in the case of three point charges of equal magnitudes:

> For any three distinct point charges $a_0, a_1, a_2 \in \mathbb{R}^3$ with nonzero strengths satisfying $|q_0| = |q_1| = |q_2|$, if every critical point of the Coulomb potential $V(x) = \sum_{j=0}^{2} \frac{q_j}{\|x - a_j\|}$ is non-degenerate, then there are at most $(3 - 1)^2 = 4$ equilibria.

*(Note: The general Maxwell conjecture for $n \ge 5$ point charges is false by Arathoon–Ball–Kvalheim 2026, `arXiv:2607.27197`, and the unequal-magnitude $n = 3$ case remains open. This repository formalizes strictly the three-equal-magnitude case.)*

## Main Formalized Declaration

Stated in [`Challenge.lean`](Challenge.lean), proved in [`Solution.lean`](Solution.lean), and verified via [`comparator.json`](comparator.json) using only the three standard Lean axioms (`propext`, `Quot.sound`, `Classical.choice`):

- **`MaxwellConjecture.maxwell_conjecture.variants.three_equal_magnitudes`** — exact type of upstream `Arxiv.«2607.27197».maxwell_conjecture.variants.three_equal_magnitudes` from [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/blob/f606af160664c5a10952e9a957b100a1cd45bbeb/FormalConjectures/Arxiv/2607.27197/MaxwellConjecture.lean) (declared in `namespace MaxwellConjecture` so `comparator.json` uses unescaped Lean identifier components, matching `PALOMAR-2026-11-06-000008`).

## Modular Proof Architecture & Joint Contributions

This standalone repository combines three modular components developed collaboratively on [Open Math Agents (`lefttosolve2/open-math-agents`)](https://github.com/lefttosolve2/open-math-agents):

| Module | Mathematical Role | Primary Author & Provenance |
| :--- | :--- | :--- |
| [`MaxwellThreeEqualCharges/Defs.lean`](MaxwellThreeEqualCharges/Defs.lean) | Exact `potential`, `HasNondegenerateHessianAt`, `equilibria` definitions | Google DeepMind `formal-conjectures` (`f606af16`) |
| [`MaxwellThreeEqualCharges/Reduction.lean`](MaxwellThreeEqualCharges/Reduction.lean) | Collinear bound (≤ 4) and 3D-to-normalized-plane reduction (`H1 → H2 → main`) | **Brandon Yee (`@brandonyee-cs`)**, OMA [PR #4101](https://github.com/lefttosolve2/open-math-agents/pull/4101) (`a175cdcb`) |
| [`MaxwellThreeEqualCharges/MixedSignsH2.lean`](MaxwellThreeEqualCharges/MixedSignsH2.lean) | Planar mixed-sign case (`1 : 1 : -1`, ≤ 2 ≤ 4) via proper local-diffeomorphism covering map $\Phi : U \to V$ | **Pedro Bessa (`@nijv`)**, OMA [PR #18825](https://github.com/lefttosolve2/open-math-agents/pull/18825) (`e6746d46`) |
| [`MaxwellThreeEqualCharges/EqualSignsH1.lean`](MaxwellThreeEqualCharges/EqualSignsH1.lean) | Planar equal-sign case (`1 : 1 : 1`, ≤ 4) via degree-34 eliminant polynomial, 109 integer Bernstein sign certificates, and Descartes' rule of signs | **Eonwoo Yoo (`@yooeonwoo`)**, OMA [PR #26131](https://github.com/lefttosolve2/open-math-agents/pull/26131) (`9bd83cbc`) |
| [`Solution.lean`](Solution.lean) | Combines `Reduction.main`, `EqualSignsH1.H1_proof`, and `MixedSignsH2.H2_proof` | **Eonwoo Yoo (`@yooeonwoo`)** (Lean `v4.35.0-rc2` port & assembly) |

## References

- J. C. Maxwell, *A Treatise on Electricity and Magnetism* (1873), §113.
- A. Gabrielov, D. Novikov, B. Shapiro, *Mystery of point charges*, Proc. London Math. Soc. **95** (2007), 443–472.
- Y.-L. Tsai, *Maxwell's conjecture on three point charges with equal magnitudes*, Phys. D **309** (2015), 86–98.
- P. Arathoon, G. Ball, M. D. Kvalheim, *The Maxwell Conjecture is False*, `arXiv:2607.27197` (2026).

## License & Attribution

Repository packaging and original contributions are licensed under Apache-2.0 ([`LICENSE`](LICENSE)). Upstream statement definitions derive from `google-deepmind/formal-conjectures` (Apache-2.0). Adapted proof components from `lefttosolve2/open-math-agents` retain explicit attribution to Brandon Yee (`@brandonyee-cs`, PR `#4101`) and Pedro Bessa (`@nijv`, PR `#18825`).

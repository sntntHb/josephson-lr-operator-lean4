# Resolution of Open Problem 6 on the Josephson Parabolic Integro-Differential Operator $\mathcal{L}_R$ (`arXiv:1509.03054v2`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR_%234805-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4805)
[![Verify Lean 4](https://github.com/sntntHb/josephson-lr-operator-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/josephson-lr-operator-lean4/actions/workflows/verify.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25076099.svg)](https://doi.org/10.5281/zenodo.25076099)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) first-principles resolution of **Open Problem 6** (Section 4, p. 9) from M. De Angelis, *Mathematical Contributions to the Dynamics of the Josephson Junctions: State of the Art and Open Problems* (`arXiv:1509.03054v2`, `ARXP-30066`): extending the analysis of

$$
\mathcal{L}_R u \equiv u_t - \varepsilon u_{xx} + a u + b \int_0^t e^{-\beta(t-\tau)} u(x,\tau)\,d\tau
$$

from the restrictive positivity assumption $a, b, \varepsilon, \beta > 0$ to arbitrary real parameters $(a, b, \varepsilon, \beta) \in \mathbb{R}^4$.

## Main Results

1. **Exact Parameter Obstructions (`psge_positivity_impossible`, `esjj_positivity_strip_iff`):** Proves $a \cdot b \le 0$ always for PSGE (1.2), and $a > 0 \land b > 0 \iff 1 - \varepsilon^2\lambda^2/4 < \alpha\varepsilon < 1$ for ESJJ (1.8), explaining why positivity fails in both the physical ($a < 0, b > 0$) and low-shunt-resistance ($a > 0, b < 0$) regimes.
2. **Complete 4-Regime Spectral Classification (`modal_hurwitz_iff`, `hadamard_ill_posed_eps_neg`, `uniform_spectral_gap_pos`, `beta_zero_no_uniform_gap`, `beta_neg_high_freq_instability`):** Hadamard ill-posedness for $\varepsilon < 0$; exact Hurwitz characterization $a + \beta > 0 \land \beta \ge 0 \land a\beta + b > 0$ for $\varepsilon > 0$ (arbitrary signs of $a, b$); uniform spectral gap $\mu_{\text{spec}} > 0$ on $\mathcal{S} = \{\varepsilon, \beta, a+\beta, a\beta+b > 0\}$; spectral gap degeneration at $\beta = 0$; explicit exponential growth outside $\mathcal{S}$.
3. **Unified First-Principles Lyapunov Exponential Decay (`lyapEnergy_exponential_decay`, `modal_u_w_exponential_decay`, `dirichlet_shifted_exponential_decay`, `esjj_physical_negative_a_decay`, `esjj_low_shunt_negative_b_decay`, `psge_dirichlet_decay`):** Exact quadratic Lyapunov functional proving $E_k(t) \le E_k(0)e^{-2\mu t}$ uniformly across all signs of $a, b$ in $\mathcal{S}$, plus shifted Dirichlet extension covering PSGE.
4. **Full Spatial Semi-Discrete PDE Lyapunov Decay (`spatial_pde_lyapunov_decay`):** Grid-independent exponential decay $E_N(t) \le E_N(0)e^{-2\mu t}$ on an $N$-point Dirichlet grid via exact discrete integration by parts.
5. **Entire Bessel Series $\Phi_1(z)$ & Failure of Bound (3.8) (`bessel_phi1_ode_coeff`, `bessel_phi1_pos_for_neg_b`, `de_angelis_renno_bound_blowup_neg_a`):** Exact Bessel ODE recurrence, strict positivity for $b \le 0$, and exponential blow-up $\ge e^{\lvert a \rvert t}$ of De Angelis–Renno's bound (3.8) whenever $a < 0$.

*Scope note:* Completely disjoint from open spec audits `#3918` (Open Problem 2 viscosity estimate) and `#1715`.

## Files

- [`JosephsonLR.lean`](JosephsonLR.lean) — 5,304-line standalone pure Lean 4 (`Init`-only) formalization building `Q`, Cauchy `R`, `sqrt`, epsilon-delta `HasDerivAt`, Bisection Monotonicity, Taylor-series `exp`, Gronwall, and discrete IBP from scratch (17 main theorems audited to `[propext, Classical.choice, Quot.sound]`).
- [`verify_all.py`](verify_all.py) — portable stdlib-only verifier (static audit, exact rational & RK4 numerical checks, and Lean 4 compile/axiom audit).
- [`REPORT.md`](REPORT.md) — complete proof and verification summary.

## Verification

```bash
lean JosephsonLR.lean
python verify_all.py
```

Requires Lean 4 `v4.36.0` and Python 3.10+.

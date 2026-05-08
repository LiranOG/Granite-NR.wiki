# 🗂 GRANITE-Astrophysics-Suite — The Definitive Theoretical & Architectural Overview

<div align="center">

### A Compendium of Solved Physics, Kinematic Proof, and Computational Design for the Most Extreme Multi-Body Gravitational Events Ever Modeled

[![Theory](https://img.shields.io/badge/Layer_1-Analytical_Frameworks-6610f2.svg?style=flat-square&labelColor=1a1a2e)](https://github.com/LiranOG/GRANITE-Astrophysics-Suite/tree/main/01_Theoretical_Limit)
[![Engines](https://img.shields.io/badge/Layer_2-Kinematic_Engines-17a2b8.svg?style=flat-square&labelColor=1a1a2e)](https://github.com/LiranOG/GRANITE-Astrophysics-Suite/tree/main/02_Kinematic_Engines)
[![GRANITE](https://img.shields.io/badge/Layer_3-GRANITE_Engine-0056b3.svg?style=flat-square&labelColor=1a1a2e)](https://github.com/LiranOG/GRANITE-Astrophysics-Suite/tree/main/03_GRANITE_Engine)
<br>
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.19502265-367bbd.svg?style=flat-square)](https://doi.org/10.5281/zenodo.19502265)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--8035--1308-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0008-8035-1308)

</div>

---

## I. The Vision: Breaking the $10^{53}$ Erg Ceiling

### 1.1 The Question That Started Everything

The GRANITE project was born from a single, unreasonably ambitious question: *What is the most powerful astrophysical event the laws of physics permit?*

The observational record provides a definitive upper bound. The most luminous sustained energy source known to astronomy is the relativistically beamed quasar — a supermassive black hole of $10^8$–$10^{10}\,M_\odot$ accreting at near-Eddington rates, sustaining jet luminosities of $\sim10^{47}$ erg/s over cosmological timescales, radiating a lifetime-integrated energy budget on the order of:

$$E_{\text{quasar}} \sim 10^{53} \text{ erg}$$

This is the **quasar ceiling** — the empirical upper bound on violent, sustained energy release in the observable universe. For decades, it was treated as the terminus of astrophysical extremity. No known mechanism, no observed phenomenon, no theorized single-object process could break it.

### 1.2 The B5_STAR Breakthrough

The ceiling was shattered — not by observation, but by rigorous analytical construction.

The scenario designated **B5_STAR** consists of five supermassive black holes of $10^8\,M_\odot$ each, arranged at the vertices of a regular gravitational pentagon at one parsec separation, accompanied by two ultra-massive stars of $4300\,M_\odot$ in the interior, undergoing **simultaneous radial coalescence** — total head-on infall with zero angular momentum.

The analytical results, derived in closed form before any computational infrastructure existed:

| Observable | Value | Origin Framework |
|-----------|-------|-----------------|
| GW energy (merger cascade) | $E_{\text{GW}} \approx 1.27\times10^{62}$ erg | SYNAPSE |
| GW energy (coherent infall) | $E_{\text{GW}}^{(\text{infall})} \approx 8.93\times10^{61}$ erg | PRISM |
| AGN jet energy ($10^8$ yr) | $E_{\text{AGN}} \approx 2.25\times10^{65}$ erg | SYNAPSE (BZ) |
| Final remnant mass | $M_f \approx 4.29\times10^8\,M_\odot$ | SYNAPSE |
| Final remnant spin | $a_f^{\ast} = 0.857$ | SYNAPSE |

The total multi-channel energy budget exceeds $10^{65}$ erg — **eleven orders of magnitude** above the quasar ceiling. This was not a speculative extrapolation; it was a closed-form derivation from first principles, obeying every conservation law, every stability criterion, and every constraint imposed by general relativity and nuclear physics.

### 1.3 Why It Matters

The B5_STAR scenario is not hypothetical exotica. Galaxy mergers in the densest nuclei produce precisely the kind of multi-SMBH configurations it describes. The scenario is **astrophysically inevitable** — it simply had never been computed because no analytical framework existed to formulate it and no numerical engine existed to simulate it.

Both were built. The theoretical framework is the [GRANITE Astrophysics Suite](https://github.com/LiranOG/GRANITE-Astrophysics-Suite). The numerical engine is this repository — [GRANITE](https://github.com/LiranOG/Granite-NR-NR-NR).

---

## II. The Three Pillars: Architecture of Provenance

The GRANITE Astrophysics Suite is organized into three chronologically ordered layers — not as a filing convention, but as a **guarantee of intellectual provenance**. Each layer was completed before the next was begun. The arrow between them is not aspirational; it is an auditable record of execution order.

### Pillar I — `01_Theoretical_Limit/` · The Era of Pure Calculation

**What it contains:** Seven peer-review-grade analytical manuscripts. Five interlocking frameworks. Every equation closed before implementation began.

**What it proves:** That the complete physics of the B5_STAR (Septad) and NEXUS (Octad) scenarios was solved analytically — in closed form, on paper — to the absolute limit of analytical tractability, before any numerical infrastructure was conceived.

**The Immutable Law:**
> No module was designed until a derivation specified its necessity.
> No architecture was chosen until the mathematics demanded it.
> No code was written until every observable had a quantitative analytical prediction.

**Scope:** The manuscripts span two research scenarios separated by the Compactness Barrier $\mathcal{C} = R_{\ast}/R_s$:

- **ENAE-7 Septad** (vacuum GR, $\mathcal{C} = 0$): Five $10^8\,M_\odot$ SMBHs in a $\mathbb{Z}_5$-symmetric pentagon — pure spacetime curvature, gravitational-wave dominated.
- **ENAE-8 Octad** (hydrodynamic, $\mathcal{C} \gg 1$): Eight tri-species objects (3 NS + 2 WR + 5 UMS) — tidal disruption, nuclear burning, neutrino emission, pair-instability supernovae.

---

### Pillar II — `02_Kinematic_Engines/` · The Laboratory of Interactive Proof

**What it contains:** Twenty-six browser-native HTML/JavaScript engines. Real-time physics at 60 fps. The experimental apparatus of a theorist who built his own instruments.

**What it proves:** That every analytical prediction from Layer 1 was interactively explored, stress-tested, and validated through real-time kinematic simulation — before the C++ engine existed to provide formal validation.

**Engine families:**

| Family | Count | Physics Domain |
|--------|-------|---------------|
| PRISM / SYNAPSE / AUE / GRANITE Spec | 4 | Pentagon SMBH vacuum GR |
| ECLIPSE | 3 | Progressive N-body integrators |
| VORTEX | 7 | Full 3D WebGL N-body + GW inspiral |
| ASTRAL / CHRONOS / CONFLUENCE / GENESIS | 5 | Pre-merger approach-phase dynamics |
| NEXUS / O.M.E.G.A. / PROMETHEUS / OCTAD | 7+ | Post-merger cascade, PISN, EMRI |

The crown jewel — **VORTEX ETERNITY** — implements 4th-order Hermite predictor-corrector integration with Kahan compensated summation, Lense-Thirring frame-dragging, mass-defect mergers, tidal disruption events, GLSL gravitational lens rendering, and gravitational wave audio sonification. It is now the designated visualization frontend for GRANITE's HDF5 simulation outputs.

---

### Pillar III — `03_GRANITE_Engine/` · The Genesis Archive

**What it contains:** The definitive intellectual chronicle of how the C++ engine was conceived, justified, and demanded into existence — and the links to the production engine itself.

**What it proves:** That the GRANITE engine's architecture — CCZ4 spacetime evolution, Valencia GRMHD, M1 radiation transport, block-structured AMR — was not an engineering judgment call but a **requirements specification** derived line-by-line from the documented failure modes of the analytical stack.

**The C++ engine resides at:** [github.com/LiranOG/Granite-NR-NR-NR](https://github.com/LiranOG/Granite-NR-NR-NR) — v0.6.7, 107 tests across 20 suites, 100% pass rate.

**The Genesis Archive resides at:** [THE GENESIS OF GRANITE](https://github.com/LiranOG/GRANITE-Astrophysics-Suite/blob/main/03_GRANITE_Engine/THE_GENESIS_OF_GRANITE.md) — the founding document of this project.

---

## III. The Analytical Hierarchy: A Locked Cascade

The five analytical frameworks are not independent papers. They form a **strict dependency chain** — a locked cascade where each framework inherits the results of its predecessor and feeds its outputs into its successor. No framework can be modified without propagating changes through every downstream dependency. This is not organizational dogma; it is mathematical necessity.

```
NRCF ──→ PRISM ──→ SYNAPSE ──→ AUE ──→ NEXUS
  │         │          │          │         │
  │         │          │          │         └─ 4-phase multi-species cascade
  │         │          │          └─ Systematic uncertainty audit
  │         │          └─ Full merger cascade with running ε_k
  │         └─ Coherent GW radiation budget
  └─ Geometric shape factor s_N
```

### 3.1 NRCF — N-body Radial Collapse Framework

**Input:** $N$-body polygon geometry.
**Output:** Geometric shape factor $s_N$.
**Central Result:**

$$s_N = \frac{1}{4}\sum_{k=1}^{N-1}\csc\frac{\pi k}{N}$$

This dimensionless scalar collapses the full combinatorial complexity of an $N$-body symmetric polygon into a single multiplicative correction to Newtonian free-fall. For $N = 5$: $s_5 = 1.3764$. The pentagon falls 37.64% faster than naive central-mass free-fall — a zeroth-order correction arising purely from geometry.

**Downstream dependency:** Every subsequent framework inherits $s_N$ as a fundamental parameter.

### 3.2 PRISM — Polyhedral Radial Infall Synthesis Module

**Input:** NRCF dynamics ($s_N$, trajectory).
**Output:** Coherent GW energy budget.
**Central Result:**

$$E_{\text{GW}} = \frac{1}{210}\frac{M_{\text{ring}}^2\,M_{\text{eff}}^{5/2}}{M_{\text{tot}}^{7/2}}\,c^2 + \varepsilon_{\text{NR}}\,M_{\text{tot}}\,c^2$$

**Key Discovery:** For $N \geq 3$ bodies in $\mathbb{Z}_N$ symmetry, the mass quadrupole moment tensor is axially symmetric regardless of $N$. Gravitational wave power scales as $N^2$ (coherent superradiant enhancement), not $N$ (incoherent sum). The pentagon of SMBHs radiates as a single effective mass ring — constructive interference from the discrete rotational symmetry of the polygon.

### 3.3 SYNAPSE — Symmetric N-body Astrophysical Phase-Space Estimator

**Input:** NRCF geometry ($\mathcal{S}_N$), PRISM GW budget.
**Output:** Full merger cascade: $M_f$, $a_f^{\ast}$, $E_{\text{GW}}$, $E_{\text{EM}}$, $v_{\text{kick}}$.
**Central Result:**

$$\varepsilon_k(\eta_k, \chi_{\text{eff},k}) = \varepsilon_0 \cdot (4\eta_k) \cdot (1 + \kappa_s\,\chi_{\text{eff},k})$$

$$a_k^{(\text{out})} = a_{\text{orb}}(\eta_k) + a_{\text{inh}}(\eta_k, \chi_{\text{eff},k})$$

SYNAPSE introduced the concept of a **running gravitational-wave efficiency** that evolves through the merger cascade. As spin accumulates from early mergers, the GW efficiency at later stages increases — a self-reinforcing cascade that produces 42% more radiated mass than fixed-efficiency models predict. The slim-disk stellar coupling functional corrected the naive electromagnetic burst estimate by **four orders of magnitude** — from $10^{55}$ erg to $10^{51}$ erg — by correctly accounting for photon trapping in the super-Eddington accretion regime.

### 3.4 AUE — Astrophysical Ultimate Estimator

**Input:** All preceding frameworks' results and documented assumptions.
**Output:** Systematic uncertainty audit; engine requirements specification.

The AUE is not a calculation tool. It is an instrument of **rigorous self-interrogation** — a complete, unflinching audit of every physical process that the preceding frameworks neglected, ranked by impact on final observables:

| Rank | Omitted Physics | Impact | Resolution |
|------|----------------|--------|------------|
| 1 | Full GR below $10\,R_s$ | **Critical** | → CCZ4 spacetime evolution |
| 2 | GW radiation reaction | High | → Backreaction coupling |
| 3 | Radiation hydrodynamics | **Critical for EM** | → M1 transport |
| 4 | Microphysics (EOS, $\nu$, $e^\pm$) | Medium | → Neutrino leakage scheme |

**The AUE's conclusion was non-negotiable:** the full scenario cannot be addressed without a complete GRMHD engine — CCZ4 + Valencia GRMHD + M1 + AMR. The AUE did not describe a simulation. **It specified a machine.**

### 3.5 NEXUS — Neutron-star EXtreme Unified Stellar Scenario

**Input:** Multi-species object catalog (3 NS + 2 WR + 5 UMS).
**Output:** 4-phase cascade: GW across 3 frequency bands, EM across 4 channels, $M_f$, $a_f^{\ast}$.

NEXUS extends the cascade methodology to a qualitatively alien physical regime — the matter-dominated, nuclear, hydrodynamic domain. It introduced six novel analytical constructs with no precedents in the published literature: the multi-shell free-fall operator $\mathcal{F}^{(\text{shell})}$, the TOV criticality test $\mathcal{T}_{\text{TOV}}$, the Kelvin-Helmholtz magnetic cascade $\mathcal{B}_{\text{KHI}}$, the PISN energy functional $\mathcal{E}_{\text{PISN}}$, the r-process yield functional $\mathcal{Y}_r$, and the Phase Ordering Theorem.

**Six unique falsifiable predictions:**

1. Three distinct GW frequency bands from one causally connected event: **4.75 Hz** (DECIGO) + **1727 Hz** + **2378 Hz** (LIGO/ET)
2. EMRI GW energy exceeds NS-NS merger GW energy by **factor 5** — a gravitational-wave budget inversion
3. No tidal disruption at Phase δ — **EM silence at maximum GW power**
4. **400 $M_\odot$ of $^{56}$Ni** synthesized simultaneously — five superluminous PISNe visible to $z\sim10$
5. PISN occurs **17 Myr** before NS arrival — a specific time-domain constraint
6. KHI-amplified **$10^{15}$ G disk field** — a hyperenergetic GRB beyond any single-star progenitor model

---

## IV. Numerical Evolution: Why CCZ4 and GRMHD Were the Only Viable Choices

### 4.1 The Strong-Field Frontier

The analytical stack owns everything above $r \sim 10\,R_s$. Below this radius, the post-Newtonian expansion diverges irrecoverably, the quadrupole approximation loses its mathematical basis, the spacetime metric itself participates dynamically in the radiation emission, and the apparent-horizon topology undergoes transitions that no closed-form model can describe.

GRANITE's domain begins at this frontier. Not one meter earlier.

### 4.2 Why CCZ4 Over BSSN

The SYNAPSE cascade unfolds over $O(10^3\text{–}10^4\,M)$ of simulated coordinate time. Over this duration, the BSSN formulation's constraint violations — generated at each puncture location — propagate outward unchecked, accumulating secularly until the simulation is numerically meaningless. CCZ4's promoted Z4 constraint variable provides exponential constraint dissipation:

$$\kappa_1 = 0.02/M_{\text{ADM}}, \qquad \tau_{\text{damp}} = 1/(\alpha\kappa_1)$$

This was not a matter of aesthetic preference. It was a mathematical necessity derived directly from the SYNAPSE cascade timescale — a number that existed on paper before the CCZ4 module was conceived.

### 4.3 Why the Valencia Conservative GRMHD

The AUE proved irrefutably that stellar disruption physics — tidal disruption events, slim-disk accretion, collapsar jets, magnetar-powered disk winds — cannot be treated as passive mass deposition onto a fixed background. The stellar material must obey exact conservation laws on the dynamically evolving curved spacetime:

$$\partial_t\mathbf{U} + \partial_i\mathbf{F}^i(\mathbf{U}) = \mathbf{S}(\mathbf{U}, g_{\mu\nu})$$

with high-resolution shock-capturing reconstruction and exact Riemann solutions at cell interfaces. Any lesser formulation would have betrayed the physics that the analytical models had labored to derive.

### 4.4 Why M1 Radiation Transport

The AUE quantified the discrepancy: the naive electromagnetic burst luminosity ($\sim10^{54}$ erg/s) is unrealizable by a factor of $\sim10^6$, because photon trapping in the optically thick accretion flow throttles the emergent flux to the diffusion rate. The Grey M1 closure with Minerbo Eddington tensor:

$$\partial_t E_r + \nabla\cdot\mathbf{F}_r = -\kappa_a(E_r - a_{\text{rad}}T^4)$$

constitutes the minimum-acceptable radiative treatment for both the Septad stellar disruption and the NEXUS PISN ejecta accretion phases.

### 4.5 Why 25+ AMR Levels

The B5_STAR scenario spans from SMBH event horizons ($\sim10^{10}$ cm) to the full parsec-scale system domain ($\sim10^{18}$ cm) — a dynamic range of $10^8$. No uniform grid in the history of human computation could hold this problem. Berger-Oliger block-structured AMR with 25+ refinement levels is not an optimization. It is an **existence requirement**.

### 4.6 Module Activation by Compactness

The engine's physics modules are activated by the Compactness Ratio — the same parameter that organizes the entire theoretical hierarchy:

| $\mathcal{C} = R_{\ast}/R_s$ | Active Modules | Scenario |
|-------------------------|----------------|----------|
| $\mathcal{C} = 0$ | CCZ4 only | BH-BH merger (Septad) |
| $\mathcal{C} \sim 1$–$5$ | CCZ4 + GRMHD + EOS | NS-NS merger (Octad Phase α) |
| $\mathcal{C} \sim 10^3$–$10^7$ | GRMHD + Radiation + Neutrino | Collapsar/TDE (Octad Phase β) |
| $\mathcal{C} \sim 10^8$ | Hydro + Nuclear Network | PISN (Octad Phase γ) |

---

## V. The Compactness Barrier — The Organizing Principle

The single parameter that separates the two research scenarios — and structures the entire theoretical hierarchy — is the **Compactness Ratio**:

$$\mathcal{C} = \frac{R_{\ast}}{R_s} = \frac{R_{\ast}\,c^2}{2GM}$$

| Regime | $\mathcal{C}$ | Governing Physics | Scenario |
|--------|------------|-------------------|----------|
| **Geometric** (vacuum GR) | $\mathcal{C} = 0$ | Spacetime curvature; GW-dominated budget | **Septad** — 5 SMBHs |
| **Hydrodynamic** (matter) | $\mathcal{C} \gg 1$ | Tidal disruption, nuclear burning, neutrino emission | **Octad** — 8 tri-species |
| **Transition** | $\mathcal{C} \sim 1$ | Both regimes compete | NS-NS mergers |

The Compactness Barrier is not a diagnostic. It is not a classification aid. It is **the architecture itself** — the organizing principle that determines which physics modules activate, which analytical frameworks apply, and where the strong-field frontier lies for each scenario.

---

## VI. Validated Engine Output (v0.6.7)

The GRANITE engine produces the following benchmarks on a single desktop workstation (Intel i5-8400, 6-core, 16 GB DDR4):

| Benchmark | Resolution | Final $\|H\|_2$ | Reduction | Duration |
|-----------|-----------|----------------|-----------|----------|
| Single Schwarzschild BH | 64³ / 4 AMR | $1.277\times10^{-4}$ | ×84.8 | 500 M ✅ |
| Equal-mass BBH inspiral | 64³ / 4 AMR | $1.341\times10^{-5}$ | ×61.3 | 500 M ✅ |
| Equal-mass BBH inspiral | 96³ / 4 AMR | $3.538\times10^{-5}$ | ×67.4 | 500 M ✅ |

A monotonically decaying Hamiltonian constraint through 500 M of binary black hole inspiral. Every test was written against a known analytical prediction — because the predictions existed before the code.

---

## VII. Cross-Repository Navigation

| Resource | Location | Purpose |
|----------|----------|---------|
| **Analytical Frameworks** | [Suite — `01_Theoretical_Limit/`](https://github.com/LiranOG/GRANITE-Astrophysics-Suite/tree/main/01_Theoretical_Limit) | Solved physics: NRCF, PRISM, SYNAPSE, AUE, NEXUS |
| **Kinematic Engines** | [Suite — `02_Kinematic_Engines/`](https://github.com/LiranOG/GRANITE-Astrophysics-Suite/tree/main/02_Kinematic_Engines) | 26 interactive HTML/JS proof-of-concept engines |
| **Genesis Archive** | [Suite — `03_GRANITE_Engine/`](https://github.com/LiranOG/GRANITE-Astrophysics-Suite/tree/main/03_GRANITE_Engine) | Why this C++ engine had to exist |
| **C++ Engine** | [github.com/LiranOG/Granite-NR-NR-NR](https://github.com/LiranOG/Granite-NR-NR-NR) | This repository — CCZ4 + GRMHD + M1 + AMR |
| **Architecture Guide** | [`docs/GENESIS_AND_ARCHITECTURE.md`](https://github.com/LiranOG/Granite-NR-NR-NR/blob/main/docs/design/GENESIS_AND_ARCHITECTURE.md) | Developer on-ramp and navigation guide |

---

## VIII. Citation

```bibtex
@software{granite_suite_2026,
  author    = {LiranOG},
  title     = {{GRANITE Astrophysics Suite}: The Complete Theoretical,
               Kinematic, and Computational Archive of Extreme
               Multi-Body Gravitational Physics},
  year      = {2026},
  url       = {https://github.com/LiranOG/GRANITE-Astrophysics-Suite},
  doi       = {10.5281/zenodo.19502265},
  note      = {Analytical frameworks (NRCF/PRISM/SYNAPSE/AUE/NEXUS)
               + 26 interactive HTML kinematic engines
               + CCZ4/GRMHD/M1/AMR engine genesis archive}
}
```

---

<div align="center">

*The [GRANITE Astrophysics Suite](https://github.com/LiranOG/GRANITE-Astrophysics-Suite) is a monument to a methodology:*
*solve the physics first — completely, rigorously, on paper —*
*and only then build the machine the equations demand.*

<br>

**Founder & Lead Architect: LiranOG**

[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--8035--1308-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0008-8035-1308)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19502265.svg)](https://doi.org/10.5281/zenodo.19502265)

*"Let's simulate the universe — together."*

</div>

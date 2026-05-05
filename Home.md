# 🌌 Welcome to the GRANITE Wiki

**GRANITE** (General‑Relativistic Adaptive N‑body Integrated Tool for Extreme Astrophysics) is a high‑performance, open‑source numerical relativity engine designed to simulate the most violent events in the universe: the simultaneous inspiral, tidal disruption, and merger of **multiple supermassive black holes** in the presence of massive stars, magnetic fields, radiation, and neutrino microphysics.

> [!NOTE]
> **Stable baseline for first-time users:** The current `main` branch is under active v0.6.7.x restructuring, including CLI cleanup, Python tooling migration, documentation synchronization, and benchmark-schema updates. If you are not comfortable debugging terminal errors, Python environment issues, or command-integration problems, use the `v0.6.5` tag as the recommended stable baseline. Download the ZIP archive from the `v0.6.5` tag, extract it inside WSL/Linux, and follow the commands documented in that tagged version. For live simulation monitoring, use the legacy `sim_tracker.py` workflow included with `v0.6.5`, which was the most stable telemetry path for that release.

> [!WARNING]
> **Documentation synchronization notice — v0.6.7.x:** GRANITE-NR recently underwent a repository restructuring and documentation refresh. The Wiki is currently being synchronized with the latest `README.md`, `docs/`, CLI workflows, and benchmark parameter schema. During this transition, some links, examples, or parameter names may temporarily lag behind the current codebase. For runnable commands, prefer the root `README.md`, `docs/getting_started/Installation.md`, and the YAML files under `benchmarks/`. I am actively reviewing and correcting the inconsistencies as part of the current stabilization pass.

## What makes GRANITE different?

Unlike traditional numerical relativity codes that focus on binary black hole or binary neutron star mergers, GRANITE is built from the ground up for **N‑body supermassive black hole coalescence** (N ≥ 3) with full physics:

- **CCZ4 spacetime evolution** – 22 evolved variables, 4th‑order finite differences, moving‑puncture gauge, Kreiss–Oliger dissipation.
- **GRMHD with advanced Riemann solvers** – HLLE and HLLD (Miyoshi & Kusano 2005), MP5/PPM/PLM reconstruction, constrained transport (∇·B = 0).
- **Multi‑physics matter** – tabulated nuclear EOS, M1 grey radiation transport, hybrid neutrino leakage + moments.
- **Block‑structured AMR** – Berger–Oliger subcycling, gradient‑based tagging, tracking spheres for moving horizons (full multi‑level AMR is under active development).
- **Post‑processing suite** – Ψ₄ gravitational‑wave extraction, spin‑weighted spherical harmonics, recoil velocity, Blandford–Znajek jet power, and EM light curves.
- **HPC ready** – MPI + OpenMP + HDF5 parallel I/O. GPU backends (CUDA/HIP) are on the roadmap.

## Current status (Latest Stable Release)

- **Release:** v0.6.7.2
- **Test suite:** 107 C++ tests across 20 suites, 100% pass rate (GoogleTest) + Python `pytest` suite
- **Validated benchmarks:** `single_puncture` (Schwarzschild stability), `B2_eq` (equal‑mass binary black hole merger), `gauge_wave` (CCZ4 code validation)
- **Production‑grade components:** CCZ4 core, GRMHD Valencia formulation, HLLD+CT, tabulated EOS, horizon finder, `granite_analysis` CLI package.


# 📚 Quick links
---

## 📖 Documentation — Start Here

| If you want to... | Go to |
|---|---|
| Install GRANITE | [Installation Guide](https://github.com/LiranOG/Granite/blob/main/docs/getting_started/Installation.md) |
| Understand the engine architecture | [Architecture Overview](https://github.com/LiranOG/Granite/wiki/Architecture-Overview) |
| Configure a simulation | [Parameter Reference](https://github.com/LiranOG/Granite/wiki/Parameter-Reference) |
| Debug a failing simulation | [Simulation Health & Debugging](https://github.com/LiranOG/Granite/wiki/Simulation-Health-&-Debugging) |
| Understand the physics equations | [Physics Formulations](https://github.com/LiranOG/Granite/wiki/Physics-Formulations) |
| See benchmark results | [Benchmarks & Validation](https://github.com/LiranOG/Granite/wiki/Benchmarks-&-Validation) |
| Deploy on HPC | [HPC Deployment](https://github.com/LiranOG/Granite/wiki/HPC-Deployment) |
| Contribute code | [Developer Guide](https://github.com/LiranOG/Granite/wiki/Developer-Guide) |
| See what bugs have been fixed | [Known Fixed Bugs](https://github.com/LiranOG/Granite/wiki/Known-Fixed-Bugs) |
| Understand initial data options | [Initial Data](https://github.com/LiranOG/Granite/wiki/Initial-Data) |
| Learn about AMR design | [AMR Design](https://github.com/LiranOG/Granite/wiki/AMR-Design) |
| Understand GW extraction | [GW Extraction](https://github.com/LiranOG/Granite/wiki/Gravitational-Wave-Extraction) |
| See what's coming next | [Roadmap](https://github.com/LiranOG/Granite/wiki/Roadmap) |
| Get answers to common questions | [FAQ](https://github.com/LiranOG/Granite/wiki/FAQ) |
| See the scientific context | [Scientific Context](https://github.com/LiranOG/Granite/wiki/Scientific-Context) |
| Navigate all documents | [Documentation Index](https://github.com/LiranOG/Granite/wiki/Documentation-Index-&-Master-Reference) |
| Version history | [CHANGELOG Summary](https://github.com/LiranOG/Granite/wiki/CHANGELOG-Summary) |
| Explore the interactive WebGL N-body simulator | [VORTEX Engine](https://github.com/LiranOG/Granite/wiki/VORTEX-Simulator) |
| Learn about the Architecture History of GRANITE & VORTEX | [Theoretical & Architectural Overview](https://github.com/LiranOG/Granite/wiki/GRANITE%E2%80%90Astrophysics%E2%80%90Suite-%E2%80%94-Theoretical-&-Architectural-Overview#-granite-astrophysics-suite--the-definitive-theoretical--architectural-overview) |

---

# Getting started

1. Follow the [**Installation Guide**](https://github.com/LiranOG/Granite/blob/main/docs/getting_started/Installation.md) (Linux / WSL2 only).  
2. Install the Python analysis package: `pip install -e .[dev]`  
3. Run the health check: `python3 scripts/health_check.py`  
4. Launch the single‑puncture benchmark: `python3 scripts/run_granite.py run --benchmark single_puncture`  
5. Explore the live dashboard: `python3 scripts/run_granite.py dev` — integrated build → run → `granite_analysis` telemetry pipeline.

## 🚀 Quick Start

```bash
git clone https://github.com/LiranOG/Granite-NR.git && cd Granite-NR

# Install dependencies (Ubuntu/WSL2)
sudo apt update && sudo apt install -y build-essential cmake libhdf5-dev libopenmpi-dev libyaml-cpp-dev

# Build
python3 scripts/run_granite.py build --release

# Install Python analysis package
pip install -e .[dev]

# Pre-flight check
python3 scripts/health_check.py

# Run all tests (C++ + Python)
python3 scripts/run_granite.py build --tests
python3 -m pytest tests/python -v

# Run single-puncture benchmark
python3 scripts/run_granite.py run --benchmark single_puncture

# Live telemetry pipe
./build/bin/granite_main benchmarks/B2_eq/params.yaml 2>&1 | python3 -m granite_analysis.cli.sim_tracker
```
---

## 🤝 Contributing & Partnership

GRANITE welcomes contributions from the scientific and open-source communities. See [Developer Guide](https://github.com/LiranOG/Granite/blob/main/docs/developer_guide/DEVELOPER_GUIDE.md) and [`.github/CONTRIBUTING.md`](https://github.com/LiranOG/Granite/blob/main/.github/CONTRIBUTING.md).

For institutional partnership, HPC allocations, or academic collaboration: open a GitHub Issue tagged `[partnership]`.

---

*"Simulate the unimaginable."*  
*GRANITE v0.6.7.2 — MAY 4, 2026 — LiranOG*

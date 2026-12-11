# Ptera Software: OSRR replication notes

(The repository already tracks its own `CLAUDE.md` for upstream development; this file
describes the Docker replication only.)

## What it is

Ptera Software is a pure-Python (NumPy/SciPy/Numba-JIT) package for the aerodynamics of
flapping-wing flight: a steady horseshoe vortex lattice method (VLM), a steady ring VLM,
an unsteady ring VLM (UVLM) with prescribed or free wakes, plus aeroelastic (torsional
spring) and free-flight (UVLM coupled to MuJoCo 6-DOF dynamics) solvers, trim and
convergence analysis, and PyVista/Matplotlib output. CPU only; no GPU, no ROS, no neural
networks.

## Build / run (host)

```bash
pip install -r requirements.txt && pip install -e .
python examples/steady_horseshoe_vortex_lattice_method_solver.py   # opens PyVista windows
python -m unittest discover -s tests                                 # upstream test suite
python validation/validation_study.py                                # experimental validation
```

## Architecture (short)

- `pterasoftware/_geometry/` Airplane / Wing / WingCrossSection / Airfoil (+ UIUC airfoil DB), meshing into `_panel.Panel`s.
- `pterasoftware/_movements/` time-dependent motion definitions -> per-time-step Airplanes.
- `_problems.py` SteadyProblem / UnsteadyProblem; solvers in `_steady_*`, `_unsteady_ring_vortex_lattice_method.py`, `_aeroelastic_*`, `_free_flight_*` (MuJoCo via `_mujoco_model.py`).
- `_aerodynamics_functions.py` Numba-jitted induced-velocity kernels.
- `_convergence.py`, `_trim.py`, `_output.py` (draw/animate/plot/log), `_serialization.py` (`.psz`).
- `validation/validation_study.py`: Yeo et al. (2011) flapping test stand, simulated vs. digitised experimental lift.

## Docker

- `Dockerfile` (root): `python:3.12-slim-bookworm`, `pip install -r requirements.txt`, editable install, Xvfb + Mesa for PyVista off-screen rendering. Usage in its header.
- `docker/entrypoint.sh`: starts Xvfb on `:99` if no `DISPLAY`.
- `docker/run_demo.sh` (default CMD): (1) README quick-start steady VLM with a CL/CDi sanity check, (2) `examples/unsteady_ring_vortex_lattice_method_solver_static.py` headless, (3) `validation/validation_study.py` with the lift MAE checked against the published 0.0291 N (threshold `DEMO_MAE_MAX`, 0.04 N); prints `[demo] RESULT: PASS|FAIL`. `DEMO_TESTS=1` adds the unittest suite, `DEMO_NOCACHE=1` re-runs the full convergence study instead of using the tracked cache, `DEMO_SKIP_ANIMATE=0` renders the animated WebPs.
- `docker/run_headless.py`: runs any upstream script with `ps.draw`/`ps.animate` forced to `testing=True` and `plt.show` disabled (same trick as `scripts/regenerate_example_outputs.py`).
- `docker/quickstart_steady.py`: the README snippet without the GUI call.

```bash
docker build --progress=plain -t osrr/campurban__pterasoftware:demo .
docker run --rm --name osrr_ptera -e NVIDIA_VISIBLE_DEVICES=void -v "$PWD/demo_out:/out" osrr/campurban__pterasoftware:demo
```

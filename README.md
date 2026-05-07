# Replication code: *Optimal Real-Data Allocation for Synthetic-Data-Augmented Inference*

This repository contains the simulation code for the paper. It is library-only:
all entry points are scripts that read a YAML config and write long-format
results to `results/`. There is no service, CLI, or hand-edited data.

## Requirements

- Python 3.13 (pinned in `.python-version`).
- [`uv`](https://docs.astral.sh/uv/) for dependency management. Bare `python` /
  `pip` are not supported; the editable install is wired through `uv`.
- A POSIX shell (bash/zsh) for the smoke-runner script.
- ~16 GB RAM is sufficient for smoke profiles. Full profiles parallelize across
  cells via `joblib`/`loky` and benefit from many cores; on a 16-core machine
  the full grid takes a few hours total.

## Setup

```bash
uv sync          # creates .venv, installs deps, and the editable dataloom package
uv run pytest    # runs the test suite (~1 minute); should be all green
```

`pyproject.toml` sets `pythonpath = ["src"]`, so once `uv sync` has run, both
tests and notebooks can `import dataloom` directly.

## Repository layout

```
src/dataloom/        # library code: oracle, estimators, DGPs, experiment runners
  oracle.py            deterministic oracle (B_eff / V_real / R_profile / safe_condition / oracle_grid)
  schema.py            master long-format output schema (one row per replication x method x estimand)
  notation.py          parameter-name conventions used throughout
  runner.py            generic Monte Carlo runner (cell-level joblib parallelism)
  estimators/          real-only, synthetic-only, fixed-share, naive pooling, corrected-oracle
  adaptive/            adaptive parametric / nonparametric / safety-fallback variants
  multichannel/        multichannel allocation (Experiment 3)
  inference/           Wald-type interval estimators (Experiment 4)
  dgp/                 Gaussian and multichannel data-generating processes
  datasets/            real-data sources for the semi-synthetic experiments (Adult, IHDP)
  semisynth/           semi-synthetic generators built on the real datasets
  experiments/         per-experiment drivers (exp1..exp4, expA, expB)
  analysis/            aggregation, table builders, and figure renderers
configs/             # YAML configs, one smoke + one full profile per experiment
scripts/             # entry points that consume configs and produce run dirs
tests/               # pytest tests
notebooks/           # exp_analysis.ipynb renders all figures from completed runs
results/             # build artifacts written here (one directory per run)
```

## Experiments

Each experiment has both a **smoke** profile (small grid, finishes in seconds
to a few minutes; intended for quickly checking that the code runs end-to-end)
and a **full** profile (the grid reported in the paper).

| ID                    | What it measures                                                                       |
|-----------------------|----------------------------------------------------------------------------------------|
| `exp1_phase_diagram`  | Oracle MSE over the (n, β, ρ) phase diagram; corrected oracle vs. baselines.            |
| `exp2_adaptive`       | Adaptive estimator vs. oracle; checks regret and stability across the same grid.        |
| `exp3_multichannel`   | Multichannel allocation across two synthetic channels with different β.                 |
| `exp4_inference`      | Coverage of Wald intervals (naive GN, bias-aware, undersmoothed, validation-debiased). |
| `expA_tabular`        | Semi-synthetic tabular experiment built from the Adult dataset (Gaussian copula).       |
| `expB_causal`         | Semi-synthetic causal experiment based on IHDP-style outcomes; ATE estimation.          |

The smoke configs are deliberately tiny so reviewers can verify the full
pipeline (run → aggregate → render) before committing to a full profile.

## How to run an experiment

The runner takes a single config path and writes a self-contained run directory
to `results/<experiment>__<git-hash>__<timestamp>[__dirty]/`. The directory
contains the raw long-format parquet, the resolved config, the random-seed
manifest, aggregated tables, and rendered figures.

```bash
# 1. Run the experiment. Prints the run-dir path on stdout.
uv run python scripts/run_experiment.py --config configs/exp1_smoke.yaml

# 2. Aggregate raw rows into tables and render the figures.
uv run python scripts/analyze_run.py results/exp1_phase_diagram__<hash>__<ts>/
```

Replace `exp1_smoke.yaml` with any of the 12 configs under `configs/`. To run
all four remaining smoke configs sequentially:

```bash
bash scripts/run_remaining_smokes.sh
```

To reproduce the paper's headline numbers, run each `*_full.yaml` config in
turn. The full grid is sized so that, on a 16-core machine, all six
experiments together complete in a few hours.

## Reproducing the figures

`notebooks/exp_analysis.ipynb` reads the aggregated tables from each run
directory and renders the figures used in the paper. The notebook references
runs by their full directory name (which embeds the git hash and timestamp),
so after a fresh local rerun update the run-dir paths near the top of each
section to match your generated directories.

```bash
uv run jupyter lab
# then open notebooks/exp_analysis.ipynb
```

## Reproducibility guarantees

- Every output row records the random seeds used for that replication.
- Every run dir keeps a copy of the resolved YAML config, so the inputs are
  self-describing.
- Raw long-format results are saved before any aggregation, so tables and
  figures can always be recomputed without rerunning Monte Carlo.
- Failures (generator errors, negative debiased squared-bias estimates,
  multiple FOC roots, boundary optima, safe-fallback activations) are logged
  in dedicated columns (`failure_flag`, `failure_reason`, `safe_pass`,
  `fallback_used`) rather than dropped, so reviewers can audit edge-case
  behaviour directly from the parquet.

## Verifying the install

A quick smoke test that exercises every experiment end-to-end:

```bash
uv sync
uv run pytest                                   # unit + sanity tests
uv run python scripts/run_experiment.py --config configs/exp1_smoke.yaml
bash scripts/run_remaining_smokes.sh            # exp3/exp4/expA/expB smokes
```

If all of the above succeed, the full configs will run with the same
invocation pattern; the only difference is wall-clock time.

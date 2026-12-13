# LEAP

**Learning from Evolutionary Archives to Fill Pareto-Front Gaps**

LEAP is a post-evolutionary completion strategy for multi-objective
optimization. A PlatEMO optimizer first constructs a cumulative archive from
all true evaluations. LEAP then detects sparsely covered, archive-supported
preference regions, trains a preference-to-decision model, refines its
proposals locally, and evaluates every proposal with the true objective
functions. The reported archive is the finite, objective-unique nondominated
set over the EA archive and all evaluated model proposals.

Reference Pareto fronts are never used by search, training, query allocation,
candidate diagnostics, or archive construction. They are loaded only after a
run to calculate HV and projected IGD-infinity.

## Repository

```text
leap/             LEAP, configuration, metrics, and problem definitions
matlab/             PlatEMO bridge, exact-FE adapters, and formal RE problems
data/               Fixed PF and normalization files for the nine-task suite
reporting/          Stage A/B aggregation and run visualization
scripts/            Formal Stage A/B launchers

run_leap.py       LEAP and equal-budget pure-EA entry point
```

Generated artifacts are written under `results/` and are not committed.

## Requirements

- Python 3.10 or newer
- MATLAB and MATLAB Engine for Python
- PlatEMO
- NumPy, SciPy, PyTorch, and matplotlib
- CUDA-capable PyTorch for model training

Install the PyTorch build appropriate for the server CUDA version, then run:

```bash
python -m pip install -e .
export PLATEMO_ROOT=/workspace/PlatEMO/PlatEMO
```

MATLAB Engine is installed using MathWorks' instructions for the local MATLAB
release; this project does not fetch it from PyPI.

## Run one experiment

LEAP with NSGA-II:

```bash
python run_leap.py \
  --algorithms NSGAII \
  --problems dtlz2 \
  --n-objectives 3 \
  --population-size 91 \
  --max-fe 91000 \
  --ea-fill-split 90:10 \
  --runs 1 --device cuda \
  --platemo-root "$PLATEMO_ROOT"
```

The equal-budget pure EA uses the same command with `--ea-only`.

All editable hyperparameters and their validation rules are in
`leap/config.py`. Command-line options override them for one run.

## Reproduce the formal study

The formal suite contains DTLZ2, DTLZ7, RE21, RE24, RE31, RE32, RE34, RE35,
and RE37. Two-objective tasks use population 100 and 100,000 true function
evaluations (FE); three-objective tasks use population 91 and 91,000 FE. The
initial population counts toward the total budget.

Stage A evaluates each pre-specified EA/FILL split with seeds 21--40:

```bash
scripts/run_stage1_ratio.sh 90:10
scripts/run_stage1_pure_ea.sh NSGAII
python -m reporting.compare_ratios --stage1-root results/stage1
python -m reporting.compare_stage1_hv --stage1-root results/stage1
```

Stage B uses paired seeds 101--120. Run one method per server:

```bash
scripts/run_stage2_method.sh LEAP_NSGAII
```

Accepted method names are `EA_NSGAII`, `EA_NSGAIII`, `EA_MOEAD`,
`LEAP_NSGAII`, `LEAP_NSGAIII`, and `LEAP_MOEAD`.
After the six methods finish:

```bash
python -m reporting.compare_stage2 --results-root results/stage2
```

The launchers accept `PROJECT_ROOT`, `PYTHON_BIN`, `PLATEMO_ROOT`, and
`OUTPUT_DIR`; their defaults reproduce the experiment-server layout.

## Result contract

Each run is stored as:

```text
results/<method>/<problem>_<M>obj/seed_<seed>/
```

The key files are:

- `fronts.npz`: evaluated history, EA archive, model candidates, and completed archive;
- `summary.json`: FE use, timing, metrics, and effective configuration;
- `training_history.csv`: training and validation losses;
- `gap_regions.csv`: query roles, empirical diagnostics, and archive status.

Every true-evaluated model proposal consumes one FE, including proposals that
are nonfinite, duplicated, dominated, or diagnostically flagged. Direction,
local-support, and empirical-envelope checks guide adaptive querying and remain
in the audit record; final retention uses finite, objective-unique,
nondominated merging.

For figures, EA archive points are blue and surviving model points are red.
Visualize a saved run with:

```bash
python -m reporting.visualize --run-dir <run-directory>
```

## Reproducibility checks

- Equal true-FE budgets within each problem.
- Paired seeds across methods.
- Objective-vector deduplication before archive size and metrics.
- Fixed external ideal/nadir values and HV reference point `(1.1, ..., 1.1)`.
- Projected IGD-infinity with one fixed reference set per problem.
- Runtime excludes metric calculation, plotting, and artifact serialization.
- Representative PF figures use the run nearest the method-problem median
  projected IGD-infinity.

PlatEMO must be cited according to the citation instructions distributed with
the installed PlatEMO version.

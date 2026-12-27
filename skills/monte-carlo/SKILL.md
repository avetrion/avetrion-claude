---
name: monte-carlo
description: How to plan, run and analyse a Monte Carlo uncertainty study of an Avetrion simulation with the MCP tools, as a design exploration study with the monteCarlo method - choosing uncertain inputs and distributions, starting and monitoring a study, and reading the spread, sensitivity, yield, worst cases and convergence. Use when asked about robustness, tolerances, uncertainty, variability, worst case, probability of meeting a requirement, or which parameters matter most.
---

# Monte Carlo uncertainty studies (via Design Exploration)

Runs count against the account's allowance. When only a preview or a plan was asked for,
stop there. Save changes, apply a design or approve one only when the user asks.

Monte Carlo studies run inside the unified Design Exploration & Optimization engine
(`start_design_exploration` with `method: "monteCarlo"`). In each run the uncertain
inputs are drawn from their probability distributions, and the recorded signals are kept.
The study answers: how much does the outcome vary, how often is a requirement met, which
inputs cause the variation, and what do the worst cases look like.

## 1. Prepare

- The outcome must be recorded: a Scope on every signal to be judged.
- Run the simulation once (`run_simulation`) and check it behaves at nominal values.
  A study of a model that is wrong at nominal is wasted.
- For a preview request, skip the nominal run and stop after `preview_design_exploration`.
- `list_variable_parameters { simulationId }` lists every numeric parameter with its
  current value, and the recorded signals.
- `get_design_exploration_config` gives `maxRuns` and `maxParallel` for this account,
  and `plan_design_exploration` (`goal: "uncertainty"`) recommends sample counts and
  translates any saved `settings.requirements` into constraints.

## 2. Describe the uncertain inputs

Each input is a block parameter (`block` + `param`) or a solver setting (`setting`) with
a `distribution` object:

| `distribution.kind` | fields | use for |
|---|---|---|
| `uniform` | `min`, `max` or `plusMinusPercent` | a tolerance band with no preferred value |
| `normal` | `mean` (default: current value), `stdDev` or `stdDevPercent`, optional `min`/`max` cut-offs | manufacturing spread, measurement error |
| `triangular` | `min`, `max` (or `plusMinusPercent`), `mode` (default: current value) | a range with a most likely value |
| `logNormal` | `mu`, `sigma` (of ln value), optional cut-offs | positive quantities spread over decades |
| `bernoulli` | `p`, `low`, `high` | a fault present or absent |
| `discrete` | `values`, optional `weights` | a choice among variants |
| `constant` | `value` | pinning a value for this study |

`integer: true` rounds draws to whole numbers. Example: a ±10 % resistor, a gain with 5 %
standard deviation, a delay somewhere between 10 and 30 ms but most likely 15:

```json
[
  { "block": "R1", "param": "resistance", "distribution": { "kind": "uniform", "plusMinusPercent": 10 } },
  { "block": "Controller", "param": "kp", "distribution": { "kind": "normal", "stdDevPercent": 5 } },
  { "block": "Delay", "param": "delay", "distribution": { "kind": "triangular", "min": 0.01, "mode": 0.015, "max": 0.03 } }
]
```

A tolerance quoted as "±x %" without more is usually `uniform`; "x % (1 sigma)" is
`normal`. A 3-sigma tolerance of ±x % is `normal` with `stdDevPercent: x/3`. If the user
did not say, state the assumption you made.

`preview_design_exploration` draws the values without running anything and reports
per-input min, max, mean, and std: check the ranges before spending runs.

## 3. Run

```json
{
  "simulationId": "…",
  "method": "monteCarlo",
  "parameters": [
    { "block": "R1", "param": "resistance", "distribution": { "kind": "uniform", "plusMinusPercent": 10 } }
  ],
  "numRuns": 200,
  "samplingMethod": "lhs",
  "seed": 1
}
```

- **How many runs.** 100 to 200 for means, spreads and sensitivities. For a yield near p,
  the 95 % interval is roughly ±2·sqrt(p(1−p)/n): 200 runs give about ±3 points at 95 %
  yield; estimating a 1 % failure rate needs thousands. Start smaller, read
  `design_exploration_convergence`, and run more if the estimates still drift.
- **Sampling.** `lhs` (Latin hypercube, default) covers the ranges evenly and gives
  steadier estimates of means and sensitivities for the same budget; `random` is plain
  independent sampling.
- **Seed.** Give one so the study can be repeated exactly, and to compare two designs
  under the same draws.
- `fixedParameters` and `settings` override saved values for the whole study without
  saving them.

`start_design_exploration` returns at once with a study `id` (or pass `waitSeconds` to
block for quick studies). `wait_for_design_exploration` blocks until the study finishes.
`cancel_design_exploration` stops it while keeping finished runs.

## 4. Analyse

Pass the study's `id` as `studyId`, and `runIndex` for a single candidate. The statistics
take one number per run: a `metric` of a `signal` (default `final`),
optionally within `tStart`/`tEnd` and optionally restricted to `feasibleOnly: true`.
Choose the measure the requirement is about: `overshootPercent`, `settlingTime`, `max`,
`peakAbs`, `rms`, `valueAt` + `atTime`. (Constraints given to `start_design_exploration`
use other names for some of these, such as `overshootPct`: see the `design-exploration`
skill.)

| Question | Tool |
|---|---|
| How much does the outcome vary? | `design_exploration_statistics` (mean with 95 % CI, std, percentiles) |
| What shape is the distribution? | `design_exploration_histogram` |
| How wide is the band over time? | `design_exploration_envelope` |
| Which inputs cause the variation? | `design_exploration_sensitivity` (or GP Sobol S1/ST in `get_design_exploration`) |
| Do pairs of uncertain inputs compound non-additively? | `design_exploration_interactions` (2-factor interactions & corner means) |
| How exactly does the outcome follow one input? | `design_exploration_dependence` |
| What share of runs meets requirements or hard constraints? | `design_exploration_yield`, `design_exploration_constraint_analysis` |
| What are the worst cases and what produces them? | `design_exploration_extremes`, then `get_design_exploration_candidate` |
| Were there enough runs? | `design_exploration_convergence` |
| Did a design change help under uncertainty? | `compare_design_explorations` |
| Inputs, status and results of each run | `list_design_exploration_candidates` |

Reading them:

- **Statistics.** Quote the mean with its 95 % interval, and percentiles (p5 to p95)
  for the spread; sample min and max depend on the number of runs.
- **Sensitivity.** Inputs are ranked by rank correlation. Values within `chanceLevel` of
  zero mean "no detectable influence". A low R² of the linear fit means non-linear
  effects or interactions: inspect `design_exploration_dependence` on the top inputs.
- **Yield.** Report the share with its 95 % Wilson interval, not a bare percentage.
  Failed simulations count against yield by default; inspect `errorSummary` in
  `get_design_exploration` and `inputsOfRunsNotMeeting` in `design_exploration_yield`.
- **Worst cases.** `design_exploration_extremes` gives the runs and their inputs.
  `run_simulation` with `parameters` set to those inputs reproduces a run for full
  single-run analysis.

## 5. Report

State: the inputs and their distributions (and any assumed), the number of runs,
sampling method and seed, the outcome measured, its spread, the yield against each
requirement with its interval, the inputs that matter most, the worst case found, and
how many runs failed to simulate.

## Improving a design

1. Study A (`method: "monteCarlo"`) on the current design.
2. Use sensitivity and worst cases to decide what to change — or launch
   `method: "robustOptimization"` to optimize directly against worst-case/percentile
   scenarios!
3. Run study B with the same seed and inputs, then compare with
   `compare_design_explorations` and `design_exploration_yield`.

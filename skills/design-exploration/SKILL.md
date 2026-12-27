---
name: design-exploration
description: How to run Design Exploration and Optimization studies of an Avetrion simulation with the MCP tools - grids over several parameters, design of experiments, controller optimization, multi-objective trade-offs, sensitivity screening, calibration to measured data, robust optimization, surrogate predictions, and verifying and approving the result. Use when asked to optimize a design, search several parameters at once, balance competing goals, fit a model to test data, or find which parameters matter.
---

# Design exploration and optimization

A **study** runs one saved simulation many times with different parameter values, judges
each run by objectives and constraints, and recommends a design. For one parameter over
a range, `sweep_parameter` is simpler (`run-and-tune` skill). For uncertainty alone, the
`monte_carlo_*` tools give more analyses (`monte-carlo` skill).

## 1. Prepare

- The outcomes to judge must be recorded: a Scope on each. Run the simulation once and
  check that it behaves at its nominal values.
- `list_variable_parameters { simulationId }` lists the parameter keys, their current
  values and the recorded signals.
- `get_design_exploration_config` gives the account's `maxRuns` and `maxParallel`, and
  the methods, metrics and distributions there are.

## 2. Choose the method

| Goal | `method` | Needs |
|---|---|---|
| Every combination of known settings | `parameterSweep` | `sweepSteps` or `sweepValues` per parameter |
| Cover the design space, fit surrogates | `doe` | `doeStrategy`: `sobol`, `lhs`, `centralComposite`, `boxBehnken`, `fullFactorial` |
| Spread and yield under uncertainty | `monteCarlo` | a `distribution` (or `min` and `max`) per parameter |
| Tune controller gains | `controllerTuning` | 1 or more objectives |
| Best design in few runs | `bayesianOptimization` | 1 or more objectives |
| Trade-off between goals, in few runs | `multiObjectiveOptimization` | 2 or more objectives |
| Trade-off between goals, irregular problem | `nsga2` | 2 or more objectives, and more runs |
| Which of many parameters matter | `morrisScreening` | objectives to measure the effect on; at least 2 × (parameters + 1) runs |
| Fit parameters to measured data | `calibration` | `calibration` (section 5); `numRuns` of at least parameters + 2 |
| A design that holds up when the plant varies | `robustOptimization` | 1 or more objectives, `robust` (section 5) |

With many candidate parameters, screen first (`morrisScreening`), then optimize the few
that matter.

## 3. Describe the study

```json
{
  "simulationId": "…",
  "method": "controllerTuning",
  "parameters": [
    { "block": "Controller", "param": "kp", "min": 0.5, "max": 20, "logScale": true },
    { "block": "Controller", "param": "ki", "min": 0, "max": 10 }
  ],
  "objectives": [
    { "signal": "Output", "metric": "settlingTime", "goal": "minimize" }
  ],
  "constraints": [
    { "signal": "Output", "metric": "overshootPct", "op": "le", "limit": 5 },
    { "signal": "Control effort", "metric": "peakAbs", "op": "le", "limit": 10 }
  ],
  "numRuns": 40,
  "seed": 1
}
```

- **Metric names differ from those of the other tools.** Studies use `overshootPct`
  (elsewhere `overshootPercent`), `integralAbs` (elsewhere `iae`) and `integralSq`
  (elsewhere `ise`). The rest: `rms`, `peakAbs`, `max`, `min`, `mean`, `std`, `final`,
  `peakToPeak`, `itae`, `settlingTime`, `riseTime`.
- **Goals** are `minimize` (the default), `maximize`, or `target` with `targetValue`.
- **Constraints** use `op` `le`, `ge`, or `between` (`limit` to `upperLimit`). Put hard
  limits here, not into an objective.
- **Bounds.** Every method needs `min` and `max` for each parameter, except `monteCarlo`
  with a `distribution`. `logScale: true` suits a gain spanning decades (`min` above 0).
- **Distributions** are nested here, and take absolute values, not percentages:
  `"distribution": { "kind": "normal", "stdDev": 0.05 }`.
- `numRuns` is the budget, 16 if not given. A `parameterSweep` takes its count from the
  grid instead, which grows quickly: 4 parameters at 5 levels are 625 runs.

`preview_design_exploration` takes the fields above and shows the planned points without
running anything (it does not take `calibration`, `robust` or `settings`). Check the ranges and the number of runs.

## 4. Run

1. `start_design_exploration` returns the study's id at once. `idempotencyKey` makes a
   repeated call safe; `maxWallTimeMs` and `maxComputeMs` set ceilings. Runs count
   against the account's allowance, so tell the user the size of a large study first.
2. `wait_for_design_exploration` waits (45 s by default, at most 300) and returns a
   summary. Call it again if the study is still running.
3. `cancel_design_exploration` stops a study and keeps what it has found.
   `resume_design_exploration` continues one, with `additionalRuns` to extend its budget.
   It works for the optimizing methods, not for `parameterSweep`, `doe`, `monteCarlo` or
   `morrisScreening`. A `calibration` starts over and spends its whole budget again.

The optimizing methods also run the unchanged design as a baseline and replay the
recommended one at the end, unless `includeBaseline` or `verifyFinalist` is `false`.

## 5. Calibration and robust optimization

**Calibration** takes the measurements as text, with a header row:

```json
"calibration": {
  "csvData": "time,speed\n0,0\n0.1,0.42\n…",
  "timeColumn": "time",
  "mappings": [{ "csvColumn": "speed", "modelSignal": "Motor speed" }]
}
```

`unitScale` and `unitOffset` in a mapping convert units. With several test runs in one
file, name their column in `sessionColumn` and keep some back in `holdoutSessions`: a fit
is only trustworthy on data it has not seen. `holdoutTargetRmse` makes that a pass or
fail.

**Robust optimization** judges each candidate in several scenarios with the parameters
perturbed: `"robust": { "relSpread": 0.1, "trainScenarios": 4, "validationScenarios": 4,
"aggregation": "worstCase", "maxViolationRate": 0 }`. `numRuns` counts
candidates, and each costs one run per training scenario: 40 candidates in 4 scenarios are
160 runs, plus the validation.

## 6. Read the result

`get_design_exploration` returns everything about the study. Pass
`includeCandidates: false` unless you need every run: a large study is long.

- `outcome`, and `feasibleCount`: whether any design met the constraints. If none did, say
  so; do not present the least bad one as a solution.
- `pareto`: the designs that no other beats on every goal, and a recommended one. With
  competing goals, show the user the trade-off and let them choose.
- `sensitivity` and `morris`: which parameters drive the outcome.
- `calibration` and `robust`: the results on held-back data and scenarios.
- `surrogates`: how well the fitted models predict (cross-validated R²).

A recommended value at the edge of its range means the best design may lie outside:
widen the range and run again.

`get_design_exploration_signals` gives the statistics of a recorded signal across the
runs, with `includeSeries: true` for the curves. `list_design_explorations` finds earlier
studies.

## 7. Ask the surrogate

A finished study can predict designs it did not run:

- `predict_surrogate { studyId, inputs }` for one design, with its uncertainty,
- `predict_surrogate_grid { studyId, objectiveId, xParamId, yParamId }` for a surface over
  two parameters.

`inputs` and the ids are those in the study, not labels: a parameter is
`block:<block id>:<param>`, the first objective `obj_1`. Predictions are estimates: trust
them only where the cross-validated R² is high, and confirm a chosen design with a run.

## 8. Verify, apply, approve

1. `verify_design_exploration` runs the recommended design again (or the one in
   `runIndex`) against the original simulation, compares the results, and lists how its
   parameters differ from the baseline.
2. **A study never changes the saved simulation.** If the user wants the design, write
   its values with `set_block_parameters`, then run and `check_requirements`.
3. `approve_design_exploration` records a formal sign-off, tied to exactly these inputs
   and results. Do it only when the user asks. It needs a passed verification, and a
   study of an organization is approved by another member than the one who ran it.

`get_design_exploration_manifest` returns the audit record for automated checks.
`get_design_exploration_report` returns the whole HTML report as text: ask for it only
when the user wants the report. `delete_design_exploration` removes a study for good; do
it only when the user asks.

## 9. Report

State the method, the parameters with their ranges, the objectives and constraints, the
number of runs and how many failed, the recommended values with each objective and
constraint measured, the improvement over the baseline, whether the verification passed,
and whether anything was saved.

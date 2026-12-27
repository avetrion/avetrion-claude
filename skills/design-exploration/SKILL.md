---
name: design-exploration
description: Guide to Design Exploration, Optimization, Calibration, Robust Optimization, Sensitivity Screening, Surrogate Modeling, Ensemble Analysis, Governance, and Unified Monte Carlo studies through the Avetrion MCP tools. Use when sweeping parameters, tuning controllers, balancing multi-objective Pareto trade-offs, fitting models to measured CSV data, quantifying stochastic uncertainty, or running replay verification, governance approval, and enterprise org workflows.
---

# Design Exploration and Optimization

Runs count against the account's allowance. When only a preview or a plan was asked for,
stop there. Save changes, apply a design or approve one only when the user asks.

Use the Design Exploration & Optimization suite to systematically search, optimize,
calibrate, quantify uncertainty, and verify a saved simulation in parallel.

## Before starting

1. Call `get_design_exploration_config` to inspect the account's `maxRuns` and
   `maxParallel` limits, plus the full list of supported methods, metrics, and
   distributions.
2. Call `list_variable_parameters` on the target simulation to confirm exact block
   names, parameter keys, nominal values, solver settings, and recorded Scope signals.
3. Call `plan_design_exploration` with your engineering `goal` (`screening`,
   `response_surface`, `space_filling_doe`, `uncertainty`, `single_objective`,
   `multi_objective`, `controller_tuning`, `calibration`, or `robust`) to get tailored
   method, `doeStrategy`, and classical/adaptive run-count recommendations plus starter
   parameter bounds and constraints from saved requirements.
4. Call `preview_design_exploration` to verify the planned design points, sweep
   combination count, Morris trajectories, or Monte Carlo draws (with per-input drawn
   range/mean/std summaries) without spending run quota.
   Give it the same `fixedParameters`, `settings`, `includeBaseline` and `seed` as the
   launch, and launch with the seed it returns if you gave none: then the planned points
   are the ones that run. For a method that searches, they are only its first points. It takes no `calibration` or `robust`.
5. For deep workflow guidance on specific study families, use the specialist skills:
   `doe-and-surrogates`, `pareto-and-robust-design`, `monte-carlo`, and
   `calibration-and-validation`.

## Choosing a method

| Goal | `method` | Key inputs |
|---|---|---|
| Exhaustive grid over known settings | `parameterSweep` | `sweepSteps` or `sweepValues` per parameter |
| Space-filling design matrix & surrogates | `doe` | `doeStrategy` (`sobol`, `lhs`, `centralComposite`, `boxBehnken`, `fullFactorial`) |
| Stochastic uncertainty & yield | `monteCarlo` | `samplingMethod` (`lhs` or `random`), parameter `distribution` (`normal`, `uniform`, `triangular`, `logNormal`, `bernoulli`, `discrete`, `constant`), optional constraints |
| Single-gain or 2–5 gain PID / Stanley / LQR tuning | `controllerTuning` | 1+ objective, optional hard constraints, `includeBaseline: true`, `verifyFinalist: true` |
| Sample-efficient constrained single-objective opt | `bayesianOptimization` | 1+ objective, `doeStrategy` for initial seed, `initialSamples` |
| Fast surrogate-guided Pareto trade-off frontier | `multiObjectiveOptimization` | 2+ competing objectives |
| Non-convex / evolutionary Pareto frontier | `nsga2` | 2+ competing objectives |
| High-dimensional parameter screening | `morrisScreening` | 2+ parameters, 1+ objective; computes Morris μ*, 95% bootstrap CI, and σ |
| Fit model parameters to measured test CSV | `calibration` | `calibration` (`csvData`, `timeColumn`, `sessionColumn`, `mappings`, `holdoutSessions`, `holdoutTargetRmse`) |
| Worst-case / percentile robustness under plant spread | `robustOptimization` | 1+ objective, `robust` (`relSpread`, `trainScenarios`, `validationScenarios`, `aggregation`, `maxViolationRate`) |

## Names and numbers that trip

- **Two sets of metric names.** `objectives` and `constraints` use `overshootPct`,
  `integralAbs` and `integralSq`. The `design_exploration_*` analysis tools and the
  single-run tools call the same measures `overshootPercent`, `iae` and `ise`, and also
  know `valueAt`, `initial` and others. Each refuses the other's names. Only
  `check_requirements` and saved requirements take both `overshootPct` and
  `overshootPercent`.
- **Ids.** `predict_surrogate`, `predict_surrogate_grid` and `disturbanceParamIds` take
  parameter ids, `block:<block id>:<param>` or `setting:<key>`; objectives are `obj_1`,
  `obj_2` in the order given. The study's manifest lists them.
- **Bounds.** `min` and `max` are needed for every parameter, except in `monteCarlo` with
  a `distribution`.
- **Budget.** `numRuns` is 16 if not given. `parameterSweep` ignores it and runs the whole
  grid: 4 parameters at 5 levels are 625 runs, and one more if a baseline is asked for.
  Other methods count the baseline within `numRuns`. Read `totalPlannedRuns` in the
  preview, and tell the user the size of a large study before starting it. For
  `robustOptimization` that number counts candidates, and each runs once per training
  scenario.

## Running and monitoring a study

1. Launch with `start_design_exploration`. Pass `fixedParameters` or `settings` to hold
   non-varied parameters at trial values without modifying the saved diagram, an
   `idempotencyKey` for retry-safe launches, optional `maxWallTimeMs` / `maxComputeMs`
   ceilings, and `waitSeconds` to block for quick studies.
2. Call `wait_for_design_exploration` with the returned study id. If it reports still
   running after `timeoutSeconds`, call `wait_for_design_exploration` again or stop
   early with `cancel_design_exploration`.
3. If an adaptive study was cancelled or you want more evaluations, call
   `resume_design_exploration` (optionally with `additionalRuns`) to continue cleanly
   from its saved checkpoint. `parameterSweep`, `doe`, `monteCarlo` and `morrisScreening`
   cannot be resumed; a `calibration` starts over and spends its whole budget again.

## Inspecting results, candidates, and surrogates

- `get_design_exploration` returns the complete manifest: `outcome`, `pareto`
  (non-dominated front, knee recommendation, hypervolume), `sensitivity` (Pearson,
  Spearman, standardized β, variance share, and GP-based Sobol S1 / ST indices),
  `morris`, `calibration`, `robust`, `surrogates` (LOO-CV R², RMSE, optional
  `looPoints`), `convergence`, `errorSummary`, and `candidates`.
- `list_design_exploration_candidates` filters candidates by `status`, `feasibleOnly`,
  `paretoOnly`, or `source`, sorts by any objective, and pages with `offset`.
- `get_design_exploration_candidate` inspects one candidate's named inputs, objectives,
  constraint margins/violations, scenario results, and optional signal stats + trajectory.
- `get_design_exploration_signals` fetches per-signal ensemble scalar statistics
  (mean, stdDev, p5, p50, p95, min, max, final) and optional downsampled trajectories.
- `predict_surrogate` predicts objective means, ±1σ uncertainty, and feasibility
  probabilities at any custom parameter vector without running a simulation.
- `batch_predict_surrogate` evaluates and ranks 1..64 candidate vectors on the fitted GP
  surrogate in one call (accepting parameter `id` or human-readable `label`).
- `predict_surrogate_grid` evaluates a 2D response-surface slice across two parameters.
- `design_exploration_surrogate_diagnostics` checks GP Leave-One-Out R², normalized
  RMSE, `±1σ`/`±2σ` uncertainty coverage calibration, ARD length scales, and outlier runs.
- `create_followup_design_exploration` chains a completed screening or DoE study into a
  zoomed follow-up optimization or response-surface study (keeping top influential
  parameters and locking minor ones at the best candidate's values; supports `dryRun`).
- `list_design_explorations` lists previous studies; `delete_design_exploration`
  removes one for good, so use it only when the user asks.

## Ensemble, DoE, Pareto & constraint analysis (any study method)

- `design_exploration_statistics` — mean with 95% CI, std, CV, min, percentiles, max for up to 8 signals (supports `feasibleOnly`).
- `design_exploration_histogram` — distribution shape in equal-width bins.
- `design_exploration_envelope` — time-varying mean/min/percentile/max band and `widestSpread`.
- `design_exploration_sensitivity` — Pearson, Spearman, standardized β, and linear R² for any signal measure.
- `design_exploration_interactions` — coded `[-1, +1]` main effects, quadratic curvature (`x_i^2`), 2-factor interactions (`x_i * x_j`), R² gain over linear fit, and 2x2 corner response tables.
- `design_exploration_dependence` — binned outcome vs. one input parameter.
- `design_exploration_pareto_tradeoffs` — non-dominated Pareto frontier, utopia/nadir bounds, distance-to-utopia knee candidate, baseline deltas, and marginal trade-off slopes.
- `design_exploration_constraint_analysis` — joint & per-constraint feasibility rates, worst violations, active `bindingOnFinalist` bottlenecks, co-violations, and margin parameter drivers.
- `design_exploration_yield` — pass rate + 95% Wilson CI against 1..20 post-hoc requirements plus `inputsOfRunsNotMeeting`.
- `design_exploration_extremes` — lowest and highest runs with their named inputs.
- `design_exploration_convergence` — running mean/std/95% CI half-width across stages.
- `compare_design_explorations` — two-study statistical shift, std ratio, and Kolmogorov-Smirnov 5% verdict.

## Verification, approval, applying, and enterprise governance

- `verify_design_exploration` replays the recommended finalist (or any `runIndex`)
  without cache, on the diagram as the study ran it (not later edits), and reports objective/constraint diffs
  and baseline-to-candidate parameter deltas.
- `approve_design_exploration` binds a governance approval to the verified study's
  `studyInputHash` and `resultHash`. Do it only when the user asks. It needs a passed
  replay and approves only the `candidateRunIndex` that was replayed. In an organization,
  another member than the one who ran the study approves it.
- After a failed replay the design is not applied automatically, and that run cannot be
  applied at all. Verify it again, or choose another run with the user.
- `get_design_exploration_manifest` returns the machine-readable CI/governance audit
  manifest (`ciPassed`, hashes, attempt ledger).
- `get_design_exploration_report` returns the whole HTML engineering report as text; it is
  long, so ask for it only when the user wants the report.
- Studies never auto-modify the saved diagram. When the user asks to apply a candidate,
  call `apply_design_exploration_candidate` (or `set_block_parameters` for manual edits).
- For enterprise teams, and only when the user asks: manage organizations, RBAC roles, segregated CI service accounts,
  daily budgets, and retention purges with `list_optimization_orgs`,
  `create_optimization_org`, `set_optimization_org_member_role`,
  `list_optimization_service_accounts`, `create_optimization_service_account`,
  `revoke_optimization_service_account`, `get_optimization_org_budget`, and
  `purge_optimization_org_retention`. The purge deletes studies for good. The
  sign-in value of a new service account is shown once: give it to the user and store it
  nowhere else.

## Applying a design

`apply_design_exploration_candidate` writes only the parameters that the study varied.
Values the study held fixed (`fixedParameters`, `settings`, or the parameters that
`create_followup_design_exploration` locked) are not saved with them, and without them the
diagram is not the design that was judged. So:

1. `create_simulation_snapshot`.
2. `apply_design_exploration_candidate`, then `set_block_parameters` (and
   `set_simulation_settings`) for the values that were held fixed.
3. `run_simulation` and `check_requirements`, and compare with the candidate's results.

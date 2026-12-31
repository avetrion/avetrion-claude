---
name: design-exploration
description: The main skill for Design Exploration and Optimization studies through the Avetrion MCP tools - choosing among the ten methods (sweep, DoE, Monte Carlo, controller tuning, Bayesian and multi-objective optimization, NSGA-II, Morris screening, calibration, robust optimization), specifying parameters, objectives and constraints, budgeting runs, previewing, starting and waiting, reading candidates and outcomes, analysing, verifying by replay, approving and applying a result. Use when a question needs many runs of one simulation - a sweep of several parameters, an optimum, a trade-off, a sensitivity ranking, an uncertainty estimate or a fit to data.
---

# Design exploration and optimization studies

Runs count against the account's allowance. When only a preview or a plan was asked for,
stop there. Save changes, apply a design or approve one only when the user asks.

A **study** runs one saved simulation many times with different parameter values and
keeps every run as a **candidate**. One tool family serves ten methods. This skill
covers what they share; four skills go deeper: `monte-carlo`, `doe-and-surrogates`,
`pareto-and-robust-design`, `calibration-and-validation`.

For one parameter and up to 30 values, `sweep_parameter` is simpler and answers at
once (the `run-and-tune` skill).

## 1. What this session may run

`get_design_exploration_config` answers `maxRuns` (the largest study), `maxParallel`,
and the lists of valid names: `methods`, `doeStrategies`, `monteCarloDistributions`,
`metrics` (for objectives and constraints) and `analysisMetrics` (for the analysis
tools).

| Limit | As shipped |
|---|---|
| Runs in one study (`maxRuns`) | 35; 10 in a guest session |
| Runs charged per account per day | 100 on a Free account, restarting at 00:00 UTC; a guest session has 30 in all |
| Studies running at once | 2 per account; 1 per guest session |
| Parameters, objectives, constraints | 32, 12, 24 |

Every simulation a study starts is charged against the allowance when the study is
started; runs that were never started are given back when it ends. Plan the whole task
against the allowance before the first study: three 30-run studies are most of a day.

A guest session can study the built-in examples only, and cannot verify, approve,
resume or apply.

## 2. Choose the method

| Question | `method` | Needs |
|---|---|---|
| What happens over a grid of values? | `parameterSweep` | levels per parameter |
| How does the response behave over the whole space; which inputs matter? | `doe` | a `doeStrategy` |
| Which of many inputs matter at all? | `morrisScreening` | at least 2·(parameters + 1) runs |
| How much does the result scatter under tolerances? | `monteCarlo` | a distribution per input |
| Best controller gains? | `controllerTuning` | 1 objective or more |
| Best value of one objective, few runs? | `bayesianOptimization` | 1 objective or more |
| Trade-off between competing objectives? | `multiObjectiveOptimization`, or `nsga2` with a large budget | 2 objectives or more |
| Parameters that make the model match measured data? | `calibration` | measurements as CSV text |
| A design that still works when parameters scatter? | `robustOptimization` | 1 objective or more |

`plan_design_exploration` recommends a method and a budget for a `goal` (`screening`,
`response_surface`, `space_filling_doe`, `uncertainty`, `single_objective`,
`multi_objective`, `controller_tuning`, `calibration`, `robust`). It also returns
`starterParameters` with bounds around the present values, `starterObjectives`,
constraints made from the simulation's saved requirements, and `warnings`. Its
`recommendedRuns` fits the server's limit; `scaledUpRuns` is what the method would like
on a server that allows it.

## 3. Parameters

`list_variable_parameters` lists the numeric parameters of every block with their
present values, the solver settings, and the recorded signals. Then each parameter of
the study is an object.

For example: `block` "Controller", `param` "kp", `min` 0.5, `max` 20, `logScale` true and
`unit` "-". About its fields:

- `block` is an id or a unique label; `param` a numeric parameter key. A solver setting
  is varied with `setting` (`stopTime`, `step` or `tolerance`) instead. A model variable
  is varied through the block parameters that use it, or by sweeping with
  `settings.variables` on single runs.
- `min` and `max` are required (except for a Monte Carlo input with a `distribution`).
  Bounds are the most important choice of a study: too wide wastes runs on absurd
  designs and failed simulations; too narrow hides the optimum at an edge. A best
  candidate sitting on a bound means the bound should move.
- `logScale: true` for a parameter that spans a decade or more (needs `min` > 0);
  `integer: true` for whole numbers; `nominal` when the reference value is not the
  present value.
- Each parameter gets an **id**: `block:<block id>:<param>` or `setting:<name>`.
  Answers name inputs by label; `predict_surrogate`, `predict_surrogate_grid` and the
  robust settings take ids. `get_design_exploration` lists them under `parameters`.
- `fixedParameters` holds other values for the whole study without saving them, and
  `settings` overrides the solver settings for it.

## 4. Objectives and constraints

An example with one objective and two constraints. The entry of `objectives`: `signal`
"Error", `metric` "itae", `goal` "minimize", `tStart` 1. The entries of `constraints`:

| `signal` | `metric` | `op` | `limit` | `tStart` |
|---|---|---|---|---|
| Output | `overshootPct` | `le` | 10 | 1 |
| Control effort | `peakAbs` | `le` | 10 | |

What holds for them:

- **Metrics** of objectives and constraints: `rms`, `peakAbs`, `max`, `min`, `mean`,
  `std`, `final`, `peakToPeak`, `integralAbs`, `integralSq`, `itae`, `overshootPct`,
  `settlingTime`, `riseTime`. These are **not** the names of the analysis tools: here it
  is `overshootPct`, `integralAbs`, `integralSq`; there `overshootPercent`, `iae`,
  `ise`. A wrong name is refused with the list.
- **`goal`**: `minimize` (the default), `maximize`, or `target` with `targetValue`.
  Spell it exactly: an unknown goal is taken as `minimize`.
- **Window**: `tStart` and `tEnd`. The step metrics are taken over the window from its
  first sample: `settlingTime` counts from the window's start, `overshootPct` is
  relative to the change from the first to the last sample. Set `tStart` to the time of
  the step.
- **Signals** are recorded signals, by label or node id. A study that names a signal
  the simulation does not record is stopped after its first run, with the reason in
  `ceilingStopReason`.
- **Constraints**: `op` is `le`, `ge` or `between` (`limit`, `upperLimit`). A candidate
  is `feasible` when it meets all of them. Its `constraintMargins` are **negative or
  zero when satisfied and positive when violated** (for `le`: measured value minus
  limit).
- **Ids**: `obj_1`, `obj_2`, … and `con_1`, … in the order given.
- **Omitted objectives are filled in**: the tool picks an RMS objective on a recorded
  signal it judges to be an error. For a sweep, a DoE or a Monte Carlo that is harmless
  (the analysis tools work on any signal and measure); for an optimization always state
  the objective.
- A run whose objective or constraint cannot be measured (no samples in the window, a
  run that stops early) counts as a failed run, not as an infeasible one.

## 5. Budget

`numRuns` is the number of candidates (10 when omitted). What it buys:

| Method | Runs |
|---|---|
| `parameterSweep` | the full grid: the product of the levels of all parameters (`sweepSteps`, default 3, or the length of `sweepValues`), plus one with `includeBaseline: true`. `numRuns` is ignored. `min` and `max` are required even with `sweepValues` |
| `doe`, `monteCarlo` | `numRuns` points |
| `morrisScreening` | whole trajectories of (parameters + 1) runs; at least 2 trajectories |
| the six search methods | `numRuns` candidates, the first being the baseline (the present values), **plus one** replay of the best candidate at the end |
| `robustOptimization` | `numRuns` × training scenarios + validation scenarios + 1 |
| `calibration` | at least parameters + 2 |

- The size limit (`maxRuns`) applies to candidates; the daily allowance to simulations.
  A robust study of 10 candidates with 4 training and 4 validation scenarios passes a
  limit of 35 and costs 45 runs.
- A search may finish below `numRuns` when it has converged; the unused runs are given
  back.
- Typical refusals: *A study runs between 1 and N simulations…* (too large for
  `maxRuns`), *… needs N simulation runs and you have M left today* (HTTP 429: tell the
  user), *You already have 2 Design Exploration studies running*.
- With a small limit, spend it where it matters: screen first with few parameters and
  wide bounds, then optimize the two or three that matter in a narrow box
  (`create_followup_design_exploration` does the narrowing).

## 6. Preview, start, wait

1. **`preview_design_exploration`** with the same specification shows the points
   without running anything and without charge: `totalPlannedRuns`, `inputSummary` (the
   range actually drawn per parameter) and `firstPlannedRows`. It also validates the
   specification. Give it the `seed` the launch will have: then the points shown are
   the points that run. For the methods that choose their own points
   (`controllerTuning`, `nsga2`, `robustOptimization`) it shows only the baseline.
2. **`start_design_exploration`**. Pass `waitSeconds` (up to 300): the answer is then a
   compact summary with the study's `id`. Without it the answer is the study's whole
   record, which is long.
3. **`wait_for_design_exploration`** (`timeoutSeconds` up to 300) until `status` is no
   longer `running`. It returns the same compact summary; on a time-out, call it again.
   Do not poll with `get_design_exploration` in a loop.

An example of the arguments of `start_design_exploration`: the `simulationId`, `method`
"bayesianOptimization", `numRuns` 20, `seed` 7, `waitSeconds` 120.

Its `parameters`:

| `block` | `param` | `min` | `max` | `logScale` |
|---|---|---|---|---|
| Controller | `kp` | 0.5 | 20 | true |
| Controller | `ki` | 0.1 | 20 | true |

Its `objectives`: one entry with `signal` "Error", `metric` "itae", `goal` "minimize" and
`tStart` 1.

Its `constraints`: one entry with `signal` "Output", `metric` "overshootPct", `op` "le",
`limit` 10 and `tStart` 1.

Other options: `seed` (give one to make a study repeatable; otherwise the server picks
one and reports it), `maxParallel` (larger waves finish sooner but give a search fewer
rounds to learn from), `initialSamples` (the space-filling start of the Bayesian
methods), `maxWallTimeMs` and `maxComputeMs` (ceilings that stop the study),
`idempotencyKey` (a repeated call with the same key returns the first study instead of
starting another).

## 7. Reading a study

The summary of `wait_for_design_exploration`, and `get_design_exploration` (use
`includeCandidates: false` for a short answer), carry:

| Field | Meaning |
|---|---|
| `status` | `running`, `completed`, `cancelled`, `failed` |
| `outcome` | `verifiedImprovement`, `unverifiedImprovement`, `noImprovement`, `noFeasibleDesign`, `incomplete` |
| `completedRuns`, `succeededRuns`, `failedRuns`, `feasibleCount` | how the runs went |
| `recommendedRunIndex`, `pareto.recommendedIndex` | the run number of the recommended candidate |
| `pareto` | `paretoIndices`, `hypervolume`, `utopiaPoint`, `nadirPoint` |
| `sensitivity` | per objective: `pearson`, `spearman`, `standardizedBeta`, `varianceShare`, `rank` per parameter |
| `surrogates` | per objective: the fitted model's `looR2`, `looRmse`, `lengthScales` |
| `convergence` | best objective and front size after each wave |
| `verification`, `verified`, `approved` | replay and sign-off (section 9) |
| `ceilingStopReason` | why a study ended early |
| `errorSummary` | the most frequent error messages of failed runs |
| `morris`, `calibration`, `robust` | the method's own summary |

- **`outcome` first.** `noImprovement`: the baseline was already as good as anything
  found. `noFeasibleDesign`: nothing met the constraints (relax a limit, widen bounds,
  or read which constraint blocks: the `pareto-and-robust-design` skill).
  `unverifiedImprovement`: a better design was found and its replay is missing or
  failed. `incomplete`: the study did not finish.
- **Failed runs.** A few failures at the edge of the box are normal. Many mean the
  bounds reach into a region where the model does not run: read `errorSummary`, narrow
  the bounds.
- **Candidates.** `list_design_exploration_candidates` (filters `feasibleOnly`,
  `paretoOnly`, `status`, `source`; `sortByObjective`; `limit`, `offset`) and
  `get_design_exploration_candidate` (one run, with `rawInputs` by id,
  `constraintMargins`, `constraintViolations`, and the samples of a `signal`).
  Candidates are numbered by `runIndex` from 1.
- **`source`** says where a candidate came from: `baseline`, `sweep`, `doe`,
  `monte_carlo`, `initial`, `bayesian`, `multi_objective`, `nsga2`, `grid_1d`, `de`,
  `robust`, `calibration`.
- **Sobol indices** (`sobolFirst`, `sobolTotal`) appear in `sensitivity` only when the
  fitted model has enough points: at least four per parameter and at least 12. A
  10-run study has correlations only.
- **Signals across runs.** `get_design_exploration_signals` returns the spread of one
  signal's final value over the runs (`stats`) and, with `includeSeries`, the traces.
  Name the signal by its label or its node id, as in the other study tools; a name
  that fits none is refused with the list of those the study recorded.

## 8. Analysing a study

These tools compute from the candidates' recorded signals. They take `studyId`, a
`signal` and a `metric` **from the analysis family** (`final`, `max`, `rms`,
`overshootPercent`, `settlingTime`, `valueAt` with `atTime`, …), optional `tStart` /
`tEnd`, and `feasibleOnly`. They work on any recorded signal, whether or not it was an
objective, and on a study that is still running.

| Question | Tool |
|---|---|
| Mean, spread and percentiles of a measure | `design_exploration_statistics` |
| Its distribution | `design_exploration_histogram` |
| The band of a signal over time across the runs | `design_exploration_envelope` |
| Which inputs drive the measure | `design_exploration_sensitivity` |
| How it depends on one input | `design_exploration_dependence` |
| Interactions and curvature | `design_exploration_interactions` |
| Share of runs meeting limits | `design_exploration_yield` |
| The best and worst runs, with their inputs | `design_exploration_extremes` |
| Whether more runs would change the statistics | `design_exploration_convergence` |
| The trade-off along the Pareto front | `design_exploration_pareto_tradeoffs` |
| Which constraints block | `design_exploration_constraint_analysis` |
| How good the fitted models are | `design_exploration_surrogate_diagnostics` |
| Two studies against each other | `compare_design_explorations` |

**Two signs for a margin.** A candidate's `constraintMargins` are violations: negative
when satisfied, positive when violated. The margins of
`design_exploration_constraint_analysis` (`minMargin`, `finalistMargin`, the `margin` of
`worstRun`) are headroom: positive when satisfied. Say which one a reported number is.
For a limit the study did not declare, `design_exploration_yield` takes it as a
requirement on the signal.

Measures of the analysis tools are computed from thinned series and by other code than
the study's objectives: the same quantity can differ in the last digits from a
candidate's `objectives` value.

## 9. Verify, approve, apply

- **Verification** replays one candidate from the inputs the study stored and compares
  objectives and constraints within tolerances (1e-4 absolute or 0.1 % relative by
  default). The six search methods replay their recommended candidate by themselves
  when the study completes. `verify_design_exploration` does it on request for any
  candidate (`runIndex`); it costs one run and needs a finished study. It replays an
  existing candidate: it cannot simulate a new point.
- `verification` holds `passed`, `objectiveDiffs`, `constraintDiffs`,
  `feasibleOnReplay` and `parameterDeltas` (each parameter's change from the baseline):
  the material for reporting a result.
- **Approval**, `approve_design_exploration`, records a sign-off on the replayed
  candidate, bound to the study's inputs and results. It needs a passed verification.
  Do it only when the user asks for a sign-off.
- **Applying**, `apply_design_exploration_candidate`, writes the candidate's parameter
  values into the saved simulation (the study's own, or `targetSimulationId`). Without
  `runIndex` it takes the verified or recommended candidate. It does not require
  verification or feasibility, writes only the study's parameters (not
  `fixedParameters` or `settings` of the study), and keeps no backup: make a copy with
  `duplicate_simulation` first (the connection this plugin uses cannot take a
  snapshot), and apply only when the user wants the simulation changed. Afterwards run
  once and compare with the candidate.
- `get_design_exploration_manifest` is the audit record: hashes of inputs and results,
  the ledger of every attempt with its compute time, verification and approval.
  `ciPassed` there means *completed with a feasible design and no failed replay*; it is
  true for a study that was never replayed. `get_design_exploration_report` returns the
  study's HTML report as text.

## 10. Continuing, and housekeeping

- **`create_followup_design_exploration`** starts a new study in a narrower box around
  the best candidates of a finished one, varying only the parameters that mattered
  (`topParameters`, `zoomFraction`). `dryRun: true` shows the narrowed ranges without
  starting. It uses the simulation as saved now and does not carry the source study's
  `fixedParameters`, `settings`, robust or calibration options.
- **`resume_design_exploration`** gives a search more runs (`additionalRuns`), up to
  `maxRuns` in total. Only the six search methods can be resumed; a sweep, DoE, Monte
  Carlo or Morris study needs a new study. A resume replays the finalist again and
  withdraws an approval.
- **`cancel_design_exploration`** stops a running study and keeps what finished.
  **`delete_design_exploration`** removes a study and its results: only when the user
  asked.
- **`list_design_explorations`** finds earlier studies (of one simulation with
  `simulationId`).

## 11. Organizations

Studies can belong to an organization with roles (author, reviewer, admin), budgets and
retention: `orgId` on start and on `list_design_explorations`, and the tools
`list_optimization_orgs`, `create_optimization_org`, `get_optimization_org_budget`,
`set_optimization_org_member_role`, `list_optimization_service_accounts`,
`create_optimization_service_account`, `revoke_optimization_service_account`,
`purge_optimization_org_retention`. An organization's study is approved by another
member than the one who ran it. Use these only when the user works with an
organization and asks; never create accounts, change roles or purge studies on your own
initiative. Creating an organization, changing members and creating or revoking service
accounts need the account's own sign-in in the web application: the connection this
plugin uses is refused (*… is not possible with an access token*). The sign-in value
of a new service account is shown once: it is for the user alone, and is stored and
repeated nowhere.

## 12. Reporting a study

State the method, the parameters with their bounds, the objective and constraints with
their windows, the number of runs (succeeded, failed, feasible) and the seed. Give the
recommended candidate's inputs and measured values with its `runIndex`, the improvement
over the baseline, and whether it was verified. Name what limits the conclusion: a
small budget, a bound that binds, a fitted model of low quality, failed runs. Say
whether anything was applied to the simulation.

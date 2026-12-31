---
name: doe-and-surrogates
description: How to plan, run and analyse Design of Experiments, Morris screening and fitted-model (Gaussian process surrogate) studies in Avetrion with the MCP tools - choosing among Sobol, Latin hypercube, central composite, Box-Behnken and full factorial designs within the run limit, screening many parameters, reading main effects, interactions and curvature, judging a surrogate by its leave-one-out figures, predicting untried points and confirming them, and narrowing the bounds for a follow-up study. Use when exploring a multi-parameter design space, ranking which parameters matter, building a response surface, or querying a fitted surrogate.
---

# Design of experiments and surrogate models

Runs count against the account's allowance. When only a preview or a plan was asked for,
stop there. Save changes, apply a design or approve one only when the user asks.

A designed experiment spreads a limited number of runs over the space of the parameters
so that their effects can be told apart. A surrogate is a model fitted to those runs
that predicts the result at points not run. The `design-exploration` skill covers what
all studies share (limits, specification, starting, waiting, candidates); this skill
covers the choice of design and the reading of what it yields.

## 1. A sequence that works within a small budget

With 35 runs per study (as shipped; `get_design_exploration_config` gives the real
`maxRuns`) one study cannot do everything. Work in stages:

1. **Screen** when there are more than four or five parameters: `morrisScreening`, or a
   space-filling `doe`, with wide bounds. Outcome: the few parameters that matter.
2. **Map** those few: a `doe` with `sobol`, `lhs`, `centralComposite` or `boxBehnken`.
   Outcome: effects, interactions, curvature, and a surrogate.
3. **Narrow or optimize**: `create_followup_design_exploration` around the best region,
   or an optimization (the `design-exploration` and `pareto-and-robust-design` skills).

`plan_design_exploration` with `goal` `screening`, `response_surface` or
`space_filling_doe` (and `parameterCount`) recommends the method and the strategy, and
lists under `classicalDoeRunSizesForK` how many runs each classical design takes for
that number of parameters. Its `recommendedRuns` is the default budget of 10 unless
`budgetRuns` is given; `scaledUpRuns` is the size of a fuller design within the
server's limit.

**Declare the objectives.** A surrogate, the study's own `sensitivity` and the
interaction analysis by objective exist only for declared objectives. Without them the
tool adds an RMS objective on a signal of its choosing.

## 2. Choosing the design

`method: "doe"` with `doeStrategy`:

| Strategy | Points | Good for | Limits |
|---|---|---|---|
| `sobol` (default) | any `numRuns`; most even at 8, 16, 32 | filling the space evenly; surrogates; adding a second study later | no exact corner or centre points |
| `lhs` | any `numRuns` | filling the space; each parameter's range is covered evenly | pairs of parameters less evenly than Sobol |
| `fullFactorial` | levels^parameters: 2 levels need 4, 8, 16, 32 runs for 2 to 5 parameters; 3 levels 9, 27 | all interactions, exactly | grows fast; refused when two levels do not fit `numRuns` |
| `centralComposite` | corners, face centres and centre: 9, 15, 25 for 2, 3, 4 parameters | a quadratic response surface (curvature) | 5 parameters need 43 |
| `boxBehnken` | edge midpoints and centre: 13, 25 for 3, 4 parameters | a quadratic surface without the extreme corners | 3 parameters or more (with 2 it becomes a central composite) |

- Set `numRuns` to the design's own size. A classical design larger than `numRuns` is
  cut to a selection of its points and a smaller one is filled up, and either loses the
  design's balance. `preview_design_exploration` shows `totalPlannedRuns` and the first
  rows without running anything.
- The central composite here is face-centred: its points stay inside the bounds.
- A DoE has no baseline run and no replay unless asked; `includeBaseline: true` makes
  run 1 the present design and takes one of the `numRuns`.
- As a rule of thumb a space-filling design wants about ten runs per parameter for a
  usable surrogate: three parameters fit one study, six do not. Screen first.
- A grid of chosen levels is `method: "parameterSweep"`: `sweepSteps` or `sweepValues`
  per parameter (and `min`, `max` in any case). Its size is the product of the levels:
  three parameters at three levels are 27 runs.

An example of the arguments of `start_design_exploration`: the `simulationId`, `method`
"doe", `doeStrategy` "centralComposite", `numRuns` 15, `seed` 3, `waitSeconds` 120.

Its `parameters`:

| `block` | `param` | `min` | `max` |
|---|---|---|---|
| Controller | `kp` | 1 | 10 |
| Controller | `ki` | 0.5 | 8 |
| Controller | `kd` | 0 | 1 |

Its `objectives`:

| `signal` | `metric` | `goal` | `tStart` |
|---|---|---|---|
| Error | `itae` | `minimize` | 1 |
| Control effort | `peakAbs` | `minimize` | |

## 3. Screening many parameters: Morris

`method: "morrisScreening"` changes one parameter at a time along random paths
(trajectories) through a four-level grid, and measures the effect of each step.

- **Budget**: each trajectory takes parameters + 1 runs and at least 2 trajectories are
  needed, so `numRuns` must be at least 2·(parameters + 1). Only whole trajectories
  run. With 35 runs: 6 parameters get 5 trajectories, 10 parameters 3, 16 parameters 2.
  More trajectories give tighter intervals; 2 give a rough ranking only. The default of
  10 runs screens at most 4 parameters.
- **Result**: the study's `morris`, on the **first objective only**: per parameter
  `muStar` (mean size of its effect: the importance), `mu` (mean signed effect: the
  direction, when `mu` and `muStar` are close in size), `sigma` (how much the effect
  varies from place to place: large against `muStar` means non-linearity or
  interaction), `muStarCiLow` / `muStarCiHigh` (a 95 % interval), `rank` (1 = most
  important) and `inactive` (the interval says the effect is negligible).
- Effects are per whole range of each parameter, so they depend on the bounds chosen.
- The entries come in the order of the study's parameters: sort by `rank`.
- Drop the `inactive` parameters (hold them at nominal) and map the rest.
  `create_followup_design_exploration` does exactly that, ranking by `muStar`.

## 4. Reading effects

- **The study's `sensitivity`** (in `get_design_exploration` and the wait summary), per
  declared objective: `pearson`, `spearman`, `standardizedBeta`, `varianceShare` and
  `rank` per parameter, and `linearR2` (how much a straight-line model explains).
  `sobolFirst` and `sobolTotal` are added when the fitted model has at least four points
  per parameter and at least 12 (and no more than 16 parameters); they come from the
  surrogate, not from extra runs. `sobolTotal` well above `sobolFirst` means the
  parameter acts through interactions.
- **`design_exploration_sensitivity`** does the same for any recorded signal and
  analysis measure (`signal`, `metric`), with `chanceLevel`: a correlation smaller than
  that is noise. At 15 runs the chance level is 0.52: only strong effects show.
- **`design_exploration_dependence`** (`input`) shows the measure along one parameter in
  groups of runs: the shape of the effect (rising, saturating, with an optimum).
- **`design_exploration_interactions`** (by `objective`, or `signal` and `metric`)
  fits main effects, each parameter's curvature and each pair's interaction on inputs
  scaled to −1…+1:
  - `mainEffects` (`mainStdCoeff`), `quadraticCurvature` (`quadraticStdCoeff`, `shape`:
    `convex_u_shaped` has an interior minimum, `concave_inverted_u` an interior
    maximum), `twoFactorInteractions` (`interactionStdCoeff`, `quadrantMeans`: the
    mean result in each corner of the pair).
  - `rSquaredLinearMainEffects` against `rSquaredFullSecondOrder`: the gain is how much
    interactions and curvature add. The second-order figure exists only with enough
    runs: 7 for 2 parameters, 11 for 3, 16 for 4, 22 for 5.
  - `shape` is stated for every parameter whether or not its curvature is real: read
    the size of the coefficient against the main effects.
- Effects are those over the ranges studied. A parameter that matters little here may
  matter a great deal outside its bounds.

## 5. The surrogate

After three succeeded runs the study fits a Gaussian process per declared objective
(and per constraint, for feasibility), and refits as runs arrive. `surrogates` in
`get_design_exploration` lists them with `trainedPoints`, `looR2`, `looRmse`, `looMae`
and `lengthScales`.

**Judge it before using it**: `design_exploration_surrogate_diagnostics`.

| Field | Meaning |
|---|---|
| `looR2` | how well each run is predicted from the others (leave-one-out): 1 is perfect, 0 no better than the mean |
| `fidelityVerdict` | `high_fidelity` (`looR2` from 0.85), `moderate_fidelity` (from 0.60), `low_fidelity_needs_infill` |
| `normalizedRmseOfRange` | the typical prediction error as a share of the objective's range |
| `meanPredictionBias` | systematic over- or under-prediction |
| `within1SigmaShare`, `within2SigmaShare`, `uncertaintyCalibration` | whether the stated uncertainty is honest: `well_calibrated`, `overconfident_narrow_sigma` (errors larger than it claims) or `conservative_wide_sigma` |
| `rankedLengthScales` | shortest first: the parameters along which the objective changes fastest |
| `worstLooOutliers` | the runs it predicts worst, with their inputs: often a region where the response changes abruptly |

- With `high_fidelity`, predictions rank designs reliably. With `moderate_fidelity`
  they show trends; confirm anything decided from them. With
  `low_fidelity_needs_infill`, use the runs themselves, not the model: add runs (a
  second study in the same or a narrower box), narrow the bounds, or drop parameters.
- A DoE study cannot be resumed (the tool's own text may suggest it): more points mean
  a new study, with another `seed` so the points differ.
- An objective that jumps (a response that is stable in part of the box and unstable in
  the rest, a settling time that hits the end of the run) fits badly. Restrict the box
  to the well-behaved region, or study a smoother measure of the same thing.

**Query it**:

- `predict_surrogate` at one point: `inputs` keyed by **parameter id**
  (`block:<block id>:<param>`; the study's `parameters` list them). Parameters left out
  take their nominal value. Per objective it returns `mean` and `stdDev`; for a
  constraint the `mean` is the predicted margin (negative is satisfied) with
  `feasibilityProb`, and `overallFeasibilityProb` combines the constraints.
- `predict_surrogate_grid` over two parameters (`objectiveId`, `xParamId`, `yParamId`,
  `fixedInputs` for the others, `resolution`): `means` and `stdDevs` as a table with
  one row per y value, and `minMean`, `maxMean`, `maxStd`. The response surface in
  numbers: where the valley is, and where the model is unsure (`stdDevs` high, far
  from any run).
- `batch_predict_surrogate` ranks up to 64 candidate `points` (keyed by id or label) by
  one objective, those likely feasible first (`minFeasibilityProb`). The ranking uses
  the predicted mean only: look at `stdDev` before trusting a winner.

**A prediction is not a result.** Confirm a point chosen from the surrogate with one
real run: `run_simulation` with the point as `parameters`, then measure with the
analysis tools. `verify_design_exploration` replays candidates of the study only; it
cannot run a new point. Predictions outside the studied bounds are extrapolation and
carry no weight.

## 6. Narrowing: the follow-up study

`create_followup_design_exploration` builds the next study from a finished one:

For example: `sourceStudyId` (the id of the finished study), `topParameters` 3,
`zoomFraction` 0.4 and `dryRun` true. What it does:

- It ranks the parameters (by Morris `muStar`, else Sobol total index, else
  correlation), keeps the `topParameters` most important ones and locks the others at
  the best candidate's values.
- It centres a box on the best candidate with `zoomFraction` of each kept parameter's
  range, widened to hold the best `eliteFraction` of the candidates, inside the
  original bounds.
- `dryRun: true` returns `activeParameters` (with `previousRange` and `narrowedRange`)
  and `lockedParameters` without starting anything: check them, then call again without
  it. `method` chooses what runs next (by default a Bayesian optimization for one
  objective, a multi-objective one for several); `numRuns`, `seed` and `waitSeconds`
  as usual.
- It builds on the simulation as saved now and takes none of the source study's
  `fixedParameters` or `settings` overrides: if the source study used them, start the
  narrower study yourself with `start_design_exploration`.
- A best candidate on the edge of the box means the optimum may lie outside: move the
  bounds rather than zooming in.

## 7. Reporting

Name the design and why it was chosen, the parameters with their bounds, the number of
runs (succeeded, failed) and the seed. Rank the parameters with the figure used
(`muStar` with its interval, correlation against the chance level, Sobol index) and say
what the ranking is relative to (the bounds). Quote the surrogate's `looR2` and verdict
with every prediction, mark predictions as predictions, and give the confirming run for
any point recommended from the model.

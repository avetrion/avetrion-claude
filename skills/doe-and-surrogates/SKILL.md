---
name: doe-and-surrogates
description: How to plan, execute, and analyze Design of Experiments (DoE) and Gaussian Process surrogate studies in Avetrion - selecting screening, response-surface, or space-filling designs, quantifying 2-factor interactions and curvature, validating GP surrogates with LOO-CV diagnostics, and narrowing parameter bounds sequentially. Use when exploring multi-parameter design spaces, running Full Factorial, Central Composite, Box-Behnken, Sobol, LHS, or Morris screening studies, or querying fitted surrogates.
---

# Design of Experiments (DoE) and surrogate modeling

Runs count against the account's allowance. When only a preview or a plan was asked for,
stop there. Save changes, apply a design or approve one only when the user asks.

Design of Experiments maps how multiple parameters jointly govern system behavior,
separates main effects from 2-factor interactions and quadratic curvature, and trains
Gaussian Process (GP) surrogates for instantaneous response-surface exploration.

## 1. Plan the study before spending runs

1. Verify that the nominal simulation runs cleanly (`run_simulation`) and records every
   outcome of interest through a `scope` block.
2. Call `plan_design_exploration` with your engineering `goal` (`"screening"`,
   `"response_surface"`, `"space_filling_doe"`, `"single_objective"`, `"multi_objective"`,
   `"uncertainty"`, `"calibration"`, or `"robust"`):
   - It inspects the diagram's numeric parameters (`list_variable_parameters`), recorded
     signals, saved requirements, and account limits (`get_design_exploration_config`).
   - It computes exact classical DoE run counts for `k` factors and recommends the best
     `method`, `doeStrategy`, and `recommendedRuns`.
3. Use `logScale: true` on positive parameters whose bounds span an order of magnitude or
   more (gains, stiffnesses, time constants, filter cutoffs).
4. Call `preview_design_exploration` to inspect the generated design matrix and per-input
   distribution before launching `start_design_exploration`.

## 2. Choosing the right DoE strategy

| Factor count & goal | `method` & `doeStrategy` | Run count & properties |
|---|---|---|
| `k >= 6`, screen vital few vs. trivial many | `method: "morrisScreening"` | `(k + 1) * r` runs (`r = 6..10` trajectories). Ranks total influence `muStar` (with 95% bootstrap CI) and flags nonlinear/interacting factors via high `sigma`. |
| `k = 2..4`, all corner combinations | `method: "doe"`, `doeStrategy: "fullFactorial"` | `2^k` (or `m^k`) corners; orthogonal main and interaction effects, no interior curvature without center/axial runs. |
| `k = 2..5`, quadratic response surface | `method: "doe"`, `doeStrategy: "centralComposite"` | `2^k + 2k + 1` runs (corners + axial star points + center); estimates linear, 2-factor interaction, and quadratic `x_i^2` curvature terms. |
| `k = 3..5`, quadratic surface avoiding extreme corners | `method: "doe"`, `doeStrategy: "boxBehnken"` | Edge midpoints + center (`13` runs for `k=3`, `25` for `k=4`, `41` for `k=5`); ideal when simultaneous extreme corners blow up the solver or violate physical limits. |
| Any `k`, global GP surrogate & Sobol indices | `method: "doe"`, `doeStrategy: "sobol"` | Use powers of 2 (`16, 32, 64, 128`) for balanced low-discrepancy space filling across projections. |
| Any `k`, stratified space filling | `method: "doe"`, `doeStrategy: "lhs"` | `~10 * k` runs; stratified 1D marginal coverage for arbitrary run budgets. |

**Set `numRuns` to the design's run count** (`plan_design_exploration` gives it). It is 16
if not given: a larger classical design is then cut down to a selection of its points, a
smaller one is filled up with space-filling points, and a full factorial that does not fit
is refused.

## 3. Analyzing DoE results: main effects, interactions, and curvature

Do not stop at linear Pearson correlation — physical and control systems routinely have
interior sweet spots (curvature) and gain/plant couplings (interactions):

1. **Global sensitivity & Sobol variance shares**:
   - `get_design_exploration` reports per-objective sensitivity including GP-based Sobol
     first-order `sobolFirst` (S1) and total-order `sobolTotal` (ST) indices. When
     ST − S1 is large (above about 0.15), that parameter strongly interacts with others.
   - `design_exploration_sensitivity` ranks inputs against *any* post-hoc signal and
     measure (`overshootPercent`, `settlingTime`, `itae`, `rms`, `peakAbs`), even signals
     not declared as study objectives.
2. **Two-factor interactions and quadratic curvature**:
   - Call `design_exploration_interactions` (targeting a declared `objective` or any
     `signal` + `metric`).
   - Compare `rSquaredLinearMainEffects` against `rSquaredFullSecondOrder`: a large
     `interactionAndCurvatureR2Gain` proves linear sensitivity missed critical physics.
   - Inspect `quadraticCurvature` (`convex_u_shaped` vs. `concave_inverted_u`) to locate
     interior optima, and inspect `twoFactorInteractions` (`quadrantMeans` across
     `lowA_lowB`, `lowA_highB`, `highA_lowB`, `highA_highB`) to see synergistic or
     antagonistic parameter pairs.
3. **1D marginal response curves**:
   - Call `design_exploration_dependence` on top factors to tabulate binned mean/min/max
     outcomes and spot saturation thresholds or cliff edges.

## 4. Validating and querying Gaussian Process surrogates

Whenever a study has declared objectives and at least 3 succeeded runs, Avetrion fits an
ARD Matérn 5/2 Gaussian Process surrogate. Always verify surrogate quality before trusting
its predictions:

1. Call `design_exploration_surrogate_diagnostics`:
   - `fidelityVerdict`: `"high_fidelity"` (`looR2 >= 0.85`) is reliable for response-surface
     decisions; `"low_fidelity_needs_infill"` (`looR2 < 0.60`) needs more simulation runs
     (`resume_design_exploration` or a larger Sobol DoE).
   - `uncertaintyCalibration`: checks whether Leave-One-Out coverage within `±1σ` (~0.683)
     and `±2σ` (~0.954) is `"well_calibrated"`, `"overconfident_narrow_sigma"`, or
     `"conservative_wide_sigma"`.
   - `rankedLengthScales`: shorter ARD length scales mark the directions of sharpest
     response curvature.
   - `worstLooOutliers`: pinpoints the exact parameter regions where the surrogate missed
     most.
2. Once validated, explore the surrogate at zero simulation cost:
   - `predict_surrogate` evaluates a single point (`mean`, `stdDev`, `overallFeasibilityProb`).
   - `batch_predict_surrogate` evaluates and ranks up to 64 candidate designs in one call
     by feasibility probability and objective merit.
   - `predict_surrogate_grid` computes a 2D contour grid across any two parameters.
   - Always confirm any surrogate-picked design with an actual simulation (`run_simulation`
     or `verify_design_exploration`) before reporting it as final.

## 5. Sequential screening-to-optimization workflow

For systems with 6 to 30+ parameters, run a two-stage funnel rather than one massive blind
optimization:

1. **Stage 1 (Screen)**: run `start_design_exploration` with `method: "morrisScreening"`
   (or a coarse `sobol` DoE) and `wait_for_design_exploration`.
2. **Stage 2 (Zoom & Optimize)**: call `create_followup_design_exploration` with
   `sourceStudyId`, `topParameters: 4`, and `zoomFraction: 0.35` (pass `dryRun: true`
   first to review which low-impact parameters are locked and how the active bounds are
   narrowed around the elite feasible region, then `dryRun: false` to launch).

The locked parameters keep the source study's best values only inside the follow-up study.
When its result is applied, set them too (`design-exploration` skill, "Applying a design").

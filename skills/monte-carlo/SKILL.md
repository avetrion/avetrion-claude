---
name: monte-carlo
description: How to plan, run and analyse a Monte Carlo uncertainty study of an Avetrion simulation with the MCP tools, as a design exploration study with the monteCarlo method - choosing uncertain inputs and their distributions, sizing the sample within the run limits, previewing, starting and waiting, and reading spread, percentiles, yield against limits with its confidence, worst cases, which inputs matter, and whether the sample is large enough. Use when asked about robustness, tolerances, uncertainty, variability, worst case, probability of meeting a requirement, or which parameters matter most.
---

# Monte Carlo studies

Runs count against the account's allowance. When only a preview or a plan was asked for,
stop there. Save changes, apply a design or approve one only when the user asks.

A Monte Carlo study runs the simulation many times with its uncertain inputs drawn at
random from distributions, and describes the scatter of the results. It is a study of
method `monteCarlo`; the `design-exploration` skill covers what all studies share
(limits, starting, waiting, candidates). This skill covers what is particular.

## 1. Before starting

- **The nominal model must be right.** Run it once and check it (`run_simulation`,
  `check_requirements`). A scatter around a wrong answer is worthless.
- **Record what will be judged.** Every signal a limit refers to needs a Scope.
- **Know the budget.** `get_design_exploration_config` gives `maxRuns`: 35 as shipped,
  10 in a guest session, and each run counts against the day's allowance. With a few
  dozen runs a study estimates a mean and a spread well, a 5th or 95th percentile
  roughly, and a rare failure not at all (section 6).
- **Pick the inputs that are uncertain in reality**: component tolerances, loads,
  initial conditions, sensor gains and offsets, environmental values.
  `list_variable_parameters` lists the candidates with their present values. A handful
  of inputs with honest distributions says more than every parameter at ±10 %.

## 2. Distributions

Each uncertain input is a parameter with a `distribution`:

| `kind` | Give | Use for |
|---|---|---|
| `uniform` | `min` and `max`, or `plusMinusPercent` | a tolerance band with no preferred value |
| `normal` | `stdDev` or `stdDevPercent`; `mean` (default: the present value); optional `min`, `max` cut-offs | variation of a manufactured quantity |
| `logNormal` | `mu`, `sigma` of the logarithm; optional `min`, `max` | positive quantities spanning a wide range |
| `triangular` | `min`, `max` or `plusMinusPercent`; `mode` (default: the present value) | a best guess with hard limits |
| `bernoulli` | `p`, `low`, `high` | an on/off condition |
| `discrete` | `values`, optional `weights` | a few distinct cases |
| `constant` | `value` | holding an input fixed while keeping it in the table |

- `plusMinusPercent` and `stdDevPercent` are relative to the parameter's present value
  in the diagram; they are refused when that value is 0 or not a number (give explicit
  bounds).
- A tolerance of ±5 % read as "three standard deviations" is `stdDevPercent` of about
  1.7; read as a hard band it is `uniform` with `plusMinusPercent: 5`. Ask which is
  meant when it matters: the uniform band is the more pessimistic.
- A parameter with only `min` and `max` is drawn uniformly between them.
- A solver setting can be an input too (`setting` in place of `block` and `param`).
- An unbounded `normal` can draw values that are not physical (a negative mass): add
  `min` and `max`.

## 3. Specify, preview, start

An example of the arguments of `start_design_exploration`: the `simulationId`, `method`
"monteCarlo", `numRuns` 35, `seed` 11, `waitSeconds` 120.

Its `parameters`, each with a `distribution`:

| `block` | `param` | `distribution` |
|---|---|---|
| Mass | `mass` | `kind` "normal", `stdDevPercent` 3, `min` 0.8, `max` 1.2 |
| Spring | `stiffness` | `kind` "uniform", `plusMinusPercent` 10 |
| Damper | `damping` | `kind` "triangular", `plusMinusPercent` 20 |

Its `objectives`: one entry with `signal` "Mass position (m)", `metric` "peakAbs" and
`goal` "minimize".

Its `constraints`: one entry with `signal` "Mass position (m)", `metric` "peakAbs", `op`
"le" and `limit` 0.15.

What to know about these arguments:

- **`preview_design_exploration`** with the same arguments (without `waitSeconds`)
  shows, per input, the range and mean actually drawn (`inputSummary`) and the first
  rows, without running anything. Check that the drawn ranges are what was meant. When
  only a preview was asked for, skip the nominal run and stop here.
- **`samplingMethod`**: `lhs` (Latin hypercube, the default) spreads the sample evenly
  over each input's distribution and gives steadier statistics from few runs; `random`
  is plain independent sampling.
- **`seed`**: give one, so the study can be repeated exactly. Another seed gives an
  independent sample.
- **Objectives and constraints are optional** here. Declaring the quantity of interest
  as an objective makes the study compute its `sensitivity` and a fitted model for it;
  declaring a limit as a constraint marks each run `feasible` or not, so `feasibleCount`
  over the succeeded runs is the yield at a glance. The names of these metrics are the
  study family's (`overshootPct`, `integralAbs`). Without objectives the tool fills in
  an RMS objective on a signal of its own choice, which does no harm.
- A Monte Carlo study has no baseline run and no replay unless asked
  (`includeBaseline: true` makes run 1 the nominal design, within `numRuns`).
- Then `wait_for_design_exploration` until `status` is `completed`.

## 4. First look

From the summary: `succeededRuns`, `failedRuns`, `feasibleCount`.

- **Failed runs are a result.** A run fails when the simulation fails or a declared
  measure cannot be taken. `get_design_exploration` (`includeCandidates: false`) lists
  the commonest messages under `errorSummary`;
  `list_design_exploration_candidates` with `status: "error"` shows which inputs they
  had. A design that cannot be simulated in a corner of its tolerance range may be a
  design that does not work there, or a model that is too fragile: find out which
  before reporting statistics of the runs that succeeded.

## 5. The analysis tools

Each takes `studyId`, a `signal`, and a `metric` of the **analysis family**: `final`,
`min`, `max`, `mean`, `rms`, `peakAbs`, `overshootPercent`, `settlingTime`, `riseTime`,
`valueAt` (with `atTime`), and the others `get_design_exploration_config` lists under
`analysisMetrics`. `tStart` and `tEnd` restrict the span. They work on any recorded
signal, declared or not.

| Question | Tool | Read |
|---|---|---|
| How much does it scatter? | `design_exploration_statistics` | `distribution`: `mean` with `meanConfidence95`, `std`, `coefficientOfVariation`, `min`, `p5`, `p50`, `p95`, `max` (other `percentiles` on request; up to 8 `signals` per call) |
| What shape has the distribution? | `design_exploration_histogram` | `bins` with `from`, `to`, `runs`, `share`: skew, two humps, a tail |
| What does the signal's band look like over time? | `design_exploration_envelope` | rows of time with `mean`, `min`, `p5`, `p50`, `p95`, `max`; `widestSpread` says when the runs differ most |
| How often are the limits met? | `design_exploration_yield` | per requirement and for `all`: `runsMeeting`, `of`, `share`, `confidence95` |
| Which runs are the worst? | `design_exploration_extremes` | `lowest` and `highest` with each run's `runIndex` and `inputs` |
| Which inputs cause the scatter? | `design_exploration_sensitivity` | `inputs` ordered by strength: `spearman`, `pearson`, `standardizedCoefficient`; `rSquaredOfLinearFit`; `chanceLevel` |
| How does the result depend on one input? | `design_exploration_dependence` | `groups` of runs along the `input`, each with `mean`, `min`, `max` |
| Do inputs act together? | `design_exploration_interactions` | `twoFactorInteractions`, `quadraticCurvature` |
| Is the sample large enough? | `design_exploration_convergence` | the mean and its `halfWidthOfMean95` as runs accumulate |
| Did a design change help? | `compare_design_explorations` | `change.meanShift`, `stdRatio`, `kolmogorovSmirnov.verdict` |

**Yield**, the usual headline, comes from `design_exploration_yield`.

Pass the `studyId`, and one entry in `requirements` per row of this example:

| `name` | `signal` | `metric` | `max` |
|---|---|---|---|
| Peak position | Mass position (m) | `peakAbs` | 0.15 |
| Settles | Mass position (m) | `settlingTime` | 2 |

How the runs are counted:

- A run meets a requirement when its measure exists and lies within `min` and `max`. A
  response that never settles does not meet a settling-time limit.
- Runs that failed to simulate count as not meeting the requirements, unless
  `ignoreFailedRuns` is set. Say which was used.
- `inputsOfRunsNotMeeting` compares the inputs of failing and passing runs
  (`shiftInStdDevs`): the inputs whose values set the failing runs apart. That is the
  first clue to the cause; `firstRunsNotMeeting` gives run numbers to look at with
  `get_design_exploration_candidate`.

**Sensitivity**:

- A correlation whose size is below `chanceLevel` (two over the square root of the
  number of runs: 0.34 at 35 runs) is not distinguishable from chance. Report only the
  inputs clearly above it.
- When `rSquaredOfLinearFit` is low, a `fitNote` says the dependence is not linear:
  trust `spearman`, and look at `design_exploration_dependence` for the inputs that
  matter.
- Sensitivity here is relative to the distributions given: an input with a tight
  tolerance ranks low even if the model is very sensitive to it.

## 6. How far a small sample goes

- **Mean**: `meanConfidence95` is its uncertainty; `design_exploration_convergence`
  shows it shrinking, and `final.halfWidthAsShareOfMean` puts it in proportion. The tool
  gives numbers, not a verdict: the sample is large enough when that half-width is
  small against the margin to the limit.
- **Percentiles**: `p5` and `p95` of 35 runs rest on the two most extreme runs at each
  end. Quote them as estimates.
- **Yield**: always quote `confidence95`. With all of 35 runs passing, the interval
  still reaches down to about 90 %: such a study cannot show a yield of 99 %. With 10
  runs passing out of 10 it reaches down to about 72 %.
- **Rare failures** (one in a thousand) are beyond a study of this size. Then argue
  from margins instead: how many standard deviations lie between the mean and the limit
  (`mean`, `std`), and what the worst run looks like.
- More samples than one study allows: run further studies with other seeds.
  `compare_design_explorations` says whether two of them agree; the tools do not pool
  studies, so report them side by side.

## 7. From analysis to design

- An input that dominates the scatter is the tolerance to tighten, or the quantity to
  make the design insensitive to.
- To make the design itself tolerant, search for it: a `robustOptimization` study (the
  `pareto-and-robust-design` skill), then a Monte Carlo study of the result to confirm.
- To judge a change, run the same study (same inputs, same seed) before and after and
  use `compare_design_explorations`: with the same seed the two samples are drawn
  alike, so the difference is the design's.

## 8. Reporting

Give the inputs with their distributions, the number of runs (succeeded and failed), the
sampling method and seed; for each quantity the mean with its confidence, the spread and
the percentiles; the yield with its confidence interval and how failed runs were
counted; the inputs that matter, with the chance level; and the worst run with its
inputs. State plainly what the sample size cannot support.

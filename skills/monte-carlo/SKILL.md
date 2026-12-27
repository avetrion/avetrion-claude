---
name: monte-carlo
description: How to plan, run and analyse a Monte Carlo study of an Avetrion simulation with the MCP tools - choosing uncertain inputs and distributions, starting and monitoring a batch, and reading the spread, sensitivity, yield, worst cases and convergence. Use when asked about robustness, tolerances, uncertainty, variability, worst case, probability of meeting a requirement, or which parameters matter most.
---

# Monte Carlo studies

A Monte Carlo batch runs one simulation many times. In each trial the uncertain inputs
are drawn afresh from their distributions, and the recorded signals are kept. The study
answers: how much does the outcome vary, how often is a requirement met, which inputs
cause the variation, and what do the worst cases look like.

## 1. Prepare

- The outcome must be recorded: a Scope on every signal to be judged.
- Run the simulation once (`run_simulation`) and check it behaves at nominal values.
  A study of a model that is wrong at nominal is wasted.
- `list_variable_parameters { simulationId }` lists every numeric parameter with its
  current value, and the recorded signals.
- `get_monte_carlo_limits` gives the most trials per batch for this account.

## 2. Describe the uncertain inputs

Each input is a block parameter (`block` + `param`) or a solver setting (`setting`) with
a distribution:

| distribution | fields | use for |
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
  { "block": "R1", "param": "resistance", "distribution": "uniform", "plusMinusPercent": 10 },
  { "block": "Controller", "param": "kp", "distribution": "normal", "stdDevPercent": 5 },
  { "block": "Delay", "param": "delay", "distribution": "triangular", "min": 0.01, "mode": 0.015, "max": 0.03 }
]
```

A tolerance quoted as "±x %" without more is usually `uniform`; "x % (1 sigma)" is
`normal`. A 3-sigma tolerance of ±x % is `normal` with `stdDevPercent: x/3`. If the user
did not say, state the assumption you made.

`preview_monte_carlo` draws the values without running anything: check the ranges are
what was meant.

## 3. Run

```json
{
  "simulationId": "…",
  "parameters": [ … ],
  "numRuns": 200,
  "samplingMethod": "lhs",
  "seed": 1
}
```

- **How many trials.** 100 to 200 for means, spreads and sensitivities. For a yield near
  p, the 95 % interval is roughly ±2·sqrt(p(1−p)/n): 200 trials give about ±3 points at
  95 % yield; estimating a 1 % failure rate needs thousands. Start smaller, read
  `monte_carlo_convergence`, and run more if the estimates still drift.
- **Sampling.** `lhs` (Latin hypercube) covers the ranges evenly and gives steadier
  estimates of means and sensitivities for the same number of trials; `random` is plain
  independent sampling.
- **Seed.** Give one so the study can be repeated exactly, and to compare two designs
  under the same draws.
- `fixedParameters` and `settings` override saved values for the whole batch without
  saving them.

`start_monte_carlo` returns at once with a `batchId`. `wait_for_monte_carlo` blocks
until the batch finishes (call again if it reports still running). `cancel_monte_carlo`
stops it; finished trials are kept.

## 4. Analyse

Every analysis takes one number per trial: a `metric` of a `signal` (default `final`),
optionally within `tStart`/`tEnd`. Choose the measure the requirement is about:
`overshootPercent`, `settlingTime`, `max`, `peakAbs`, `rms`, `valueAt` + `atTime`.

| Question | Tool |
|---|---|
| How much does the outcome vary? | `monte_carlo_statistics` (mean with confidence interval, std, percentiles) |
| What shape is the distribution? | `monte_carlo_histogram` |
| How wide is the band over time? | `monte_carlo_envelope` |
| Which inputs cause the variation? | `monte_carlo_sensitivity` |
| How exactly does the outcome follow one input? | `monte_carlo_dependence` |
| What share of trials meets the requirements? | `monte_carlo_yield` |
| What are the worst cases and what produces them? | `monte_carlo_extremes`, then `get_monte_carlo_trial` |
| Were there enough trials? | `monte_carlo_convergence` |
| Did a design change help under uncertainty? | `compare_monte_carlo_batches` |
| Inputs and status of each trial | `list_monte_carlo_trials` |

Reading them:

- **Statistics.** Quote the mean with its 95 % interval, and percentiles (p5 to p95)
  for the spread; minimum and maximum of a sample depend on the number of trials.
- **Sensitivity.** Inputs are ranked by rank correlation. Values within the reported
  `chanceLevel` of zero mean "no detectable influence". A low R² of the linear fit means
  non-linear effects or interactions: use `monte_carlo_dependence` on the top inputs.
  Sensitivity depends on the ranges given: a parameter with a narrow tolerance looks
  unimportant even if the model is sensitive to it.
- **Yield.** Report the share with its interval, not a bare percentage. Trials that
  failed to run count against the yield by default; look at why they failed
  (`get_monte_carlo_batch` groups the errors): a solver failure at extreme inputs is
  either a real instability or a numerical problem, and the difference matters.
  `inputsOfTrialsNotMeeting` shows which inputs set the failing trials apart.
- **Worst cases.** `monte_carlo_extremes` gives the trials and their inputs.
  `run_simulation` with `parameters` set to those inputs reproduces a trial as an
  ordinary run for full analysis.

## 5. Report

State: the inputs and their distributions (and any assumed), the number of trials,
sampling method and seed, the outcome measured, its spread, the yield against each
requirement with its interval, the inputs that matter most, the worst case found, and
how many trials failed to run. Say plainly if the number of trials is too small for the
conclusion asked for.

## Improving a design

1. Batch A on the current design. 2. Use sensitivity and worst cases to decide what to
change (tighten the tolerance of the dominant input, or change the design to be less
sensitive to it). 3. Make the change, run batch B with the same seed and inputs.
4. `compare_monte_carlo_batches` for the shift, and `monte_carlo_yield` on both.

To have the design searched for instead, use a `robustOptimization` study
(`design-exploration` skill), then check its design with a batch as above.

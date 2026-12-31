---
name: compare-runs
description: How to compare Avetrion simulation runs with the MCP tools - two runs signal by signal with what differed in their inputs, several runs side by side in one table, a signal against its reference or against a signal of another run, the delay and gain between two signals, and keeping the runs that matter. Use when asked what a change did, which variant is better, whether two results agree, or to validate one model against another.
---

# Comparing runs

## 1. Have the runs to compare

- Every run of a saved simulation is recorded with the diagram and settings it was
  made with. `list_runs` shows a simulation's runs, newest first, with `when`,
  `status`, the solver settings and, where set, `name`, `pinned` and `notes`.
- The history keeps the newest 100 runs of a simulation. Before a long piece of work,
  mark the baseline: `annotate_run` with `pinned: true` and a `name`
  (`"Baseline before retune"`). A pinned run is never trimmed.
- To make the two sides of a comparison, run the simulation twice with different
  `parameters` or `settings` on `run_simulation`: nothing needs to be saved. Change one
  thing between the runs, so the difference has one cause.
- Keep the handles. `"<simulationId>#latest"` moves with every new run: do not use it
  for the baseline.

## 2. Two runs: what changed, and what it did

`compare_runs` with `baseline` and `run`:

For example: `baseline` "…#12", `run` "…#13", and `signals` with "Output" and "Control
effort".

Per signal it returns both runs' `final`, `min`, `max` and `mean`, and a `difference`
(run minus baseline, over the time both cover):

| Field | Meaning |
|---|---|
| `rmsDifference` | typical size of the difference |
| `rmsDifferenceOfRange` | the same as a share of the baseline signal's range; `null` for a flat baseline |
| `maxAbsDifference`, `tMaxAbsDifference` | the largest difference and when it occurs |
| `meanDifference` | signed average: a persistent offset |
| `finalDifference` | difference at the end |
| `correlation` | 1 when the two have the same shape |

It also reports the **inputs that differ**, which is what makes a comparison
explainable:

- `settingsThatDiffer`: `stopTime`, `step`, `solver` and `tolerance`. A change of model
  variables is not listed here: read it with `get_run_inputs` on both runs.
- `diagramDifferences`: `parameters` (block, parameter, value in each run), blocks only
  in one of the runs, and the number of wires when it differs. A rewiring that keeps
  the number of wires does not show: compare `get_run_inputs`.

Reading the numbers:

- The tool gives no verdict: what counts as "the same" depends on the purpose. State
  the share of range and the largest difference, and judge against the user's
  tolerance. A share of range around 1e-6 is solver noise; a few percent is plainly
  visible on a plot.
- A large `maxAbsDifference` with a small `rmsDifference` is a short event: a shifted
  edge, a spike. Look at `tMaxAbsDifference` and analyse a span around it.
- A `correlation` near 1 with a large difference means the same shape at another scale
  or offset: check `meanDifference`.
- Signals are paired by node id, then by label. Runs of different simulations compare
  as long as their recorded signals share labels.
- Without `signals` the first 40 common signals are compared. `tStart` and `tEnd`
  restrict the comparison to a span.

## 3. Several runs: a table

`tabulate_runs` puts 2 to 12 runs side by side, one row per run:

For example: `runs` with the handles "…#12", "…#13" and "…#14", `signals` with "Output",
and `metrics` with "overshootPercent", "settlingTime" and "peakAbs".

- `metrics` are the measures of the `run-and-tune` skill; without them `final`, `min`
  and `max`. Without `signals`, the first 6 signals of the first run.
- Each row carries the run's `settings`, so a table over a step-size study explains
  itself. A failed run is a row with `status: "error"`; a signal a run does not have
  reads *not recorded in this run*.
- Measures cover the whole run. For a span, use `measure_signals` per run.
- `iae`, `ise` and `itae` integrate the signal itself. To rank variants by tracking
  error, record the error signal with a Scope and tabulate that, or use
  `compare_signals` per run (below).

A sweep made with `sweep_parameter` is already such a table, and its rows hold the
handles for further comparison.

## 4. A signal against a reference

`compare_signals` compares `signalB` with `signalA` (the reference):

- within one run: an output against its setpoint, a model against a reference model
  running beside it in the same diagram;
- across runs, with `runB`: a signal of one run against a signal of another, which may
  have different names.

It returns the same `difference` fields (B minus A) and `errorIntegrals`: `iae`
(integral of the absolute error), `ise` (of the squared error) and `itae` (of time
times absolute error, which penalises error that persists). These are the figures by
which controller variants are usually ranked.

## 5. Delay and gain between two signals

`cross_correlate_signals` (`signalA` the input or reference, `signalB` the response,
`runB` for a signal of another run):

- `dominantLagS`: the shift at which the two agree best in absolute correlation.
  Positive: B lags A. `dominantCorrelation` says how well they agree at that shift, and
  its sign whether B is inverted.
- `alignedLinearFit`: `gain` and `offset` of B against the shifted A, with `rSquared`
  and `rmse`. A model that differs from a measurement only by a delay and a scale shows
  a high `rSquared` here and a poor `rmsDifference` in `compare_signals`.
- `bestPositiveLagS` is the shift of the most positive correlation and
  `bestNegativeLagS` that of the most negative one; either may be a negative number.
- The search covers shifts up to `maxLag` (a quarter of the common span by default, at
  most about half of it). A delay near that limit, or a signal without features (a
  constant, a pure ramp), gives no reliable lag: a constant gives `null`.

## 6. Recipes

**What did this change do?** Baseline run, changed run, `compare_runs`. Report the
changed inputs from `diagramDifferences` and the effect per signal, then the measures
the user cares about from `tabulate_runs`.

**Which variant is better?** Fix the criterion first (overshoot, settling time,
tracking error, peak effort). `tabulate_runs` over the variants with those measures;
check hard limits with `check_requirements` on each. Report the table and name the
trade-off, not only the winner.

**Is the step small enough?** Run with the step halved (`settings.step`), then
`compare_runs`. If the largest difference is negligible for the purpose, the larger
step is adequate. The same test serves for `tolerance`, and for one solver against
another.

**Does the simplified model match the detailed one?** Run both with the same input,
`compare_runs` across the two simulations (signals pair by label), and
`cross_correlate_signals` if a delay is suspected. State over which span they agree.

**Did a refactoring leave the behaviour unchanged?** Pin a run before, run after,
`compare_runs`: `rmsDifferenceOfRange` at the level of solver noise on every signal,
and `diff_simulations` against the copy or snapshot kept before it for what changed in
the diagram.

**Model against a measurement?** Bring the measurement into the diagram as a signal (a
data-file source block feeding a Scope; see the `files-and-cosimulation` skill), then
`compare_signals` and `cross_correlate_signals` within one run. Fitting the model's
parameters to the data is a calibration study: `calibration-and-validation`.

## 7. Reporting

Name both runs by their handles and say what distinguishes them, give the differences
with units, and say over which span of time they were measured. If the runs differ in
more than the intended change (`settingsThatDiffer` lists a step size nobody meant to
change), say so before drawing a conclusion.

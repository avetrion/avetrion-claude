---
name: compare-runs
description: How to compare Avetrion simulation runs with the MCP tools - two runs signal by signal, several runs side by side, a signal against its reference, and what differed in the inputs. Use when asked what a change did, which variant is better, whether two results agree, or to validate one model against another.
---

# Comparing runs

Every run of a saved simulation is recorded and stays comparable: `list_runs` gives the
handles, including runs made in the web application, and `annotate_run` names, pins, or
adds notes to baseline and variant runs. A run made with per-run overrides records the
parameters it actually used, so a comparison can say what differed. To compare two saved
diagrams or compare a live simulation against a revision checkpoint without running them,
use `diff_simulations`.

## Two runs: `compare_runs`

Pass the two handles as `baseline` (e.g. "…#7") and `run` (e.g. "…#9"), and the labels to
compare as the list `signals` (e.g. "Output" and "Control effort").

For every signal both recorded: the RMS difference (also as a share of the baseline's
range), the largest difference and when it occurs, the difference of the final values,
the correlation, and each run's final, minimum and maximum. And for the inputs:
`settingsThatDiffer` and `diagramDifferences` (parameters that changed, blocks only one
has).

Read it in this order:

1. `diagramDifferences` / `settingsThatDiffer`: confirm the runs differ in what you
   think they differ in, and nothing else.
2. `rmsDifferenceOfRange`: below about 0.001 the signals agree for practical purposes;
   a few percent is a visible change.
3. `tMaxAbsDifference`: where the runs disagree most. Look there with
   `get_signal_samples` using `tStart`/`tEnd` on both runs.

Signals are matched by node id, then by label, so runs of two different simulations
compare as long as their Scopes carry the same labels.

## Several runs: `tabulate_runs`

Pass the handles as the list `runs` (e.g. "…#7", "…#8", "…#9" and "…#10"), the labels as
the list `signals` (e.g. "Output"), and the measures as the list `metrics` (e.g.
"overshootPercent", "settlingTime" and "iae").

One row per run with its settings and the measures: the form for choosing among
variants or showing the progress of a tuning. Up to 12 runs. To generate the variants
from one parameter, `sweep_parameter` runs and tabulates in one step.

## A signal against a reference: `compare_signals` and `cross_correlate_signals`

`compare_signals { run, signalA: "Reference", signalB: "Output" }` measures the
point-in-time tracking error: RMS, largest, final, and the integrals IAE, ISE and ITAE
that controller tuning is judged by. With `runB` the second signal comes from another
run, e.g. a simplified model against a detailed one, or a fixed-step run against a tight
variable-step run of the same model.

When two signals look similar in shape but shifted in time (transport delay, phase lag,
sensor filtering), `compare_signals` alone reports a large point-by-point RMSE. Call
`cross_correlate_signals` (also supporting `runB`) to measure the exact lag
`dominantLagS` and the delay-aligned linear fit `B(t) ≈ gain * A(t - lag) + offset`
(`alignedLinearFit.rSquared` and `rmse`).

## Typical comparisons

**Before and after a change.** Run, note the handle, make the change, run again,
`compare_runs`. Or without saving: run once plain and once with `parameters` overrides.

**Is the step small enough?** Run with the step and with half of it
(`run_simulation` with `settings: { "step": … }`), `compare_runs`. If
`rmsDifferenceOfRange` is not small, the larger step is not accurate.

**Which solver?** Run with each, `tabulate_runs` for the measures; `get_run` shows
`solverSteps` and `elapsedMs` for the cost.

**Model validation.** Give both models Scopes with the same labels, run both,
`compare_runs` across the two simulations.

## Reporting

Say which run is the baseline, what differed in the inputs, and the size of the effect
in the user's terms ("settling time fell from 3.1 s to 1.8 s; overshoot rose from 4 % to
9 %"). A difference smaller than the effect of halving the step is not a finding.

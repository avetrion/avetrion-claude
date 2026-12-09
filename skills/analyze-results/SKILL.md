---
name: analyze-results
description: How to analyse the result of one Avetrion simulation run with the MCP tools - statistics, step-response measures, frequency content, level crossings, peaks, requirement checks, Bode plots, and exporting data. Use when asked what a simulation shows, whether it meets a specification, or to characterise a signal's behaviour.
---

# Analysing a run

A run is named by its handle: `"<simulationId>#<runNumber>"`, as `run_simulation` and
`list_runs` give it, or `"<simulationId>#latest"`. Every tool here takes `run`. Signals
are named by the label of their Scope (any case; a unique part of the label is enough)
or by node id.

## Start with the summary

`get_run` (or the answer of `run_simulation`) lists every recorded signal with its
final, minimum, maximum and mean, plus warnings and problems from the log. Read it
first: it often answers the question, and it shows whether the run is sane (no values
of 1e300, no `nonFiniteSamples`).

## Pick the tool by the question

| Question | Tool |
|---|---|
| How large, what average, where are the extremes? | `signal_statistics` |
| How well does it follow a step? Overshoot, rise and settling time, steady-state error | `analyze_step_response` |
| Does it oscillate, and at what frequency? | `analyze_spectrum`, `find_peaks` |
| When does it reach a level? How long above it? What period? | `find_crossings` |
| How quickly does an oscillation die out? | `find_peaks` (decay ratio, damping estimate) |
| Several measures of several signals in one table | `measure_signals` |
| Does it meet the specification? | `check_requirements` |
| What does the waveform look like? | `get_signal_samples` |
| Gain and phase against frequency, margins | `get_analysis_plot` (needs a `bode_plot` block) |
| One signal against another | `get_xy_plot` (needs an `xy_graph` block), `compare_signals` |
| Data for a spreadsheet or notebook | `export_run_csv` |

Most tools take `tStart` and `tEnd` to look at part of the run: the transient only, or
the steady state only.

## Step responses

`analyze_step_response { run, signal }` finds the step time, the initial and the final
value from the signal. Help it when you know better:

- `target`: the setpoint, to get the steady-state error.
- `stepTime`: when the input stepped, if the signal starts moving late (dead time).
- `finalValue`: if the run is too short to settle, or the response drifts.
- `settlingBandPercent`: 2 by default; 5 is the other common convention. Say which.

`settled: false` means the response is still outside the band at the end: lengthen
`stopTime` rather than trusting the numbers. The damping ratio and natural frequency are
estimates from the overshoot, valid for a response that looks second-order.

## Frequency

- `analyze_spectrum` gives the strongest components of a signal. The frequency
  resolution is about 1 / (span in seconds): to separate close frequencies, run longer.
  The highest visible frequency is half the sample rate: to see fast content, use a
  smaller step.
- For a system's frequency response, the simulation needs a `bode_plot` block wired to
  the system's input and output, driven by a broadband input (`white_noise`, `chirp`).
  `get_analysis_plot` then returns gain and phase with bandwidth, resonance peak and, for
  an open loop, gain and phase margins. Distrust points where coherence is low.

## Requirements

Turn a specification into measures and let `check_requirements` judge:

```json
{
  "run": "…#12",
  "requirements": [
    { "name": "Overshoot", "signal": "Output", "metric": "overshootPercent", "max": 10 },
    { "name": "Settles", "signal": "Output", "metric": "settlingTime", "max": 2 },
    { "name": "Tracks", "signal": "Output", "metric": "final", "min": 0.98, "max": 1.02 },
    { "name": "Actuator limit", "signal": "Control effort", "metric": "peakAbs", "max": 10 }
  ]
}
```

A measure that does not exist (a response that never settles has no settling time)
fails its requirement, which is the right verdict.

## Reading samples

`get_signal_samples` returns a reduced set of points that keeps every peak
(`sampling: "shape"`, the default), evenly spaced points (`"even"`), or values at given
`times`. Ask for a span and a few dozen points; that is enough to describe a waveform.
Do not pull thousands of points to compute something a tool already computes.

## Judging the result

- Compare against physical expectation: sign, order of magnitude, time scale.
- A result that changes when the step is halved is a numerical artefact, not physics.
- A flat signal may be a saturated one: look at the block feeding it.
- Report numbers with their units if the labels give them, the time span they cover,
  and the run they come from.

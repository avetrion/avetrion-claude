---
name: analyze-results
description: How to analyse the result of one Avetrion simulation run with the MCP tools - statistics, step-response measures, frequency content, level crossings, peaks, requirement checks, and Bode plots. Use when asked what a simulation shows, whether it meets a specification, or to characterise a signal's behaviour.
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
| Is it settling, drifting, or stuck in a limit cycle across time windows? | `windowed_signal_statistics` |
| How well does it follow a step? Overshoot, rise and settling time, steady-state error | `analyze_step_response` |
| How fast is it slewing (`dv/dt`), or what is its cumulative integral over time? | `analyze_signal_calculus` |
| Does it oscillate, and at what frequency? | `analyze_spectrum`, `find_peaks` |
| When does it reach a level? How long above it? What period? | `find_crossings` |
| How quickly does an oscillation die out? | `find_peaks` (decay ratio, damping estimate) |
| What is the transport delay, phase lag, or empirical gain between two signals? | `cross_correlate_signals` |
| Several measures of several signals in one table | `measure_signals` |
| Does it meet the specification (inline or saved on the simulation)? | `check_requirements` |
| What does the waveform look like? | `get_signal_samples` |
| Gain and phase against frequency, margins | `get_analysis_plot` (needs a `bode_plot` block) |
| Data for a spreadsheet or notebook | `get_signal_samples` (a bounded number of points) |
| One signal against another | `get_xy_plot` (needs an `xy_graph` block), `compare_signals`, `cross_correlate_signals` |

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

Turn a specification into measures and let `check_requirements` judge.

Pass the run's handle as `run`, and one entry in `requirements` per line of this example
(each has a `name`, a `signal`, a `metric`, and `min`, `max` or both):

| `name` | `signal` | `metric` | `min` | `max` |
|---|---|---|---|---|
| Overshoot | Output | `overshootPercent` | | 10 |
| Settles | Output | `settlingTime` | | 2 |
| Tracks | Output | `final` | 0.98 | 1.02 |
| Actuator limit | Control effort | `peakAbs` | | 10 |

A measure that does not exist (a response that never settles has no settling time)
fails its requirement, which is the right verdict. When requirements have been saved on
the diagram via `set_simulation_requirements` (or the web application's Requirements
tab), calling `check_requirements { "run": "…#12" }` with `requirements` omitted checks
every active saved requirement automatically.

## Derivatives, integrals, lags, and steady-state regimes

- **Slew rate and cumulative integral (`analyze_signal_calculus`)**: computes `dv/dt`
  (peak rising and falling rates, RMS rate, total variation, with optional
  `smoothingSamples` for noisy waveforms) and the running integral `∫ v(τ) dτ` without
  needing to rewire differentiator or integrator blocks.
- **Delay and empirical gain (`cross_correlate_signals`)**: correlates `signalA` against
  `signalB` across time lags to measure dead time (`dominantLagS`) and fit
  `B(t) ≈ gain * A(t - lag) + offset`.
- **Steady state vs. limit cycle (`windowed_signal_statistics`)**: splits the run into
  equal time segments and classifies late-window behavior (`settled`,
  `damped_transient`, `sustained_oscillation`, `growing_oscillation`, or `drifting`).

## Reading samples

`get_signal_samples` returns a reduced set of points that keeps the lows and highs of each
stretch (`sampling: "shape"`, the default; a narrow peak can still be missing, so take
extremes from `signal_statistics`), evenly spaced points (`"even"`), or values at given
`times`. Ask for a span and a few dozen points; that is enough to describe a waveform.
Do not pull thousands of points to compute something a tool already computes.

## Judging the result

- Compare against physical expectation: sign, order of magnitude, time scale.
- A result that changes when the step is halved is a numerical artefact, not physics.
- A flat signal may be a saturated one: look at the block feeding it.
- Report numbers with their units if the labels give them, the time span they cover,
  and the run they come from.

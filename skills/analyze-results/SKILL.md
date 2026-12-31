---
name: analyze-results
description: How to analyse the result of one Avetrion simulation run with the MCP tools - which tool answers which question, statistics and measures, step-response figures and how they are defined, frequency content, crossings, peaks, rates and integrals, pass/fail requirement checks, Bode, Nyquist, Nichols and pole-zero plots, XY plots and raw samples. Use when asked what a simulation shows, whether it meets a specification, or to characterise a signal's behaviour.
---

# Analysing a run

Every tool here takes a run handle: the `run` of a `run_simulation` answer,
`"<simulationId>#<runNumber>"` from `list_runs`, `"<simulationId>#latest"`, or a
`local#<n>` handle of an unsaved run. Runs made in the web application can be analysed
the same way.

## 1. Signals

- A signal is what a recording block recorded: a `scope` (named by the block's label),
  a `to_csv` (named by its `column` parameter), and the other file sinks. Nothing else
  is in the result.
- Name a signal by its label or its node id. Case does not matter for a label and a
  unique part of it is enough. If the name fits several signals the tool says so and
  lists them: use the node id. If it fits none, the error lists the run's signals.
- `get_run` lists a run's signals with `final`, `min`, `max` and `mean`.
- Most tools take `tStart` and `tEnd` (seconds) to analyse a span of the run: use them
  to leave out a start-up transient, or to look at one event.
- Numbers come back rounded to 6 significant digits. A value that does not exist is
  `null`.

## 2. Which tool for which question

| Question | Tool |
|---|---|
| What are the mean, extremes, RMS, where do they occur? | `signal_statistics` |
| A few named measures of several signals, as a table | `measure_signals` |
| How fast, how much overshoot, does it settle? | `analyze_step_response` |
| Does it meet these limits? | `check_requirements` |
| Is it oscillating, at what frequency? | `analyze_spectrum`, `find_peaks` |
| When does it cross a level; how long is it above it? | `find_crossings` |
| Peaks, their spacing, how fast they decay | `find_peaks` |
| How fast does it change; what does it accumulate to? | `analyze_signal_calculus` |
| Has it settled, is it drifting, is an oscillation growing? | `windowed_signal_statistics` |
| How do two signals of the run relate (error, delay, gain)? | `compare_signals`, `cross_correlate_signals` |
| Gain and phase margins, bandwidth, poles | `get_analysis_plot` |
| A trajectory of one signal against another | `get_xy_plot` |
| The values themselves | `get_signal_samples` |
| Data for a spreadsheet or notebook | `get_signal_samples` (a bounded number of points) |

Prefer the tool that computes the answer to reading samples and estimating by eye.

## 3. Statistics and measures

`signal_statistics` gives, per signal: `samples`, `first`, `final`, `min` at `tMin`,
`max` at `tMax`, `mean`, `std`, `rms` and `integral`. The averages are over time, so
they are right for unevenly spaced samples. Without `signals` it covers the first 40.

`measure_signals` returns only the measures asked for (`metrics`), one row per signal.
The names are those of the table in the `run-and-tune` skill: `final`, `initial`, `min`,
`max`, `mean`, `rms`, `std`, `peakAbs`, `peakToPeak`, `integral`, `iae`, `ise`, `itae`,
`timeOfMax`, `timeOfMin`, `overshootPercent`, `riseTime`, `settlingTime`, `valueAt`
(with `atTime`). `iae`, `ise` and `itae` integrate the signal itself: they are error
measures only for a recorded error signal, or through `compare_signals` (section 8).

## 4. Step response

`analyze_step_response` on one signal:

| Field | Definition |
|---|---|
| `stepTime` | where the step starts (simulation time) |
| `initialValue`, `finalValue`, `stepSize` | the levels, and their difference |
| `riseTime` | from 10 % to 90 % of the step |
| `delayTime` | from the step time to 50 % of the step |
| `peak`, `peakTime` | the extreme in the direction of the step, and when |
| `overshootPercent` | how far the peak passes the final value, in percent of the step size |
| `undershootPercent` | how far the response goes to the wrong side of the initial value, in percent of the step size |
| `settlingTime` | from the step time until the response stays within the band around the final value |
| `settled` | `false` when the run ends outside the band |
| `steadyStateError` | `target − finalValue` (signed); only with `target` |
| `estimatedDampingRatio`, `estimatedNaturalFrequencyRadPerS` | from the overshoot and the peak time, when there is an overshoot |
| `crossingsOfFinalValue` | how often the response crosses its final value: a count of the ringing |

Times are measured from the step time, except `stepTime` and `peakTime`.

How the three references are found, and when to give them yourself:

- **Step time**: where the signal leaves its first value. That is when the *response*
  starts to move, not when the input stepped: a dead time is not in `delayTime` unless
  you pass `stepTime` (the time the input stepped). Always pass `stepTime` for a step
  that is not the first thing in the span.
- **Initial value**: the first sample of the span.
- **Final value**: the average over the last twentieth of the time after the step. If
  the response has not settled, the figures are provisional and a `note` says so: run
  longer, or pass `finalValue`.
- **Overshoot is relative to the final value found**, not to `target`. A response that
  settles at 0.9 of its setpoint without passing 0.9 has zero overshoot and a
  `steadyStateError` of 0.1.
- `settlingBandPercent` sets the band (2 by default; 5 is the other common convention).
  Say which band a settling time refers to.
- A signal that ends where it started has no step: the tool says so. Give
  `initialValue` and `finalValue`, or narrow the span to one step.

## 5. Requirements

`check_requirements` evaluates pass/fail limits on a run and returns `verdict`
(`"pass"` or `"fail"`), `passed`, `failed`, and per requirement the measured `value`
and `result`.

Pass the run's handle as `run` (such as "…#12"), and one entry in `requirements` per row
of this example:

| `name` | `signal` | `metric` | `target` | `min` | `max` |
|---|---|---|---|---|---|
| Overshoot | Output | `overshootPercent` | | | 10 |
| Settles | Output | `settlingTime` | | | 2 |
| Tracks | Output | `steadyStateError` | 1 | | 0.02 |
| Effort in range | Control effort | `signalBounds` | | -10 | 10 |

What a requirement may carry:

- **Limits**: `min` and/or `max`, or `op` (`lt`, `le`, `gt`, `ge`, `between`) with
  `limit` (and `upperLimit`). When `op` is given, `min` and `max` are not used.
- **Metrics**: every measure of section 3, plus `steadyStateError` (needs `target`;
  the distance of the final value from the target), `signalBounds` (every sample must
  lie within the limits) and `overshootPct` (the same as `overshootPercent`).
- **Per requirement**: `tStart` / `tEnd`, `atTime` (for `valueAt`), `settlingBandPct`,
  and `unit` (`ms` or `µs` puts a settling or rise time in that unit).
- **Settling time has two definitions.** By default it is the measure of section 3 (from
  the automatically found step). With `timingOrigin` it is elapsed time from that
  origin: `window` (start of the span), `simulation`, `event` (with `eventTime`) or
  `step` (with `stepSignal`, the node id of a recorded input that changes once). The
  row then also shows `originSeconds` and `settledAtSeconds`.
- **Without `requirements`** the tool evaluates the requirements saved on the
  simulation (`source: "saved"`; see the `simulation-architecture` skill). Saved
  settling-time requirements always use the origin definition, so a saved and an inline
  requirement with the same limit can measure different times.
- A measure that does not exist (the response never settles) is `value: null`, fails,
  and `why` gives the reason. An unknown signal or measure, or an origin that cannot be
  found, fails the whole call.

A specification the user states in words should be checked with this tool and reported
as its verdict with the measured values, not judged by eye from other tools.

## 6. Oscillation, frequency, crossings and peaks

- **`analyze_spectrum`**: the strongest frequency components of a signal
  (`components`: `frequencyHz`, `periodS`, `amplitude`), with `resolutionHz` (one over
  the length of the span) and `highestFrequencyHz`. Two components closer than the
  resolution are not told apart: analyse a longer span. The highest frequency follows
  from the number of samples the run recorded (about 4000 per signal at most), so for
  fast content analyse a shorter run or span rather than a smaller step.
- **`find_peaks`**: local maxima and minima that stand out by `prominence` (default 5 %
  of the signal's range), with `meanPeriodS`, `meanFrequencyHz` and, for a decaying
  oscillation, `decayRatio` and `estimatedDampingRatio`. A last peak the signal has not
  yet turned back from is not reported.
- **`find_crossings`**: the times a signal crosses `level` (`direction`: `rising`,
  `falling` or `both`), the count, `meanPeriodS` (from the rising crossings) and
  `timeAboveLevelS` out of `spanS`: a duty cycle, a time over a limit.
- **`windowed_signal_statistics`** cuts the span into equal windows (5 by default) and
  labels the trend as `regime`: `constant`, `settled`, `drifting`,
  `growing_oscillation`, `damped_transient`, or `sustained_oscillation`. The last is
  also what anything else is called: confirm an oscillation with `find_peaks` or
  `analyze_spectrum` before reporting one. The per-window `mean`, `peakToPeak` and
  `netChange` show the trend directly.
- **`analyze_signal_calculus`**: the rate of change (`derivative`: `maxRate`,
  `minRate`, `peakAbsRate`, `rmsRate`, `totalVariation`) and the running integral
  (`integral`: `netIntegral`, `absIntegral`, extremes of the cumulative value). For a
  noisy signal set `smoothingSamples`, which smooths the derivative only. Typical uses:
  slew rate against an actuator's limit, energy from power, distance from speed.

## 7. Frequency-response and other plots

A run lists what it has under `analysisPlots` and `xyPlots`. `get_analysis_plot` reads
one (`plot`: its label or node id), with the figures an engineer reads from it:

| Block | `kind` | Key figures |
|---|---|---|
| `bode_plot` | `bode` | `lowFrequencyGainDb`, `bandwidthMinus3dBHz`, `peakGainDb`, `resonancePeakDb`, `gainCrossoverHz` with `phaseMarginDeg`, `phaseCrossoverHz` with `gainMarginDb`; rows of frequency, magnitude, phase, coherence |
| `nyquist_plot` | `nyquist` | margins, `minDistanceFromMinusOne`, `peakSensitivity`, `encirclements`, `closedLoopStable` |
| `nichols_plot` | `nichols` | margins, `closedLoopPeakDb` |
| `pole_zero_map` | `pole_zero` | `poles` and `zeros` with damping ratio and natural frequency, `stability`, `leastDampedPole`, `dcGain` |
| `histogram` | `histogram` | `binEdges`, `values`, `mean`, `stdDev` |
| `spectrogram` | `spectrogram` | the strongest frequency over time (`ridge`), `peakFrequencyHz` |
| `constellation`, `eye_diagram` | `constellation`, `eye` | `evmPercent`; `eyeHeight`, `eyeWidth` |

- A Bode block estimates the response from its two inputs (input 0 the excitation,
  input 1 the response) over the run. Trust it only where `coherence` is near 1: the
  excitation must have energy at the frequencies of interest (a `chirp` or noise, not a
  step) and the run must be long enough for several segments.
- **The margins are those of a loop only if the plot measures the open loop**, from
  the error to the fed-back signal. A plot across the closed loop gives the closed-loop
  bandwidth and resonance instead.
- A margin with no crossing in the plotted range is missing from a Bode answer and
  `null` in a Nyquist or Nichols answer. That is not an infinite margin by itself: check
  the frequency range.
- The Nyquist, Nichols and pole-zero blocks can also work from a transfer function
  given in their parameters, with no excitation needed.
- If the run has no such block, add one (the `control-design` and `build-simulation`
  skills), or estimate from a step response: `estimatedDampingRatio`,
  `estimatedNaturalFrequencyRadPerS`.

`get_xy_plot` returns the points of an `xy_graph` block (`x`, `y`, `xRange`, `yRange`)
in the order they were recorded: a phase portrait, a hysteresis loop, a path.

## 8. Two signals of one run

- `compare_signals` with `signalA` as the reference and `signalB` as the response gives
  the difference B − A (`rmsDifference`, `maxAbsDifference` at `tMaxAbsDifference`,
  `finalDifference`, `correlation`) and `errorIntegrals` (`iae`, `ise`, `itae` of the
  difference): the tracking error of an output against its reference.
- `cross_correlate_signals` finds the delay between them: `dominantLagS` (positive when
  B lags A) with `dominantCorrelation`, and `alignedLinearFit` (`gain`, `offset`,
  `rSquared`) of B on the shifted A.

## 9. The samples

`get_signal_samples` returns values of up to 12 signals (without `signals`, the first
recorded signal only).

- `maxPoints` (60 by default) thins the series. `sampling: "shape"` keeps the lowest and
  highest sample of each stretch, so extremes survive; `"even"` gives evenly spaced
  interpolated points.
- `times` returns the values at given times (interpolated), which is the way to read a
  signal at particular instants.
- Ask for a narrow span rather than many points. An answer that would be too long is
  refused.
- These tools write no files: a table for a spreadsheet or a notebook is read here and
  given to the user in the answer.

## 10. Reporting

- State the run a number comes from, the signal, and the span if one was set.
- Give numbers with their unit and a sensible number of digits; the unit is whatever
  the model uses, usually named in the signal's label.
- Say which definition a figure follows where it matters: the settling band, the step
  time, the origin of a settling time.
- If a tool says the figure is provisional (`settled: false`, low coherence, a
  resolution too coarse), say so, and say what would firm it up.

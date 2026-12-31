---
name: calibration-and-validation
description: How to fit the parameters of an Avetrion simulation to measured data and to validate a model against measurements with the MCP tools - preparing the measurement CSV, mapping its columns to recorded signals, sessions and the held-out session, reading the fit and holdout error, the identifiability warnings and the measured-against-predicted traces, deciding whether to apply the fitted values, and quantifying model-to-measurement error, delay, gain and drift in a run. Use when fitting physical parameters to test data, identifying a plant, checking a model against a recording, or diagnosing why model and measurement disagree.
---

# Calibration and validation against measurements

Runs count against the account's allowance. When only a preview or a plan was asked for,
stop there. Save changes, apply a design or approve one only when the user asks.

Calibration finds the parameter values with which the model reproduces a measurement.
Validation checks, on data the fit did not see, that it really does. The
`design-exploration` skill covers what all studies share (limits, parameters,
starting, waiting, candidates); this skill covers the `calibration` method and the
comparison of a model with measurements in general.

## 1. Before fitting

**The model must run the experiment that was measured.** Every evaluation is one run of
the saved simulation; each measurement session is compared with that same run at the
session's own time stamps. So:

- The simulation's inputs (step time and size, the excitation, initial conditions) and
  its stop time must be those of the test. If the test input was recorded, play it into
  the model (section 6) so that both see the same excitation.
- Several sessions must be **repeats of the same experiment**. Sessions with different
  inputs cannot be fitted together: they would all be compared with the one run.
- Time zero of the file is time zero of the run. Shift the file if the recording
  started earlier.
- Each measured quantity needs a recorded signal in the model: a Scope on the signal
  that corresponds to the sensor, at the sensor's place and in a known unit.

**Choose few parameters, with physical bounds.** Fit what is uncertain and observable
in the data; hold the rest at known values. The search starts from each parameter's
`nominal` (by default the value in the diagram) and is local: start from the best
estimate available, and give `min` and `max` that are physically possible. Two
parameters that the data can only see as a product or ratio cannot both be found
(section 4).

**Look first.** Run the simulation once and compare its signal with the measurement by
eye or with the tools of section 6. If the model is far off in shape, not only in
numbers, no parameter fit will repair it: the structure is wrong.

## 2. The measurement file

`calibration.csvData` takes the measurement as **CSV text in the call itself**; there
is no file path or file reference for it.

- A header row, then one row per sample. Columns: the time (`timeColumn`, by default
  `time`, in seconds), optionally a session name (`sessionColumn`), and one column per
  measured quantity.
- Fields are separated by commas; quoting is not understood. Blank lines and lines
  starting with `#` are skipped. Column names match without regard to case.
- Within a session the time must not go backwards.
- At most 4 MB, 256 sessions and 64 mapped columns. A recorded signal has a few
  thousand points; a file sampled far more densely than the model's output step adds
  nothing: thin it (every n-th row) before sending. A few hundred rows per session are
  usually plenty.
- Without a session column everything is one session, `session_1`.

`mappings` connects columns to signals, each `{ "csvColumn", "modelSignal" }` with
optional conversions:

| Field | Meaning |
|---|---|
| `csvColumn` | the column's header |
| `modelSignal` | the recorded signal: its **exact** label (any case) or node id; a part of the label does not match |
| `unitScale`, `unitOffset` | the measured value is taken as raw × `unitScale` + `unitOffset`: converts the file's unit to the model's (mm to m: 0.001; °C to K: offset 273.15) |
| `residualScale` | the error of this signal is divided by it before the errors are combined; default 1 |

`residualScale` matters with more than one signal: without it, a signal with large
numbers (a pressure in Pa) swamps one with small numbers (a position in m). Give each
signal its typical size or its acceptable error. All error figures of the study are
then in these scaled units: with a `residualScale` of 0.1, an RMSE of 0.005 means
0.0005 in the signal's unit.

## 3. Starting the fit

An example of the arguments of `start_design_exploration`: the `simulationId`, `method`
"calibration", `numRuns` 12, `waitSeconds` 240.

Its `parameters`:

| `block` | `param` | `min` | `max` |
|---|---|---|---|
| spring | `stiffness` | 80 | 140 |
| damper | `damping` | 1 | 8 |

Its `calibration` object:

- `csvData`: the measurement as one text. Its first line is the header
  `time,session,position`, and each further line is one sample, such as
  `0.00,bench-1,0.0000`. The samples of this example, two sessions of three:

  | time | session | position |
  |---|---|---|
  | 0.00 | bench-1 | 0.0000 |
  | 0.25 | bench-1 | 0.0142 |
  | 0.50 | bench-1 | 0.1210 |
  | 0.00 | bench-2 | 0.0000 |
  | 0.25 | bench-2 | 0.0139 |
  | 0.50 | bench-2 | 0.1198 |

- `timeColumn` "time" and `sessionColumn` "session";
- `mappings`: one entry with `csvColumn` "position" and `modelSignal` "Mass position (m)";
- `holdoutSessions` with "bench-2", and `holdoutTargetRmse` 0.002.

What to know about these arguments:

- **No objectives**: the fit minimizes the combined error by itself. Objectives given
  anyway take over the choice of the recommended run; leave them out.
- **`numRuns`** must be at least the number of parameters + 2. Each evaluation is one
  run. The fit may stop earlier when it has converged; more runs help only while the
  error still falls. 10 to 20 runs suit two or three parameters.
- **Sessions and the holdout.** `holdoutSessions` names the sessions kept out of the
  fit and used only to test it. **With two or more sessions and no `holdoutSessions`,
  the last session in the file is held out automatically.** With one session there is
  no holdout, and the study cannot confirm the fit (section 4). A name in
  `holdoutSessions` that matches no session is ignored without a message: check
  `calibration.holdoutSessions` in the result.
- **`holdoutTargetRmse`**: the largest holdout error (in scaled units) that passes.
  Without it any finite holdout error passes, which tests nothing: set it from the
  measurement's noise and the accuracy the model is needed for.
- **Time coverage.** The measured times must lie inside the simulated time span. A
  session reaching beyond the run's stop time fails every evaluation unless
  `allowExtrapolation` is true; set the stop time to cover the data, or cut the file.
  `minOverlapFraction` (0.8) is the share of a session's time span the run must cover.
- A refusal or a failure names its cause: at the start *Calibration CSV invalid: …*
  (a missing column, a row with too few columns, a value that is not a number,
  timestamps going backwards), later in `ceilingStopReason` (*Calibration halted: …*).
  A `calibration` study without the `calibration` block fits nothing.

## 4. Reading the result

The study's `calibration` (in the wait summary and in `get_design_exploration`):

| Field | Meaning |
|---|---|
| `methodUsed` | the search used: a bounded Levenberg-Marquardt, or Nelder-Mead |
| `fitSessions`, `holdoutSessions` | which sessions were fitted and which held out |
| `fitRmse` | the root-mean-square error over the fitted sessions, in scaled units |
| `holdoutRmse` | the same over the held-out sessions |
| `holdoutPassed` | the holdout error is within `holdoutTargetRmse`; **false when there is no holdout** |
| `identifiabilityWarnings` | parameters the data cannot pin down (below) |
| `conditionNumber` | how well-posed the fit is: near 1 is good; above 10 000 the estimates are not unique |
| `promotedOnHoldout` | the holdout passed and there are no warnings |
| `bestRunIndex` | the run with the best fit |
| `traceComparisons` | per session and signal: `time`, `measured`, `predicted` (up to 160 points) and that trace's `rmse` |

- **The fitted values** are the inputs of the candidate `bestRunIndex`:
  `get_design_exploration_candidate` (`rawInputs`). Each candidate's objective
  `calibration_rmse` is its fit error; the list sorted by it shows how the error fell.
- **Judge the fit by the traces, not by the RMSE alone.** A small error can hide a
  systematic difference: a delay, a wrong final value, a missed oscillation. Look at
  `predicted` minus `measured` over time for each session: scattered about zero is a
  good fit; a trend, an offset or a wave is a model that lacks something.
- **Compare `holdoutRmse` with `fitRmse`.** Similar values: the model generalizes. A
  holdout error several times the fit error: the fit has adapted to one session's
  noise or to a difference between the sessions, not to the plant.
- **A fitted value at its bound** was stopped by the bound. Either the bound is wrong
  or the model compensates for something else with that parameter.

**Identifiability warnings**, in the server's words:

| Warning | Meaning | What to do |
|---|---|---|
| *Parameter '…' is weakly identified …* | changing it hardly changes the compared signals | fix it at a known value; or add a measurement or an experiment that excites it |
| *Parameters '…' and '…' are strongly collinear …* | only a combination of the two shows in the data (mass and stiffness when only the frequency is seen) | fix one of them; or add a signal that separates them |
| *Calibration Jacobian is ill-conditioned …* | the estimates are not unique | fewer parameters, or a richer experiment |

A fit with warnings may reproduce the data perfectly and still have the wrong values:
it will then fail on any other experiment.

## 5. Accepting the fit

- **With a holdout, the study recommends a run only when the fit is confirmed**: if the
  holdout did not pass, or there are identifiability warnings, there is no recommended
  run, the final replay is not made, and `apply_design_exploration_candidate` without
  `runIndex` refuses (*No recommended candidate found in this study; specify `runIndex`
  explicitly.*). That is the gate working, not a fault.
- With one session there is no holdout and no gate: the study recommends its best fit
  whatever the warnings say, `holdoutPassed` is false, and nothing has confirmed the
  fit. Read the warnings yourself, and say that the fit is unconfirmed.
- To apply a fit that the gate did not pass, on the user's decision: give
  `runIndex` = `calibration.bestRunIndex`. Applying writes the values into the
  simulation and makes no backup: keep a copy first (`duplicate_simulation`).
- After applying, run once and compare with the measurement (section 6), and where
  possible with a recording of a **different** experiment: that is the real validation.
- `get_design_exploration` and the manifest return the study's specification with the
  whole CSV text. With a large file read results with `wait_for_design_exploration`,
  whose summary leaves it out.
- A calibration cannot be continued: `resume_design_exploration` would repeat it from
  the start. Start a new one from the fitted values (apply them, or give them as
  `nominal`) with narrower bounds.

When a fit does not succeed:

| What is seen | Likely cause |
|---|---|
| every evaluation fails | measured times outside the run; `modelSignal` not an exact label; the simulation itself fails (run it once) |
| the error hardly falls | the parameters chosen do not affect the signal; or the start is far from the answer in a local search: start nearer, or scan first with a `doe` study on the same signals |
| a good fit, a failed holdout | sessions that are not repeats of one experiment; too many parameters for the data; a time shift between sessions |
| a constant delay in the traces | sensor or actuator delay not in the model: add a `transport_delay` and fit its `delay`; or shift the file's time |
| a constant offset | sensor bias, or a unit conversion: check `unitScale` and `unitOffset` |

## 6. Comparing a model with a measurement in a run

For validation outside a calibration study, bring the measurement into the diagram as
a signal and compare inside one run:

- **`csv_file`** (From CSV file) plays one column of a CSV: `data` takes the CSV text
  itself, or the `fileRef` of a file already in the account's storage; `time_signal`
  and `value_signal` name the columns;
  `interp` and `extrap` say how to read between and beyond the rows.
- **`from_csv`** (Time-series source) takes the numbers directly: `times` and `values`
  as lists. Right for a few dozen points.
- Wire it to a Scope labelled as the measurement (*Measured position*), and, if it is
  the test's input, also into the model in place of the ideal source.

Then, on one run:

| Question | Tool | Read |
|---|---|---|
| How large is the error? | `compare_signals` with `signalA` the measurement and `signalB` the model | `difference`: model minus measurement (`rmsDifference`, `maxAbsDifference` at `tMaxAbsDifference`, `meanDifference`, `correlation`); `errorIntegrals` |
| Is there a delay, a gain error? | `cross_correlate_signals`, same order | `dominantLagS` (positive: the model lags the measurement), `alignedLinearFit` (the gain and offset once the delay is removed) |
| Does the error grow with time? | `windowed_signal_statistics` on an error signal (a `sum` with signs `+-` of the two, recorded by a Scope) | the mean and RMS per window: a rising mean is drift, a rising RMS a growing oscillation |
| Are rates and integrals right? | `analyze_signal_calculus` on each signal | peak rate of change, the integral: slew limits and accumulated quantities |
| Are the dynamics right? | `analyze_step_response` on each (give the same `stepTime`); `analyze_spectrum` | rise time, overshoot and settling side by side; the dominant frequencies |

Reading the pattern of the error tells what is missing: a pure delay means transport
or sampling delay; a gain error a wrong static gain or unit; an error at the start
only, wrong initial conditions; an error that grows, a missing loss or a wrong
integrator; an error at one frequency, an unmodelled resonance. The `compare-runs`
skill covers these tools in detail.

## 7. Reporting

State what was measured and how the model was driven, the parameters fitted with their
bounds and start values, the fitted values, `fitRmse` and `holdoutRmse` with the scale
they are in, whether the holdout passed and against which target, every identifiability
warning in full, and where the traces still differ. Say which sessions were fitted and
which held out, and whether the fitted values have been applied to the simulation. A
fit without a passed holdout is a fit, not a validated model: say that too.

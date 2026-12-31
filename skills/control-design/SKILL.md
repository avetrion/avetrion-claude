---
name: control-design
description: How to design and tune a feedback controller (PID and similar) in an Avetrion simulation with the MCP tools - building the loop with the signals that tuning needs, measuring the plant, first gains from a model, tuning by sweeps or a tuning study against step-response requirements, stability margins from Bode, Nyquist and pole-zero blocks, actuator limits, sampled controllers, and verification under uncertainty. Use when asked to tune a PID, design a controller, stabilise a loop, or meet overshoot, settling-time, steady-state or margin requirements.
---

# Designing and tuning a controller

Runs count against the account's allowance. When only a preview or a plan was asked for,
stop there. Save changes, apply a design or approve one only when the user asks.

## 1. Build the loop so that it can be measured

A loop for tuning needs more than the loop itself.

The signal path: reference → (+) error → controller → [limit] → plant → output, with
the output fed back to the (−) input of the sum.

- **Blocks**: a `step` as reference, a `sum` with `signs: "+-"` (reference into input 0,
  fed-back output into input 1), the controller, the plant. A `pid` block takes the
  error as its one input; a `pid_2dof` block takes the reference (input 0) and the
  measurement (input 1) itself and needs no `sum`.
- **Scopes** on the output, the **control effort** (the controller's output), the
  **error** (the output of the `sum`) and the reference. The error Scope is what makes
  error integrals measurable; the effort Scope shows saturation.
- **Step the reference after the start** (`time: 1`), so the response starts from rest
  and the step is clearly marked; pass that time as `stepTime` when analysing.
- **Run long enough to settle**: several times the expected settling time. A response
  that has not settled gives provisional figures (`settled: false`).
- **A disturbance input**: a second `step` added between controller and plant, later in
  the run, tests rejection in the same run. Analyse each event in its own span
  (`tStart`, `tEnd`).
- If the plant is given as a transfer function, `transfer_fn` takes `num` and `den` as
  coefficients, highest power first. A plant with a dead time is a `transfer_fn`
  followed by a `transport_delay`.

The `build-simulation` skill has this loop as a ready `create_simulation` call.

## 2. Controller blocks

| Block | Parameters | Notes |
|---|---|---|
| `pid` | `kp`, `ki`, `kd`, `n`, `limits` | u = kp·e + ki·∫e + kd·de/dt; `n` is the derivative filter's corner (rad/s); `limits` (`"-10 10"`) clamps the output and stops the integrator while clamped |
| `pid_2dof` | `kp`, `ki`, `kd`, `n`, `b`, `c`, `kb`, `limits` | setpoint weights `b` and `c` cut the kick on reference steps; `kb` is the back-calculation anti-windup gain |
| `discrete_pid` | the `pid` parameters and `ts` | a sampled PID with period `ts` |
| `lead_lag` | `gain`, `tau_z`, `tau_p` | K·(tau_z·s + 1)/(tau_p·s + 1): lead when `tau_z` > `tau_p` |

The gains are parallel-form gains: `ki` is not kp/Ti. A controller given as Kp, Ti, Td
converts as ki = Kp/Ti, kd = Kp·Td.

`search_blocks` with `category: "Control"` lists the rest (state feedback, LQR, MPC,
observers and Kalman filters, gain scheduling, anti-windup, feedforward); `get_block`
with `detail: "full"` explains each.

## 3. Know the plant first

Run the plant open-loop with a step input (a copy of the model without the feedback
wire, or the plant alone through `run_unsaved_simulation`) and analyse its output with
`analyze_step_response`, passing the input's step time as `stepTime`:

- **Gain** K: the change of the output (`stepSize`) divided by the size of the input
  step.
- **Dead time** L: the time from the input step until the output starts to move.
  Without `stepTime` the tool starts the clock where the output moves, and the dead
  time is lost.
- **Time scale**: `riseTime` (10 % to 90 %) and `delayTime` (to 50 %). For a
  first-order lag the time constant is about `riseTime` / 2.2.
- **Order and damping**: an overshoot in the open-loop step means complex poles
  (`estimatedDampingRatio`, `estimatedNaturalFrequencyRadPerS`). An output that keeps
  rising (the tool reports no settling) is an integrating plant.

These give a starting point. For a first-order lag with dead time (gain K, time
constant T, dead time L) a conservative PI start is kp = T / (K·(L + T)) with
ki = kp / T; for an integrating or lightly damped plant start lower and add derivative
action. Rules give a start, never the result: tune from there against the measured
response.

## 4. State the requirements as numbers

Agree what "good" means before tuning, and write it as requirements:

Pass the run's handle as `run` (such as "…#3"), and one entry in `requirements` per row
of this example:

| `name` | `signal` | `metric` | `target` | `min` | `max` | `tStart` |
|---|---|---|---|---|---|---|
| Overshoot | Output | `overshootPercent` | | | 10 | |
| Settles in 2 s | Output | `settlingTime` | | | 2 | 1 |
| No steady-state error | Output | `steadyStateError` | 1 | | 0.01 | |
| Effort within the actuator | Control effort | `signalBounds` | | -10 | 10 | |

`check_requirements` gives the verdict for any run. Save the list on the simulation
with `set_simulation_requirements` when it should stay with the model (the
`simulation-architecture` skill); a saved settling-time requirement counts from its
`timingOrigin`, so set that to the step.

## 5. Tune by sweeps

Nothing is saved while tuning: `sweep_parameter` and `run_simulation` try values.

1. **Proportional gain first**, with `ki` and `kd` at 0 (hold them with `parameters`).
   Sweep `kp` over a decade or two with `metrics`
   `["overshootPercent", "settlingTime", "final"]` on the output. Rising `kp` speeds the
   loop up and raises overshoot; `final` shows the steady-state error that remains.
2. **Integral gain**: with `kp` at about half the value that gives the overshoot limit,
   sweep `ki`. It removes the steady-state error and adds overshoot and slow tails.
3. **Derivative gain** if overshoot must come down or the plant is lightly damped:
   sweep `kd`, and keep `n` several times above the loop's bandwidth. Derivative action
   amplifies noise: watch the effort signal.
4. **Refine**: a narrower sweep of each gain around the best values, the others held.
5. **Check the effort** in every candidate (`peakAbs` of the control effort): a tuning
   that meets the output requirements with an effort the actuator cannot deliver is not
   a solution.

Rank candidates by the tracking error as well as by the step figures: measure `iae` or
`itae` **on the error signal** (these measures integrate the signal named, so on the
output they mean nothing), or use `compare_signals` between reference and output, whose
`errorIntegrals` are the error integrals.

## 6. Tune by a study

For several gains at once, a `controllerTuning` study searches the gains for the best
value of an objective (the `design-exploration` skill has the full procedure):

An example of the arguments of `start_design_exploration`: the `simulationId`, `method`
"controllerTuning", `numRuns` 24, `waitSeconds` 120.

Its `parameters`:

| `block` | `param` | `min` | `max` | `logScale` |
|---|---|---|---|---|
| Controller | `kp` | 0.5 | 20 | true |
| Controller | `ki` | 0.1 | 20 | true |

Its `objectives`: one entry with `signal` "Error", `metric` "itae", `goal` "minimize" and
`tStart` 1.

Its `constraints`:

| `signal` | `metric` | `op` | `limit` | `tStart` |
|---|---|---|---|---|
| Output | `overshootPct` | `le` | 10 | 1 |
| Control effort | `peakAbs` | `le` | 10 | |

What to know about such a study:

- One gain is searched on a refined grid, two or more by differential evolution
  starting from the present values. Give bounds that contain the present gains.
- The names of the metrics differ from the analysis tools: `overshootPct` (not
  `overshootPercent`), `integralAbs` and `integralSq` (not `iae`, `ise`).
- In a study `settlingTime`, `riseTime` and `overshootPct` are taken over the
  objective's window, from its first sample: set `tStart` to the step time, or a step at
  1 s adds a second to every settling time.
- The study runs the present gains first (run 1, the baseline) and replays its best
  design once at the end; that replay is one run more than `numRuns`. Its `outcome`
  says whether the best design beat the baseline.
- Put limits on overshoot and effort in as `constraints`: an objective alone finds the
  fastest response, which usually saturates the actuator.
- `apply_design_exploration_candidate` writes the chosen gains into the simulation;
  keep a copy first (`duplicate_simulation`). Then run once and `check_requirements`.

`bayesianOptimization` suits the same problem when each run is slow, and
`multiObjectiveOptimization` shows the trade-off between two aims (speed against
effort) instead of one answer.

## 7. Stability margins

Step figures do not show how close the loop is to instability. Three ways to measure:

- **From a model of the open loop.** A `nyquist_plot`, `nichols_plot` or
  `pole_zero_map` block whose source is a transfer function takes the open-loop
  `num` and `den` (controller times plant) and needs no wiring to signals.
  `get_analysis_plot` then gives `gainMarginDb`, `phaseMarginDeg`, the crossover
  frequencies, `minDistanceFromMinusOne`, `peakSensitivity` and `closedLoopStable`; a
  pole-zero map with its loop option on closed loop gives the closed-loop `poles` with
  damping ratio and natural frequency, and `leastDampedPole`.
- **From the running loop.** A `bode_plot` block with input 0 on the error and input 1
  on the fed-back output estimates the open-loop response while the loop runs. The
  loop must be excited over the band of interest: add a `chirp` or `white_noise` to the
  reference, and run long. Trust the estimate where `coherence` is near 1.
- **From the step response.** `estimatedDampingRatio` of the closed-loop step, and
  `crossingsOfFinalValue` (ringing), as a rough guide: a damping ratio of 0.5 to 0.7
  corresponds to a comfortable phase margin.

Usual targets: gain margin above 6 dB, phase margin 45° to 60°, peak sensitivity below
about 2. A margin missing from the answer (Bode) or `null` (Nyquist, Nichols) has no
crossing in the plotted range: widen `f_min` and `f_max` before concluding it is
unlimited. A Bode block across the closed loop (reference to output) gives the
bandwidth (`bandwidthMinus3dBHz`) and the resonance (`resonancePeakDb`), not margins.

A direct test of robustness that needs no extra block: raise the loop gain by 50 % or
100 % and add a small delay with `parameters` on `run_simulation`, and see whether the
requirements still hold.

## 8. Actuator limits and windup

- Put the actuator's limit in the model: the controller's `limits`, or a `saturation`
  block after it (and a `rate_limiter` where the slew rate is limited).
- With an integrator and a saturated actuator the response overshoots late and
  recovers slowly (windup). The `pid` block stops integrating while its own `limits`
  clamp, and `pid_2dof` has back-calculation (`kb`). A separate `saturation` after an
  unlimited controller gives no anti-windup: set the controller's `limits` to the same
  values.
- Test with a reference step large enough to saturate, and look at the effort signal
  (`timeAboveLevelS` of `find_crossings` at the limit shows how long it is saturated).

## 9. A sampled controller

A controller that will run in software is discrete: `discrete_pid` with sample time
`ts`, or a continuous design checked with a `zero_order_hold` on the measurement.

- Choose `ts` well below the loop's time scale: about a tenth of the closed-loop rise
  time or faster. Sweep `ts` to find where the response starts to degrade.
- The sampling adds about half a sample of delay: margins shrink. Re-check them.
- The solver step must be no larger than `ts` (a fraction of it for a fixed-step
  solver).

## 10. Verify before reporting

1. One run with the final gains and `check_requirements`: every requirement passes.
2. The disturbance response, and a reference step of another size (a linear loop
   scales; a loop with limits does not).
3. Robustness to the plant: a `monteCarlo` study over the plant parameters' tolerances
   with the requirements as yield limits (`design_exploration_yield`); the
   `monte-carlo` skill. A tuning that passes only at the nominal plant is fragile.
4. A halved solver step gives the same result (`compare_runs`).

Then save the gains if the user wants the simulation changed (`set_block_parameters`),
and report: the gains, the measured figures against each requirement with the run they
are from, the margins and how they were obtained, the effort used, and what was not
tested.

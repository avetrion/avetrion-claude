---
name: control-design
description: How to design and tune a feedback controller (PID and similar) in an Avetrion simulation with the MCP tools - building the loop, measuring the plant, tuning by sweeps against step-response requirements, checking robustness, and verifying under uncertainty. Use when asked to tune a PID, design a controller, stabilise a loop, or meet overshoot, settling-time or steady-state requirements.
---

# Designing and tuning a controller

## 1. The loop

Reference → `sum` (`signs: "+-"`) → controller (`pid`) → plant → output, with the output
fed back to the minus input of the sum. Record at least:

- the output (Scope labelled e.g. "Output"),
- the reference ("Reference"), to measure tracking error with `compare_signals`,
- the controller output ("Control effort"), to check actuator limits.

`get_block { types: ["pid"] }` lists the controller's parameters (`kp`, `ki`, `kd`, the
derivative filter `n`, output `limits`). The `build-simulation` guide has the loop as a
`create_simulation` call.

## 2. Requirements first

Agree what "good" means, as measures: overshoot (%), settling time (s, with the band),
steady-state error, peak control effort. Write them as a `check_requirements` list once
and reuse it after every change.

## 3. Know the plant

Run the plant alone with a step input (`run_unsaved_simulation`, or temporarily in open
loop) and `analyze_step_response`:

- final value / step size = the plant's gain K,
- `delayTime` and `riseTime` give its time scale; an apparent dead time L and a time
  constant T (time to 63 %) describe a first-order-plus-delay plant,
- overshoot in open loop means a resonant plant: expect to need derivative action or a
  lower bandwidth.

If the plant integrates (the step response ramps), the loop needs no integral action
for reference tracking, only for disturbance rejection.

## 4. A starting point

For a plant that looks like gain K, time constant T, dead time L:

- PI: `kp` ≈ 0.4·T/(K·L) to 0.9·T/(K·L), `ki` ≈ kp/(3·L) to kp/T.
- PID: `kp` ≈ 1.2·T/(K·L), `ki` ≈ kp/(2·L), `kd` ≈ kp·L/2 (aggressive; expect to back off).
- With negligible dead time: choose a closed-loop time constant Tc of T/2 to T/4, then
  `kp` = T/(K·Tc), `ki` = kp/T.

These are starting values. The simulation decides.

## 5. Tune with sweeps

One parameter at a time, coarse then fine, reading the table that `sweep_parameter`
returns:

```json
{
  "simulationId": "…", "block": "Controller", "param": "kp",
  "values": [0.5, 1, 2, 4, 8],
  "signals": ["Output"],
  "metrics": ["overshootPercent", "settlingTime", "riseTime", "final"]
}
```

- **kp** first, with `ki` and `kd` at zero: raise until the response is fast with
  modest overshoot. Too high: oscillation, then instability.
- **ki** next (override `kp` through the sweep's `parameters`): raise until the
  steady-state error is removed within the settling time. Too high: slow oscillation and
  overshoot.
- **kd** last, only if overshoot remains: it damps, and amplifies noise. Keep the
  derivative filter.
- Re-sweep `kp` after `ki` and `kd` are set; they interact.

To sweep one parameter with others held at trial values, pass them in `parameters`:
`"parameters": [{ "block": "Controller", "param": "kp", "value": 4 }]`.

To search all gains at once, start a study with `method: "controllerTuning"`, the
requirements as constraints and what to improve as the objective (`design-exploration`
skill). Sweep first anyway: it shows sensible ranges to search in.

## 6. Check what the step response hides

- **Control effort**: `measure_signals` with `peakAbs` on the controller output. A real
  actuator saturates; if the peak exceeds its limit, set the `pid` block's `limits` (or
  add a `saturation`) and re-tune, since saturation with integral action causes wind-up.
- **Disturbance rejection**: add a `step` disturbance at the plant input at a later time
  and measure the recovery with `analyze_step_response` over `tStart`/`tEnd` around it.
- **Stability margins**: a `bode_plot` block across the open loop (from the error to the
  fed-back signal) with a broadband excitation gives gain and phase margins through
  `get_analysis_plot`. Rules of thumb: phase margin above 45°, gain margin above 6 dB.
- **Numerics**: confirm the chosen design at half the step (`compare_runs`).

## 7. Robustness

A tuning that only works at nominal values is not finished. Vary the plant's uncertain
parameters in a Monte Carlo batch (`monte-carlo` guide) and use `monte_carlo_yield` with
the same requirements: the share of trials that meet them is the robustness of the
design. `monte_carlo_extremes` on `overshootPercent` shows the worst plants; if they are
unacceptable, detune (lower `kp`) and compare the two batches, or let a
`robustOptimization` study look for gains that hold up (`design-exploration` skill).

## 8. Finish

Save the chosen values with `set_block_parameters`, run once more, `check_requirements`,
and report: the controller values, each requirement with its measured value, the peak
control effort, the margins if measured, the robustness result if studied, and anything
not met.

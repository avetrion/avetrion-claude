---
name: run-and-tune
description: How to run an Avetrion simulation, choose solver settings, try parameter values without saving, sweep a parameter over a range, and make a chosen value permanent. Use when asked to run a simulation, change or tune parameters, find a parameter value that meets a goal, or explore how a parameter affects the result.
---

# Running and tuning

Runs count against the account's allowance. When only a preview or a plan was asked for,
stop there. Save changes, apply a design or approve one only when the user asks.

## Run

`run_simulation { simulationId }` runs the saved simulation and returns a summary: the
run's handle, solver steps, and per recorded signal its final, minimum, maximum and mean.
Keep the handle (`"<id>#<n>"`): every analysis tool takes it. `"<id>#latest"` names the
newest run.

A run that fails returns `status: "error"` with the simulator's message and the problems
from its log. That is a result, not a tool failure: read it, fix the cause, run again
(`debug-simulation` guide).

Runs of an account's saved simulations are recorded in the simulation's history
(`list_runs`), also those made in the web application. Use `annotate_run` to label,
pin, or attach engineering notes to baseline and milestone runs so they remain easy to
find. Each run counts against the account's daily allowance, so do not run the same
thing twice.

## Try values without saving

`run_simulation` takes overrides that apply to that run only:

```json
{
  "simulationId": "…",
  "parameters": [
    { "block": "Controller", "param": "kp", "value": 4 },
    { "block": "Controller", "param": "ki", "value": 2 }
  ],
  "settings": { "stopTime": 20 }
}
```

`block` is a block's id or its label (if unique); `param` is the parameter's key
(`get_block_parameters` lists them with current values). Nothing is saved, so this is
also how to vary a built-in example or a view-only simulation.

When a value is settled, make it permanent with `set_block_parameters` (or
`set_simulation_settings`), and say so to the user.

## Sweep a parameter

To see how an outcome depends on one parameter, do not run by hand in a loop:

```json
{
  "simulationId": "…",
  "block": "Controller", "param": "kp",
  "from": 1, "to": 10, "count": 6,
  "signals": ["Output"],
  "metrics": ["overshootPercent", "settlingTime", "final"]
}
```

`sweep_parameter` runs once per value (at most 30) and returns a table of the measures
against the value. Give `values: [...]` for an uneven spacing (decades for gains:
`[0.1, 0.3, 1, 3, 10]`), or `setting: "step"` to sweep a solver setting instead. Each row
carries its run handle for a closer look.

Measures (also used by `measure_signals`, `check_requirements` and Monte Carlo): final,
initial, min, max, mean, rms, std, peakAbs, peakToPeak, integral, iae, ise, itae,
timeOfMax, timeOfMin, overshootPercent, riseTime, settlingTime, valueAt (with `atTime`).

## Tuning towards a goal

1. State the goal as requirements on measures, e.g. overshoot at most 10 %, settling
   time at most 2 s, final value within 2 % of 1. Save persistent specifications on the
   diagram with `set_simulation_requirements` so `check_requirements` evaluates them
   automatically on every run without repeating the list.
2. Run the baseline, pin it with `annotate_run`, and run `check_requirements` on it.
   Know where you start.
3. Sweep the most influential parameter coarsely (a decade either side), pick the best
   region from the table, sweep it finely. When tuning 2+ interacting parameters
   together, prefer `plan_design_exploration` and `start_design_exploration` (with
   `controllerTuning`, `bayesianOptimization`, or `multiObjectiveOptimization`).
4. Tune one parameter at a time unless they interact strongly; re-check earlier ones
   after changing later ones.
5. Take a checkpoint (`create_simulation_snapshot`), save the chosen values with
   `set_block_parameters` (or `set_simulation_variables`), and confirm with one
   `run_simulation` and `check_requirements`.
6. Report: the values, the measures before and after (`compare_runs` or
   `tabulate_runs`), and any requirement still not met.

For a run-off between a handful of complete designs, run each and use `tabulate_runs`.
For robustness to parameter uncertainty, use a Monte Carlo study, not a sweep.

## Solver settings

`list_solvers` describes them. In short:

- `stopTime`: long enough for the response to settle; `analyze_step_response` warns when
  it has not.
- `step`: for the fixed-step solvers (default `rk4`), about a tenth of the fastest time
  constant. **Check it**: run with half the step; if the measures change noticeably, the
  step was too large. `sweep_parameter` with `setting: "step"` does this in one call.
- Stiff models (time constants far apart: electrical with mechanical, stiff springs) and
  models with switching: use a variable-step implicit solver (`dassl`, `cvode`, `radau`,
  `trbdf2`), where `step` is only the output interval and `tolerance` sets the accuracy.
- A smaller step means more samples and a longer run; do not shrink it without reason.

## Quick experiments

`run_unsaved_simulation` builds a diagram from blocks and wires and runs it once without
saving, under a `local#n` handle in a temporary cache (the last 3 runs). Use it to
check an idea or a block's behaviour; build the real model with `create_simulation`.

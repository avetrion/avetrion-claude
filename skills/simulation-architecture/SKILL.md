---
name: simulation-architecture
description: How to architect modular, maintainable Avetrion block-diagram simulations using symbolic model variables, feedback-loop topology checks, multi-channel block cloning, persistent requirements, and revision snapshots. Use when structuring multi-domain models, parameterizing blocks with shared physical constants, diagnosing algebraic-loop risks, managing design checkpoints, or defining saved pass/fail specifications.
---

# Simulation architecture, variables, requirements, and snapshots

Runs count against the account's allowance. When only a preview or a plan was asked for,
stop there. Save changes, apply a design or approve one only when the user asks.

Well-structured simulations separate physical constants from block wiring, verify feedback
causality before running, encode pass/fail requirements directly on the diagram, and take
snapshots before structural edits.

## 1. Centralize shared physical constants with model variables

When several blocks depend on the same physical quantity (mass `m`, natural frequency
`wn`, damping `zeta`, supply voltage `Vdc`, sample period `Ts`), store the constants in
`settings.variables` rather than duplicating hard-coded numbers across blocks:

1. Call `set_simulation_variables` to define named constants:
   ```json
   {
     "simulationId": "…",
     "variables": { "wn": 12.0, "zeta": 0.7, "Kdc": 2.5 }
   }
   ```
2. Reference those variables in numeric block parameters using standard math expressions
   (`+`, `-`, `*`, `/`, `^`, parentheses, `pi`, `e`, `tau`, `sqrt(...)`, `sin(...)`,
   `cos(...)`, `exp(...)`, `ln(...)`), for example setting a `gain` block's `k` to
   `"Kdc * wn^2"` or `"2 * zeta * wn"`.
3. Call `list_simulation_variables` at any time to audit which blocks reference each
   variable, check the live evaluated numeric values of every expression, and catch any
   undefined variable names.
4. For one-off what-if runs without changing the saved diagram, override `settings.variables`
   directly in `run_simulation`:
   `{ "simulationId": "…", "settings": { "variables": { "zeta": 0.4 } } }`.

## 2. Audit topology and prevent algebraic loops

Before running a large or newly wired feedback diagram, call `analyze_simulation_topology`:

- **Connected components**: `connectedComponentCount > 1` reveals disconnected islands or
  forgotten sub-chains that never reach a Scope.
- **Feedback loops (`feedbackLoops`)**: every directed cycle is listed and classified as:
  - `"stateful"` — safe; broken by at least one block without direct feedthrough
    (`integrator`, strictly proper `transfer_fn` with `deg(num) < deg(den)`, `state_space`
    with `D = 0`, `unit_delay`, `memory`, `transport_delay`, `zero_order_hold`).
  - `"algebraic_loop_risk"` — every block in the cycle has direct feedthrough (e.g. a
    `pid` with nonzero `kp` or `kd` wired around a pure `gain`, `sum`, or static
    nonlinearity). Break direct feedthrough by inserting real actuator/sensor dynamics
    (a fast first-order `transfer_fn` such as `num: "1"`, `den: "0.005 1"`), an
    `integrator`, or a `unit_delay` in discrete loops.
- **Signal paths (`signalPaths`)**: pass `fromBlock` and/or `toBlock` to verify exact
  cause-to-effect routing from disturbances or references to recorded Scopes.

## 3. Scale channels and organize subsystems

- **Duplicate sub-chains cleanly**: when building multi-axis controllers, redundant
  channels, or A/B comparison branches inside a single simulation (e.g. comparing a
  classic PID against a lead-lag compensator driven by the same reference), call
  `clone_simulation_blocks`:
  ```json
  {
    "simulationId": "…",
    "blocks": ["err", "ctrl", "plant", "out"],
    "idPrefix": "alt_",
    "labelPrefix": "Alt ",
    "copyExternalInputs": true
  }
  ```
  `copyExternalInputs: true` automatically branches external driving wires (such as a
  shared `step` reference) into the cloned blocks while preserving all internal wiring
  and avoiding canvas overlap.
- **Hierarchical subsystems**: encapsulate reusable sub-models inside a `subsystem` block
  using `inport` and `outport` boundary blocks, and call `auto_layout` after structural
  edits so left-to-right signal flow stays clean in the web editor.

## 4. Persist engineering requirements on the diagram

Instead of re-typing pass/fail thresholds on every run, store the specification once on
the simulation with `set_simulation_requirements`:

```json
{
  "simulationId": "…",
  "requirements": [
    { "name": "Overshoot <= 8%", "signal": "Output", "metric": "overshootPct", "op": "le", "limit": 8, "unit": "%" },
    { "name": "Settling <= 1.5 s", "signal": "Output", "metric": "settlingTime", "op": "le", "limit": 1.5, "unit": "s" },
    { "name": "Steady-state band", "signal": "Output", "metric": "final", "min": 0.99, "max": 1.01 },
    { "name": "Actuator torque", "signal": "Control effort", "metric": "peakAbs", "op": "le", "limit": 25, "unit": "N*m" }
  ]
}
```

- Saved requirements take these measures: `overshootPct` (or `overshootPercent`),
  `riseTime`, `settlingTime`, `steadyStateError`, `rms`, `max`, `min`, `peakAbs`, `final`
  and `signalBounds`. For any other, give the requirement to `check_requirements` inline.
- Saved requirements appear immediately in the web application's **Requirements** tab.
- Calling `check_requirements { "run": "<simId>#latest" }` (omitting `requirements`)
  automatically evaluates all active saved requirements!
- `plan_design_exploration` also translates saved requirements into ready-to-use hard
  `constraints` for optimization and robust design studies.

## 5. Version checkpoints, diffs, and run annotations

1. Before restructuring a working diagram or applying optimization candidates, save a
   checkpoint with `create_simulation_snapshot { "simulationId": "…", "label": "Pre-cascade baseline" }`.
2. Bookmark key runs in history with `annotate_run` (`name`, `pinned: true`, `notes`) so
   baseline and milestone runs remain documented in `list_runs`.
3. After editing, call `diff_simulations` with `snapshotId` (or `otherSimulationId` when
   comparing an edited copy against an original example) to review every added/removed
   block, parameter change, wire change, solver change, and variable change.
4. If an architectural experiment regresses, roll back cleanly with
   `restore_simulation_snapshot` (taking a snapshot of the experiment first if needed).

---
name: pareto-and-robust-design
description: How to formulate and analyze multi-objective Pareto optimizations, hard constraint bottlenecks, and robust designs under uncertainty in Avetrion, through replay verification, governance approval, and safe candidate application. Use when balancing competing engineering objectives, diagnosing infeasible constraints, optimizing worst-case or percentile performance across disturbance scenarios, or signing off an optimization finalist.
---

# Multi-objective Pareto optimization, constraints, and robust design

Runs count against the account's allowance. When only a preview or a plan was asked for,
stop there. Save changes, apply a design or approve one only when the user asks.

Real engineering designs balance competing goals (speed vs. energy, tracking bandwidth vs.
actuator effort, ride comfort vs. handling) subject to hard safety limits and parameter
uncertainty.

## 1. Formulating objectives and scaled constraints

1. Call `list_variable_parameters` (or `plan_design_exploration` with
   `goal: "multi_objective"` or `goal: "robust"`) to confirm Scope signal names and
   saved requirements.
2. Express **true trade-offs as `objectives`** (`minimize`, `maximize`, or `target` with
   `targetValue`) and **non-negotiable pass/fail limits as `constraints`** (`le`, `ge`,
   or `between`, with an engineering `scale` so infeasible candidates are ranked
   dimensionlessly when searching for a feasible region).
3. Choose the multi-objective solver by run budget:
   - **Under ~80 runs (`method: "multiObjectiveOptimization"`)**: surrogate-assisted
     q-ParEGO scalarizes objectives across waves with Constrained Expected Improvement,
     finding high-quality Pareto fronts in 25–60 runs.
   - **80+ runs or discontinuous/non-convex fronts (`method: "nsga2"`)**: evolutionary
     non-dominated sorting with crowding distance explores complex fronts directly.

## 2. Analyzing Pareto trade-offs and selecting a design

After `wait_for_design_exploration` completes, call `design_exploration_pareto_tradeoffs`:

- **`utopiaPoint` and `nadirPoint`**: show the best achievable value of each objective
  individually and the worst values on the Pareto frontier — defining the exact span of
  the engineering compromise.
- **`kneeCandidate`**: the non-dominated feasible run closest to the utopia point in
  normalized objective space (`normalizedDistanceToUtopia`), alongside `vsBaselineRun`
  percentage improvements over Run #1.
- **`orderedParetoFrontier` and `marginalTradeoffs`**: orders non-dominated runs from one
  anchor extreme to the other and computes `marginalRateObj2PerObj1` (`Δobj2 / Δobj1`)
  between neighboring Pareto candidates. Use these slopes to tell the user where returns
  diminish (e.g. *"moving from Run #14 to Run #22 shaves only 0.03 s off settling time
  at the cost of +4.8% overshoot"*).
- Inspect key frontier candidates' time-domain waveforms with
  `get_design_exploration_candidate` (passing `signal` and `maxPoints`) to confirm smooth
  physical behavior before recommending one.

## 3. Diagnosing constraint bottlenecks and zero-feasible outcomes

When many runs fail constraints — or `feasibleCount` is zero — call
`design_exploration_constraint_analysis`:

- **Feasibility rates & worst violations**: inspect `jointFeasibleShare` and each
  constraint's `passShare` and `worstRun` (`measuredValue`, signed `margin`).
- **Active bottlenecks (`bindingOnFinalist: true`)**: constraints whose margin on the
  recommended candidate sits near zero are actively limiting further objective improvement.
- **Co-violations (`coViolations`)**: reveals pairs of constraints that fail together vs.
  constraints in tension.
- **Parameter drivers (`topMarginDrivers`)**: Spearman correlation between each parameter
  and the signed constraint margin shows which parameter bounds must be widened or shifted
  to open up feasible design space.

## 4. Robust optimization under plant and environmental spread

A nominal optimum sitting on a sharp cliff or active constraint boundary often fails in
production when tolerances shift by `±10%`.

1. Launch `start_design_exploration` with `method: "robustOptimization"` and a `robust`
   configuration:
   ```json
   {
     "simulationId": "…",
     "method": "robustOptimization",
     "parameters": [ … ],
     "objectives": [{ "signal": "Output", "metric": "itae", "goal": "minimize" }],
     "constraints": [{ "signal": "Output", "metric": "overshootPct", "op": "le", "limit": 10 }],
     "numRuns": 48,
     "robust": {
       "disturbanceParamIds": ["block:plant:gain", "block:plant:tau"],
       "relSpread": 0.10,
       "trainScenarios": 4,
       "validationScenarios": 6,
       "aggregation": "worstCase",
       "maxViolationRate": 0.0
     }
   }
   ```
   - `aggregation`: `"worstCase"` (minimax), `"percentile"` (e.g. `aggregationParam: 95`),
     or `"meanPlusStd"` (e.g. `aggregationParam: 2`).
   - The engine evaluates each candidate across seeded training scenarios and tests the
     locked finalist on independent `validationScenarios` (reporting holdout pass/fail in
     `robust` inside `get_design_exploration`).
   - Cost: `numRuns` counts candidates, and each runs once per training scenario. The
     example is 48 × 4 = 192 simulations, plus the validation.
2. For full probability distributions (normal, log-normal, triangular, discrete faults),
   follow up with a 100–200 run `method: "monteCarlo"` validation study and compare
   before vs. after robustness using `design_exploration_yield` and
   `compare_design_explorations`.

## 5. Verification, governance sign-off, and applying the finalist

1. **Replay verification**: call `verify_design_exploration` (if `verifyFinalist: true`
   was not already set) to run the finalist again, uncached, and confirm that it
   gives the same result: read `passed`, and stop if it is false. It replays the diagram
   as the study ran it, not later edits.
2. **Governance & audit artifacts** (only when the user asks for a sign-off): call
   `approve_design_exploration` to bind sign-off to `studyInputHash` and `resultHash` (only
   for the `candidateRunIndex` that passed the replay), and retrieve `get_design_exploration_manifest` or `get_design_exploration_report`.
3. **Checkpoint & apply**: studies never mutate the saved simulation automatically. When
   the user wants the new design saved, call `create_simulation_snapshot` first, then
   `apply_design_exploration_candidate`, followed by `run_simulation` and
   `check_requirements` to confirm the updated diagram.

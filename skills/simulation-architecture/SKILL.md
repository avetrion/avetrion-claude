---
name: simulation-architecture
description: How to structure a larger Avetrion simulation so that it stays correct and easy to change - shared model variables and parameter expressions, the topology check for feedback loops and disconnected parts, cloning a group of blocks into a second channel, saved pass/fail requirements, revision snapshots and differences between versions. Use when a model has shared physical constants, repeated channels, feedback loops to verify, specifications to keep with it, or a restructuring that must be reversible.
---

# Structuring a simulation

Runs count against the account's allowance. When only a preview or a plan was asked for,
stop there. Save changes, apply a design or approve one only when the user asks.

These tools change a saved simulation, so they need an account and a simulation the
account may edit. Reading tools (`list_simulation_variables`,
`analyze_simulation_topology`, `get_simulation_requirements`, `diff_simulations`,
`list_simulation_snapshots`) work on examples and shared simulations too.

## 1. Model variables: one place for each constant

A simulation carries a table of named numbers (`settings.variables`). Any **numeric**
block parameter may be an expression over them, written as text.

For example, `set_simulation_variables` with the `simulationId` and `variables` holding
`wn` 12, `zeta` 0.7 and `Kdc` 2.5 defines three of them.

`set_simulation_variables` merges the names given into the table; `remove` deletes
names; `replaceAll: true` makes `variables` the whole table. Names start with a letter
or `_` and continue with letters, digits and `_`. Values are finite numbers.

Then give parameters their expressions with `set_block_parameters` (or at creation):

For example: `block` "ctrl", with `params` holding `kp` "Kdc * wn^2 / 100" and `ki`
"2 * zeta * wn / 10". The rules:

- **Grammar**: `+ - * / ^`, parentheses, the constants `pi`, `e`, `tau`, and the
  functions `sin cos tan asin acos atan sinh cosh tanh sqrt abs exp ln log log10 floor
  ceil round min max pow atan2` (`log` is the natural logarithm). Write every product
  with `*` (`2*zeta*wn`), and put a negated power in parentheses, `-(x^2)`: without them
  the negative value is squared. Do not name a variable `pi`, `e` or `tau`: it would
  replace the constant.
- **Where**: parameters whose kind is a number. Text parameters (polynomials such as
  `num` and `den`, matrices, tables, code) are not evaluated: a transfer function whose
  coefficients depend on a variable is better built from `gain` and `integrator` blocks,
  or as a `state_space` whose text you rewrite.
- **`list_simulation_variables`** shows the table and every expression in the diagram:
  `variables` (each with `value` and `usedBy`, which names each use as the block's id, a
  dot and the parameter key), `parameterExpressions` (`block`, `param`, `expression`,
  `referencedVariables`, `result.evaluated`) and `undefinedVariables`. Read it before
  renaming or removing a variable.
- **An undefined name is saved, not refused**: the answer's `check` then carries an
  error (`unknown variable "…"`) and the simulation will not run until the variable is
  defined or the expression corrected. Read `check` after every change.
- **Per run**: `run_simulation` takes `settings.variables` to try values for one run
  without saving, and a study can vary a variable like any parameter
  (`list_variable_parameters` lists them). A model written over variables is therefore
  the easiest to sweep, tune and study: one name moves every parameter that depends on
  it.

## 2. Topology: is the diagram what you think it is?

`analyze_simulation_topology` reads the saved diagram and reports:

| Field | Tells you |
|---|---|
| `blockCount`, `wireCount`, `categories` | size and what it is made of |
| `sources`, `sinks`, `recordedSignals` | what drives the model and what is recorded |
| `connectedComponentCount`, `connectedComponents` | more than one means a part is disconnected from the rest |
| `feedbackLoopCount`, `feedbackLoops` | each loop's `path`, `length`, `classification` and `statefulBlocks` |
| `algebraicLoopRiskCount` | loops with no block that has memory |
| `subsystems`, `codeAndCoSimBlocks` | nested diagrams, scripted and co-simulated blocks |
| `signalPaths` | with `fromBlock` and `toBlock`: the routes a signal takes between two blocks |

A loop is `stateful` when the tool recognises a block in it that does not pass its
input straight through: an `integrator`, a `unit_delay`, `memory`, `transport_delay` or
`zero_order_hold`, a transfer function with fewer numerator than denominator
coefficients, a state-space block with a zero `d`. Otherwise it is
`algebraic_loop_risk`: the solver would have to solve the loop at every instant, and
such a run fails with *Algebraic loop: … feed each other with no delay*.

- The classification is a screening, not a verdict. Blocks the tool does not know to
  have memory (limited or resettable integrators, zero-pole blocks, physical
  components, subsystems, Modelica and FMU blocks) are counted as passing straight
  through, so a loop closed only through them is flagged although it runs. A transfer
  function is judged by counting the numbers in `num` and `den`: pad neither with
  leading zeros. A run settles the question.
- To break a real algebraic loop, put a block with memory where the physics has one (an
  actuator lag, a sensor filter), or a `unit_delay` or `memory` block in a sampled loop.
- Only wires are followed: connections through `goto` and `from` tags, and the inside
  of a subsystem, are not seen, and may show as separate components.
- At most 24 loops and 16 paths are listed; in a diagram of more than 80 blocks give
  `fromBlock` or `toBlock` to get paths.
- `recordedSignals` lists every block that records, with the name its signal has in a
  result: a Scope's label, a file sink's `column`, `variable` or `channel` when that is
  set. `subsystems` says of each whether its child is `inline`, `referenced` (a saved
  simulation) or `empty`.

Use it after building a loop, after cloning, and whenever a run's result suggests that a
branch is not connected.

## 3. Repeated structure: clone, do not rebuild

`clone_simulation_blocks` copies a group of blocks with their parameters and the wires
among them:

For example: the `simulationId`, `blocks` with "err", "ctrl", "plant" and "y",
`idPrefix` "ch2_", `labelPrefix` "Channel 2 " (with the space at its end) and
`copyExternalInputs` true. What it does:

- `copyExternalInputs: true` also feeds the copies from whatever drove the originals
  (the same reference, say); without it the copies' outer inputs are left open.
- Wires from a selected block to a block outside the selection are never copied: select
  the whole chain including its Scopes, or connect the copies' outputs afterwards.
- The answer lists `clonedBlocks` (`originalId`, `newId`, `label`, `type`),
  `clonedInternalWires`, `branchedExternalInputWires` and the check.
- The label prefix is put in front of each label as it is written, a space at its end
  included (`"Channel 2 "` and `Error` give `Channel 2 Error`). Recorded signals are
  named by label, so the copies' Scopes must end up with labels of their own.
- Then change what differs in the copy (`set_block_parameters`), and run
  `analyze_simulation_topology` to confirm the second loop is closed.

For structure that is the same everywhere and should be drawn once, a `subsystem` block
holds a nested diagram with `inport` and `outport` blocks as its ports. Its ports are
filled in from the child when the block is added, so it can be wired in the same call:
the `block-library` skill says how, and the examples show working ones
(`list_simulations` with `scope: "examples"` and `query: "subsystem"`).

## 4. Requirements that stay with the model

`set_simulation_requirements` saves up to 40 pass/fail requirements. The web
application shows them in its Requirements tab, and `check_requirements` evaluates them
on any run of the simulation when it is called without `requirements`.

For example, with the `simulationId`, these four `requirements`:

| `name` | `signal` | `metric` | `op` | `limit` | Further fields |
|---|---|---|---|---|---|
| Overshoot <= 8% | Output | `overshootPct` | `le` | 8 | `unit` "%" |
| Settles within 1.5 s of the step | Output | `settlingTime` | `le` | 1.5 | `unit` "s", `timingOrigin` "step", `stepSignal` "ref_scope" |
| Tracks the reference | Output | `steadyStateError` | `le` | 0.02 | `target` 1 |
| Effort stays in range | Control effort | `signalBounds` | `between` | -10 | `upperLimit` 10 |

What the fields mean:

- **Metrics**: `overshootPct`, `riseTime`, `settlingTime`, `steadyStateError`, `rms`,
  `max`, `min`, `peakAbs`, `final`, `signalBounds` (every sample inside the bounds).
- **Bounds**: `op` (`lt`, `le`, `gt`, `ge`, `between`) with `limit` (and `upperLimit`
  for `between`), or the shorthand `min` and/or `max`, which is stored as the matching
  `op`.
- **`target`** is needed by `steadyStateError` (the value is the distance of the final
  value from the target, never negative).
- **`unit`** `ms` or `µs` on a `settlingTime` or `riseTime` requirement makes the limit
  a time in that unit; for other metrics it is only a label.
- **Settling time is elapsed time from an origin**, `timingOrigin`: `window` (the start
  of the evaluated span, the default), `simulation` (the start of the run), `step` (the
  moment the input named by `stepSignal` changes: that input must be recorded, and
  `stepSignal` is the id of the Scope that records it; it must change exactly once in
  the span) or `event` (`eventTime`, in seconds). With the default origin a step applied
  at 1 s counts that second as settling time: set `timingOrigin`, or `tStart` at the
  step. These three fields are kept on `settlingTime` requirements only.
- **`tStart` / `tEnd`** restrict one requirement to a span of time; `settlingBandPct`
  sets the settling band (2 by default); `enabled: false` keeps a requirement without
  checking it.
- Each saved requirement gets an `id` (`req_1`, …). The call replaces the saved list;
  `append: true` adds to it. `get_simulation_requirements` reads it back.
- Nothing is evaluated when a run is made: call `check_requirements` with the run's
  handle and no `requirements`. The answer has `source: "saved"`, a `verdict`, and per
  requirement the measured `value` and `result`. It reads the requirements as they are
  saved now, not as they were when the run was made.
- A requirement whose measure does not exist for the run (it never settles) fails, with
  the reason in `why`. A requirement that names a signal the run does not have, or a
  timing origin that cannot be found, fails the whole call: correct the requirement.

The `analyze-results` skill covers `check_requirements` with requirements given in the
call, which is the way to test a one-off specification without saving it.

## 5. Copies and snapshots: make restructuring reversible

- Keep the earlier state before a restructuring, before `replace_simulation_graph`, and
  before applying a study's candidate.
- **A copy** is what these tools can make: `duplicate_simulation`, which counts against
  the account's number of saved simulations.
- **A snapshot** stores the diagram with its settings, variables and requirements under
  a `label`, and a simulation keeps its 50 newest. The connection this plugin uses
  cannot make, restore or delete one (`create_simulation_snapshot`,
  `restore_simulation_snapshot`, `delete_simulation_snapshot`): the simulator answers
  *Saving revision snapshots is not possible with an access token. Sign in to the
  account to do it.* Ask the user to take or restore the snapshot in the web
  application. Listing snapshots and `diff_simulations` work.
- `list_simulation_snapshots`: newest first, with `label`, `blockCount`, `createdBy`
  and `when`.
- `diff_simulations` with `snapshotId` compares a snapshot (`first`) with the live
  simulation (`second`); with `otherSimulationId` it compares two simulations. It
  answers `identical`, `blocksOnlyInFirst` / `blocksOnlyInSecond`, `typeChanges`,
  `labelChanges`, `parameterChanges`, `wiresOnlyInFirst` / `wiresOnlyInSecond`,
  `settingsChanges`, `variableChanges` and `requirementCount` (the numbers of
  requirements only). Blocks are paired by id and positions are ignored. Use it to
  report exactly what an edit changed, and to find what differs between a working copy
  and a broken one.
- Restoring a snapshot overwrites the live diagram and settings with it, variables and
  requirements included: the present state should be kept first if it may be wanted
  again. Deleting one is for when the user asked.

Runs keep the diagram they were made with, so `get_run_inputs` and `compare_runs` still
explain an old run after the simulation has changed. `annotate_run` with `pinned: true`
and a `name` marks the run that represents a checkpoint; a pinned run is not removed
when the run history is trimmed.

## 6. A sound order for a large change

1. `get_simulation` and `analyze_simulation_topology`: know what is there.
2. Keep the present state: a copy (`duplicate_simulation`), or a snapshot the user
   takes in the web application.
3. Introduce variables for every constant that appears twice.
4. Restructure with `edit_simulation` (all-or-nothing) or `clone_simulation_blocks`.
5. Read the `check` of every answer; `analyze_simulation_topology` again.
6. Run, then `check_requirements` against the saved requirements.
7. `diff_simulations` against the copy (`otherSimulationId`) or the snapshot
   (`snapshotId`), and report the change from it.

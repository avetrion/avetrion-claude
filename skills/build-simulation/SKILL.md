---
name: build-simulation
description: How to build or restructure an Avetrion block-diagram simulation with the MCP tools - finding blocks and examples, creating the diagram with blocks and wires in one call, wiring ports correctly, writing text and expression parameters, recording signals with Scopes, editing an existing diagram safely, and reading the check and the refusals. Use when asked to create, model, extend, rewire or reorganize a simulation.
---

# Building a simulation

Needs an account: a guest session cannot create, save or edit. Built-in examples and
simulations shared for viewing are read-only for everyone: copy one with
`duplicate_simulation` and change the copy.

## 1. Decide what the model is before touching tools

Write down, for yourself: the signals that matter (what the user wants to see), the
blocks that produce them, and how they connect. A feedback loop needs a summing junction
and a block with memory in the loop. Every outcome needs a Scope.

## 2. Find the blocks, or a model to start from

- **An example first.** `list_simulations` with `scope: "examples"` and a `query` or a
  `tag`. The `query` is one piece of text, matched as a whole against names, folders,
  tags and the blocks' types and labels: `"pid"` or `"transport_delay"` finds the
  examples that use such a block; several words must appear together as written. Give
  a query rather than listing everything: a listing covers the 200 most recently
  changed simulations. The examples sit in folders `Examples / <Category>` and cover
  nearly every block. `get_simulation` on one shows how its blocks are parameterized
  and wired; `duplicate_simulation` gives an editable copy.
- **`search_blocks`** with words (`"pid"`, `"low pass filter"`, `"dc motor"`) and/or a
  `category` (the exact name of a category or of one of its subgroups, as
  `list_block_categories` gives them). Every word must match. The answer gives `matches`
  and says when more match than were returned: narrow the query or raise `limit` (25 by
  default, at most 200).
- **`get_block`** for every type you will use (up to 12 types per call). It gives the
  parameter keys with defaults and allowed values, what each port carries in port order,
  and `portRule` when the number of ports follows a parameter. `detail: "full"` adds
  tips and worked examples: ask for it when a block is unfamiliar.

The blocks most models start from, with their parameter keys (confirm with `get_block`):

| Role | Types and keys |
|---|---|
| Sources | `constant` (`value`), `step` (`time`, `initial`, `final`), `sine` (`amplitude`, `frequency` in Hz, `phase`, `bias`), `ramp` (`slope`, `start`), `pulse` (`amplitude`, `period`, `duty` in percent, `delay`), `chirp`, `white_noise`, `clock` |
| Math | `gain` (`k`), `sum` (`signs`), `product`, `divide`, `abs`, `saturation` (`min`, `max`), `expression` |
| Dynamics | `integrator` (`initial`), `transfer_fn` (`num`, `den`), `state_space` (`a`, `b`, `c`, `d`, `x0`), `zero_pole`, `transport_delay` (`delay`), `pid` (`kp`, `ki`, `kd`, `n`, `limits`) |
| Discrete | `unit_delay` and `zero_order_hold` (`ts`), `discrete_transfer_fn`, `discrete_pid` |
| Nonlinear | `rate_limiter` (`rising`, `falling`), `dead_zone`, `relay`, `quantizer`, `backlash` |
| Routing and logic | `switch`, `mux`, `demux`, `goto` and `from` (`tag`), `relational`, `logical` |
| Lookup | `lookup_1d` (`breakpoints`, `table`), `lookup_2d` |
| Sinks | `scope`, `display`, `xy_graph`, `to_csv`, `bode_plot`, `histogram` |

The `block-library` skill maps the whole library by domain.

## 3. Create it in one call

`create_simulation` takes all blocks and wires together. A block type, a parameter key
or a port that does not exist, or a second wire into an input, refuses the whole call:
nothing is created and the error names the operation (blocks first, then wires) and
what to fix. A problem with a value (an expression naming an undefined variable) does
not refuse: the simulation is created and the answer's `check` lists the error.

Example: a PID speed loop, with the `name` "Speed loop". Its `blocks`:

| `type` | `id` | `label` | `params` |
|---|---|---|---|
| `step` | `ref` | Reference | `time` 1, `final` 1 |
| `sum` | `err` | Error | `signs` "+-" |
| `pid` | `ctrl` | Controller | `kp` 2, `ki` 1 |
| `transfer_fn` | `plant` | Plant | `num` "1", `den` "1 2 1" |
| `scope` | `y` | Output | |
| `scope` | `u` | Control effort | |

Its `wires`, each an object with `from` and `to`:

| `from` | `to` |
|---|---|
| `ref` | `err:0` |
| `plant` | `err:1` |
| `err` | `ctrl` |
| `ctrl` | `plant` |
| `plant` | `y` |
| `ctrl` | `u` |

Its `settings`: `stopTime` 10, `step` 0.01, `solver` "rk4".

Rules that the example shows:

- Give each block a short `id` (no spaces or colons) and wire by id. A wire end is
  text: `"plant"` means port 0; `"err:1"` means input 1. Ports count from 0, inputs and
  outputs separately, in the order `get_block` lists them. Without an `id` a block is
  named `<type>_<n>`. A block may also be named by its label when the label is unique.
- An output may feed many inputs. An input takes exactly one wire.
- The number of ports of some blocks follows a parameter: a `sum` with `signs: "+-"` has
  two inputs (`+` is input 0, `-` is input 1), with `"++-"` three; a `mux` has `inputs`
  inputs (16 at most); a `state_space` has one input per column of `b`. `get_block`
  gives the rule as `portRule`. Set that parameter in the same call as the wires.
  Making a block's ports fewer later removes the wires to the ports that go, and says
  so only in `warnings`.
- Where a block's description counts its ports from 1 ("port 1", "port 2"), the first
  of them is still port 0 in a wire.
- Label every Scope with what it measures, with the unit if there is one
  (`"Motor speed (rad/s)"`): that label is the signal's name everywhere.
- Leave `position` out: blocks are laid out automatically, left to right along the
  signal flow.
- Parameters you do not give take the block's defaults.
- `settings` defaults to `stopTime` 10, `step` 0.01, `solver` `rk4`, `tolerance` 1e-6.
  It can carry `variables` too (see the `simulation-architecture` skill).

The answer carries `simulationId`, the `blockIds`, the number of `wires`, and `check`
(`errors`, `warnings`, `verdict`). `folderId` and `tags` file the simulation on creation.

An account holds a limited number of saved simulations (10 on a Free account). Rebuild a
draft in place with `replace_simulation_graph`, which keeps the name, id, settings and
run history, rather than creating a new simulation for every attempt.

## 4. Parameters that are text, and expressions

- **Polynomials** are coefficients separated by spaces, highest power first:
  `"den": "1 2 1"` is s² + 2s + 1.
- **Matrices** have rows separated by `;`: `"a": "0 1; -2 -3"`. One input per column of
  `b`, one output per row of `c`.
- **Vectors and tables** are numbers separated by spaces: `"breakpoints": "-1 0 1"`.
- **Limits** of a `pid` are `"limits": "-10 10"` (lower, then upper); empty means none.
- **Options** must be one of the listed values, spelled exactly as `get_block` gives them.
- **Numeric parameters accept an expression** written as text, such as `"2 * zeta * wn"`
  or `"pi / 4"`: the operators `+ - * / ^`, parentheses, the constants `pi`, `e` and
  `tau`, functions (`sqrt`, `exp`, `ln`, `log10`, `sin`, `cos`, `tan`, `atan2`, `abs`,
  `min`, `max`, `pow`, `floor`, `ceil`, `round`) and the simulation's variables. Text
  parameters such as `num` and `den` do not take expressions.
- An expression naming a variable that is not defined **is saved**, and reported as an
  error in `check`; the simulation will not run until it is corrected.

## 5. Check, then run

Every creating and editing call answers with a check, and `validate_simulation` repeats
it at any time:

- **Errors** (the simulation will not run): a block type or parameter that does not
  exist, a wire to a port that does not exist, an input driven by two wires, an
  expression that cannot be evaluated.
- **Warnings** (it runs, but probably not as meant): an unconnected input (it reads 0, or
  the block's default for it), a block none of whose outputs goes anywhere, a sink with
  nothing connected, and no recording block at all.

The check does not look at algebraic loops, at whether a value is in its valid range,
at the form of text parameters, or inside a subsystem. The simulator finds those when
it runs. So run once (`run_simulation`) and look at the summary: do the signals
have plausible ranges?

## 6. Changing an existing simulation

Read it first: `get_simulation`. The summary lists, per block, the parameters that differ
from the defaults and `inputsFrom` (what drives each input); `format: "full"` returns the
stored graph with every parameter and position, and can be large.

- **One change**: `add_block`, `remove_block` (takes the block's wires with it),
  `connect_blocks`, `disconnect_blocks`, `set_block_parameters`, `set_block_label`,
  `set_simulation_settings`. These name the block with `block`: its id, or its label
  when no other block has the same label. A parameter keeps its value unless the call
  names it.
- **Several related changes**: `edit_simulation` with a list of operations. They apply in
  order and together or not at all, which matters when rewiring. To insert a block into a
  wire: add it, connect the source to it, and connect it to the destination with
  `replace: true`, in one call.

  For example, to put a limiter between `ctrl` and `plant`, give the `simulationId` and
  three `operations`, in this order:

  1. `op` "add_block", `type` "saturation", `id` "limit", `params` with `min` -10 and
     `max` 10.
  2. `op` "connect", `from` "ctrl", `to` "limit".
  3. `op` "connect", `from` "limit", `to` "plant", `replace` true.

  The value of `op` is one of `"add_block"` (`type`, optional `id`, `label`, `params`),
  `"remove_block"` (`id`), `"set_params"` (`id`, `params`), `"set_label"` (`id`,
  `label`), `"move_block"` (`id`, `position`), `"connect"` (`from`, `to`, optional
  `replace`) and `"disconnect"` (`from` and/or `to`). In an operation the block is `id`,
  not `block`. A failure reads *Operation 2 of 3 failed: … Nothing was changed.* The
  answer lists `addedBlockIds` and the new check.
- **`disconnect_blocks`**: `to` alone removes the wire into that input, `from` alone
  every wire out of that output, both the wire between them. A bare block id matches
  every port of the block.
- **A whole new diagram in the same simulation**: `replace_simulation_graph`.
- **A copy of a sub-chain** with its internal wires: `clone_simulation_blocks`.
- **Tidy the canvas** after many edits: `auto_layout` moves blocks only.
- **Before a heavy edit**, keep the earlier state as a copy (`duplicate_simulation`);
  afterwards `diff_simulations` with `otherSimulationId` shows what changed. The
  connection this plugin uses may read snapshots but not make or restore them
  (*… is not possible with an access token*): a snapshot is taken and restored by the
  user in the web application, and `diff_simulations` with its `snapshotId` compares
  with it.

A save is refused (HTTP 409) if someone saved the simulation in between, the user
editing it in the web application, say: read it again and repeat the change.

Every answer of an editing tool says `saved: true` and carries the check of the
simulation as it now is. Read `check.errors` each time: an edit is saved even when it
leaves the simulation unable to run.

## 7. What the refusals look like

Nothing is changed when a call is refused. Typical messages and what to do:

| Message | Do |
|---|---|
| There is no block of type …. Did you mean: …? | take the suggested type, or `search_blocks` |
| block type … has no parameter …. Its parameters: … | use one of the listed keys |
| … has 1 input port(s) (numbered from 0); there is no input 3 | `get_block` for the ports; check the parameter that sets their number |
| input … is already driven by …. An input takes one wire | `replace: true`, or disconnect first |
| … is a built-in example and cannot be changed | `duplicate_simulation`, then change the copy |
| Saving simulations is not available in a guest session | the user needs an account |
| … is not possible with an access token | snapshots and organization administration need the user signed in to the web application |
| `fmu` "…": … list_fmus shows the FMUs and their ids (or `diagram` "…": …) | the block names an FMU or a child simulation the account does not have: take the id from `list_fmus` or `list_simulations` |

## 8. Things that go wrong in a model

- **Algebraic loop**: a feedback path in which every block passes its input straight to
  its output (gains, sums, a `pid` with proportional action around a static block).
  `analyze_simulation_topology` lists every feedback loop and classifies it. Put a block
  with memory in the loop: the plant's dynamics, an `integrator`, a `transfer_fn` with
  more poles than zeros, a `unit_delay` or a `transport_delay`.
- **A signal is missing from the result**: it has no Scope.
- **The feedback has the wrong sign**: the fed-back signal must enter the `-` input of
  the `sum`.
- **The run blows up or is ragged**: the step is too large for the fastest dynamics, or
  the model is stiff. See the `run-and-tune` and `debug-simulation` skills.

## 9. Organizing

`list_folders`, `create_folder`, `update_folder` (rename or move), `organize_simulation`
(folder and tags) and `rename_simulation` keep an account's simulations in order.
`share_simulation` shows a simulation to another user: only when the user named that
person. `delete_simulation` and `delete_folder` only when the user asked for the deletion.

## 10. Beyond plain blocks

Modelica models, FMUs, data files, Python and Rust blocks, firmware in the loop and
finite-element meshes are covered by the `files-and-cosimulation` skill; shared
constants, saved requirements, cloning and snapshots by `simulation-architecture`.

---
name: build-simulation
description: How to build or restructure an Avetrion block-diagram simulation with the MCP tools - finding blocks, creating the diagram with blocks and wires, wiring ports correctly, recording signals with Scopes, and checking the result. Use when asked to create, model, extend or rewire a simulation.
---

# Building a simulation

## 1. Decide what the model is before touching tools

Write down, for yourself: the signals that matter (what the user wants to see), the
blocks that produce them, and how they connect. A feedback loop needs a summing junction;
every outcome needs a Scope.

## 2. Find the blocks

- `search_blocks` with words (`"pid"`, `"low pass"`, `"dc motor"`) or a category.
- `get_block` for every type you will use: it lists the **parameter keys**, their
  defaults and allowed values, and **what each port carries, in port order**.
- Check for an example first: `list_simulations` with `scope: "examples"` and a query.
  `get_simulation` on an example shows how its blocks are parameterized and wired.

Common types: `constant`, `step`, `sine`, `ramp`, `pulse` (sources); `gain`, `sum`,
`product` (math); `integrator`, `transfer_fn`, `state_space`, `transport_delay`
(dynamics); `pid` (control); `saturation` (nonlinear); `unit_delay` (discrete); `scope`,
`display`, `xy_graph`, `bode_plot`, `histogram` (sinks). Always confirm with `get_block`.

## 3. Create it in one call

`create_simulation` takes all blocks and wires together and checks everything; if
anything is wrong nothing is created and the error says what to fix.

```json
{
  "name": "Speed loop",
  "blocks": [
    { "type": "step", "id": "ref", "label": "Reference", "params": { "time": 1, "final": 1 } },
    { "type": "sum", "id": "err", "label": "Error", "params": { "signs": "+-" } },
    { "type": "pid", "id": "ctrl", "label": "Controller", "params": { "kp": 2, "ki": 1 } },
    { "type": "transfer_fn", "id": "plant", "label": "Plant", "params": { "num": "1", "den": "1 2 1" } },
    { "type": "scope", "id": "y", "label": "Output" },
    { "type": "scope", "id": "u", "label": "Control effort" }
  ],
  "wires": [
    { "from": "ref", "to": "err:0" },
    { "from": "plant", "to": "err:1" },
    { "from": "err", "to": "ctrl" },
    { "from": "ctrl", "to": "plant" },
    { "from": "plant", "to": "y" },
    { "from": "ctrl", "to": "u" }
  ],
  "settings": { "stopTime": 10, "step": 0.01, "solver": "rk4" }
}
```

Rules that the example shows:

- Give each block a short `id` and wire by id. `"plant"` means port 0; `"err:1"` means
  input 1. Ports count from 0.
- An output may feed many inputs. An input takes exactly one wire.
- The number of inputs of some blocks follows a parameter: a `sum` with `signs: "+-"` has
  two inputs (`+` is input 0, `-` is input 1), with `"++-"` three. `get_block` says which
  parameter sets the port count.
- Label every Scope with what it measures; that label is the signal's name everywhere.
- Leave `position` out: blocks are laid out automatically, left to right along the
  signal flow.
- Parameters you do not give take the block's defaults.

## 4. Check, then run

The answer of `create_simulation` includes a check: unconnected inputs, wires to ports
that do not exist, a missing Scope. Fix what it reports (`validate_simulation` repeats
the check at any time). Then `run_simulation` and look at the summary: do the signals
have plausible ranges?

## 5. Changing an existing simulation

- Read it first: `get_simulation`.
- One change: `add_block`, `remove_block`, `connect_blocks`, `disconnect_blocks`,
  `set_block_parameters`, `set_block_label`, `set_simulation_settings`.
- Several related changes: `edit_simulation` with a list of operations. They apply
  together or not at all, which matters when rewiring: to insert a block into a wire,
  add the block, connect the source to it, and connect it to the destination with
  `replace: true`, all in one call.

```json
{
  "simulationId": "…",
  "operations": [
    { "op": "add_block", "type": "saturation", "id": "limit", "params": { "min": -10, "max": 10 } },
    { "op": "connect", "from": "ctrl", "to": "limit" },
    { "op": "connect", "from": "limit", "to": "plant", "replace": true }
  ]
}
```

- Built-in examples and simulations shared for viewing cannot be changed: copy with
  `duplicate_simulation` and change the copy.
- Before heavy edits on an existing model, save a checkpoint with
  `create_simulation_snapshot` (and inspect changes afterwards with `diff_simulations`
  or roll back with `restore_simulation_snapshot`).
- To duplicate an existing channel or sub-chain with its internal wires intact, use
  `clone_simulation_blocks`.
- When several blocks share physical constants (`m`, `wn`, `zeta`, `Ts`), store them as
  named variables via `set_simulation_variables` and audit references with
  `list_simulation_variables` (see the `simulation-architecture` guide).
- To persist pass/fail specifications directly on the simulation, use
  `set_simulation_requirements` (`get_simulation_requirements` reads them back).
- `auto_layout` tidies the canvas after many edits.

## 6. Things that go wrong

- **Algebraic loop**: a feedback path in which every block passes its input straight to
  its output (gains, sums, or a PID with proportional/derivative feedthrough into a
  stateless block). Call `analyze_simulation_topology` to detect and classify all
  feedback cycles before running, and put a block with memory in the loop: the plant's
  dynamics, an `integrator`, a strictly proper `transfer_fn`, a `unit_delay` or
  `transport_delay`.
- **A signal is missing from the result**: it has no Scope.
- **The run blows up or is ragged**: the step is too large for the fastest dynamics, or
  the model is stiff. See the `run-and-tune` and `debug-simulation` guides.
- **Text parameters**: polynomial and matrix parameters are text, e.g. `"den": "1 2 1"`
  for s² + 2s + 1 (highest power first). `get_block` shows the form.

## 7. Beyond plain blocks

- **Modelica**: `search_modelica_library` and `get_modelica_model` give ready models;
  put the code in the `code` parameter of a `modelica` block. `inspect_modelica` checks
  code and tells the block's ports.
- **FMUs**: `register_fmu` registers the `fileRef` of one that is already in the account's
  storage; use the id it returns in the `fmu` parameter of an `fmi2` or `fmi3` block.
- **Data files**: a file block (`csv_file` and the like) takes a `fileRef` in its file
  parameter; the file must already be in the account's storage.

---
name: files-and-cosimulation
description: How to use files and external models in an Avetrion simulation with the MCP tools - how a file reaches a simulation, pointing a block at a data file, the blocks that read CSV, MAT, MDF, Parquet, telemetry and mesh files, reading results out as numbers, Modelica models from code or from the bundled Modelica Standard Library, FMUs, PX4 and ROS 2 software in the loop, MCAP recordings, finite-element meshes, and generating a Rust crate from a diagram. Use when a model needs measured data, a mesh, an FMU, Modelica code or firmware, when results must leave the simulator, or when code is to be generated.
---

# Files, Modelica, FMUs and generated code

Most of a simulation is blocks and numbers. This skill covers the rest: data and
models that come from files, models written as code, and what leaves the simulator.

## 1. What these tools can do with files

The tools are part of the simulator. They cannot read or write files of the user's
computer, so a file cannot be brought in through them. What works:

- **Text goes straight into the parameter**: CSV text in a `csv_file` block's `data`,
  numbers in a `from_csv` block's `times` and `values`, Modelica and Python code, a
  tyre or track file's text in its code parameter.
- **A `fileRef` that already exists**: one a run produced (an MCAP recording), or a file
  the user added in the web application. `register_fmu`, `register_firmware`,
  `inspect_mcap` and `inspect_fem_mesh` take a `fileRef`.
- **Results come back as numbers**: `get_signal_samples`,
  `list_design_exploration_candidates`.
- **Generated code comes back as text**: `generate_rust_code` returns the list of files,
  and `showFile` reads one of them.
- Otherwise ask the user to add the file in the web application.

A guest session can use the block library, the three Modelica tools, `list_fmus`,
`get_fmu` and `list_firmware`. It cannot register or delete an FMU or firmware, inspect
an MCAP file or a mesh, or generate code (*… is not available in a guest session*).

## 2. A data file as a signal source

1. The file must be in the account's storage, where it has a `fileRef` (a hash and a
   size; the same file stored twice has the same reference): the user adds it in the
   web application. For a CSV, the text itself can go into `data` instead.
2. Put the reference into the block's file parameter. `get_block` names the parameter;
   for every data source it is `data`.
3. Say which columns or channels to play.

For example, `set_block_parameters` with the `simulationId`, `block` "measured", and
`params` holding `data` "9f2c…e1:48213" (the reference), `time_signal` "time" and
`value_signal` "position".

| Block type | Reads | Signals chosen by |
|---|---|---|
| `csv_file` | CSV: comma, semicolon, tab or blank separated, optional header row | `time_signal`, `value_signal` (one output) |
| `mat_file` | MATLAB MAT, any version | `time_signal`, `value_signal` (one output) |
| `mdf_file` | MDF 3 and MDF 4 measurement files | `value_signals`, one name per line: one output each; `time_signal` |
| `parquet_file`, `protobuf_file` | Parquet; serialized Protobuf | `value_signals`, `time_signal` |
| `ld_file`, `aim_file`, `cosworth_file`, `vbox_file`, `telemetry_file` | motorsport loggers' formats | `value_signals` |
| `from_csv` | no file: `times` and `values` as lists | |
| `onnx_inference` (Control) | an ONNX model with its weights | `input_names`, `output_names`, one per line |

- All of them share `interp` (`linear`, `flat`, `cubic`) and `extrap` (`clip` holds the
  first and last value, `linear` extends the end slopes). Without a `time_signal` the
  rows are spaced by `sample_time`.
- The time column must increase and is in seconds from the start of the run. A file
  that starts at another time is not shifted for you.
- With several `value_signals`, set them before wiring the outputs: each line is a port.
- A column or channel name that is not in the file fails the run, and the message
  lists the names the file has: that is also a way to find out what a file contains.
- A `csv_file` block with no data fails with *choose a CSV file*.
- **Limits**: a data block reads at most 10 MB, 2 000 000 samples per signal and 4096
  signals. A larger recording must be cut or thinned before it is stored; a run keeps
  only about 4000 points per signal anyway.
- A file that is no longer stored fails the run with *The file "…" uses is no longer
  stored. Choose it again.*: the user stores it again, and the parameter takes the new
  reference.

Measured data as a source is how a model is compared with a test: play the measured
input into the model and the measured output into a Scope beside the model's. The
`calibration-and-validation` skill takes it from there. (A calibration study takes its
measurements as CSV text in the call, not as a file.)

## 3. Results out of the simulator

These tools write no files. What a run or a study produced is read as numbers:

| Wanted | Tool | Notes |
|---|---|---|
| the signals of a run | `get_signal_samples` | up to 2000 points per signal, or exact values at given `times`; `signals`, `tStart`, `tEnd` select |
| a study's candidates | `list_design_exploration_candidates` | each candidate with its inputs and objective values |
| a file a run produced | `inspect_mcap` with its `fileRef` | an MCAP recording, listed under the run's `otherOutputs` with its `fileRef` |

- The file sinks (`to_csv`, `to_mat`, `to_mdf`, `to_parquet`) record their input like a
  Scope; the files themselves are produced by the web application.
- A whole simulation leaves the account as a package (a `.zip` with the data files and
  saved subsystems it uses) through the web application.
- When the user needs a file, give the numbers in the answer, or point to the web
  application.

## 4. Modelica

A `modelica` block runs a model written in Modelica: equations instead of signal flow,
and the components of the bundled Modelica Standard Library 4.1.0 (blocks, electrical,
mechanics, magnetic, thermal).

**The block's ports are the model's top-level `input Real` and `output Real`
declarations**, in the order they are written, followed by one output per name in
`probes`. `code` holds the model; beside it the block reads `parameters`, `initials`,
`probes` and the port lists `inputs` and `outputs` (`get_block` on `modelica` describes
each).

An example, a model named `RcFilter` (an RC low-pass built from library parts). Each item
is one line of its code, in order:

- `model RcFilter "RC low-pass built from library parts"`
- `Modelica.Electrical.Analog.Sources.SignalVoltage src;`
- `Modelica.Electrical.Analog.Basic.Resistor r(R = 100);`
- `Modelica.Electrical.Analog.Basic.Capacitor c(C = 0.001);`
- `Modelica.Electrical.Analog.Basic.Ground g;`
- `input Real v_in "source voltage";`
- `output Real v_c "capacitor voltage";`
- `equation`
- `connect(src.p, r.p);`
- `connect(r.n, c.p);`
- `connect(c.n, g.p);`
- `connect(src.n, g.p);`
- `src.v = v_in;`
- `v_c = c.v;`
- `end RcFilter;`

The way of working:

1. **Find a part or an example**: `search_modelica_library` (`query`; `domain` such as
   `Electrical`; about 440 entries, `kind` `block` or `example`).
   `get_modelica_model` returns its `code` (a small wrapper that `extends` the library
   model), the example's own `stopTime` and `interval`, and `defaultProbes`: the names
   of its interesting internal variables.
2. **Write the model**: declare the signals that cross the block's boundary as
   `input Real` and `output Real`, and bind them to the inside in the `equation`
   section, as above. A library example used as it comes has no outputs: wrap it,
   `extends Modelica.….Examples.First;`, add `output Real w;` and an equation
   `w = inertia2.w;` for each variable wanted outside.
3. **Check it before use**: `inspect_modelica` with the `code` compiles it without
   running. `valid`, and if not, `error` with the compiler's message and line.
   `inputs` and `outputs` are the ports in order; `locals` the internal variables that
   an added output can expose; `parameters` and `initials` the values with their
   `start`; `stateCount`; `stopTime` if the model has an experiment annotation. Given
   `probes`, it also answers `blockOutputs`, the output ports in order of a block with
   that code and those probes, and `unknownProbes`, the names the model does not have.
4. **Add the block** with `params: { "code": … }` and, where wanted, `probes`,
   `parameters` and `initials`; wire it, record its outputs.

Things to know:

- **Values without touching the code.** `parameters` replaces the values the code
  gives the model's parameters, and `initials` the start values of its variables: text
  of `name = value` entries separated by a comma, a semicolon or a new line
  (`"r.R = 220, c.C = 0.002"`), with the names `inspect_modelica` lists. An entry that
  is not `name = value`, or a name twice, fails the run. In the code itself a value is
  written where the part is declared (`r(R = 100)`), in the `extends` clause
  (`extends Modelica.Blocks.Continuous.FirstOrder(k = 2, T = 0.3);`), or as a
  `parameter Real … = …;`, and a start value as `x(start = 1.0)`.
- **Internal variables as outputs.** `probes` names variables inside the model
  (`"r.i, c.v"`; a library example's `defaultProbes` are made for this): each becomes
  a further output port after the declared outputs, in the order given, with no change
  to the code. A name the model does not have adds no port and gives no error, and
  neither does a parameter or a constant: check with `inspect_modelica` and its
  `unknownProbes` first, so that every wire leaves a port that exists.
- `inputs` and `outputs` (one name per line) choose the ports and their order
  outright: `outputs` instead of the declared outputs and the probes, `inputs` among
  the declared inputs, those left out being held constant. Rarely needed; a name the
  model does not have fails the run.
- The tools do not read the code, so they assume one input and one output for a
  Modelica block. A wire to a further port is accepted with a warning that it *may
  still be right*: with a model that has the port, it is. A block that sets both
  `inputs` and `outputs` is checked against exactly those.
- A Modelica value cannot be a study parameter or a sweep value directly: it is text,
  in `code` or in `parameters`. To vary one, make it an `input Real` and feed it from
  a `constant` block, whose `value` can be swept.
- Models with fast and slow parts together are stiff: use an implicit solver (`dassl`,
  `cvode`, `radau`) with a tolerance, not a small fixed step.
- An example's `stopTime` and `interval` are good first settings for the simulation.
- The source may be at most 128 KB; the inspection stops after 5 seconds.

## 5. FMUs

An FMU is a model that another tool has written to the FMI standard, as one `.fmu`
file.

1. **Register it**: `register_fmu` with a `name` and the `fileRef` of an FMU file that
   is already in the account's storage. The answer describes it; `list_fmus` and
   `get_fmu` do so later. `get_fmu` gives `fmiVersion`, `modelExchange`, `coSimulation`,
   `platformSupported`, the default port names `inputs` and `outputs`, all the variables
   that can be ports (`availableInputs`, `availableOutputs`), and its `parameters` and
   `initials`.
2. **Add the block**: type `fmi2` or `fmi3` to match the FMU's version.

   For example, `add_block` with the `simulationId`, `type` "fmi2", `id` "plant", `label`
   "Plant FMU", and `params` holding `fmu` (the FMU's id) and `mode` "Co-Simulation".

About the block's parameters:

- `fmu` is the FMU's **id** from `register_fmu` or `list_fmus`, not a file reference.
  An id the account does not have is refused when the block is added.
- **The ports are filled in from the FMU.** `inputs` and `outputs` are the FMU
  variable names that are the block's ports, one per line, in port order. When `fmu`
  is set and they are not given, the tools set them to the FMU's default ports
  (`get_fmu`: `inputs`, `outputs`) and report them under `portsSet`, so the block can
  be wired in the same call. Give them yourself to choose among `availableInputs` and
  `availableOutputs`, or another order: `outputs` holding the two lines `y` and `speed`.
- `mode`: `"Co-Simulation"` (the FMU brings its own solver and is stepped at the
  simulation's step) or `"Model Exchange"` (the simulator's solver integrates its
  states); `fmi3` also has `"Scheduled Execution"`. The FMU must support the mode.
- `platformSupported` false means the FMU has no binary for the simulator's machine: it
  cannot run there, whatever the settings.
- `parameters` and `initials` set the FMU's own parameters and start values for this
  block: `name = value` entries separated by a comma, a semicolon or a new line, or an
  object (`{ "k": 2.5 }`), with the names `get_fmu` lists. Without them the block runs
  with the values in the file.
- An unconnected FMU input keeps the FMU's start value.
- At most 256 MB. `delete_fmu` removes one for good and breaks the simulations that
  use it: only when asked.

## 6. Software in the loop: PX4 and ROS 2

- `register_firmware` with `kind` (`px4` or `ros2`), a `name` and the `fileRef` of a
  build already in the account's storage registers it: an executable, or a `.zip`
  bundle. `list_firmware` lists them; the build's `id` goes into the block: `binary` of
  a `px4_sitl` block, `ros2_binary` of a `ros2_node`.
- The ports of these blocks are lists of signal names, one per line, in
  `input_signals` and `output_signals`: read the block's entry with `detail: "full"`
  for the names that exist and their units.
- The program runs as a child process of the simulation and is stepped in lockstep. It
  must speak the block's protocol: a stock build needs the start script the block's
  description names. ROS 2 topics live on the simulator's own bus: `ros2_dds_pub` and
  `ros2_dds_sub` blocks exchange with nodes inside the simulation, not with a ROS
  network outside it.
- A `ros2_node` block without a binary runs one of its built-in behaviours (`mode`):
  enough to model a node's place in the system.
- The built-in PX4 and ROS 2 examples show the wiring; they need a build and do not
  run as they come.
- `delete_firmware` only when asked.

## 7. MCAP recordings

- A `ros2_mcap_writer` block records its inputs (`input_signals`, one per line) into an
  MCAP file during a run. The run's answer lists it under `otherOutputs` with
  `fileName`, `messageCount`, `durationS` and `fileRef`.
- `inspect_mcap` (`fileRef`) lists a recording's
  `channels` (topic, message type, count), `durationS`, `suggestedSignals`,
  `videoTopics` and `attachments`.
- A `ros2_mcap_reader` block replays one: `mcap_file` takes the reference,
  `output_signals` the fields to output (`/odom/pose.position.x`, one per line),
  with `playback_rate`, `time_offset` and `loop_playback`.

## 8. Finite-element meshes

The Finite Element blocks have built-in parametric geometry. Seven also take a mesh:

| Block type | Set this choice to `"Mesh File"` |
|---|---|
| `fem_truss_2d` | `topology` |
| `fem_plane_stress_2d`, `fem_heat_2d`, `fem_electrostatic_2d` | `geometry` |
| `fem_modal_analysis`, `fem_rom_craig_bampton` | `structure` |
| `fem_plate_shell` | `support` |

1. `inspect_fem_mesh` (`fileRef`) reports `format`, `nNodes`, `nElems`,
   `elemTypes`, the bounding box, `nFixed` and `nLoads` (supports and loads the file
   carries), `physicalGroups` and `warnings`.
2. Set the block's `mesh_file` to the reference and its choice parameter to
   `"Mesh File"`.

- **Formats**: Gmsh `.msh`, Nastran `.bdf` / `.nas` / `.dat`, Abaqus `.inp`, CGNS. Read
  are 2-node lines, triangles and quadrilaterals; higher-order elements keep their
  corner nodes; solids are reduced to their outer skin; 3-D coordinates are projected
  onto a plane.
- **Supports and loads**: Nastran and Abaqus files bring theirs (`nFixed`, `nLoads`
  above zero). In Gmsh and CGNS files they come from group names: a name containing
  *fix*, *clamp*, *support*, *pin*, *ground* or *wall* fixes its nodes; *load*,
  *force* or *traction* loads them; *hot* and *cold* set temperatures; *volt* or
  *electrode* a potential. With none, the block clamps or holds one edge and loads the
  opposite one: check that this is the case meant.
- **Size**: up to 8000 nodes and 16 000 elements are solved as given. A larger mesh is
  coarsened to about 500 nodes (structural) or 900 (thermal, electrostatic), which
  smooths stress peaks: keep under the limit when a stress concentration matters.
- The block's outputs are scalars; the field picture exists in the web application.

## 9. Custom Rust blocks and generated code

**`rust_block`** is a block written in Rust and compiled into the run: three code
parameters (`rust_lib`, `rust_spec` declaring ports and parameters, `rust_behavior`
with the computation) and `params_json`. Its ports follow the declarations in the
spec; the tools assume one input and one output and warn beyond that. Read the block's
full entry and the Scripting example first; for most needs a `python` or `expression`
block is quicker to get right.

**`generate_rust_code`** turns a saved simulation into a self-contained Rust crate: a
`Model` whose `step` function takes the inputs and the time step, with `Inputs` and
`Outputs` structures, without allocation, for embedding in a controller or a real-time
target.

- It takes `simulationId`; `name` of the crate; `solvers` to include besides the
  simulation's own, Euler and RK4; `showFile` to return the text of one file, named by
  its path as `files` lists it.
- The answer: `crateName`, `files` (path and size), `inputs` and `outputs` (each
  field with the block it came from), `numStates`, `includedBlockCount`,
  `excludedBlocks` (each with the reason) and `warnings`.
- **The boundary**: Inport blocks and wired Source blocks become fields of `Inputs`;
  Outport blocks and wired Sink blocks become fields of `Outputs`. So a controller
  to be generated is a diagram whose plant has been replaced by inports and outports.
- **Left out**: Sources and Sinks (they become the boundary), FMU, PX4, ROS 2, JSBSim,
  Python and Rust blocks, Motorsport and Finite Element blocks, ONNX inference,
  sockets, the 3-D viewer and the drive cycle. Modelica blocks are translated. Read
  `excludedBlocks` every time: a block left out changes what the code computes.
- **Access**: code generation is enabled per account. Without it the call answers
  *Rust code generation is not enabled for this account.*, and no tool says so
  beforehand: report the refusal to the user. A guest session is refused too.
- The files are read one at a time with `showFile`. Verify generated code against the
  simulation: run both on the same inputs and compare the outputs.

## 10. Sizes

| What | Limit |
|---|---|
| a stored file | 640 MB |
| an FMU, a PX4 or ROS 2 build | 256 MB |
| a data file used by a data block | 10 MB |
| a mesh solved without coarsening | 8000 nodes, 16 000 elements |
| Modelica source for inspection | 128 KB |
| a calibration study's CSV text | 4 MB |

## 11. Care

- Registering an FMU or firmware adds it to the user's library. Do it for the files the
  user named.
- Deleting an FMU or firmware cannot be undone.
- In a report, name the file, its reference and what was read from it (columns,
  channels, node and element counts), so that the result can be traced to its data.

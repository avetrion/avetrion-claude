---
name: simulator-overview
description: Orientation for working with the Avetrion simulator through its MCP tools - what the simulator is, the tools by area, and the usual order of work. Use at the start of any task that involves building, running or analysing a block-diagram simulation, before choosing more specific guidance.
---

# Working with the Avetrion simulator

Avetrion simulates dynamic systems drawn as block diagrams: blocks (sources, gains,
integrators, transfer functions, controllers, physical components, sinks) joined by wires
that carry signals. A **simulation** is a saved diagram with solver settings. Running it
produces a **run**: the signals recorded over time. A **Monte Carlo batch** runs it many
times with uncertain inputs drawn from distributions. A **study** runs it many times to
search for a better design.

## Three facts that prevent most mistakes

1. **Only a Scope records.** A signal exists in a result only if a block of type `scope`
   is wired to it. The Scope's label is the signal's name. No Scope, nothing to analyse.
2. **Block types, parameter keys and port order are specific.** Do not guess them:
   `search_blocks` finds types, `get_block` gives parameters and ports. Ports count from 0.
3. **Results stay on the server.** A run returns a summary and a *handle*
   (`"<simulationId>#<runNumber>"`). Ask questions about the result with the analysis
   tools and the handle; never try to read every sample.

## The tools by area

| Area | Tools |
|---|---|
| Session | `get_server_status`, `get_guide` (the server's own guides, on the same topics as these skills) |
| Block library | `list_block_categories`, `search_blocks`, `get_block`, `list_solvers` |
| Modelica | `search_modelica_library`, `get_modelica_model`, `inspect_modelica` |
| Simulations | `list_simulations`, `get_simulation`, `create_simulation`, `duplicate_simulation`, `rename_simulation`, `delete_simulation`, `validate_simulation` |
| Organizing | `list_folders`, `create_folder`, `update_folder`, `delete_folder`, `organize_simulation`, `list_shares`, `share_simulation`, `unshare_simulation` |
| Editing | `edit_simulation` (several changes at once), `add_block`, `remove_block`, `connect_blocks`, `disconnect_blocks`, `set_block_parameters`, `get_block_parameters`, `set_block_label`, `set_simulation_settings`, `auto_layout`, `replace_simulation_graph` |
| Running | `run_simulation`, `run_unsaved_simulation`, `sweep_parameter`, `list_runs`, `get_run`, `get_run_logs`, `get_run_inputs` |
| Analysing a run | `signal_statistics`, `get_signal_samples`, `analyze_step_response`, `analyze_spectrum`, `find_crossings`, `find_peaks`, `measure_signals`, `check_requirements`, `get_xy_plot`, `get_analysis_plot` |
| Comparing | `compare_runs`, `tabulate_runs`, `compare_signals` |
| Monte Carlo | `get_monte_carlo_limits`, `list_variable_parameters`, `preview_monte_carlo`, `start_monte_carlo`, `wait_for_monte_carlo`, `get_monte_carlo_batch`, `list_monte_carlo_batches`, `list_monte_carlo_trials`, `cancel_monte_carlo`, `delete_monte_carlo_batch` |
| Monte Carlo analysis | `monte_carlo_statistics`, `monte_carlo_histogram`, `monte_carlo_envelope`, `monte_carlo_sensitivity`, `monte_carlo_dependence`, `monte_carlo_yield`, `monte_carlo_extremes`, `monte_carlo_convergence`, `get_monte_carlo_trial`, `compare_monte_carlo_batches` |
| Design exploration and optimization | `get_design_exploration_config`, `preview_design_exploration`, `start_design_exploration`, `wait_for_design_exploration`, `cancel_design_exploration`, `resume_design_exploration`, `list_design_explorations`, `delete_design_exploration` |
| Studying the results | `get_design_exploration`, `get_design_exploration_signals`, `predict_surrogate`, `predict_surrogate_grid`, `verify_design_exploration`, `approve_design_exploration`, `get_design_exploration_manifest`, `get_design_exploration_report` |
| Files and code | `list_fmus`, `get_fmu`, `register_fmu`, `delete_fmu`, `list_firmware`, `register_firmware`, `delete_firmware`, `inspect_mcap`, `inspect_fem_mesh`, `generate_rust_code` |

## The usual order of work

1. `get_server_status` once: is the simulator reachable, and is the session an account or
   a guest? A guest can read and run the built-in examples (with parameters overridden per
   run) but cannot save anything.
2. Find a starting point. `list_simulations` with `scope: "examples"` lists more than
   170 ready-made models; one close to the task, copied with `duplicate_simulation`, beats
   starting from nothing. Otherwise build with `create_simulation`.
3. Read before changing: `get_simulation` shows blocks, parameters and wiring.
4. Change with the editing tools; every change is checked and reports problems.
5. `run_simulation`, then analyse with the run's handle.
6. Iterate: `run_simulation` with `parameters` tries values without saving;
   `sweep_parameter` tries a range; `set_block_parameters` makes a value permanent.
7. For uncertainty and robustness: `start_monte_carlo`, then the `monte_carlo_*` tools.
8. To optimize several parameters, balance goals or fit measured data:
   `preview_design_exploration`, `start_design_exploration`, `wait_for_design_exploration`.

## Skills for each kind of work

This plugin includes a skill for each: `build-simulation`, `run-and-tune`,
`analyze-results`, `compare-runs`, `monte-carlo`, `design-exploration`,
`debug-simulation`, `control-design`. Use the one that fits the task.

## Reporting to the user

Quote numbers from tool results, with the run or batch they came from. Say what was
changed and saved, and what was only tried. If a run failed, say so and give the
simulator's message; do not present results that were not computed.

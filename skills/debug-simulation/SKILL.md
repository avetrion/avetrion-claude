---
name: debug-simulation
description: How to find out why an Avetrion simulation fails to run or gives a wrong, unstable or empty result, using the MCP tools - reading errors and logs, checking the diagram, isolating the faulty part, and fixing numerical problems. Use when a run reports an error, signals are missing, values blow up or are NaN, or the result does not match expectation.
---

# Debugging a simulation

Work from evidence: the error message, the log, the check of the diagram, and the
signals. Change one thing at a time and re-run.

## The run failed

1. Read `error` and `problemsInLogs` in the answer of `run_simulation`.
2. `get_run_logs { run, level: "problems" }` for every error and warning; `search`
   narrows to a block's name. Python and Modelica blocks print there too
   (`level: "stdout"` / `"stderr"`).
3. `validate_simulation { simulationId }` for structural problems, `list_simulation_variables`
   to spot undefined or mis-scaled variable expressions, and `analyze_simulation_topology`
   to detect disconnected components or direct-feedthrough feedback cycles
   (`algebraic_loop_risk`).
4. `get_run_inputs { run }` shows exactly what was run, if the simulation was edited
   since (and `diff_simulations` compares the live diagram against a saved snapshot).

| Message mentions | Cause | Fix |
|---|---|---|
| algebraic loop | a feedback path with no block that has memory | put dynamics in the loop: `integrator`, `transfer_fn` with more poles than zeros, `unit_delay`, `transport_delay` |
| input not connected / missing input | an input port has no wire | `connect_blocks`; `get_simulation` lists what drives each input |
| unknown block / parameter | a type or key that does not exist | `search_blocks`, `get_block` |
| parse / invalid value in a text parameter | malformed polynomial, matrix or expression | `get_block` shows the expected form (`"1 2 1"`, `"[1 0; 0 1]"`) |
| dimension / size mismatch | vector signals of different widths meet | check the widths the ports carry with `get_block`; add `mux`/`demux` |
| step size too small / failed to converge / tolerance | stiff or discontinuous model, or a singularity | implicit variable-step solver (`dassl`, `cvode`, `radau`); look for division by zero |
| limit / quota / 429 | the account's allowance | wait; do not retry in a loop |
| timeout / too many steps | the run is too long for its step | larger step, shorter `stopTime`, or a variable-step solver |

## The run succeeded but something is wrong

**A signal is missing.** Check the recording sinks. Add a `scope`, label it, wire it.

**Values are huge, NaN, or `nonFiniteSamples` is reported.**
- Find when it starts: `find_crossings` at a large level, or `get_signal_samples` over
  the early part.
- Halve the step (`run_simulation` with `settings: { "step": … }`). If the blow-up moves
  or disappears, it is numerical: the step is too large for the fastest dynamics, or the
  model is stiff. Use a smaller step or an implicit variable-step solver.
- If it persists at any step, the model itself is unstable: positive feedback where
  negative was meant (check the `signs` of the `sum`), a gain too high, an integrator
  with no feedback, a wrong sign in a coefficient.

**The output is flat or zero.**
- Is the source doing anything within the run? A `step` at time 1 with `stopTime` 0.5
  never steps.
- Follow the signal: put temporary Scopes along the chain (source, after each block),
  run, and find the first place where the signal is not what it should be. Remove them
  afterwards.
- A saturation or a limit may be clamping; a gain may be zero; a wire may go to the
  wrong port (`get_simulation` shows `from` for every input).

**The result is plausible but not what was expected.**
- `get_block_parameters` on the blocks involved: are the values and units what was
  intended (rad/s against Hz, degrees against radians, seconds against milliseconds)?
- Port order: is the feedback on the minus input? Is the numerator on the right port of
  a divide? `get_block` gives the order.
- Initial conditions of integrators and delays.
- Check the solver: compare with a run at half the step (`compare_runs`).

**It oscillates or drifts when it should not.**
- `windowed_signal_statistics` classifies whether the oscillation is dying out
  (`damped_transient`), locked in a limit cycle (`sustained_oscillation`), growing
  toward instability (`growing_oscillation`), or monotonically `drifting`.
- `analyze_signal_calculus` checks where `dv/dt` spikes (e.g. chatter across a
  discontinuity or missing rate limit).
- `analyze_spectrum` finds the oscillation frequency. At or near half the sample rate:
  numerical (step too large, or a discrete block's sample time). At a lower,
  step-independent frequency: a property of the model (a lightly damped mode, a loop
  near instability).

## Isolate

When the whole does not work, test parts. `run_unsaved_simulation` runs a few blocks
without saving: drive the suspect block with a known input (`step`, `sine`) and look at
its output alone. A block that behaves alone but not in the loop points at the loop:
wiring, signs, or the interaction.

A known-good reference helps: the built-in examples (`list_simulations` with
`scope: "examples"`) contain working uses of nearly every block.

## Do not

- Do not retry a failing run unchanged.
- Do not paper over a failure by removing the block that reports it, unless the block
  is the mistake.
- Do not report numbers from a run whose signals contain non-finite samples or whose
  response has not settled without saying so.

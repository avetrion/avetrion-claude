---
name: debug-simulation
description: How to find out why an Avetrion simulation fails to run or gives a wrong, unstable or empty result, using the MCP tools - telling the kinds of failure apart, reading errors and logs, checking the diagram and its loops, isolating the faulty part, fixing numerical problems, and comparing against a version that worked. Use when a run reports an error, signals are missing, values blow up or are NaN, the result does not match expectation, or a tool call is refused.
---

# Debugging a simulation

## 1. Which kind of failure is it?

| What you got | It means | Go to |
|---|---|---|
| A tool error saying a block, parameter, port, signal or argument does not exist | the call was wrong; nothing was changed or run | section 2 |
| *The simulation was not run: its diagram has N error(s)* | the diagram fails the check; no run was spent | section 3 |
| An answer with `status: "error"` | the simulator started and failed | section 4 |
| A tool error naming an HTTP status | the simulator refused the request | section 8 |
| `status: "ok"` but no signals, or wrong values | the model is not what was intended | sections 5 to 7 |

If several calls fail in a row for no clear reason, call `get_server_status`: it says
whether the simulator is reachable, how the session is signed in, and what a guest
session may do.

## 2. A refused call

The message names what is wrong and usually what is right. Nothing was changed.

- *There is no block of type …. Did you mean: …?* Take the suggestion or
  `search_blocks`.
- *block type … has no parameter …. Its parameters: …* Use a listed key;
  `get_block` describes each.
- *… has N input port(s) (numbered from 0); there is no input M.* Ports count from 0
  and their number may follow a parameter (`portRule` of `get_block`).
- *input … is already driven by …* An input takes one wire: connect with
  `replace: true`.
- *Run … has no signal …. Its signals, as label (nodeId): …* Use a listed name.
- *… matches N signals* or *N blocks are labelled …*: name it by node id or block id.
- *Unknown argument …* or *Unknown member …*: the tool lists its arguments. Arguments
  are never ignored.
- *… is a built-in example and cannot be changed.* `duplicate_simulation`, then edit
  the copy; or keep the example and override `parameters` and `settings` per run.

## 3. The diagram fails the check

`validate_simulation` lists every error and warning (a refused run shows only the first
three errors):

- **Errors**: unknown block types; a parameter value of the wrong form; wires to ports
  that do not exist; an input driven by several wires; a parameter expression that
  cannot be evaluated (*unknown variable "…"*: define it with
  `set_simulation_variables`, or correct the expression).
- **Warnings** worth acting on: an unconnected input (it reads 0, or the block's
  default), a block whose outputs go nowhere, a sink with nothing connected, and
  *Nothing records a signal*.

`get_simulation` shows per block the parameters that differ from the defaults and what
drives each input (`inputsFrom`, as `"blockId:outputPort"`, or `null` for an open
input): read it against what the model should be.

**What the web application stores on a block passes the check**: a block mirrored on
the canvas, the values of a Modelica or FMU block's panel (`parameters`, `initials`,
`probes`, and the port lists), a Subsystem's inline diagram. A value under any other
key gives the warning *… carries a value `…`, which is not a parameter of block type
`…`: the simulator does not read it*. The simulation runs; the value has no effect, so
look for the key that was meant (`get_block`). Setting an unknown key through the tools
is still refused, with the keys the block has.

The check does not look inside a subsystem, and for blocks whose ports follow their
parameters in ways it cannot compute it reports neither bad ports nor open inputs.

## 4. The run fails

The answer has `error` (the simulator's message), `problemsInLogs` (the first errors
and warnings of the log) and `next`. `get_run_logs` with `level: "problems"` lists the
rest; `tail: true` shows the last entries, which are the ones just before the failure;
`search` filters by text. A log has 60 entries per call by default (`limit` up to 500)
and `matching` says how many there are.

Common messages:

- **Algebraic loop: … feed each other with no delay.** The blocks named form a
  feedback path in which every block passes its input straight to its output.
  `analyze_simulation_topology` shows each loop with its `classification`. Put a block
  with memory in the loop where the physics has one: an `integrator`, a `transfer_fn`
  with more poles than zeros, a `transport_delay`, or a `unit_delay` in a sampled loop.
- **The simulation produced a non-finite value at t = …** The model is unstable or the
  step is too large. See section 6. The time in the message says where to look: run
  again with `stopTime` just before it and inspect the signals.
- **A parameter is not acceptable** (*the denominator cannot be zero*, a negative
  mass, a matrix of the wrong size). The message names the block by its label.
  `get_block` gives the valid range and the format of text parameters.
- **Simulation timed out after … s.** The run took longer than the server allows.
  Shorten `stopTime`, enlarge the step, or choose a solver suited to the model.
- **That is N steps; the limit is 5000000.** Use a larger step or a shorter stop time.
- **A scripted or co-simulated block failed** (Python, Rust, Modelica, an FMU): the
  log holds the block's own output at `level: "stdout"` and `"stderr"`.

A failed run is recorded and counted. `get_run_inputs` on its handle shows exactly
what was run, overrides included.

## 5. It runs, but a signal is missing or flat

- **No signals at all**: nothing is wired to a recording block. Add a `scope` per
  signal and label it.
- **One signal missing**: its Scope is not connected, or carries another label than
  expected. The run summary lists the recorded signals with their node ids.
- **A signal is constantly 0** (`min` = `max` = 0): something upstream is unconnected
  (an open input reads 0), a gain is 0, a switch selects the other input, or the source
  has not started yet (a `step` whose `time` is after `stopTime`).
  `analyze_simulation_topology` with `fromBlock` and `toBlock` shows whether a path
  exists between the source and the Scope, and `connectedComponentCount` above 1 says
  part of the diagram is an island.
- **A signal is constant but not 0**: a saturation is holding it at its limit, an
  integrator is at its bound, or the source is constant.

Work **backwards from the Scope**: put a Scope on the signal one block upstream
(`edit_simulation`, or on a copy), run, and repeat until the signal is as expected.
The fault is in the block between the last good and the first bad signal.

## 6. Values blow up, are NaN, or look ragged

First decide: is the **model** unstable, or is the **numerical method** failing?

1. Run with the step divided by 10 (`settings.step` on `run_simulation`, nothing saved)
   or with a variable-step solver (`dopri5`; `dassl` or `cvode` for a stiff model).
2. `compare_runs` between the two runs.
   - The result changes much, or the blow-up disappears: **numerical**. Keep the smaller
     step or the stiff solver. A fixed step must be well below the fastest time
     constant in the model; one very fast dynamic next to slow ones (a stiff model)
     needs an implicit solver rather than an ever smaller step.
   - The result stays the same: the **model** does this. Go on.
3. Model causes, in order of likelihood:
   - **Positive feedback**: the fed-back signal enters a `+` input of the `sum`
     (`signs`), or a gain in the loop has the wrong sign.
   - **Loop gain too high** for the delay and lag in the loop. Reduce the controller
     gain and watch the trend with `sweep_parameter`.
   - **An unstable block**: poles in the right half-plane (a negative coefficient in a
     denominator), an integrator integrating a constant offset without feedback.
   - **Division by a signal that passes through zero**, a logarithm or root of a
     negative value: the run summary's `nonFiniteSamples` and the log say where.
   - **Units**: degrees fed to a block that expects radians, Hz against rad/s, a mass
     in grams.

`windowed_signal_statistics` names the trend of a signal (`growing_oscillation`,
`drifting`, `damped_transient`), and `find_peaks` gives the period of an oscillation
and its `decayRatio` (above 1: growing). `analyze_spectrum` gives its frequency: one
that moves when the step changes is numerical; one that stays is the model's.

## 7. It runs, but the answer is wrong

- **Check the inputs**: `get_run_inputs` shows the settings and the parameters the run
  really used. An override that was meant to be saved, or a saved value that was meant
  to be tried, is a common cause.
- **Check one block at a time** against a hand calculation: the DC gain of a transfer
  function (`num` at s = 0 over `den` at s = 0), the final value of a loop, the period
  of an oscillator. `analyze_step_response` and `signal_statistics` give the numbers to
  compare.
- **Check the conventions of the blocks involved** with `get_block` and
  `detail: "full"`: coefficient order (highest power first), which input is which
  (port order), units of each parameter, sample time `ts` of discrete blocks, the
  meaning of a sign.
- **Initial conditions**: an `integrator` starts at `initial`, a `state_space` at `x0`,
  a delay holds its `initial` value until the first delayed sample arrives.
- **Sampled against continuous**: a discrete block updates every `ts`; a loop that is
  stable in continuous time can oscillate when its controller is sampled too slowly.
- **Compare with a version that worked**: `diff_simulations` against a snapshot or a
  copy, `compare_runs` against an earlier run (it lists the parameters and settings
  that differ). An example of the same kind (`list_simulations` with
  `scope: "examples"`) shows a working arrangement of the same blocks.

## 8. The simulator refuses the request

A tool error of the form *The simulator refused the request (HTTP …): …*.

| Status | Meaning | Do |
|---|---|---|
| 401 | no valid session | tell the user that the plugin must be signed in again; never ask for sign-in details in the chat |
| 403 | not allowed for this session: a guest saving, editing or running a diagram of its own; a simulation that may only be viewed | use an account, or `duplicate_simulation` |
| 404 | the simulation, run or study does not exist for this account (any more): deleted, never shared, or a run trimmed from the history. The text says *That simulation no longer exists* even when a run or a study is what is missing | list again (`list_simulations`, `list_runs`, `list_design_explorations`) |
| 409 | *This simulation was saved by someone else after you opened it*: the user changed it in the web application meanwhile; or a study is already running | read it again and repeat the change |
| 429 | an allowance is used up, or too much is running at once | tell the user; do not retry in a loop |
| 503 | the server is busy | wait, then try once more |

*Could not reach the simulator at …* means the server address is wrong or the server
is down: `get_server_status`, then tell the user.

## 9. Reporting a fault

Say what failed (the message, quoted), where (the block by label and id, the time),
what the cause is and how it was established (which run or comparison shows it), and
what was changed. If the cause is not established, say what was ruled out. Do not
present a workaround (a smaller step that hides an instability, a saturation that
hides a wrong sign) as a fix without saying that it is one.

---
name: calibration-and-validation
description: How to calibrate Avetrion simulation parameters to measured CSV telemetry and quantitatively validate model fidelity against test data using holdout gates, identifiability screening, cross-correlation delay estimation, signal calculus, and residual analysis. Use when fitting physical parameters to experimental data, performing system identification, diagnosing model-to-test lag or drift, or validating digital twins.
---

# Model calibration, system identification, and validation

Runs count against the account's allowance. When only a preview or a plan was asked for,
stop there. Save changes, apply a design or approve one only when the user asks.

Calibrating a physics or control model against measured telemetry requires structural
alignment, parameter identifiability checks, holdout validation against overfitting, and
multi-metric residual inspection.

## 1. Prepare the model and check identifiability

1. **Inspect topology and signals**: call `get_simulation`, `analyze_simulation_topology`,
   and `list_variable_parameters` to verify that every measured channel has a matching
   `scope` block and that solver `stopTime` covers the measurement time span.
2. **Align units and scales**: if telemetry is recorded in engineering units that differ
   from internal model signals (e.g. RPM vs. `rad/s`, `°C` vs. `K`, `mm` vs. `m`), use
   `unitScale` and `unitOffset` in the calibration mapping (`scaled = unitScale * csv + unitOffset`),
   and set `residualScale` to the channel's characteristic amplitude or sensor noise floor
   so multi-channel residuals are weighted fairly.
3. **Screen for identifiability before fitting**: fitting 8+ collinear parameters at once
   (for example numerator and denominator gains that cancel, or friction terms never
   excited by the input) leads to ill-conditioned fits. When `k >= 5`, run a quick
   `morrisScreening` study or inspect `design_exploration_interactions` first, and lock
   insensitive parameters at nominal engineering values.

## 2. Run bounded least-squares calibration with holdout sessions

Launch `start_design_exploration` with `method: "calibration"`:

- `simulationId`, `numRuns` 40 and `verifyFinalist` true.
- `parameters`, one entry for each value to fit:
  - `block` "Plant", `param` "inertia", `min` 0.01, `max` 0.20;
  - `block` "Plant", `param` "damping", `min` 0.001, `max` 0.50, `logScale` true.
- `calibration`, an object with:
  - `csvData`: the measured data as CSV text, a header line and then one line per sample,
    here with the columns `time`, `session` and `omega_meas`;
  - `timeColumn` "time" and `sessionColumn` "session";
  - `holdoutSessions`, a list of session names, here "chirp2" alone;
  - `holdoutTargetRmse` 0.25 and `minOverlapFraction` 0.8;
  - `mappings`, one entry per measured channel: `csvColumn` "omega_meas", `modelSignal`
    "Motor speed", `residualScale` 10.0.

What to watch:

- **Holdout validation (`holdoutSessions` + `holdoutTargetRmse`)**: always reserve an
  independent operating regime or maneuver (e.g. a different step amplitude or frequency
  sweep) as a holdout session when multi-session data is available. A fit with low
  training RMSE but high holdout RMSE indicates overfitting or missing physics.
- Wait with `wait_for_design_exploration` and inspect `calibration` in
  `get_design_exploration` for training RMSE, holdout RMSE, gate pass/fail, and parameter
  identifiability warnings (parameters pinned against their `min`/`max` bounds often mean
  the search range was too narrow or a structural offset is missing).

## 3. Time-domain, lag, calculus, and spectral validation

After running the calibrated candidate (`run_simulation` with `parameters` overrides, or
after `create_simulation_snapshot` + `apply_design_exploration_candidate`), diagnose any
remaining model-to-reference mismatch systematically:

1. **Waveform error & error integrals**:
   - When the reference/measured trace is driven into the diagram via a CSV source block
     and recorded on a Scope alongside the model output, call `compare_signals` to compute
     RMSE, `rmsDifferenceOfRange`, `maxAbsDifference`, `tMaxAbsDifference`, correlation,
     and `iae` / `ise` / `itae`.
   - To compare pre-calibration vs. post-calibration runs directly, call `compare_runs`
     (and `annotate_run` to pin both baseline and calibrated milestone runs).
2. **Unmodeled transport delay or sensor lag (`cross_correlate_signals`)**:
   - Call `cross_correlate_signals` between the excitation/measured trace (`signalA`) and
     the simulated response (`signalB`).
   - If `dominantLagS` is nonzero and `alignedLinearFit.rSquared` jumps higher than
     `zeroLagCorrelation^2`, the model has an unmodeled dead time (`transport_delay`) or
     sensor filter lag, or `alignedLinearFit.gain` / `offset` reveals a static gain/bias
     error!
3. **Slew-rate and conservation checks (`analyze_signal_calculus`)**:
   - Call `analyze_signal_calculus` to compare peak positive/negative slew rates (`dv/dt`)
     and cumulative integrals (`netIntegral`, `absIntegral`) — immediately exposing missing
     rate limiters, actuator saturation, or energy/mass conservation leaks.
4. **Transient vs. steady-state drift (`windowed_signal_statistics`)**:
   - Call `windowed_signal_statistics` to check whether residuals settle (`"settled"`),
     ring in an unmodeled limit cycle (`"sustained_oscillation"`), or slowly diverge
     (`"drifting"`, e.g. thermal drift or integrator bias).
5. **Resonance mismatch (`analyze_spectrum`)**:
   - Call `analyze_spectrum` on the residual or output signal to identify unmodeled
     structural modes or harmonic distortion frequencies.

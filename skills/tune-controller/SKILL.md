---
name: tune-controller
description: Iteratively tune PID, LQR, MPC, or state-feedback controllers in Avetrion, compare runs quantitatively, and verify robustness with Monte Carlo sweeps.
---

Use this workflow when the user wants to tune controller gains, meet step-response specifications, compare control architectures, or check robustness to parameter uncertainty.

## Workflow

1. **Establish a baseline**: Run the current simulation with `run_simulation` and record baseline metrics via `analyze_step_response` and `signal_statistics`.
2. **State explicit engineering targets**: Confirm target rise time, maximum overshoot, settling time, steady-state error, and actuator saturation limits.
3. **Iterate systematically**:
   - Adjust controller parameters with `set_block_parameters`.
   - Re-run with `run_simulation` and compare against the baseline using `compare_runs` (checking `deltaFinal`, `maxAbsDiff`, `rmsDiff`) and `analyze_step_response`.
   - Check actuator effort and saturation so improvements do not rely on unrealistic control authority.
4. **Verify requirements & robustness**:
   - Use `check_requirements` to confirm all pass/fail thresholds are met.
   - When robustness is requested, launch a parameter sweep with `start_monte_carlo`, wait with `wait_for_monte_carlo`, and report `monte_carlo_statistics`, `monte_carlo_sensitivity`, and `monte_carlo_yield`.
5. **Summarize quantitatively**: Present a concise before/after table of parameter values and measured performance metrics.

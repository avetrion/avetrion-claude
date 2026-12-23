# Avetrion Engineering Simulator — Claude Plugin

Connect Claude directly to [Avetrion](https://avetrion.com), a cloud-based multi-domain engineering simulation platform supporting block diagrams, 16 ODE/DAE solvers, Modelica, FMI 2.0/3.0 co-simulation, robotics, vehicle dynamics, flight dynamics, and Monte Carlo analysis.

## What This Plugin Does

This plugin connects Claude to Avetrion's hosted simulator and bundles eight engineering workflow skills:

* **`simulator-overview`**: Orientation for working with Avetrion via MCP — what the simulator models, how tools are organized by area, and the recommended order of work.
* **`build-simulation`**: Finding blocks, creating or restructuring block-diagram models, wiring ports correctly, attaching Scopes to record signals, and validating the diagram.
* **`run-and-tune`**: Executing simulations, choosing solver settings, testing parameter overrides without saving, sweeping parameters over a range, and saving chosen values.
* **`analyze-results`**: Characterizing a simulation run with signal statistics, step-response metrics, frequency content, level crossings, peaks, requirement checks, and Bode plots.
* **`compare-runs`**: Comparing two or more runs signal by signal, validating a signal against a reference, and inspecting what differed in parameters or solver settings.
* **`control-design`**: Designing and tuning feedback controllers (PID and similar), measuring plant dynamics, sweeping against overshoot/settling/steady-state specifications, and verifying robustness.
* **`monte-carlo`**: Planning, launching, and analyzing Monte Carlo batches — selecting uncertain inputs and distributions, and reading spread, sensitivity, requirement yield, worst cases, and convergence.
* **`debug-simulation`**: Diagnosing failed, unstable, NaN, empty, or unexpected runs by inspecting errors and logs, checking diagram structure, isolating faulty parts, and resolving numerical issues.

Every simulation created or updated through Claude is saved in your Avetrion workspace and can be inspected, edited, and replayed in 3D in your browser.

## Example Prompts

* *"Build a mass-spring-damper system with PID position control, run a step response, and report rise time, overshoot, and 2% settling time."*
* *"Tune the PID gains to keep overshoot under 5% and settling time under 1.5 s, then compare the baseline and tuned runs."*
* *"Run a 20-trial Monte Carlo sweep with ±15% mass and damping variation and report requirement yield."*

## Data Privacy & Transmission

* **Data transmitted:** When you use the Avetrion tools, your model diagrams, simulation settings, parameter edits, and analysis requests are sent over an encrypted connection to Avetrion's server at `https://avetrion.com/api/mcp`.
* **Execution isolation:** Simulations run in isolated, single-use sandboxes that cannot reach the internet.
* **Account control:** Your diagrams and run artifacts remain scoped to your Avetrion account. See the [privacy policy](https://avetrion.com/privacy).
* **No local telemetry:** This plugin contains only configuration and skill text, and collects no local telemetry.

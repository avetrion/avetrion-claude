# Avetrion Engineering Simulator

[Avetrion](https://avetrion.com) is a cloud-based simulator for multi-domain engineering. It covers block diagrams, 16 ODE/DAE solvers, Modelica, FMI 2.0/3.0 co-simulation, robotics, vehicle dynamics, flight dynamics, and Monte Carlo analysis. With this plugin, Claude can build, simulate, and analyze models in your Avetrion workspace.

## What It Does

The plugin links Claude to Avetrion's hosted simulator and includes fifteen engineering skills:

* **Simulator overview**: What the simulator models, how its tools are organized, and the recommended order of work.
* **Block library**: Which blocks exist in each category, the conventions every block follows, which sinks record what, and how physical-domain blocks connect.
* **Build simulation**: Finding blocks, creating or restructuring block diagrams, wiring ports correctly, recording signals with Scopes, and validating the diagram.
* **Run and tune**: Simulating a model, choosing a solver, trying parameter values without saving them, sweeping a parameter over a range, and saving chosen values.
* **Analyze results**: Signal statistics, step-response metrics, frequency content, level crossings, peaks, requirement checks, and Bode plots.
* **Compare runs**: Comparing two or more results signal by signal, checking a signal against a reference, and finding what differed in the inputs.
* **Control design**: Designing and tuning feedback controllers (PID and similar), measuring plant dynamics, meeting overshoot, settling-time, and steady-state specifications, and verifying robustness.
* **Monte Carlo**: Choosing uncertain inputs and distributions, and reading spread, sensitivity, requirement yield, worst cases, and convergence.
* **Simulation architecture**: Structuring larger models with shared variables, saved requirements, snapshots, and checks of the feedback loops.
* **Design exploration**: Choosing, running, and verifying a study that optimizes or screens several parameters at once.
* **DoE and surrogates**: Designed experiments, interactions between parameters, and fitted models that predict designs without running them.
* **Pareto and robust design**: Balancing competing goals under hard limits, and finding designs that hold up when the plant varies.
* **Calibration and validation**: Fitting model parameters to measured data and checking the fit on data held back.
* **Files and co-simulation**: Data-file sources, Modelica models, FMUs, PX4 and ROS 2 software in the loop, MCAP recordings, finite-element meshes, and generated Rust code.
* **Debug simulation**: Diagnosing failed, unstable, empty, or unexpected results by checking errors, logs, and diagram structure.

Every simulation that Claude creates or updates is saved in your Avetrion workspace. You can inspect, edit, and replay it in 3D in your browser.

## Example Prompts

* "Build a mass-spring-damper system with PID position control, simulate a step response, and report rise time, overshoot, and 2% settling time."
* "Tune the PID gains to keep overshoot under 5% and settling time under 1.5 s, then compare the baseline and tuned results."
* "Do a 20-trial Monte Carlo study with 15% mass and damping variation and report requirement yield."
* "Optimize the PID gains for the shortest settling time with overshoot under 5% and control effort under 10 V, then verify the best design."

## Data and Privacy

* **What is sent:** When Claude uses the Avetrion tools, your model diagrams, solver choices, parameter edits, analysis requests, and any measured data you ask Claude to fit a model to go to Avetrion's servers over an encrypted connection.
* **Isolation:** Each simulation takes place in an isolated, single-use sandbox that cannot reach the internet.
* **Allowance:** Runs count against your account's allowance and appear in its run history, even when they leave the saved diagram unchanged.
* **Your account:** Your diagrams and results stay in your Avetrion account, unless you share them. See the [privacy policy](https://avetrion.com/privacy).
* **On your computer:** The plugin contains only text and one image. It collects no local telemetry.

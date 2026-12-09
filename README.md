# Avetrion Engineering Simulator — Claude Plugin

Connect Claude directly to [Avetrion](https://avetrion.com), a cloud-based multi-domain engineering simulation platform supporting block diagrams, 16 ODE/DAE solvers, Modelica, FMI 2.0/3.0 co-simulation, robotics, vehicle dynamics, flight dynamics, and Monte Carlo analysis.

## What This Plugin Does

This plugin connects Claude to Avetrion's hosted Streamable HTTP MCP server (`https://avetrion.com/api/mcp`) and bundles eight engineering workflow skills under `skills/`:

* **`simulator-overview`**: Orientation for working with Avetrion via MCP — what the simulator models, how tools are organized by area, and the recommended order of work.
* **`build-simulation`**: Finding blocks, creating or restructuring block-diagram models, wiring ports correctly, attaching Scopes to record signals, and validating the diagram.
* **`run-and-tune`**: Executing simulations, choosing solver settings, testing parameter overrides without saving, sweeping parameters over a range, and saving chosen values.
* **`analyze-results`**: Characterizing a simulation run with signal statistics, step-response metrics, frequency content, level crossings, peaks, requirement checks, Bode plots, and data export.
* **`compare-runs`**: Comparing two or more runs signal by signal, validating a signal against a reference, and inspecting what differed in parameters or solver settings.
* **`control-design`**: Designing and tuning feedback controllers (PID and similar), measuring plant dynamics, sweeping against overshoot/settling/steady-state specifications, and verifying robustness.
* **`monte-carlo`**: Planning, launching, and analyzing Monte Carlo batches — selecting uncertain inputs and distributions, and reading spread, sensitivity, requirement yield, worst cases, and convergence.
* **`debug-simulation`**: Diagnosing failed, unstable, NaN, empty, or unexpected runs by inspecting errors and logs, checking diagram structure, isolating faulty parts, and resolving numerical issues.

Every simulation created or updated through Claude is saved in your Avetrion workspace and can be inspected, edited, and replayed in 3D in your browser.

## Prerequisites & Setup

1. Create a free or paid account at [https://avetrion.com](https://avetrion.com).
2. Open **Profile settings** in the top-right corner of the workspace and create a personal **Access Token** for MCP.
3. Install the plugin in Claude. When prompted for **Avetrion Access Token**, paste your token — Claude stores it securely in your system keychain via the plugin's `userConfig` setting.

To install in Claude Code (v2.1.275 or later), run this in a session. It adds the `avetrion/avetrion-claude` marketplace and opens the plugin's install details in one step:

```text
/plugin install avetrion --marketplace avetrion/avetrion-claude
```

To test locally with Claude Code:

```bash
claude --plugin-dir ./plugins/avetrion-claude
```

To validate the plugin manifest before submitting to the Official Anthropic Plugin Directory (`https://claude.ai/directory/manage`):

```bash
claude plugin validate ./plugins/avetrion-claude
```

## Example Prompts

* *"Build a mass-spring-damper system with PID position control, run a step response, and report rise time, overshoot, and 2% settling time."*
* *"Tune the PID gains to keep overshoot under 5% and settling time under 1.5 s, then compare the baseline and tuned runs."*
* *"Run a 20-trial Monte Carlo sweep with ±15% mass and damping variation and report requirement yield."*

## Data Privacy & Transmission

* **Data transmitted:** When you invoke Avetrion MCP tools, the plugin sends your model diagrams, simulation settings, parameter edits, and analysis requests over HTTPS to `https://avetrion.com/api/mcp`, authenticated with your personal Avetrion Access Token (`userConfig.api_token`).
* **Execution isolation:** Simulations execute inside disposable, non-root sandboxed containers with no outbound internet access.
* **Account control:** Your diagrams and run artifacts remain scoped to your Avetrion account. You can revoke or rotate your access token at any time from your Avetrion Profile settings, and review full privacy details at [https://avetrion.com/privacy](https://avetrion.com/privacy).
* **No local telemetry:** This plugin contains no executable code and collects no local telemetry.

## Submitting to the Official Anthropic Plugin Directory

1. Publish the contents of `plugins/avetrion-claude/` in a public GitHub repository (or point the portal to this path in your public repository).
2. Run `claude plugin validate ./plugins/avetrion-claude` to verify manifest and schema compliance.
3. Submit the repository and remote MCP connector (`https://avetrion.com/api/mcp`) through the Anthropic Developer Portal at [https://claude.ai/directory/manage](https://claude.ai/directory/manage).

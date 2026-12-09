# Avetrion Engineering Simulator — Claude Plugin

Connect Claude directly to [Avetrion](https://avetrion.com), a cloud-based multi-domain engineering simulation platform supporting block diagrams, 16 ODE/DAE solvers, Modelica, FMI 2.0/3.0 co-simulation, robotics, vehicle dynamics, flight dynamics, and Monte Carlo analysis.

## What This Plugin Does

This plugin connects Claude to Avetrion's hosted Streamable HTTP MCP server (`https://avetrion.com/api/mcp`) and includes engineering workflow skills for:

* **Building and running simulations (`simulate`)**: Discover blocks and port schemas, assemble and auto-layout block diagrams, validate models, execute simulations in isolated cloud runners, and compute quantitative signal and step-response metrics.
* **Controller tuning and robustness (`tune-controller`)**: Iteratively tune PID, LQR, MPC, and state-feedback controllers, compare runs quantitatively, verify pass/fail requirements, and run Monte Carlo sensitivity and yield studies.

Every simulation created or updated through Claude is saved in your Avetrion workspace and can be inspected, edited, and replayed in 3D in your browser.

## Prerequisites & Setup

1. Create a free or paid account at [https://avetrion.com](https://avetrion.com).
2. Open **Profile settings** in the top-right corner of the workspace and create a personal **Access Token** for MCP.
3. Export your token in your shell environment before starting Claude:

```bash
export AVETRION_TOKEN="your_personal_access_token"
```

4. Test locally with Claude Code:

```bash
claude --plugin-dir ./plugins/avetrion-claude
```

Or validate the plugin manifest before submitting to the Official Anthropic Plugin Directory (`https://claude.ai/directory/manage`):

```bash
claude plugin validate ./plugins/avetrion-claude
```

## Example Prompts

* *"Build a mass-spring-damper system with PID position control, run a step response, and report rise time, overshoot, and 2% settling time."*
* *"Tune the PID gains to keep overshoot under 5% and settling time under 1.5 s, then compare the baseline and tuned runs."*
* *"Run a 20-trial Monte Carlo sweep with ±15% mass and damping variation and report requirement yield."*

## Data Privacy & Transmission

* **Data transmitted:** When you invoke Avetrion MCP tools, the plugin sends your model diagrams, simulation settings, parameter edits, and analysis requests over HTTPS to `https://avetrion.com/api/mcp`, authenticated with your personal `AVETRION_TOKEN` Bearer token.
* **Execution isolation:** Simulations execute inside disposable, non-root sandboxed containers with no outbound internet access.
* **Account control:** Your diagrams and run artifacts remain scoped to your Avetrion account. You can revoke or rotate your `AVETRION_TOKEN` at any time from your Avetrion Profile settings, and review full privacy details at [https://avetrion.com/privacy](https://avetrion.com/privacy).
* **No local telemetry:** This plugin contains no executable code and collects no local telemetry.

## Submitting to the Official Anthropic Plugin Directory

1. Publish the contents of `plugins/avetrion-claude/` in a public GitHub repository (or point the portal to this path in your public repository).
2. Run `claude plugin validate ./plugins/avetrion-claude` to verify manifest and schema compliance.
3. Submit the repository and remote MCP connector (`https://avetrion.com/api/mcp`) through the Anthropic Developer Portal at [https://claude.ai/directory/manage](https://claude.ai/directory/manage).

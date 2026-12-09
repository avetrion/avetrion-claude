---
name: simulate
description: Build, validate, run, and analyze physical and control-system simulations in Avetrion via MCP.
---

Use this workflow when the user asks to model, simulate, or analyze a dynamic physical, control, robotics, vehicle, aerospace, electrical, or process system in Avetrion.

## Workflow

1. **Orient first**: On the first call in a session, call `get_guide` (`topic: "overview"`) or `get_server_status` to confirm connectivity and available capabilities.
2. **Inspect blocks before wiring**: Use `list_block_categories`, `search_blocks`, and `get_block` to verify exact block type names, port indices/names, and parameter schemas before adding blocks. Never guess port numbers or parameter keys.
3. **Construct the diagram**:
   - Start with `create_simulation` (or open an existing diagram with `edit_simulation`).
   - Add blocks (`add_block`), set parameters (`set_block_parameters`), wire signals (`connect_blocks`), and attach `scope` (or analysis) sinks to all key outputs.
   - Run `auto_layout` so the diagram is clean and readable in the user's browser workspace.
4. **Validate before executing**: Always call `validate_simulation` to catch algebraic loops, invalid parameters, or port mismatches before running.
5. **Choose an appropriate solver**:
   - Smooth non-stiff ODEs: `dopri5` or `rk4`.
   - Stiff systems, electrical circuits, contact mechanics, or Modelica DAEs: `dassl`, `cvode`, or `radau`.
6. **Quantify results**: Call `run_simulation`, then use `signal_statistics`, `analyze_step_response`, `analyze_spectrum`, or `check_requirements` to report exact numerical metrics (rise time, overshoot, settling time, steady-state error, RMS, min/max) rather than guessing from raw arrays.
7. **Link back to the workspace**: Remind the user that the saved diagram and run results are immediately viewable in their Avetrion browser workspace at `https://avetrion.com`.

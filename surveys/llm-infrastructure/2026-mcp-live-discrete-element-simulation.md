**English** | [日本語](2026-mcp-live-discrete-element-simulation.ja.md)

# MCP tools for inspecting and steering live discrete element simulations

## Overview

- An arXiv preprint describing an MCP bridge between general-purpose AI agents and running discrete element method (DEM) simulations.
- The authors demonstrate shared PFC and YADE sessions, then report that 20 of 21 unassisted YADE sessions reached all three calibration targets.
- The benchmark fits three scalar features of one laboratory test. It leaves the full curves and any advantage over manual calibration unmeasured.

## Six practical takeaways

- The MCP bridge lets the agent consult engine documentation, start long jobs, read the live simulation, and interrupt a job while keeping the engine session available.
- PFC and YADE demonstrations put the human operator and the agent on the same engine process. The agent could observe changes made at the console.
- The calibration fits the simulated response of dense Toyoura sand to laboratory measurements from a drained triaxial test.
- In YADE, seven language models ran three sessions each without operator intervention. Twenty of 21 sessions met the stiffness, strength, and dilatancy tolerances in the same iteration.
- Nineteen of 21 final parameter sets lay in one region. With four adjustable parameters and three tolerance-based targets, several different settings could pass.
- A small local trial could validate observation and interruption first, then score fit and effort against a human baseline.

## Source and verification scope

- Yusong Han, Ryosuke Uzuoka, and Kyohei Ueda. *Connecting AI Agents to Live Discrete Element Simulations via the Model Context Protocol*. arXiv:2611.33926v1, 2026-11-25.
- Primary sources checked on 2026-11-29. Reviewed the full-text design, evaluation and limitations, and the two linked code repositories. Archived run files and independent reproduction are unverified.
- [arXiv record](https://arxiv.org/abs/2611.33926) · [v1 full text](https://arxiv.org/html/2611.33926v1) · [itasca-mcp](https://github.com/yusong652/itasca-mcp) · [yade-mcp](https://github.com/yusong652/yade-mcp) · [Archive cited by the authors](https://doi.org/10.5281/zenodo.23054301)

## Interface and engine requirements

Two documentation tools support keyword search and hierarchical browsing. Long jobs run in the background while short reads occur at a consistent simulation step. The bridge relies on an embedded scripting runtime and a callback at each cycle for those reads and for structured interruption.

## Comparison and scoring

The PFC and YADE demonstrations included an operator at the engine. The 21-session comparison used OpenCode with YADE, fresh workspaces and processes, and budgets of 12 task submissions and eight hours per session. Each of three errors is divided by its tolerance. A single iteration passes if the largest normalized error is at most one. Curve shape, post-peak softening, and critical-state behavior were outside the scoring scope. The study did not compare calibration time or results with a human-only baseline.

## Related note

[TimeTravelContainer](2026-timetravelcontainer-live-forking.md) studies branching initialized tool state. This paper studies inspecting and steering a single shared simulation while it runs.

## Proposed local check

Use a small disposable YADE model to compare a scripted baseline and the same run monitored through MCP. Check that repeated reads return a consistent step and that interrupting a run preserves a usable engine state. For a later calibration comparison, record target fit, whole-curve error, time, and operator interventions separately. Status is proposed.

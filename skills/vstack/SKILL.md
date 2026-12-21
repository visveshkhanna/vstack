---
name: vstack
description: "Use when the user invokes vstack to investigate, plan, implement, review or deliver a software change. Choose a workflow from the requested outcome."
---

# vstack

Start with the outcome the person will notice. A question calls for an explanation. A request to change something calls for a working result and a check that demonstrates it. If the change is obvious and local, make it directly.

## Choose a workflow

Read only the relevant playbook. If a request spans phases, switch when the next phase begins. For a review, read the diff and its callers, then use [blast-radius](../blast-radius/SKILL.md) to check adjacent behavior. Lead with concrete findings, their impact and file locations.

- [Understand existing behavior](playbooks/investigation.md)
- [Fix a reproducible defect](playbooks/bug-fix.md)
- [Build or change a feature](playbooks/feature.md)
- [Restructure code while preserving behavior](playbooks/refactoring.md)
- [Test a design assumption](playbooks/prototype.md)
- [Investigate measured slowness](playbooks/perf-issue.md)
- [Improve a metric through repeated experiments](playbooks/hillclimb.md)
- [Diagnose a live symptom](playbooks/runtime-forensics.md)
- [Interpret a captured trace](playbooks/trace-forensics.md)
- [Compare a UI with its reference](playbooks/visual-parity.md)
- [Create or improve a skill](playbooks/authoring-a-skill.md)
- [Compare skill or prompt variants](playbooks/eval.md)
- [Plan a change across components](playbooks/multi-phase-plan.md)
- [Resume earlier work](playbooks/session-pickup.md)
- [Carry a longer task through completion](playbooks/autonomous-run.md)
- [Pause work and prepare a handoff](playbooks/pause-safely.md)
- [Prepare or open a pull request](playbooks/opening-a-pr.md)
- [Monitor checks and review feedback](playbooks/babysit.md)
- [Land a verified change](playbooks/shipping.md)
- [Manage independent pull requests](playbooks/autopilot-full.md)
- [Manage dependent pull requests](playbooks/autopilot-stack.md)
- [Audit and clean up worktrees](playbooks/worktree-cleanup.md)

## Principles

Use the repository's conventions and existing tools. For a new interface, sketch [the contract](../architect/SKILL.md) before changing callers. For a regression, trace [the cause](../principle-fix-root-causes/SKILL.md). Choose [evidence](../principle-prove-it-works/SKILL.md) that tests the claim at the boundary the user cares about. A passing type check alone cannot demonstrate that a saved preference survives a restart.

## Subagents

Work directly by default. Use parallel workers when requested and supported, with disjoint write scopes and a clear check for each. Share [worker instructions](worker.md) and the relevant files. Use the current model unless the user specifies another available one. Respect the host's tools, permissions and project instructions throughout. A playbook never grants permission to publish, merge, delete data or contact someone.

## Finish

Explain the outcome in plain language. Include the strongest evidence, any assumption that changed the result and remaining limitations. For an investigation, show the shortest useful path through the code. For a decision, give a recommendation and the tradeoff that could change it.

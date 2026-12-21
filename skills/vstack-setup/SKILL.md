---
name: vstack-setup
description: "Inspect a local vstack installation or choose workflow and model preferences for the current environment."
---

# Set up vstack

Check which host and project the user is working in. Find the loaded vstack folder and verify that its sibling skills and playbooks resolve. If a command is missing, check discovery paths, duplicate names and whether the session predates installation.

Use the current model and direct execution by default. When the user requests a role assignment, check supported models first. Report unavailable choices precisely. Keep preferences in the conversation unless the user asks to persist them. For persistent settings, use the host's existing project convention and preserve unrelated settings.

Confirm setup with a read-only example such as “Where is this setting saved?” Check that the investigation playbook opens and the answer points to a real caller. State what was tested and which settings changed.

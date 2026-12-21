---
name: audit-instructions
description: "Audit agent instructions for conflicting rules, duplication and checks that belong in tooling."
---

# Audit instructions

Trace which instruction files actually load for the task. Compare each recurring rule with existing types, tests and lint checks. Identify one concrete failure per proposed change. Preserve exceptions and local conventions. When editing, replace redundant instructions only after verifying the alternative catches the same failure. Use the [evaluation playbook](../vstack/playbooks/eval.md) for uncertain changes.

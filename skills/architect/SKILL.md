---
name: architect
description: "Design a data model or API when a change affects ownership, contracts or several callers."
---

# Architect

Trace an existing caller and sketch the smallest compatible interface. Name the owner of each mutable value. Check an ordinary case, a missing value and a failure. When alternatives differ materially, explain the tradeoff and recommend one. Include a migration path for existing callers. Use [arena](../arena/SKILL.md) for explicitly requested independent proposals.

# Combining workflows

For a slow screen, measure first with `$check-benchmark`, then ask `$vstack` to trace the slow path with the same workload.

For a migration, ask `$plan-work` for a sequence with checkpoints. Use `$vstack` on the first approved slice, then `$blast-radius` to check older callers.

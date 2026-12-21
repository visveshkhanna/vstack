# Audit and clean up worktrees

Start with git worktree list --porcelain and inspect [the audit script](../scripts/worktree-audit.sh) if available. Check dirty files, untracked files, unique commits and active use. List uncertain trees separately. Remove only confirmed disposable trees in scope with git worktree remove. Recheck the inventory.

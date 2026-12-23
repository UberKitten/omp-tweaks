# Harness guide: Codex and other nested-agent harnesses

The role, authority, acceptance, and stopping rules in `SKILL.md` are harness-agnostic. Map four primitives onto whatever your harness provides:

| Orchestration concept | Harness primitive |
|---|---|
| Fresh assignment | Spawn a fresh subagent or detached worker session with a self-contained brief |
| Continuation / decision reply | Message or resume the active handle while live; otherwise hand off cleanly to a fresh session |
| Parallel writers | Separate Git worktrees or branches per active writer |
| Stopping | Graceful wind-down message (`WIND DOWN`) vs. harness cancel/abort + `STOP` |

## Portability checklist

Before adopting a three-tier executive -> conductor -> worker model on a new harness, verify four mechanical facts:

1. **Recursion depth:** Can a delegated agent spawn its own workers? If not, use the two-tier topology (root coordinates workers directly).
2. **Context inheritance:** Does a child receive workspace instruction files, repo rules, or user attachments automatically? Anything not inherited must be linked or summarized explicitly in the assignment.
3. **Decision channel:** Does asking the parent block the child's entire turn, or can the child continue unrelated work while waiting?
4. **Final reply capture:** Does the harness return the child's substantive final report even if an automated wrap-up reminder fires afterward?

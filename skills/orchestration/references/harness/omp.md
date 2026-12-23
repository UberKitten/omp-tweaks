# Harness guide: Oh My Pi (OMP)

## Depth and topology setup

OMP defaults to `task.maxRecursionDepth = 1`, which gives subagents no `task` tool:

- **Default depth 1 (two-tier):** Root OMP session coordinates directly and dispatches `task`, `scout`, and `reviewer` workers for independent slices. Do not spawn a `conductor` at depth 1 expecting it to fan out.
- **Depth 2+ (three-tier):** Enable nested conductors in `~/.omp/agent/config.yml`:

```yaml
task:
  maxRecursionDepth: 2
  isolation:
    enabled: true
```

Place `conductor.md` (template in `agents/omp/conductor.md`) in `~/.omp/agent/agents/` (or `.omp/agents/`). Native `task(agent="conductor")` spawns honor `autoloadSkills: [orchestration]` automatically.

## Native routing contract

Use the active tool schemas as authoritative; never guess undocumented parameters.

- **Fresh assignment or quiescent replacement:** Call `task` with `agent: "conductor"` inside a `tasks[]` item, the full assignment (and transfer state if replacing) in `task`, design latitude in `solutionSpace`, and shared constraints in top-level `context`. Retain the returned agent ID.
- **Continue an available conductor:** Use `write` to `agent://<returned-id>` with executive-authored deltas or answers to pending decisions. Verify the agent is still live or idle—a completed result does not prove the session is still open, and `write` does not revive a terminated agent.
- **Results and waiting:** Results auto-deliver; retrieve a report with `read agent://<returned-id>` when needed. Call `wait` only when genuinely blocked on outstanding work with nothing independent to do. Never poll workers or micromanage the conductor's children.
- **Standalone RPC / CLI conductors:** Launching `omp --mode rpc --append-system-prompt <file>` starts a depth-0 process (so its workers are depth 1), but `--append-system-prompt` appends plain text without parsing YAML frontmatter or `autoloadSkills`. Pass a frontmatter-free prompt file that includes the conductor contract directly.
- **Isolation:** Prefer OMP's `task.isolation` or dedicated Git worktrees when parallel writers touch the same repository.

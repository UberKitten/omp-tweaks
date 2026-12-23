# Harness guide: Claude Code

## Depth and topology

Claude Code subagents (`.claude/agents/*.md`, invoked via the Agent/Task tool) run at depth 1 and cannot spawn nested subagents.

- **Two-tier (recommended default):** Keep the main Claude Code session as coordinator. Delegate independent research, parallel implementation slices (using worktree isolation where supported), and final black-box code review to subagents directly. Pair with a repo `verify` skill or Claude Code's completion checks (`/goal`, where available) for end-to-end verification.
- **Isolated single-context conductor (still two-tier):** Install `agents/claude-code/conductor.md` in `.claude/agents/` (or `~/.claude/agents/`) when you want one cohesive outcome isolated from chat context without nested fan-out.
- **True three-tier (when the conductor itself must fan out):** Run an independent top-level Claude Code session in a dedicated worktree rather than a depth-1 subagent.

## Practical notes

- **Progressive disclosure:** Place `skills/orchestration/` under `~/.claude/skills/orchestration/` or `.claude/skills/orchestration/`. Claude Code loads only the frontmatter `description` at startup and reads `SKILL.md` and `references/*` on demand.
- **Context isolation:** Subagents start without parent conversation history; pass goal, constraints, acceptance criteria, and exact file paths in the delegation prompt.
- **Continuation:** Use the native agent continuation/messaging channel only while the agent handle is live; otherwise start a fresh agent with a bounded transfer handoff per [../transfer.md](../transfer.md).
- **Verification:** Pair with repo-local verification skills (`.claude/skills/verify/`) and `REVIEW.md` rules kept on the base branch so changes cannot weaken their own checks.

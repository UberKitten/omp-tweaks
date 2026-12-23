# omp-tweaks

Small, standalone extensions, skills, and agent templates for [Oh My Pi](https://github.com/can1357/oh-my-pi) and other nested-agent harnesses.

## Extensions

### User message timestamp

`extensions/user-message-timestamp.ts` adds this annotation to each timestamped user message in the context sent to the model:

```xml
<omp-message-metadata timestamp="2026-08-10T00:57:27.810Z"/>
```

The value is derived from the message's stored timestamp. The extension changes only the outgoing LLM context: the visible prompt and persisted session message remain unchanged. Images, non-user messages, and messages without a finite timestamp are preserved.

OMP discovers extensions when a process starts. Start a new OMP process after installing or updating this package; an already-running process keeps its startup snapshot.

## Skills

### Orchestration

[`skills/orchestration/SKILL.md`](skills/orchestration/SKILL.md) defines lightweight executive, conductor, and worker boundaries for multi-step delegated work, with progressive-disclosure reference guides under `skills/orchestration/references/` covering conductor delivery, lifecycle/follow-ups, quiescent transfer, approval calibration, bounded investigation, and harness-specific routing (`omp`, `claude-code`, and generic nested-agent harnesses).

Ready-to-copy conductor agent templates ship in:

- [`agents/omp/conductor.md`](agents/omp/conductor.md) — for OMP (`~/.omp/agent/agents/` or `.omp/agents/`). Set `task.maxRecursionDepth: 2` (or `3`) in `~/.omp/agent/config.yml` if you want nested three-tier conductors (`executive -> conductor -> workers`); OMP's default of `1` runs two-tier (`root -> workers`).
- [`agents/claude-code/conductor.md`](agents/claude-code/conductor.md) — for Claude Code (`.claude/agents/` or `~/.claude/agents/`).

### Audience review

[`skills/audience-review/SKILL.md`](skills/audience-review/SKILL.md) audits authored text (READMEs, docs, UI strings, CLI help, comments, PRs, commit messages) for audience fit, necessity, placement, clarity, privacy, and durability before delivery or publication, with destination scrutiny tiers in [`skills/audience-review/references/destinations.md`](skills/audience-review/references/destinations.md).

### Model routing

[`skills/model-routing/SKILL.md`](skills/model-routing/SKILL.md) maps work such as planning, implementation, scouting, and review to a model and reasoning effort. The routing rules work independently of OMP; apply the settings through your harness's own controls.

## Configuration

### Model roles

[`docs/model-roles.md`](docs/model-roles.md) provides the `~/.omp/agent/config.yml` `modelRoles` and `task.agentModelOverrides` configuration implementing the model-routing skill in OMP.

## Install

### Oh My Pi (OMP)

Clone the repository, then configure its directory as an extension path:

```sh
git clone https://github.com/UberKitten/omp-tweaks.git /path/to/omp-tweaks
```

Add the package directory to the `extensions` list in `~/.omp/agent/config.yml`:

```yaml
extensions:
  - /path/to/omp-tweaks
```

OMP resolves the entries declared in `package.json` under `omp.extensions` and discovers the package's `skills/` directory. Copy `agents/omp/conductor.md` into `~/.omp/agent/agents/` (or your project's `.omp/agents/`) to enable the `conductor` agent.

### Other harnesses (Claude Code, Codex, etc.)

Copy or symlink `skills/orchestration/` (and optionally `skills/audience-review/` and `skills/model-routing/`) into your harness's skills directory (for example `~/.claude/skills/` or `.claude/skills/`), and copy `agents/claude-code/conductor.md` into `.claude/agents/` if you want an isolated conductor subagent.

## License

[MIT](LICENSE)

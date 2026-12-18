# omp-tweaks

Small, standalone extensions and skills for [Oh My Pi](https://github.com/can1357/oh-my-pi).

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

[`skills/orchestration/SKILL.md`](skills/orchestration/SKILL.md) defines executive and conductor roles for nested-agent sessions. The executive owns user intent, authority, and acceptance; the conductor owns technical design, implementation, verification, and delivery. It covers bounded handoffs, continuity and ownership transfer, approval judgment, retention, independent review, and stopping safely.

OMP routing uses native task and agent messaging tools; other harnesses can use equivalent nested-agent interfaces. Configure the conductor role and supported tools in your harness.

### Model routing

[`skills/model-routing/SKILL.md`](skills/model-routing/SKILL.md) maps work such as planning, implementation, scouting, and review to a model and reasoning effort. The routing rules work independently of OMP; apply the settings through your harness's own controls.

## Configuration

### Model roles

[`docs/model-roles.md`](docs/model-roles.md) provides the `~/.omp/agent/config.yml` `modelRoles` and `task.agentModelOverrides` configuration implementing the model-routing skill in OMP.

## Install

Clone the repository, then configure its directory as an extension path:

```sh
git clone https://github.com/UberKitten/omp-tweaks.git /path/to/omp-tweaks
```

Add the package directory to the `extensions` list in `~/.omp/agent/config.yml`:

```yaml
extensions:
  - /path/to/omp-tweaks
```

OMP resolves the entries declared in `package.json` under `omp.extensions` and discovers the package's `skills/` directory. Each tweak remains a separate entry, so additional extensions or skills can be added without combining their implementations.

## License

[MIT](LICENSE)

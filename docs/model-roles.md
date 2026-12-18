# OMP model roles

Concrete `~/.omp/agent/config.yml` configuration implementing [`skills/model-routing/SKILL.md`](../skills/model-routing/SKILL.md) in [Oh My Pi](https://github.com/can1357/oh-my-pi).

```yaml
modelRoles:
  web: web/parallel
  default: openai-codex/gpt-6.3-astra:high
  task: openai-codex/gpt-6.3-astra:high
  slow: openai-codex/gpt-6.3-astra:xhigh
  plan: openai-codex/gpt-6.3-astra:xhigh
  smol: openai-codex/gpt-6-luna:high
  commit: openai-codex/gpt-6-luna:low
  tiny: openai-codex/gpt-6-luna:low
  memory: openai-codex/gpt-6-luna:high
  advisor: openai-codex/gpt-6.3-astra:xhigh
  review: openai-codex/gpt-6.3-astra:xhigh
task:
  agentModelOverrides:
    task: "@task:high"
    reviewer: "@review:xhigh"
    security-reviewer: "@review:xhigh"
    scout: "@smol:high"
    sonic: "@smol:low"
```

## Role mapping

- **`modelRoles`** binds each `@role` selector to a `<provider>/<model>:<effort>` target. Replace the `openai-codex/` prefix if your models come from another provider, and change or omit `web` to match your web-search backend.
- **`default`** backs Main conversation and lead agents; **`slow`** backs Deep reasoning; **`smol`** backs Scout (at `high`) and Mechanical work (at `low`).
- **`task.agentModelOverrides`** pins OMP's built-in subagents to the matching role and effort: `scout` (`@smol:high`), `sonic` (`@smol:low`), `reviewer` and `security-reviewer` (`@review:xhigh`), and `task` (`@task:high`).

---
name: model-routing
description: Select a model and reasoning effort when starting a session, delegating work, or invoking a specialized workflow.
---

# Model routing

Choose the role by the job being assigned. Apply its model and reasoning effort through the host's native controls. Model IDs omit the provider prefix; use the host's identifier for the same model.

| Role | Use for | Model | Effort |
|---|---|---|---|
| Main | User-facing conversation, decisions, and coordination, including lead agents responsible for delivery | `gpt-6.3-astra` | high |
| Task | Implementation, debugging, and execution, including operators acting on a specific host | `gpt-6.3-astra` | high |
| Deep reasoning | Work explicitly routed for sustained analysis | `gpt-6.3-astra` | xhigh |
| Plan | A dedicated planning session or delegated planning assignment | `gpt-6.3-astra` | xhigh |
| Review | Independent review of correctness, maintainability, or security | `gpt-6.3-astra` | xhigh |
| Advisor | A second opinion while another agent retains ownership of the task | `gpt-6.3-astra` | xhigh |
| Scout | Read-only exploration: locate relevant files, trace existing behavior, and return evidence | `gpt-6-luna` | high |
| Mechanical | Apply a fully specified change or collect specified data without making design decisions | `gpt-6-luna` | low |
| Commit | Draft a commit message from the actual changes | `gpt-6-luna` | low |
| Tiny | Small background jobs such as generating a session title | `gpt-6-luna` | low |
| Memory | Extract and consolidate retained context in the host's memory workflow | `gpt-6-luna` | high |
| Refusal fallback | Authorized work refused by the default model (for example credential or security workflows) | `deepseek-v4.1-flash` | max |

## Routing rules

- Keep ordinary conversation on Main. A difficult question or a request for a plan does not, by itself, require switching the current session.
- Route a delegated assignment independently of its parent. Use Scout to find how something works, Task to change it, and Review to assess the result. These are choices, not mandatory stages.
- Use Mechanical only when the work is fully specified. If the worker must choose the design, use Task.
- Treat effort as part of the assignment, not a property of the model. Scout and Mechanical use the same model at different efforts.
- A role selects a model; it does not grant tools, credentials, write access, or permission to delegate or deploy.
- If the host cannot select a model or effort per task, apply the mapping at session creation where supported. If an exact setting is unavailable, distinguish the requested setting from the one actually used.
- Use Refusal fallback when the default model refuses legitimate authorized work. Start with a narrow scope covering only the refused slice or phase and return to default roles for unrelated follow-up work; expand Refusal fallback scope if narrow scoping blocks completion. Ask the user before switching to a costlier model or a pay-per-token provider.

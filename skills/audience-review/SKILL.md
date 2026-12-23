---
name: audience-review
description: "Audit authored text for audience fit, necessity, clarity, placement, and privacy before delivery or publication. Trigger before publishing or committing READMEs, public docs, UI copy, error/help strings, examples, PR descriptions, or when reviewing agent-authored prose for residue and disclosure."
version: 1.0.0
license: MIT
---

# Audience review

Write text for its intended reader, not to narrate the agent session or prove how much work occurred. Empty space and omitted documentation are valid outcomes; prefer deleting unnecessary text over shortening it.

## When to run

Review added or changed authored text before delivering or publishing: UI strings, errors, CLI help, READMEs, documentation, examples, code comments, agent instructions, commit messages, and PR descriptions.

Read additions inside their destination file (and on the rendered surface for UI changes).

## Six review checks

For each addition, ask:

1. **Audience:** Who reads this and what are they trying to do? Does it make sense without the session conversation or private context?
2. **Necessity:** Does this help the reader understand, decide, or act correctly? What breaks if it is removed?
3. **Placement:** Does it belong here, or is it implementation narration, an operational log, an agent instruction, or conversation residue?
4. **Clarity and proportion:** Remove repetition, obvious explanations, defensive caveats, and filler that distracts from the reader's task. Keep non-obvious constraints, warnings, and rationale.
5. **Privacy and disclosure:** Does it expose private infrastructure, local paths, identities, internal repository names, procedures, or task context? Access to information is never permission to publish it.
6. **Durability:** Does it describe maintained behavior or a lasting contract rather than the circumstances of this editing session?

## Resolving findings

- Delete text that does not earn its place. Move text only when a real destination needs it—never invent a new file merely to preserve narration.
- For substantial public-facing text (public READMEs, user docs, published artifacts, release notes), use a reviewer distinct from the author—folded into an existing review pass where possible rather than creating a separate loop.
- Report findings with exact text, intended audience, concrete problem, and proposed deletion or revision. Verify the fix once without spiraling into stylistic churn.

For how scrutiny scales across internal memory, maintainer docs, and public/UI surfaces, read [references/destinations.md](references/destinations.md).

# Conductor lifecycle and follow-ups

## Translating follow-ups

When the user follows up, interpret their message in the executive session first and send an executive-authored delta: what changed, what stays authorized, and how acceptance or priority shifts.

- Route factual or technical questions as bounded read-only evidence requests, not change deltas. Answer the user, then continue prior authorized work without inventing a fresh permission gate.
- Apply the continue-vs-fresh decision below before sending work; never dispatch a competing writer onto files an active owner still holds.

## Continue the current owner vs. start fresh

Decide by **context relevance and scope boundary**, not timers, token counts, or reflexive cache loyalty:

- **Continue the current owner** for unmet acceptance on its bounded outcome, narrow corrections, integration, verification, deployment reconciliation, and in-flight effects where its existing context is still the context the work needs.
- **Start a fresh owner** when the scope materially changes—a repair expanding into a cross-service audit, a completed audit becoming substantial remediation, a new deliverable after acceptance, or a different architecture/surface—or when the current owner's context is compromised by drift, contradictions, or stale assumptions.

A single conductor discovering unclear scope may raise the scoping decision mid-run and continue seamlessly once approved when its discovery context is directly needed for execution; prefer a fresh conductor when discovery uncovered an unrelated or much broader workstream.

Never replace an owner to evade valid constraints, review-shop, or trigger an automatic replacement loop. Preserve valid findings and decisions across handoffs.

## Non-overlapping parallel work

An independent, non-overlapping assignment (including read-only investigation) may start alongside an active owner without stopping it. Whenever unfinished file or operation ownership overlaps, follow [transfer.md](transfer.md) before the new owner touches the shared surface.

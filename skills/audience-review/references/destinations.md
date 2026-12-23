# Destination scrutiny tiers

Apply all six review checks everywhere; adjust how much detail earns its place by destination.

| Destination | Editorial bar | What belongs |
|---|---|---|
| **Public UI, READMEs, public docs, examples, public commits/PRs** | Strict necessity & audience fit | Only text with direct reader benefit; assume zero access to private context. Zero internal hostnames, local paths, private repo names, incident narration, or session caveats. |
| **Agent instructions & maintainer docs** | Moderate | Non-obvious constraints, setup/run contracts, gotchas, and maintenance boundaries. Cut obvious general knowledge and session history. |
| **Internal agent memory & work logs** | Light | Substantial context that aids future recall; still cut noisy transcript dumps and sensitive material that does not belong there. |

**Privacy follows visibility and authorization, not destination tier.** Public code comments and public agent instructions receive the same disclosure scrutiny as public READMEs.

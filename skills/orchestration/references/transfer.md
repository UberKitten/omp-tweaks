# Continuation and unfinished-work transfer

Use this guide when recovering after compaction/reconnect, resuming an interrupted run, or handing unfinished overlapping work to a replacement owner.

## Recovering after compaction or reconnect

1. Reconstruct the original goal, binding decisions, active holds, current owner ID, and last verified progress from saved context and harness state.
2. Continue remaining authorized work without repeating completed effects or inventing a new approval gate.
3. Never infer success from a process exit, closed label, or reconnect. Establish uncertain external state before repeating any consequential or non-idempotent action.

## Transferring overlapping unfinished work

Prevent concurrent writers and blind effect replay by completing these steps in order before the new owner mutates shared files or systems:

1. **Quiesce the old owner:** Send `WIND DOWN` (start no new work, finish only current atomic edits/transactions, direct owned children likewise, and reconcile acknowledgements and non-responders).
2. **Verify quiescence:** Confirm the old owner, its children, and active external operations have stopped or been accounted for. Silence, timeout, or a lifecycle label alone does not prove quiescence. Uncertain ownership, a non-responding writer, or an active external effect blocks overlapping takeover until reconciled (unrelated work may still proceed).
3. **Transfer explicitly:** Give the replacement owner a complete initial assignment plus this state handoff:
   - Original goal, current scope, binding decisions, constraints, and active holds.
   - Accepted work, verified revisions/environments, evidence locations, and untested scope.
   - Current state of owned files and operations, completed effects, active or uncertain effects, and who is reconciling them.
   - Remaining acceptance criteria, open blockers, and failed approaches with actionable lessons and still-valid findings.

Work already confirmed complete and quiescent needs no shutdown ceremony—preserve only the effect facts (such as delivered jobs or commits) needed to prevent duplicate work. Keep transfer context bounded; pass verified facts and artifact paths, not raw transcripts or logs.

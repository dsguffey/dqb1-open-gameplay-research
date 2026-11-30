# NPC design requirements and acceptance cases

**Proposed improvement.** Use this checklist to choose compatible contracts for an independent voxel settlement system.

| Design decision | Required behavior if chosen | Acceptance case |
| --- | --- | --- |
| Versioned room and fixture identities | Validate handles at selection, approach, interaction and commit. Define split/merge successors explicitly. | Destroy and replace a kitchen with the same category and slot while a resident is approaching. The old task is rejected or explicitly migrated. |
| Explicit reservations | Give a task a renewable owner and atomic fixture claim. Release on failure, interruption, expiry or deletion. | Two residents select one fixture during the same update. Only one incompatible claim succeeds. |
| Incremental routing | Queue work under per-actor and global limits. Inspect relevant dirty chunks or edge versions and honor an unreachable result. | Seal a doorway while routes are pending. Invalid paths are repaired or cancelled without a burst above the configured budget. |
| Distant simulation | Define which events may progress while physical actors are inactive and how a saved approximation resumes. | Resume after downtime and a moved or destroyed destination. |
| Material-based production | Reserve valid inputs, perform the interaction and commit a single consumption/output transaction. | An interrupt just before completion preserves or releases inputs under the policy. |
| Abstract or buffered output | Store promised output independently of current room classification if that is the design. Commit accepted storage quantity once. | A full cabinet and save/reload do not duplicate or silently erase a promised output under the persistence policy. |

A compact registry and state machine are sufficient for many small settlements. Add explicit leases, external priorities or indexed invalidation when varied workloads or player-facing guarantees justify them.

[Reference constraints](../../current-functionality/npc-lifecycle/README.md)

## Authorship and methodology

David Guffey directed the AI-assisted research as Technical Design Consultant. [Authorship and attribution](../../../ATTRIBUTION.md)

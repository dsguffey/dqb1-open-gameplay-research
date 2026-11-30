# Designing navigation and production for larger settlements

**Proposed improvements.** Treat activity selection, motion and resource delivery as separately scalable components.

| Choice | Prefer it when | Cost |
| --- | --- | --- |
| Local state machine | Residents are ambient and only a few actors compete for a fixture. | Work ordering emerges from state and timing. |
| Central jobs or utility scoring | Many agents compete for work with settlement-wide priorities. | Requires ownership, cancellation, and a predictable scoring or dispatch policy. |
| Versioned handles and claims | Players frequently replace rooms and fixtures during work. | Need generations, release rules and split/merge decisions. |
| Local path repair under a global budget | Terrain edits would invalidate many active routes. | Track spatial dependencies and decide how to schedule work fairly. |
| Persistent outputs | A completed task is a promise that should survive save/load and full containers. | Needs idempotent delivery and a decision about overflow, cancellation and ownership. |
| Simulated distance tiers | Far areas need broad continuity without full locomotion cost. | Model catch-up explicitly and resolve discrepancies when actors reactivate. |

An abstract bonus fits ambient activity. If players need to reason about logistics, reserve inputs, fixture use and output capacity with explicit transitions. Exact paths are unnecessary during coarse simulation if the work model defines what can happen without them.

[Recovered reference](../../current-functionality/npc-lifecycle/README.md)

## Authorship and methodology

David Guffey directed the AI-assisted research as Technical Design Consultant. [Authorship and attribution](../../../ATTRIBUTION.md)

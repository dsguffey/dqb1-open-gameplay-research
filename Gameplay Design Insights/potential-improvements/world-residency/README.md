# Designing a voxel world that can safely forget regions

**Proposed improvements.** The choice is how much gameplay data to keep and what every subsystem should do when it is missing. [Reference world case study](../../current-functionality/world-residency/README.md) · [AI implementation design](../../../AI-Ready%20Technical%20Specifications/potential-improvements/world-residency/README.md)

## Start with the lifetime of the world you actually need

For a compact stage, keep authoritative terrain, placed parts and collision available and put a tighter budget on visuals. That makes doors, room lookups and routes simpler. If the world is too large to keep backed or if region boundaries are part of play, split logical data, collision, rendering and actor activity into explicit readiness states.

Consider a seam crossed by a workshop wall. One half is available while the other is loading. A room search needs to answer whether the boundary is intact. Treating the unanswered side as empty can tear down a still-valid room. A provisional room can keep the last known classification visible while withholding new fixture claims. Once the missing data arrives, a revision-checked recheck can establish a new shape or confirm the old one.

## Decide what can happen while data is absent

| Situation | One workable design |
| --- | --- |
| A route reaches an unresolved seam | Report unavailable and recheck when collision is ready. Try an already usable route when the policy permits it. |
| The player crosses the same edge repeatedly | Use entry and exit thresholds, cancel stale work by generation and reserve bounded capacity for saving dirty regions. |
| A resident's next task requires a physical fixture | Recreate or resume the actor only when the relevant logical data and collision are ready. Release transient leases while it waits. |
| A finished order is due while its cabinet is missing | Retain the output on a durable owner. Retry or reroute without debiting inputs or delivering already accepted units again. |

Separating availability from emptiness costs state and testing. It lets design choose which inconveniences are acceptable. An ambient bonus can adopt a deliberate loss policy. A job that has consumed inventory needs a durable promise and a recoverable receipt. Decide both before implementing a background simulation tier.

## Replace a neighborhood at one clear boundary

Suppose a player asks to reset a district while a resident is using a shared workshop. For a bounded settlement, I would hold gameplay and its clock, rebuild only the affected world and seam in staging, and publish the new data at one simulation boundary. The screen can display progress independently. If preparation fails, the player returns to a coherent old world. The visible pause is a real cost. It is easier to explain and test than protecting every background reader while the ground changes beneath it.

When the new collision is ready, recheck the rooms and place residents on supported ground. A job that was walking to a replaced bench starts a new attempt. An order that already spent ingredients keeps its outstanding output in the settlement ledger, even if its cabinet is gone. Delay new room claims when classification still needs work. Once gameplay has a coherent world, the renderer can catch up on its own budget. [Implementation and recovery contract](../../../AI-Ready%20Technical%20Specifications/potential-improvements/world-residency/transition-restoration.md)

Verify the system under movement bursts, overlapping seams, partial delivery, failed persistence and reload. Compare request age, frame cost and memory pressure. A larger cache can hide outages for a while. A useful acceptance test can force each readiness state independently. [Residency lifecycle](../../../AI-Ready%20Technical%20Specifications/potential-improvements/world-residency/README.md) · [Consumer and transaction contracts](../../../AI-Ready%20Technical%20Specifications/potential-improvements/world-residency/simulation-contracts.md) · [Attribution](../../../ATTRIBUTION.md)

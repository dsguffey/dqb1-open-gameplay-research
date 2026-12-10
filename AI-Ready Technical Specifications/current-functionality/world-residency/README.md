# World streaming and collision residency

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** The inspected world uses stage-backed gameplay data and a separate proximity-driven render cache. A grid can have blocks, placed parts and collision without a render handle. A saved actor, live actor and enrolled controller are also separate states.

| Handoff | Questions answered |
| --- | --- |
| [World layout and lifecycle](world-lifecycle.md) | Coordinates, backing storage, initial load, region rebuild, render allocation, prioritization and limits |
| [Collision and world queries](collision-queries.md) | World-to-grid lookup, block and part representation, edit propagation, seams and missing-data results |
| [Room, NPC, navigation and production integration](gameplay-integration.md) | Who consumes committed room state or live collision, what can run at a distance and how missing storage affects payout |
| [Explicit area replacement](area-replacement.md) | Event admission, suspension, terrain and collision reconstruction, room retirement, resident relocation and restoration order |

## Integration contract

| Layer | Source of state | What losing it means in the inspected path |
| --- | --- | --- |
| Logical presence | Stage mapping from world-grid coordinate to backed runtime record | Checked gameplay queries cannot retrieve the absent grid. |
| Terrain, parts and collision | Block and part backings and derived collision attached to a mapped record | A missing mapping prevents those reads. Collision readiness also depends on initialization or rebuild. |
| Render representation | Pooled render handle, dirty updates and camera visibility | Ordinary eviction discards presentation without evicting logical gameplay data. Allocated representation and visibility are different milestones. |
| Simulation | Live actor/controller registration, committed room records or scheduled clock events | Each consumer owns its own activation and update gates. The inspected resident and payout dispatches do not use the render window. |

The reference establishes these boundaries through static control flow. The traced reset suspends ordinary task progress and clock advancement and separately gates town updates on manager readiness. Some zero-delta actor work can still read the world. Exact timing and physical contact behavior remain unresolved. [Independent streamed-world design](../../potential-improvements/world-residency/README.md) supplies explicit defaults for implementations that also stream gameplay data.

[Gameplay Design Insights](../../../Gameplay%20Design%20Insights/current-functionality/world-residency/README.md) · [Research method](../../../Gameplay%20Design%20Insights/current-functionality/research-method.md) · [Attribution](../../../ATTRIBUTION.md)

# Room management designs for editable and streamed worlds

**Proposed improvements.** Start with expected room count, edit patterns and the outcomes players must observe. [Reference room case study](../../current-functionality/room-management/README.md) · [AI room design](../../../AI-Ready%20Technical%20Specifications/potential-improvements/room-management/README.md)

## A chair move and a wall break need different work

If a chair changes contents but leaves the shell, doorway and required recognition objects intact, reuse the footprint. Recount or update the chair's membership and reclassify the room. A demolished wall can change reachable cells, connect two rooms, or expose the interior to open space. That edit invalidates geometry and everything derived from it. A chair that is itself part of a recognition rule also needs a geometry recheck.

[![An ordinary furniture move reuses the footprint, while breaking a wall invalidates both geometry and contents.](../../assets/illustrations/06-edit-invalidation-policy.svg)](../../assets/illustrations/06-edit-invalidation-policy.svg)

*Proposed independent design. Reuse the footprint only when the edit leaves the geometry and recognition predicates intact.*

A dependency index covering each room's interior, boundary and doorway can route those edits to the right rooms. Coalesce repeated edits into one pending job per room revision. If a geometry edit arrives while a content job runs, keep the old live result and reject the obsolete content job at the commit boundary. This is more work to implement than a periodic check, but it can avoid repeat floods during dense, nonstructural editing.

## Decide when identity helps the player

Retain the old handle when one footprint clearly replaces another. If a split creates two valid rooms, require a new decision about which one should own a resident's task. Retiring an ambiguous old room is simple and predictable. A custom lineage rule can preserve continuity when one successor contains the entrance and all relevant fixtures, but needs precise ownership and dispute rules. Check the published handle before resuming an old task.

| Design pressure | Pattern to evaluate |
| --- | --- |
| Small, always active settlements | Fixed slots, compact masks and local periodic checks provide straightforward limits. |
| Frequent furnishings in large established spaces | Separate content work and count each eligible object instance once. |
| Large sparse worlds and bursts | Spatial dependencies, per-room jobs and a global budget limit idle and peak cost. Let jobs age so distant edits eventually finish. |
| Doorless or streamed enclosures | Region seeds and boundary reconciliation can discover rooms without doors. Treat missing data as provisional until it becomes available. |

To compare these approaches, measure work spent per edit and time until commit, as well as frame cost and the wait of the oldest queued job. Report HUD animation delay separately. A fixed room array is often the simpler baseline until those measurements show a need for indexing.

## Let the room provide an opportunity

Imagine an outfitting bench that residents use to adopt work gear. The player builds one. The settlement can tell that outfitting is available, while each resident still needs an accessible room and a usable bench. If the bench disappears during the visit, the resident can choose another task. If the resident already received their work gear, keep that outcome on their own record. A catalog entry can also survive as a reminder of how to rebuild.

For a bounded settlement, recompute a small capability summary whenever live room results change. Let residents check that summary before looking for an actual destination. Keep the check at the end of the interaction, too. That is the point where the resident's durable outcome changes. Separate catalog discovery from granting item recipes, and give each UI a clear source of truth. [Reference dressing-room case study](../../current-functionality/room-capabilities/README.md)

## Give sandbox builders feedback they can act on

Keep an optional room inspector and resident roster when campaign advancement is disabled. A room card can report its current activity, requirements or location problem. A roster can show when the cooldown ends and when the next recruitment check can happen. Showing a campaign progress bar without an active progression rule would give the player a target the simulation cannot award.

If full settlements can welcome new residents, give favorite status a clear effect and keep the outgoing resident until the incoming one can be placed. A failed placement should feel like a delayed arrival. [Reference sandbox case](../../current-functionality/sandbox-settlement/README.md) · [AI procedures and acceptance scenarios](../../../AI-Ready%20Technical%20Specifications/potential-improvements/room-management/README.md) · [Attribution](../../../ATTRIBUTION.md)

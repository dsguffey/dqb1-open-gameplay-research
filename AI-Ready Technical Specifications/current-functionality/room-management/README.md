# Voxel room management

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** This handoff describes the reference behavior. [Independent room designs](../../potential-improvements/room-management/README.md) supply implementation choices and testable defaults.

## Service contract

The room manager turns editable voxel space and placed objects into committed room records. Its inputs are collision and placed-object queries, door geometry, bounded world edit notifications, player location, elapsed time and authored room rules. It provides geometry membership, settlement-eligible lookup, an entrance for movement, a classification, a score and capabilities. Simulation and presentation consume the committed results independently. [World residency](../world-residency/gameplay-integration.md) clarifies why a render eviction leaves logical room samples available, whereas genuine mapping gaps can affect a selected recheck.

| Topic | Responsibility |
| --- | --- |
| [Discovery and geometry](geometry.md) | Door eligibility, sample planes, bounded flood, footprint masks and query shapes |
| [Identity, scheduling and persistence](lifecycle.md) | Registry, edit batching, work advancement, revalidation, identity, save/load and result dispatch |
| [Furniture, recipes and consumers](classification.md) | Object association, allocations, score, settlement eligibility, capabilities and title refresh |

## End-to-end scenario

A player adds a chair. The world records its affected bounds. A subsequent room pass captures those bounds and rechecks the existing door side. Geometry passes unchanged, but the successful recheck still schedules furnishing review. Review finds the chair through occupied world cells, counts its eligible contribution, and evaluates competing room rules. A reciprocal match keeps the original live slot. The NPC and HUD can both read the new committed record, with the HUD applying its own update timing.

If the player adds a partition, two non-overlapping components must each qualify independently. More than one new footprint sharing cells with the old room prevents one-to-one identity retention. Slots can be retired and reused. Consumers must account for that possibility when they hold a numeric reference across a commit.

## Integration map

- [Resident behavior](../npc-lifecycle/README.md) asks for eligible rooms and revalidates the expected category. It uses the stored entrance for entry, then samples the footprint to find activities.
- [Voxel navigation](../navigation/README.md) owns path search against collision. Geometry membership can establish arrival for room entry.
- [Autonomous production](../autonomous-production/README.md) uses room capabilities and stores one pending reward on the live room in the inspected path.
- Settlement progression, room bonuses and the title are separate consumers. An eligibility or mode gate in one consumer does not establish removal of the geometry record.

## Scope

Player-visible latency, every doorway encoding, exact contribution counts for particular multi-cell objects and some corner cases are **Unresolved**. The numeric limits are properties of this build. Test comparable implementations with synthetic layouts and controlled update ticks. [Evidence and attribution](../../../Gameplay%20Design%20Insights/current-functionality/research-method.md) · [Credit and license](../../../ATTRIBUTION.md)

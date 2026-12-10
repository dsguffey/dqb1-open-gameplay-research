# Room registry, scheduling and identity

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** [Room service overview](README.md) · [Independent update scheduler](../../potential-improvements/room-management/README.md)

## Lifetime and ownership

One active manager owns three pools of 50 records each. The live pool is authoritative, the work pool is reviewed before results are applied, and the backup supports explicit in-memory restoration. The 50 live slots include recognized rooms outside settlement eligibility. No separate per-region reservation was identified within this manager. This is a per-manager cap, rather than a count across saves. Discovery needs a free work slot and a new result needs a free live slot. Either can block publication without implying invalid geometry.

A live record includes an entrance anchor and side, plane, X/Z footprint and offset pairs, type, score, eligibility and transient invalidation state. The slot, door and type serve different roles. A door discovers geometry and directs residents. A type classifies the room. A numeric slot is the reusable handle. On disk, a record is stored by slot and carries the anchor, dimensions and relative footprint offsets, type, score and eligibility. Loading reconstructs the membership mask. The in-memory backup is a distinct operation and can retain fields absent from the disk schema, such as the [pending production output](../autonomous-production/README.md).

## What advances the manager

| Pass | Work and continuation |
| --- | --- |
| Capture | Coalesce block, placement, removal and relevant construction notifications into one world-space box. Growth can feed the placement path. Begin a pass by consuming and clearing that box, refreshing working copies and resetting review marks. Edits during the pass collect for the next one. |
| Known rooms | Recheck a valid room's saved door side when its padded bounds touch the captured edits or the compact player-local volume, or when it is already marked for destruction. A normal furniture edit can trigger full geometry work. Success clears the failure mark and schedules review even when the footprint is unchanged. |
| Door discovery | Scan loaded parts in a broader player-local volume. Its part, grid and door-side cursors resume across calls. This runs in the recurring pass even without edit bounds. |
| Reconcile and review | Compare old and new footprints to work out identity. Check work-room eligibility and review dirty or newly eligible rooms. |
| Apply results | Handle reductions and retirements, then publish usable results. Distance helps choose among eligible results. NPC, quest, settlement or presentation consequences can follow room commits. |

The compact player selection spans one block either side in X/Z and one below through two above the player's block before clamping. With the shipped width, new-door discovery extends 36 blocks either side in X/Z and six either side vertically before clamping. These volumes are different from the search envelope around a door seed. A distant edit can select a known room if world data is available. A new distant door still depends on the discovery window and a logical part grid. Rendering and gameplay availability are separate. A genuinely missing anchor enters ordinary failure when selected. [World residency](../world-residency/gameplay-integration.md)

The [representative area rebuild](../world-residency/area-replacement.md) resets the room work phase and destroys selected live room records by saved entrance before mutating terrain. It clears the room-review pause reason while the event retains its own reason. The manager-ready and positive-delta gates then lead back to ordinary discovery. The event has no separate saved-room restore pass.

One active phase advances per manager call. Most phases need positive elapsed time. The heavy loops use separate counters near 1,000 **weighted operations** with persistent cursors, rather than a single millisecond budget or a fixed number of rooms. The geometry counter charges a dequeue, considered neighbors and a larger cost for first visits. Discovery distinguishes an ordinary part from a door, linking can finish an expensive footprint pair before yielding, and review yields between spatial samples. Some smaller subpasses run to completion. Reductions and rises can advance individually, while quiet results can be copied in bulk.

In the traced geometry loop, charge two units for the dequeued cell, one per considered neighbor and ten more for each previously unseen neighbor. Test the slice after processing the cell, so the counter can cross its nominal bound before yielding. The other phases use their own accounting. An independent scheduler can use this pattern without adopting those particular weights.

The first failed recheck marks the room and starts its destruction timer. Shipped grace is zero, so a later failed recheck can retire it. A successful recheck cancels that failure. A wall breach, lost anchor or removed qualifying part can converge on the same lifecycle. A distant untouched room can skip geometry while still costing fixed-pool copying, tests and timer bookkeeping.

## Identity reconciliation and publication

Compare live and candidate rooms on the same search plane. Padded rectangle tests narrow the comparisons. One shared interior cell can establish a link. Consider links in both directions. A reciprocal one-to-one pair can preserve the live slot through geometry or type changes. A split or merge can create competing links, preventing that retention. The manager can retire the old record and allocate a freed slot to an incoming room. This does not establish durable split/merge lineage.

A quiet result can overwrite geometry in place when classification, effective settlement score and rectangle area match. This comparison is weaker than equality of all interior cells. The ordinary publication path also preserves the destination slot for a retained room. Consumers reading while a pass is incomplete keep seeing live results. The reference applies results in phases, so there is no established single atomic publication of every affected room in a cycle.

A qualifying update may wait for result pause conditions, a countdown if armed, a log callback or score animation completion. The inspected ordinary edit path has no fixed poll period or positive universal furniture debounce. The [title](classification.md) samples after room phase processing and can defer again. **Inferred.** Edit timing within the active pass, candidate complexity and result waits can all affect perceived latency. Wall-clock delay and scaling in play are **Unresolved**.

## Verification scenarios

- Add a furnishing during review. Check that it is captured by the next pass and that consumers never read the working histogram as committed state.
- Trigger a failure, repair before the next failed check, then repeat without repair. Verify both recovery and retirement. Fill the two pools independently and verify that inability to allocate is distinguishable from geometry rejection.
- Give one old room one linked successor, then split it into two valid successors with separate doors and parts. Check retention only in the reciprocal case. Test an oversized merge that fails geometry. A reused numeric slot is not a durable reference for an active task.
- Save a nonrectangular room and rebuild its mask from its offsets. Compare strict and expanded queries after load. Test an ordinary in-memory backup against fresh disk load for pending production.

A first-room quest can test the committed recognized-room count on acceptance and during ordinary quest evaluation. A blueprint quest records a completion milestone during its active phase. [Construction-aware quest predicates](../construction-objectives/README.md)

[Classification and consumer contracts](classification.md) · [Research method](../../../Gameplay%20Design%20Insights/current-functionality/research-method.md) · [Attribution](../../../ATTRIBUTION.md)

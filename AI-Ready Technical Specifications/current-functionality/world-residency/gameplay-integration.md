# How gameplay consumers cross residency boundaries

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** This page distinguishes normal render distance from unavailable logical data. [Residency overview](README.md) · [Collision query contract](collision-queries.md)

## Resident activation and distant updates

A saved population entry holds durable resident data. Load can create an actor from a saved entry and enroll a controller. Campaign recruitment checks authored progression, resident absence and a position with mapped terrain and usable height. A separate mode can apply its own population rules. This spatial spawn validation is different from an ordinary player-distance enrollment radius.

The actor loop examines the live resident slots, updates eligible actors and removes actors marked for despawn by actor state. The controller dispatcher visits enrolled controllers without testing render residency or player distance at that point. The ordinary controller entry also has event/state gates. Teardown can remove an actor and release its controller, and explicit area rebuild can relocate selected live residents. A resident still needs collision and world data for physical movement or fixture interaction.

The daily resident hook iterates active slots and calls eligible controllers. One observed handler can update a saved treatment record. The hook does not establish abstract furniture work for saved-only residents. The examined restore, ordinary task and daily dispatch paths showed no suspended task replay when a render grid appears. Other actor subsystems, all despawn causes and exact mid-action restoration are **Unresolved**. [Resident lifecycle](../npc-lifecycle/README.md)

## Rooms and navigation

| Consumer | Mapped grid without render handle | Genuinely missing grid |
| --- | --- | --- |
| Room discovery | Scans its normal local set of mapped part grids. Render allocation does not gate the door list. | Skips missing logical grids when enumerating door candidates. |
| Existing room recheck | Rechecks by edit bounds, proximity or failure marks. A room can cross valid seams. | A missing door can enter the ordinary failure path. If a selected flood samples a mapping hole, the zero block result fails the wall predicate and can lead to leak/limit failure. No explicit availability-wait state was identified. |
| Room membership and contents | Membership uses the committed mask. A review uses block and part samples from mapped data. Duplicate recognition is constrained by front-strip/footprint checks and normal reconciliation. | The old mask may still answer until a recheck commits or explicit pruning removes the room. A missing sample contributes no usable furnishing in the traced review. |
| Navigation search and traversal | Logical collision remains available. The planner checks live support, clearance, hazard and movement constraints rather than using the render window. | The basic collision probe can report clear. Normal neighbor expansion still requires support in a limited vertical search. A completely unmapped candidate column adds no ordinary ground neighbor. No separate data-wait result was observed in that path. |

The ordinary room failure and retirement lifecycle remains in force. This is a statically derived consequence of the missing-data branch, with no runtime incidence estimate. The navigation path can fail/reset when live traversal stalls after data or geometry changes. No separate map-availability event, route pin or render-eviction invalidation was identified in the inspected route flow. The representative area rebuild suspends regular controller dispatch and gates room work. It does not broadcast cancellation to in-flight requests. Exact outcomes for particular routes and other warp modes remain **Unresolved**. [Area replacement and restoration](area-replacement.md)

## Scheduled output versus delivery

The room manager's ordinary clock crossing and the day hook can attempt payout without consulting resident enrollment or a render radius. An already armed output is a room record. Crossing a render window alone does not remove the record or a mapped cabinet. During payout the room consumes the mark and reads block/part cells from the committed footprint. A missing-mapping lookup returns zero, so that sample cannot identify a supported cabinet. The scan may still find another valid cabinet and can pass along a remainder in the same pass. Once the pass ends, no pending remainder or data-availability retry is retained. An explicit room retirement can clear the mark before payout.

This room bonus reserves or consumes no inventory inputs in the traced action. Actor completion can arm a result; the room owns its timing and pending record; the storage service owns accepted stack insertion. The separate [independent design](../../potential-improvements/world-residency/simulation-contracts.md) defines when a streamed material-backed order can reserve, consume or release resources.

On the traced replacement, room retirement precedes world mutation and clears affected marks. System pause also removes ordinary clock progression during reconstruction. The day callback directly invokes payout when called, and this representative reset does not invoke it as a reconstruction step. [Transition clock and room gates](area-replacement.md)

## Verification scenarios

- Move the render center away while holding the stage map fixed. Compare room recognition, NPC dispatch and storage acceptance with their equivalents when the grid has a render handle.
- Hold a committed room across two mapped grids, then simulate a genuinely missing boundary address in a synthetic implementation. Compare old membership, new door discovery, failed recheck and missing furnishing sample independently.
- Feed the path evaluator a clear supported node and an unmapped column. Check read defaults and candidate outcome separately. A model with explicit availability can defer the second request.
- Present a pending reward with two cabinets, one missing and one with limited capacity. Compare accepted storage, the consumed mark and a second day trigger. Separately test when an area rebuild retires the source room first.

[Research method](../../../Gameplay%20Design%20Insights/current-functionality/research-method.md) · [Attribution](../../../ATTRIBUTION.md)

# Settlement NPC behavior and activity lifecycle

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** Scope is the ordinary resident room-activity path. [Independent NPC design](../../potential-improvements/npc-lifecycle/README.md)

## Ownership and input contracts

| Owner | State and responsibilities |
| --- | --- |
| Resident population | Saved identity, position, health and behavior payload. Checks authored progression and recruitment prerequisites, prevents duplicate residents, and restores or places actors. Spawn search advances separately from task selection. |
| Character and controller registries | Live actor identity, controller enrollment, termination and reference cleanup. Save slot, actor ID and controller index are distinct. |
| Resident controller | Active state, separately saved behavior state, schedule, transition guards, transient timers and recent activity. State entry and exit own setup and cleanup. |
| Room and world | Committed eligible room lookup, private access rules, capabilities, footprint samples and placed-object evidence. |
| Movement and interaction | Movement takes a world destination and reports arrival or failure. An interactive fixture can require separate acquisition. The room service owns deferred output after it is armed. |

The build has 13 resident save slots, 13 resident actor slots, 30 general NPC actor slots and 55 shared controller entries. Resident binding searches a subset shared with other controllers. Creation and binding can fail when their respective pools are full. Removal terminates the actor, detaches its controller, clears the live slot and can clear incoming actor references or notify other residents. Restoring a saved record creates or binds a live actor through the population path. The mode can choose a different recruitment policy under the same manager bounds.

On positive elapsed ticks the shared loop visits registered controllers. The ordinary resident entry can gate on event and actor state. There is no player-distance test in that inspected dispatch. Physics and interaction still require available world data. Normal stage load and progression can create residents. A resident in actor despawn state can be removed. The render window is separate from those lifecycles. The examined daily callback works through eligible live actors. No abstract task catch-up for a saved-only resident was identified there. Exact activity restoration and other activation or teardown paths remain **Unresolved**. [Actor residency and clock dispatch](../world-residency/gameplay-integration.md) No separate ordinary furniture-task quota or central dispatcher was identified in this path.

During the [representative area rebuild](../world-residency/area-replacement.md), ordinary decisions pause, and selected live residents relocate before the terrain jobs. Relocation updates their saved positions and does not re-create their controllers or clear all transient task state. Ordinary room and fixture guards govern the next relevant activity updates.

## Choosing a room and discovering an activity

The clock is mapped into four authored activity segments and a sleep segment. Ordinary thinking first considers conditions such as weakness and defense, with behavior differences for some roles, then sleep or ordinary room work. A schedule and resident type select the authored room-search group. Scan committed settlement-eligible room slots, filter access and permissions, and rank category matches. The inspected ranking distinguishes ordinary, primary and a special-purpose opportunity, in increasing order. Ties use randomness. Travel distance enters later through movement and reachability, rather than this ranking. The guard branch admits only its special-purpose class in this room transition.

| State | Entry, outputs and exits |
| --- | --- |
| Room entry | Save room slot, expected main category and schedule. Resolve the latest eligible room and request movement to its entrance. Movement arrival or expanded membership can complete entry. A move error can enter error wandering and later ordinary thinking. |
| Room thinking | Sample cells from the live footprint and inspect blocks or parts around the sampled height. Filter authored activity rules by target type, room category, actor capabilities, interaction state and recent action. Room-specific matches outrank generic ones. Candidate draws can be random. |
| Fixture approach | Resolve a valid standing position, check conflicting actor destinations and any required fixture state. Save action choice, target world coordinates and approach coordinates. Send a move request with the furniture movement jump restriction. Failure or target change can return to room thinking. |
| Execution | Re-fetch room and action data. Acquire interactive furniture when the rule requires it. Use elapsed time or the relevant animation condition to drive completion. A qualifying placed-part action can attempt a room bonus. Exit can release the fixture. |
| Action end | Wait for applicable closing animation, then return to room thinking. Record the last activity and coordinates for a five-second local exclusion. A separate condition can use a three-second item search window and a five-second post-roll wait. These are local behavior timers. |

An exclusive rule checks the saved target coordinates of up to 13 residents whose active states count as object use. A multi-user rule can bypass that check. Interaction acquisition and standable approach checks provide different protections. The functional model is an opportunity discovered from live world state and carried in per-actor data.

A qualifying dressing room can redirect an eligible resident and lead to a saved outfit change. The fixture action and resident outcome have different lifetimes. [Dressing-room capability trace](../room-capabilities/README.md)

## Guards and stale references

The dispatcher evaluates enabled interrupts ahead of active-state updates in an authored, ordered pass. Among the room guards, room validity is checked before schedule-end, fixture discovery and fixture-type cancellation. Some successful handlers refresh the active row for subsequent guards. Avoid assuming the reference allows only one transition in a tick. A separate saved-state behavior update can advance transient task conditions without making the active state the persisted behavior state.

| Active phase | Expected eligible room and category | Schedule-end cancellation | Changed fixture type cancellation |
| --- | --- | --- | --- |
| Room entry or room thinking | Enabled | Enabled | Inactive |
| Fixture approach | Enabled | Enabled | Enabled |
| Execution | Enabled | Inactive | Enabled |
| Action end | Enabled | Inactive | Inactive |

A missing or ineligible room or a changed main category can return the actor to ordinary thinking. A recipe change within the same category can pass, and some later rules still recheck the room or bonus. The reference room slot has no generation in this task contract. **Inferred.** If a replacement reuses the slot and expected category before a guard sees it invalid, the subsequent lookup can return the new entrance. A fixture is validated by configured type at coordinates, so same-type replacement can also pass. These edge cases remain unmeasured in play.

The selected room-state transitions leave the separately saved state unchanged under the shipped save flags. Some task data belongs to a shared payload, so exact restoration of an in-progress action across disk load remains **Unresolved**. A new-room reaction callback is separate from task cancellation, and an active task still owns lifecycle validation.

## Verification scenarios

- Make two eligible rooms tie, then add a higher-priority category. Control the random draw and verify eligibility and priority before movement.
- Offer one exclusive fixture to two actors, then repeat under an authored multi-user rule. Check interaction ownership, occupied approach and cleanup separately.
- End a schedule during approach, then during execution. Change the fixture type during execution and check interrupt-before-update behavior.
- Remove the room, reclassify it within and across its main category, and recycle the room and fixture while a task is pending. Compare the reference's weak handle with the [independent generation policy](../../potential-improvements/npc-lifecycle/README.md).
- Force room-entry and fixture-approach movement failures. Verify their different recovery states. Delete an enrolled actor and verify no further dispatch targets it.

[Rooms](../room-management/README.md) · [Navigation](../navigation/README.md) · [Autonomous production](../autonomous-production/README.md) · [Research method](../../../Gameplay%20Design%20Insights/current-functionality/research-method.md) · [Attribution](../../../ATTRIBUTION.md)

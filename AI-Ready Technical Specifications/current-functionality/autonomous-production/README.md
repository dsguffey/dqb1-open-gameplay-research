# Autonomous room bonuses and delivery

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** This handoff covers one furniture-action room bonus. Player crafting, farming, quests and other reward systems require separate evidence. [Independent production designs](../../potential-improvements/autonomous-production/README.md)

## Contract

The NPC action owns eligibility and the attempt to schedule output. The live room owns one pending selected row. The room clock owns when to consume that record. Storage owns item stacking and reports the accepted quantity. Inputs include the eligible completed action and part, room capability, stage, saved daytime and authored output weights. Outputs are an armed room record or no award, then an attempt to add items to storage.

## Arming and delivery

1. A qualifying placed-part activity reaches completion and checks the live eligible room and its output capability. Only allowed modes and saved daytime below the cutoff can arm production. The shipped cutoff is 420 in-game units, built from 360 daytime and 60 evening units. These are simulator units.
2. A room with a pending record cannot accept a second one. Otherwise select eligible rows from the room's output group for the furniture part and stage. The cumulative draw can leave an uncovered range, producing no award and leaving the room free for a later attempt. A winning row arms the live room. This path contains no ingredient consumption or player recipe order.
3. When the clock crosses from below 420 to at least 420, the room manager attempts payout. The day-update hook also runs the same payout function and can be reached by sleep. Use the previous and current time to distinguish a crossing from continuous time spent in the night segment.
4. Payout clears the mark before insertion, preventing the same mark from being paid twice by those triggers. Resolve item and quantity from the pending row and current stage. Scan the eligible room space for supported containers using its footprint at the room plane and one block above or below. No container is bound at arming time. The traced pass walks live rooms and includes no resident-presence or player-distance test.
5. Storage resolves a cabinet by world coordinates, merges compatible stacks or uses empty slots subject to capacity, and returns the number of units actually accepted. Pass a remainder to later eligible cabinets. When the pass ends the mark is already consumed, so absent or full storage leaves no retained retry. Mapped world and container data are still required at payout. An absent render handle leaves mapped storage addressable. With a genuinely missing mapping the checked block sample cannot identify a cabinet. The scan proceeds to other candidate cells with no retained data-availability retry. [Payout and residency](../world-residency/gameplay-integration.md)

The day-update route calls the resident day hook before the room day hook. The payout pass uses the fixed live-room registry and stops each packed footprint scan at its terminator, subject to the inspected bound of 200 entries. The cabinet lookup scans a separate collection of up to 97 coordinate records. These are bounds on late lookup work, not valid room size or inventory stack limits. [Room registry](../room-management/lifecycle.md) · [Geometry limits](../room-management/geometry.md)

## Lifecycle and persistence

| Event | Pending-output behavior |
| --- | --- |
| Ordinary in-place room edit | The destination record keeps its pending row, even when the room is reclassified. Payout resolves the row later rather than repeating the originating action's eligibility check. |
| Room retires or is destroyed | The mark clears. A room using a newly freed slot starts clear. A split or merge that retires a record does not give its output to a successor. |
| Explicit in-memory backup and restore | Copies the pending row. |
| Ordinary disk save and fresh initialization/load | The disk schema omits the pending row, so a fresh load does not restore it. The load writer also omits the field, which leaves same-instance load-clearing behavior unestablished for every caller. Previous daytime is loaded from the save. Loading does not establish a synthesized missed crossing. |

## Verification scenarios

- Set the clock just before and at the cutoff. Exercise a roll with no award, an accepted row, and a second attempt while the room already has pending output.
- Deliver through both crossing and day-update triggers on the same marked room. Check a sleeping transition that reaches the day hook. The mark can pay at most once.
- Replace or remove storage after arming. Check compatible stacks, partial acceptance across two cabinets, and all storage full or absent. Missing world data must not be confused with absence of a clock trigger.
- Reclassify an in-place room, retire it, restore an in-memory backup and perform a fresh disk load. Check the different outcomes for each, and confirm the traced path never spends an inventory input.

Distance-independent scheduling is established only for the inspected pending room path. The observed sampling and storage behavior establishes the missing-data path. The [representative area rebuild](../world-residency/area-replacement.md) holds ordinary clock advancement and retires affected room marks before mutation. The threshold comparison is outside the positive-delta discovery phases and becomes eligible again at town readiness. Its completion path makes no forced day call. Exact wall-clock timing, other transitions and other production systems remain **Unresolved**.

The sandbox uses this room-based production path. The verified workshop joins a classified room, a matching placed-part action and an output row with a positive sandbox weight. A player-usable station can function without satisfying that resident opportunity. [Sandbox construction scenarios](../sandbox-settlement/README.md)

[NPC behavior](../npc-lifecycle/README.md) · [Room lifecycle](../room-management/lifecycle.md) · [Research method](../../../Gameplay%20Design%20Insights/current-functionality/research-method.md) · [Attribution](../../../ATTRIBUTION.md)

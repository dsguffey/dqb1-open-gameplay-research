# How a room turns an NPC activity into a later reward

A resident finishes an activity in the morning. When the reward is due later, the cabinet has moved or filled up. Who owns the item in between? That question guided the production trace. A decision that sounds like inventory bookkeeping changes what the player can expect after a room edit, storage change or reload.

**Statically verified · Dragon Quest Builders 1 on Steam PC, build 20265588.** [AI production handoff](../../../AI-Ready%20Technical%20Specifications/current-functionality/autonomous-production/README.md) · [Independent production designs](../../potential-improvements/autonomous-production/README.md)

```mermaid
flowchart TD
    Action["Eligible fixture action completes"] --> Chance{"Award selected before cutoff?"}
    Chance -->|Yes| Pending["Room holds one pending row"]
    Chance -->|No| Free["This attempt creates no new output"]
    Pending --> Time["Clock boundary or day update"]
    Time --> Storage["Clear mark and attempt current room storage"]
    Storage -->|Partial and more cabinets available| Remainder["Try another cabinet in this pass"]
    classDef output fill:#38522d,stroke:#a6c18d,color:#ffffff
    class Pending,Storage output
```

## The room owns the delay

A successful roll reserves the room's one pending output. A second resident cannot replace it. The normal clock crossing and the day-update hook can both attempt payout. Consuming the mark before insertion prevents that mark from paying twice. At delivery, the game locates supported storage from the current footprint. It can fill more than one cabinet, but remaining items are not kept as a new pending delivery.

The cabinet can change between the work and the payout, which lets the player remodel without assigning a new destination to an already completed action. The late search has its own bounded cabinet bookkeeping. An output that must eventually reach the player needs a different promise, such as the durable delivery design. [Independent production](../../potential-improvements/autonomous-production/README.md)

[![An activity arms one room reward. The clock triggers payout, a cabinet accepts two of three example items, and an undelivered remainder can be lost.](../../assets/illustrations/11-room-bonus-delivery.svg)](../../assets/illustrations/11-room-bonus-delivery.svg)

*Static trace of one room-bonus path. The 420 threshold uses simulator units. The quantities are synthetic. Unmapped cells provide no cabinet, and the pass retains no retry. A mapped cabinet remains addressable without a render handle.*

| Change before payout | Recovered behavior |
| --- | --- |
| A surviving room changes classification | The pending output can survive the in-place edit. |
| The room is destroyed | The pending output clears. |
| A supported container moves | The next payout searches the room's current storage. |
| The room is restored from the manager's in-memory backup | The backup carries the mark. |
| A fresh disk save load recreates the room | The disk room record omits the mark. |

**Inferred rationale.** This design gives ambient work a visible reward with little state. Late-bound storage decouples activity selection from cabinet placement. The tradeoff is that the pending output can disappear if storage is full or the room is retired. A crafting order that consumed a player's resources would need a more durable completion and delivery policy.

This path has no ingredient debit. It establishes one abstract production mechanism within the build. Payout can run without an active resident or render handle. A genuinely missing grid contributes no cabinet, and the traced payout keeps no retry for an unavailable destination. Exact payout timing during special transitions remains **Unresolved**. [World residency case study](../world-residency/README.md) [Compare ambient rewards and durable orders](../../potential-improvements/autonomous-production/README.md)

[Resident behavior](../npc-lifecycle/README.md) · [Research method and evidence labels](../research-method.md) · [Attribution](../../../ATTRIBUTION.md)

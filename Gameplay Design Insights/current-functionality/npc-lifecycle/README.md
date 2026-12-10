# How settlement NPCs choose work in a mutable world

Imagine two residents setting out for the same workbench while the player rearranges the room. At that moment, choosing useful work is only part of the problem. One resident needs a place to stand, one may have to yield the fixture, and both need to recognize if the destination disappears. Our investigation followed the room activity from selection through completion to see where the reference settles each decision.

**Statically verified · Dragon Quest Builders 1 on Steam PC, build 20265588.** [AI resident behavior handoff](../../../AI-Ready%20Technical%20Specifications/current-functionality/npc-lifecycle/README.md) · [Independent resident designs](../../potential-improvements/npc-lifecycle/README.md)

```mermaid
flowchart TD
    Clock["Schedule and resident role"] --> Choose["Select eligible room"]
    Choose --> Entrance["Move to room entrance"]
    Entrance --> Fixture["Find a fixture and standable position"]
    Fixture --> Use["Approach, recheck and interact"]
    Use --> Finish["Finish and return to room thinking"]
    Use --> Bonus["Qualifying action may arm output"]
    Finish --> Fixture
    Entrance -->|Move error| Recover["Recover and reconsider"]
    classDef task fill:#173d52,stroke:#70b8d6,color:#ffffff
    class Choose,Fixture,Use task
```

## Work emerges from a small set of local decisions

The resident follows a schedule and state guards. It ranks eligible committed rooms by authored category preference after checking access, then uses the winning room's entrance. The room choice can ignore travel distance because reachability is handled by movement. Within the room it samples the footprint and matches what it finds to activity rules. The movement component tries a route to a standable position, while the action owns fixture use and completion.

An exclusive activity can find out another resident is already using the same fixture by inspecting active states and target coordinates. It also checks whether the actor can stand at the intended spot. These checks solve different problems. A target can be unclaimed and still physically unreachable.

## Changing the room can change the task

If the work window closes while an actor approaches its fixture, the reference's schedule guard can cancel the trip. Execution can finish across that boundary. Throughout those room phases, room validity is checked. A fixture whose type changes can interrupt approach or execution before the action update. The room slot and coordinates make these checks cheap. **Inferred.** Replacing the target with the same type or category can pass a weak identity check. The runtime consequences remain unresolved.

[![The matrix shows room checks in all five listed phases, schedule checks through approach, and fixture-type checks during approach and execution.](../../assets/illustrations/07-npc-interrupt-matrix.svg)](../../assets/illustrations/07-npc-interrupt-matrix.svg)

*Statically recovered guard applicability for the inspected room-activity path. Other interrupts and their full precedence are outside this matrix.*

A room-entry movement failure can send a resident to a recovery state. A failed furniture approach can return it to room thinking to try a different activity. If the activity qualifies for a reward, the room service owns delivery later. [Movement case study](../navigation/README.md) · [Production case study](../autonomous-production/README.md)

**Inferred rationale.** Small, local state machines work well when a settlement is bounded and work is mostly ambient. A policy on each state makes it clear what can be interrupted. The cost rises when many residents compete for the same scarce job, or when save and edit behavior must preserve commitments. Leases, stronger handles and a shared job board then buy explicit ownership and recovery. [Larger-settlement options](../../potential-improvements/npc-lifecycle/README.md)

The inspected update loop visits enrolled controllers without a distance cutoff at that point. The reference can restore residents at stage load and recruit them through progression and usable spawn checks. Moving a mapped workshop out of view does not by itself unenroll its residents. The examined daily callback also goes through active actors. Other activation events and exact behavior in genuinely unavailable world data are **Unresolved**. [World residency case study](../world-residency/README.md)

[Research method and evidence labels](../research-method.md) · [Attribution](../../../ATTRIBUTION.md)

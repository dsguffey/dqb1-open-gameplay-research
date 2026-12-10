# Designing quests that understand player construction

**Proposed improvement.** An original design for a bounded voxel settlement. David Guffey · Technical Design Consultant. David directed the AI-assisted investigation and evaluated this design.

Suppose a settlement asks the player to build a signal kiosk. One contract says “show us that you built it.” The player can finish it and take it down once the demonstration is over. Another says the settlement needs an operating kiosk. A dismantled one can no longer satisfy the requirement. The difference should be visible in the quest text. It also has to be visible in the data, so an edit, a saved game or an NPC conversation cannot silently change the contract.

## Author the parts that matter

Give the designer four choices for cell requirements. Require one material, accept any material in an authored group, require clear space, or leave the space free for the player to build in. Give placed objects explicit position, footprint and facing rules. For our kiosk we might accept any masonry base, require the device to face out, keep its access cell clear and leave roof design to the player. Use the same transformed requirements for the preview and the checker so the preview explains the rule the player will be judged against.

*Original schematic of the kiosk requirements. The device occupies two cells starting at its anchor. Its front faces the access cell. The roof space is unconstrained.*

```mermaid
flowchart TD
    R[Roof space permitted]
    D[Signal device with exact facing]
    B[Masonry base cell]
    P[Device anchor cell]
    T[Device extension cell]
    C[Clear access cell]
    D --> P
    D --> T
    B --- P
    P --- T
    T --> C
    R -.-> D
```

A bare-bones implementation can check every requirement on placement, then only when a relevant edit arrives. For large structures or bursts of edits, assign validation a shared work budget. Pause a partially scanned check between frames and record the revisions it relied on. An edit to a previously scanned cell makes that attempt obsolete. An unloaded part of the build leaves the outcome pending. A player should be able to distinguish “still checking” from “put the device here.”

## Let the quest decide which truth it needs

The construction checker can publish a match and report which current snapshot supports it. The quest can either preserve that match as evidence or require a current match at reporting time. A room objective can query a committed room through the same quest conditions without duplicating the room search. The quests can still use different lifetimes and rules for existing constructions. A live requirement can accept a room that already exists. A demonstration can default to evidence earned after acceptance and explicitly opt in to earlier accomplishments.

Use report-back as a second boundary. A live requirement should still hold when the player confirms the report. Once the quest closes, record its reward entitlement with the same durable change. If the backpack is full, delivering the prize becomes pending work. A saved entitlement and delivery receipt let the player reload or repeat a conversation without receiving a second reward or losing the first.

## Give the settlement its own contracts

A kiosk can satisfy a quest while remaining an outdoor fixture. An enclosed, classified signaling room might also contribute settlement score or let a resident use a signaling capability. If the doorway gets blocked, navigation can reject the route even though the room recipe still matches. If an explicit replacement removes the room, pending work for that room can be canceled while a recorded demonstration and a committed reward survive. Each result has an owner, and each owner can explain why its outcome changed.

Begin with a single simulation tick, a shared bounded validation queue and durable quest rewards. A larger or more editable settlement may justify tracking individual requirements, keeping per-region dependency indexes or evaluating on workers. These options add state to recover when a region is replaced. Measure the delay from edit to decision and the amount of work discarded by edits before adding those structures.

## Let a completed request survive rebuilding

Suppose an original settlement asks for a signal station before it opens a messenger route. It can check a working station when the player reports, then record approval for that route. The route can remain approved after rebuilding starts. Dispatch still needs a station and a reachable departure point. Give players separate feedback for completing the request and for the state of the service they can use today.

Use the same separation for people. If a progression milestone authorizes a new resident, a roster entry can record that invitation while the actor waits for a safe place to arrive. Later tasks get their own facility checks. The original building gives the player a clear way to earn the opportunity and can eventually be replaced without undoing the story. [Reference progression case](../../current-functionality/settlement-progression/README.md)

[Standalone implementation handoff and scenarios](../../../AI-Ready%20Technical%20Specifications/potential-improvements/construction-objectives/README.md) · [Reference case study](../../current-functionality/construction-objectives/README.md) · [World replacement design](../world-residency/README.md) · [Attribution](../../../ATTRIBUTION.md)

## Let residents build the plan

Consider an original shed whose walls are ready but whose roof needs another tile. Workers can finish other placements while the roof waits. Delivering a tile or placing one directly wakes the relevant work. Removing it later reopens the live objective, while the first-completion reward remains earned.

Allow a player to pause delegated work, protect deliberate edits and see when stock is missing or inaccessible. Give residents enough control to reserve stock and reach the site, then recheck the placement on arrival. A resident could find someone else already installed the tile and return their own piece. Delegating work feels natural when the player can still participate in the build. [DQB2 gameplay comparison](../../../DQB2%20Gameplay%20Evolution/blueprint-construction.md) · [Original construction logistics specification](../../../AI-Ready%20Technical%20Specifications/potential-improvements/blueprint-logistics/README.md)

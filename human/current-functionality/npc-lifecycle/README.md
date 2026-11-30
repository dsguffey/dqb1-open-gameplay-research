# How settlement NPCs choose work in a mutable world

This installed-game case study follows tasks that are discovered while an NPC is thinking, paths that are built in editable terrain, and rewards that are delivered by a separate room system.

## Who owns each part of the task?

```mermaid
flowchart TD
    A["Resident selects a room activity"] --> B["Movement checks route and arrival"]
    B --> C["Resident validates and uses fixture"]
    C -->|"Qualifying activity"| D["Room holds pending output"]
    E["Clock crosses payout boundary"] --> F["Room attempts delivery to storage"]
    D --> F
    classDef planning fill:#173d52,stroke:#70b8d6,color:#ffffff
    classDef delivery fill:#38522d,stroke:#a6c18d,color:#ffffff
    class A,B,C planning
    class D,F delivery
```

*Resident behavior chooses and executes the activity. Movement owns route search. A room can hold the qualifying output for a later delivery.*

| Question | Pattern observed in Dragon Quest Builders 1 |
| --- | --- |
| Who chooses the work? | The resident checks the time, its state and room permissions. After reaching a room, it finds a furniture activity by inspecting the world and authored rules. |
| Who owns the movement? | Each resident's movement component starts with local steering and can fall back to a bounded voxel search. The movement component feeds the character and handles nearby doors. |
| Who owns the reward? | A completed activity may mark a reward on its room. A later clock update delivers from the room to storage. The result is a stage-weighted bonus without material consumption on this production path. |
| Which parts persist? | Saved room and resident records keep the information needed to rebuild ordinary structures. A pending room reward is only in memory under the traced save contract. |

The design gives the movement component freedom to fail and return control to the actor. Each actor search has a capped data structure and an incremental step limit. These local limits are easy to reason about for a small active settlement. They do not establish a global CPU budget for larger populations.

A room index and expected category provide cheap validation. A matching replacement could pass that check, an **Inferred** edge case. Keeping the same live room can preserve an already-pending output. Destroying the room clears it. These outcomes illustrate why activity state, room identity and a delivery record benefit from explicit lifetime policies.

In the reference settings, the time window may end a trip to the fixture. An interaction already underway can finish across that boundary. Removing or replacing the fixture with another type triggers its own cancellation check even during execution.

**Verification.** Statically verified case study of Steam PC build 20265588. Behavior across distant unloaded regions and the user-visible impact of same-category replacement remain unverified.

[Room case study](../room-management/README.md) · [Compare alternatives](../../potential-improvements/npc-lifecycle/README.md)

## Evidence and scope

[Research methodology and verification labels](../../../human/current-functionality/research-method.md). Recovered facts in this chapter are static unless individually qualified. No runtime result is claimed.

## Authorship and methodology

David Guffey directed the AI-assisted research as Technical Design Consultant. [Authorship and attribution](../../../ATTRIBUTION.md)

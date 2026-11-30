# NPC tasks, voxel navigation and production · Current Functionality

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** This reference describes the inspected tasks, lower-level navigation, and one autonomous room-bonus path. [Independent NPC designs](../../potential-improvements/npc-lifecycle/README.md)

## Responsibilities

| Component | State and decisions |
| --- | --- |
| Resident registry | Active and saved resident state, actor registration and lifecycle |
| Resident behavior | Current action, saved behavior state, schedule and cancellation rules, expected room class and furniture target |
| Room registry | Live room slot, entrance, classification and eligibility |
| Per-actor movement | Direct steering, incremental voxel search, waypoints, doors, arrival and failure |
| Room production | One pending output per eligible live room and a later attempt to deliver it to mapped storage |

## Task and navigation behavior

Schedules and state guards help choose activities. Room preferences use a category match with random tie-breaking after filtering. A room candidate gives the actor an entrance target. A suitable place to stand by a fixture is validated separately. An activity can keep other residents from using the same fixture by checking active states and target positions. The room can be checked again when the action begins.

Movement starts with direct steering and can fall back to a bounded search of reachable voxel positions. The search tests clearance, support, and permitted vertical and diagonal moves against live collision. It favors smaller stored goal distance and separately records travel cost to recognize cheaper arrivals. A path can fail and return control to replanning or recovery. Each search and waypoint buffer holds up to 400 entries, and each pathfinder requests up to 15 steps per update. A game-wide movement budget remains **Unresolved**.

Current behavior uses distinct interruption rules by stage. The schedule can end travel, searching for a room activity, or approaching a fixture. It can leave an already executing activity in progress. Validation of the expected room continues through action end, and the fixture type at the target position can cancel both approach and execution. Same-class room reuse or same-type fixture replacement could pass these checks. That is an **Inferred** edge case with no measured runtime outcome.

## Registry and deferred production

The reference has 13 common resident actor slots and 13 corresponding saved-resident slots. The inspected loop updates enrolled controllers without a player-distance check at that point. Actor activation, deactivation and fully unloaded simulation are **Unresolved**. Physical movement still depends on available collision data.

A qualifying furniture action can schedule a stage-weighted reward before a cutoff. This path consumes no material inputs. A live room holds one pending output and keeps it across an ordinary in-place room edit. At the payout threshold or day update, the room system attempts cabinet insertion and clears the pending mark before delivery. Partial delivery can occur without keeping a remainder for retry. Destroying the room clears the mark. An in-memory room backup copies the value, while the disk room schema omits it. These findings apply to the inspected reward path.

[Room data model and scheduling](../room-management/README.md)

## Authorship and evidence

David Guffey directed the AI-assisted research as Technical Design Consultant. [Research method and evidence labels](../../../human/current-functionality/research-method.md) · [License and attribution](../../../ATTRIBUTION.md)

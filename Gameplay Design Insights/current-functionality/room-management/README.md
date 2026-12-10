# How to update rooms efficiently in a voxel game

Picture a player furnishing a small workshop. To the player, moving a chair is a quick action. To the simulation, it can change the answer to a bigger question. Which region counts as a room, what can a resident do there, and when should the new room type become visible? That tension between immediate editing and dependable simulation drove this part of the research.

**Statically verified · Dragon Quest Builders 1 on Steam PC, build 20265588.** [AI engineering handoff](../../../AI-Ready%20Technical%20Specifications/current-functionality/room-management/README.md) · [Independent room designs](../../potential-improvements/room-management/README.md)

## A doorway makes discovery local

The sides of a placed door give the system places to start. The game picks an open tile on one side and explores eight horizontal neighbors at the door's height. A diagonal step tests its destination directly, so a missing corner can connect the interior to the surrounding world.

[![Three room plans show an open tile on one side of a door, eight-neighbor exploration, and a diagonal connection through a missing corner.](../../assets/illustrations/02-door-seeded-flood.svg)](../../assets/illustrations/02-door-seeded-flood.svg)

*Synthetic plan views of the statically recovered door seed and diagonal rule. Aperture checks, qualifying parts and footprint limits still apply.*

At each column, the flood samples the doorway plane and the block above it. A two-block-high pillar with qualifying blocks at both levels leaves a hole in the footprint. A single qualifying block with air above it can remain inside the footprint, subject to the other recognition checks.

[![Side views compare two qualifying blocks, a one-block obstacle and empty space at the doorway search plane.](../../assets/illustrations/03-wall-column-sampling.svg)](../../assets/illustrations/03-wall-column-sampling.svg)

*The room flood checks the column at the doorway plane and one block above. Two qualifying samples stop the flood. Physical movement has separate clearance checks.*

A shape still must respect its size bounds and door aperture, avoid overlap with another room, and contain an authored qualifying part. Continuous flooring is absent from the geometry gate. A chair and a floor block can change classification or score in different ways. The reference allows 4–100 traversable cells and spans up to 32 on each horizontal axis. It separately limits how far candidate cells can be from the seed and holds 50 live rooms per active manager. [Exact bounds and geometry rules](../../../AI-Ready%20Technical%20Specifications/current-functionality/room-management/geometry.md)

**Inferred rationale.** Using a door as a seed avoids finding every enclosure by scanning all open world space. It also supplies a practical movement target for a resident. The cost is dependence on eligible entrances and local discovery. A game with doorless or multi-story interiors may need a component model that discovers spaces independently of doors.

## Why the title can lag the edit

```mermaid
flowchart TD
    World["Edited blocks and furnishings"] --> Bounds["Combine changed bounds"]
    Bounds --> Work["Recheck selected room geometry"]
    Doors["Discover nearby doors"] --> Work
    Work --> Review["Count contents and classify"]
    Review --> Live["Commit reviewed room"]
    Live --> Resident["Resident reads entrance and capabilities"]
    Live --> HUD["HUD samples room and refreshes"]
    classDef work fill:#173d52,stroke:#70b8d6,color:#ffffff
    classDef committed fill:#38522d,stroke:#a6c18d,color:#ffffff
    class Work,Review work
    class Live committed
```

The manager batches world edits and combines them with recurring checks near the player. It can resume search and review over several updates. The work limits are weighted operation counts. A dense room or a busy edit pass can still cost more than a quiet one. Most distant untouched rooms avoid flood search but still occupy registry slots and take some bookkeeping. The HUD has its own sampling and refresh step after room processing. Walking away can retire a visual handle while the room's mapped world data stays available. A genuine gap in the logical map can instead change what a door or wall check sees. [World residency case study](../world-residency/README.md)

[![Parallel lanes show the world edit followed by working geometry, review, committed room state and a possible later HUD refresh.](../../assets/illustrations/05-edit-to-commit-timeline.svg)](../../assets/illustrations/05-edit-to-commit-timeline.svg)

*Conceptual sequence from static evidence. Lane lengths carry no measured timing or frame counts. A HUD title can stay the same after some commits.*

**Owner-reported, qualitative.** Furnishing changes can visibly change the room classification after a delay. **Unresolved.** No timed gameplay experiment isolated geometry, result waits or HUD refresh as the dominant cause. [Scheduling and latency details](../../../AI-Ready%20Technical%20Specifications/current-functionality/room-management/lifecycle.md)

## A room can stay the same room after an edit

A room record holds an irregular footprint, an entrance and a classification. A working version can change while residents continue to read the live version. If the old and new footprints are a reciprocal one-to-one match, the manager can keep the live slot. If one room splits into two independently valid components, that relationship becomes ambiguous and the old numeric slot can be reused. An NPC holding a slot and expected category can then face a stale-target case. The in-play outcome remains **Unresolved**.

[![One room can retain its slot after a furnishing edit. A partition with separate entrances creates two possible successor rooms.](../../assets/illustrations/04-room-identity-and-split.svg)](../../assets/illustrations/04-room-identity-and-split.svg)

*Synthetic example of one-to-one retention and an ambiguous split. Each successor must qualify independently. Reconciliation determines which slots survive or are reused.*

**Inferred rationale.** Compact masks let queries look up a room without flooding again. Live/work separation makes incremental processing practical. A small fixed pool also makes work and memory easier to bound. The tradeoffs are a hard capacity, duplicated state and weaker identity than long-lived work may need. Large worlds or frequent edits in one room can justify generation-checked IDs, per-room dirty work and geometry/content revisions. [Design tradeoffs](../../potential-improvements/room-management/README.md)

## How contents become room state

The room type, settlement eligibility, score and title are different outputs. The reference can evaluate them independently. That is the decision I would carry into a design review. Keep the region that simulation shares separate from its presentation, then choose a discovery and scheduling strategy that fits the workload. [Furniture and consumer contracts](../../../AI-Ready%20Technical%20Specifications/current-functionality/room-management/classification.md)

[![One footprint and its furnishings feed recipe selection, weighted score and settlement eligibility before the committed state is read.](../../assets/illustrations/13-room-classification-outputs.svg)](../../assets/illustrations/13-room-classification-outputs.svg)

*Conceptual relationships from static evidence, using a synthetic room recipe. HUD visibility and refresh are separate consumer decisions.*

[Research method and evidence labels](../research-method.md) · [Attribution](../../../ATTRIBUTION.md)

# How to update rooms efficiently in a voxel game

Picture a player furnishing a small workshop. To the player, moving a chair is a quick action. To the simulation, it can change the answer to a bigger question. Which region counts as a room, what can a resident do there, and when should the new room type become visible? That tension between immediate editing and dependable simulation drove this part of the research.

**Statically verified · Dragon Quest Builders 1 on Steam PC, build 20265588.** [AI engineering handoff](../../../ai/current-functionality/room-management/README.md) · [Independent room designs](../../potential-improvements/room-management/README.md)

## A doorway makes discovery local

The sides of a placed door give the system places to start. The game picks an open tile on one side and explores horizontal neighbors at the door's height. A column stops the search when both sampled levels qualify as wall. A short pillar can remain in the footprint while a two-block-high pillar leaves a hole. Diagonals test the destination directly, which makes a diagonal gap enough to leak into the surrounding world.

| Sample | Wall at this column | Low obstacle |
| --- | --- | --- |
| One block above the search plane | Qualifying block | Air |
| At the search plane | Qualifying block | Qualifying block |
| Flood can pass through the column | No | Yes, subject to the other rules |

A shape still must respect its size bounds and door aperture, avoid overlap with another room, and contain an authored qualifying part. Continuous flooring is absent from the geometry gate. A chair and a floor block can change classification or score in different ways. The reference allows 4–100 traversable cells and spans up to 32 on each horizontal axis. It separately limits how far candidate cells can be from the seed and holds 50 live rooms per active manager. [Exact bounds and geometry rules](../../../ai/current-functionality/room-management/geometry.md)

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

**Owner-reported, qualitative.** Furnishing changes can visibly change the room classification after a delay. **Unresolved.** No timed gameplay experiment isolated geometry, result waits or HUD refresh as the dominant cause. [Scheduling and latency details](../../../ai/current-functionality/room-management/lifecycle.md)

## A room can stay the same room after an edit

A room record holds an irregular footprint, an entrance and a classification. A working version can change while residents continue to read the live version. If the old and new footprints are a reciprocal one-to-one match, the manager can keep the live slot. If one room splits into two independently valid components, that relationship becomes ambiguous and the old numeric slot can be reused. An NPC holding a slot and expected category can then face a stale-target case. The in-play outcome remains **Unresolved**.

**Inferred rationale.** Compact masks let queries look up a room without flooding again. Live/work separation makes incremental processing practical. A small fixed pool also makes work and memory easier to bound. The tradeoffs are a hard capacity, duplicated state and weaker identity than long-lived work may need. Large worlds or frequent edits in one room can justify generation-checked IDs, per-room dirty work and geometry/content revisions. [Design tradeoffs](../../potential-improvements/room-management/README.md)

The room type, settlement eligibility, score and title are different outputs. The reference can evaluate them independently. That is the decision I would carry into a design review. Keep the region that simulation shares separate from its presentation, then choose a discovery and scheduling strategy that fits the workload. [Furniture and consumer contracts](../../../ai/current-functionality/room-management/classification.md)

[Research method and evidence labels](../research-method.md) · [Attribution](../../../ATTRIBUTION.md)

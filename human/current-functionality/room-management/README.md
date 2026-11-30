# How to update rooms efficiently in a voxel game

The reference design combines door-seeded geometry, bounded review and a committed room registry. These decisions help separate edit cost from the speed of the building interface.

**Statically verified case study · Dragon Quest Builders 1, Steam PC build 20265588.** Use this case study to reason about edit cost, room identity and how consumers read state in a mutable world.

[AI reference](../../../ai/current-functionality/room-management/README.md) · [Independent room designs](../../potential-improvements/room-management/README.md)

## From a voxel edit to a published room

```mermaid
flowchart TD
    A["Edit blocks or parts"] --> B["Accumulate changed bounds"]
    B --> C["Recheck room geometry"]
    C --> D["Review objects and classify"]
    D --> E["Commit live room"]
    G["Nearby door discovery"] --> C
    E --> F["NPC reads room and entrance"]
    E --> H["HUD samples room state"]
    classDef work fill:#173d52,stroke:#70b8d6,color:#ffffff
    classDef published fill:#38522d,stroke:#a6c18d,color:#ffffff
    class C,D work
    class E published
```

Nearby door discovery also feeds the geometry checks. The HUD reads committed state on its own update path.

## Lifecycle and geometry

A settled room starts from a placed entrance. A door side seeds a horizontal search at the doorway’s level. A cell blocks the search when both sampled vertical blocks qualify as wall. The search examines eight neighbors and uses separate visited and wall masks. It tests diagonal destination cells directly. A diagonal-only opening can therefore connect two otherwise separated areas. Padding, doorway-side checks, overlap checks and a qualifying placed-part flag contribute to validation. The examined geometry uses a horizontal footprint. Continuous flooring is absent from that gate, and the furnishing review scores surfaces separately.

This conceptual cross-section shows how two sampled levels determine whether a column blocks the flood.

| Sampled level | Wall column | Traversable column |
| --- | --- | --- |
| One block above the search plane | Qualifying block | Air |
| Search plane at doorway height | Qualifying block | Air |
| Flood enters the column | No | Yes, if the other search rules allow it |

| Bound | Shipped Steam PC build |
| --- | ---: |
| Hard-coded live slots per active room manager | 50 |
| Configured traversable cells per footprint | 4–100 |
| Configured span on each horizontal axis | 1–32 cells |
| Configured insertion distance from the seed | ±32 per horizontal axis |
| Hard-coded spatial queue capacity | 200 entries |

A room record retains its local footprint, entrance side, type, score, and eligibility. The manager keeps live and working copies. Matching geometry is related by shared cells on the same floor plane. Reciprocal one-to-one relationships can keep the live slot through an edit. A split or merge branches the relationship and can allocate new/reused slots. A failed recheck first marks destruction. The shipped grace setting is zero seconds, and the next failed recheck can remove the room.

## Edits and classification

Block and part edits merge into one pending world-space region. A recurring manager cycle snapshots that region, rechecks relevant existing door sides and discovers nearby doors. An ordinary furnishing edit can run through geometry before content review. Affected content is rescanned by footprint and normalized into a histogram. Recipes allocate quantities against requirements, can use category/rank substitutions, and compete by base score. Higher score replaces the incumbent, so equal scores retain the earlier match in the traced traversal. The recipe score and the final weighted room score are separate values.

Each manager call can advance one active phase, with time and result-state gates. Cursors resume expensive work across updates. Discovery, traversal, linking and review use stage-specific budgets near 1,000 weighted work units. Nearby unchanged rooms can receive a geometry recheck. Distant untouched rooms generally avoid the flood but still incur registry bookkeeping. A position lookup uses committed rooms. NPCs consume slots, door locations and capabilities. Town eligibility gates contribution where settlement progression is enabled and town-wide bonuses take the maximum supported parameter per type. A UI agent samples committed room information separately.

## Design decisions embodied by the system

The door is a discovery anchor and a useful movement target. The footprint answers location questions without searching the world on every query. Keeping a live view and a working view lets classification span several updates while consumers keep a stable view. The same cycle also incurs overhead for unchanged rooms. These tradeoffs are **Inferred** from the recovered structure.

**Unresolved.** Static evidence does not quantify player-visible latency or enumerate how every furniture encoding contributes to the histogram. Treat the documented limits as properties of the reference title.

## Resident integrations

The case study stores a room index and expected category on the action. A surviving room can retain an already-pending output. A retired slot can later represent another room. See the [NPC chapter](../npc-lifecycle/README.md) for the case study and a link to independent identity and invalidation designs.

## Evidence and scope

[Research methodology and verification labels](../../../human/current-functionality/research-method.md). Recovered facts in this chapter are static unless individually qualified. No runtime result is claimed.

## Authorship and methodology

David Guffey directed the AI-assisted research as Technical Design Consultant. [Authorship and attribution](../../../ATTRIBUTION.md)

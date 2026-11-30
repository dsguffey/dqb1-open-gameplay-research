# Voxel rooms, NPC decisions and deferred production

**Illustrated research summary · v0.1**

A player moves a chair. The room may receive a different classification, an NPC may be on its way there, and the HUD may still show the previous result. Dragon Quest Builders 1 on Steam PC is a case study in keeping those responsibilities separate while a world changes.

```mermaid
flowchart TD
    A["Placed door and world edits"] --> B["Find or recheck the footprint"]
    B --> C["Review objects and classify the room"]
    C --> D["Commit a room record"]
    D --> E["NPC reads room and entrance"]
    D --> F["HUD samples the committed result"]
    E --> G["Qualifying activity may schedule output"]
    G --> H["Later clock update attempts delivery"]
    classDef decision fill:#173d52,stroke:#70b8d6,color:#ffffff
    classDef committed fill:#38522d,stroke:#a6c18d,color:#ffffff
    class B,C decision
    class D committed
```

*The diagram combines the inspected room-update path with one room-bonus production path. A door seeds the room search. Edits can request rechecks of existing rooms. The HUD and NPCs read committed rooms independently. An eligible NPC activity can schedule a later delivery to storage.*

## How a voxel game recognizes rooms

The inspected manager searches from the door at a fixed height, stores a compact footprint, and breaks room work into bounded phases. A furniture change can trigger both a geometry check and content review. A developer with bigger settlements or frequent furniture edits can compare this design with a deduplicated work queue and separate geometry and content invalidation. [Room case study](room-management/README.md) · [Independent room designs](../potential-improvements/room-management/README.md)

## How settlement NPCs work in editable terrain

Residents choose activities with state and time guards. Their movement controllers can fall back from direct steering to incremental voxel search. One qualifying furniture action can schedule a room reward for later delivery. Its pending output survives an in-memory backup and restoration, while the inspected disk room format omits it. [NPC case study](npc-lifecycle/README.md) · [Independent NPC designs](../potential-improvements/npc-lifecycle/README.md)

The findings are from AI-assisted static analysis of **Dragon Quest Builders 1, Steam PC build 20265588**. Player-visible latency and the behavior of fully unloaded actors remain open. **David Guffey, Technical Design Consultant**, directed the research and evaluated design alternatives. [Research method](research-method.md) · [License and attribution](../../ATTRIBUTION.md)

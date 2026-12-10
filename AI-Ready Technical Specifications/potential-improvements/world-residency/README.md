# Independent streamed voxel world design

**Proposed improvement.** This baseline keeps rendering, logical data, collision and simulation separately schedulable. It is a design for an original game, including a version for worlds too large to keep mapped gameplay data active. [Reference world behavior](../../current-functionality/world-residency/README.md)

## Define the residency contract

| Layer | Owner and identity | Default policy |
| --- | --- | --- |
| Persistent world | Storage owns stage/region key, generator/save version, edit journal and durable revision | Authoritative for data that must survive unloading. Eviction and save are separate operations. |
| Logical region | Residency manager owns region key, generation, state, coherent terrain/parts snapshot and logical revision | Prioritize around active simulation interests. Keep explicit handles for work that needs it. |
| Collision | Collision service owns derived representation and dependencies, tagged by region generation and source revisions | Ready only for a coherent snapshot or an immediate published edit overlay; unknown at unresolved seams. |
| Rendering | Renderer owns handle, mesh revision and visibility | Can allocate later or evict earlier. Render readiness does not control gameplay queries. |
| Simulation | Room manager, actor scheduler, clock and production own distinct records and subscriptions | Active physical actors require usable simulation data and collision. Dormant actors use explicit retained state or bounded coarse work. |

Pick grid dimensions and a coordinate rule. A workable baseline uses horizontal fixed-size grids with floor division for signed world addresses and matching nonnegative local coordinates. If vertical streaming is needed, add a vertical grid axis. Keep logical coordinates stable through floating-origin or presentation rebasing. Use one region key format for save, neighbor dependencies and interest. Keep stage or world generation separate so a handle from an old stage cannot address a new one.

Use a [bounded replacement transition](transition-restoration.md) for an explicit administrative reset. That design suspends interactive simulation, stages the replacement and restores actors and ownership around one coherent world/collision commit.

Expose checked reads as **Out of world**, **Unavailable** (including missing relevant neighbor or collision pending), or **Available** with a typed result and snapshot revision. Available results distinguish empty, block, shape, part and collision semantics. Subsystems can apply different policies to out-of-world and temporary unavailability. Batch region access under immutable views or short pins. Workers use generation-tagged handles rather than shared mutable cursors or raw pointers to recyclable storage.

## Request, prepare and publish

1. Collect interests from the player, camera, active actors, shared rooms and explicit transitions. Distinguish visual demand from needed collision and simulation demand. Use separate entry and exit thresholds. Default to predicting a short lead in the direction of movement and including seam dependencies for relevant region edges. A teleport replaces the spatial interest set and raises generation of obsolete requests. A queue key combines stage, region and desired readiness level.
2. Coalesce work for each key and upgrade demand without enqueuing duplicates. Prioritize current collision safety and required startup, then nearby visible data and speculative work. Within a class, combine distance or deadline with an age term. Reserve a bounded share for older work and for saves/eviction; otherwise continuous movement can starve old repairs or durable writes. Track request age, cancellation, failed I/O and budget saturation separately.
3. Schedule I/O, generation, collision builds and main-thread publication with separate concurrency and memory limits. Use bounded queues and resident-memory accounting. If the soft limit is crossed, shed speculative visual work first and later evict distant unpinned regions. Under a hard limit, defer noncritical requests or transition safely. Do not invalidate live handles to meet a memory number. Time out inactive pins and return explicit cancellation or unavailable outcomes.
4. Read a saved base or regenerate the correct version. Replay durable deltas in revision order, validate headers and coordinates, and initialize terrain, authoritative parts and lookup indexes. Compute collision locally and reconcile neighbor stamps or edge facts. A region can expose logical reads before complete collision if consumers see the distinction. Boundary-dependent reads remain unavailable until their required data is published.
5. At commit validate the request and region generation, source/dependency revisions, dirty overlays and stage. Discard obsolete work. Publish a coherent snapshot by atomic swap on the simulation boundary. Signal data-ready, collision-ready or revised separately. Render consumes the published backing and can build visuals on another budget. Dropped or reordered events are recoverable by re-reading a committed revision.
6. On departure, mark logical data retiring, reject new readers, finish or cancel bounded pins, and move dependents to their safe state. Persist dirty data before releasing it, or keep a durable journal from which this exact revision can be recovered. Invalidate neighbor seams and bump generation before reusing a slot. A read on a stale handle fails instead of seeing another region. A render-only release leaves logical and simulation lifetimes unchanged.

Use a save watermark or atomic commit per durability unit. Save metadata references only a complete snapshot/journal revision. A later worker cannot overwrite a newer edit with an older snapshot. Failed persistence retains the last complete revision and retries dirty data with bounded memory and backoff. Multi-region changes either commit together or have a replayable operation ID and explicit completion state. A render cache can be rebuilt from world data after reload.

## Mutations and dependency maintenance

Give the world authority a revisioned edit transaction covering old and new cells and affected region keys. Emit dependency facts for boundaries, object footprints, and collision along swept edges. For normal voxel edits, update a small collision region inline or publish an authoritative narrow overlay while rebuilding. Consumers see either the updated collision or explicit unavailable. Rebuild only derived regions that depend on the edited data, including neighbor edges. Recompute aggregated collision contributions where overlap matters. A visual update can lag without reopening a blocked route.

[Room, actor and production policies](simulation-contracts.md) specify consumer responses. [Existing integration walkthrough](../integration.md) specifies the base transaction sequence.

## Acceptance cases

- Oscillate around a boundary. Entry/exit thresholds reduce churn. Move suddenly and confirm stale jobs cannot publish over newer interests or a stage generation.
- Saturate I/O, collision jobs, dirty saves and main-thread commits. Check per-frame work, queue watermarks and maximum request age. Ensure critical collision and durability receive service.
- Save a region while editing it again, then crash or replay after a failed write. Recover a complete durable revision and reapply pending changes exactly once.
- Place an object spanning two regions. Unload and re-enter one side, then replace the object. Rebuild only affected contributions and reject references from the old generation.
- Evict visual state while holding an active actor/room pin. Gameplay reads continue. Remove collision readiness while keeping a mesh. The HUD can show a mesh while physical consumers safely wait or fail.

For small finite stages, stage-backed terrain and a separate render cache can remove entire classes of gameplay availability failures. The larger design adds state, persistence complexity, testing surface and memory accounting in exchange for bounded resident gameplay data. [Human design discussion](../../../Gameplay%20Design%20Insights/potential-improvements/world-residency/README.md) · [Attribution](../../../ATTRIBUTION.md)

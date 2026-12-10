# Designing bounded environmental propagation

**Proposed improvement.** For shallow pools, store fluid kind in its own cell layer. Give the stage a configurable band of supported elevations and an explicit sea boundary. Start with deterministic four-way spread within a layer and opt-in vertical edges. Decide separately whether disconnected water remains, drains as a component or follows a volume simulation. A starter implementation can leave it in place and provide an explicit drain tool.

## Choosing the storage and simulation model

Keep these choices independent. Storage determines which question a world query can answer efficiently. A ruleset determines where medium can move, and its scheduler determines how much work runs in a tick. A renderer consumes a stable snapshot. All four options below can expose the same point query and typed edit event. These are **proposed independent designs**.

| Architecture | Memory and lookup | Propagation and rendering | Persistence, consumers and complexity |
| --- | --- | --- | --- |
| **A. Expanded dense fluid layers** | A packed 32 × 32 plane costs 512 bytes per grid. Space is proportional to supported elevations across allocated grids. Point reads require a bounds test and indexed load. | Keep a fixed number of neighbor probes per dequeued cell. A renderer can consume contiguous slices plus a border, ideally limited to dirty sections. Rebuilding the whole vertical band scales with its height. | Version the band origin and length. Coordinate-based consumers keep their interfaces. The smallest extension when the design only needs a few more layers. Empty reserved planes still take memory and can cost time on full copies. |
| **B. Sparse fluid storage** | Allocate a packed plane, slab or subchunk only when first populated. A directory check precedes the local index. A known mapped grid with no overlay is dry, while a map that is unavailable has a different result. Plane payload is 512 bytes per occupied plane plus indexing and allocation overhead. | Queue only candidates, check dry neighbors without allocating, and allocate after an accepted write. Render occupied sections plus a border. Take care when creating, freeing or rebuilding the last occupied plane in a section. | Persist occupied sections and bounds with deterministic section keys. Consumers can use unchanged queries. Good for rare roof pools or waterfalls at arbitrary elevations. Adds allocation, section lifetime and seam bookkeeping. Dense occupation can cost more than dense arrays. |
| **C. Unified voxel representation** | Reserve existing voxel type values for fluid where solid and fluid are mutually exclusive. Extra base payload can be zero if the existing encoding has room. Widening from one byte to two adds 64 KiB per full 32 × 32 × 64 grid. Coexistence with fixtures or partial shapes can require additional data. | Read the same cell for obstruction and medium, then use medium-specific neighborhood rules. Keep translucent fluid surfaces or effects in their own mesh pass. A unified cell does not make an ordinary solid mesh adequate for fluid. | An existing voxel save path can carry committed type once its schema and semantics are versioned. Audit every terrain consumer that treats a nonempty voxel as solid, room material or support. Appropriate when starting with a material registry that exposes independent collision, capacity and rendering traits. Retrofitting assumptions can dominate the work. |
| **D. Hybrid representation** | Store the common fluid kind in voxel data, with sparse source, level, falling-flow, direction or rendering state as needed. Cost depends on the voxel encoding and the fraction of cells with metadata. A simple read can avoid the metadata lookup. | Use a bounded queue over world cells. Read specialized state for flow or surface shape only where needed. A waterfall can use vertical flow flags and a surface derived from committed neighboring cells. Avoid running a second simulation from renderer state. | Define one owner for committed type and an atomic write contract for state that changes gameplay. Persist durable source and level records when they cannot be derived. Rebuild transient render state. Supports richer behavior but adds synchronization, migration and debug cases. |

For a bounded settlement with shallow pools, start with A and a small configurable band. For occasional water features at arbitrary elevations, use B with packed planes and omit empty sections from storage. Choose C when the world's material model already treats medium, collision and occupancy separately. Add D when a concrete requirement needs flow level, source ownership or explicit in-air streams. Full-height dense storage across 700 grids consumes 21.875 MiB of array payload with four-bit cells. For an illustrative 700-grid map with only 200 populated planes in total, sparse plane payload is 100 KiB before indexing and overhead. This is a worked example with original inputs, not a reference occupancy estimate or performance benchmark. [Recovered capacity calculations](../../current-functionality/dynamic-environment/fluid-architecture.md)

## Service contract

- Terrain edits publish openings and closures after commit. Source placement publishes authorized fluid kind and coordinate. A bounded queue stores generation, coordinate and proposed fluid kind. Deduplicate on generation and coordinate, and resolve competing kinds using a stable priority or a declared reaction. Coalesce repeat edits and retain the most recent committed world revision to recheck.
- Use a configurable budget of popped work items and a constant neighbor count. A starter rule uses four horizontal neighbors plus one downward neighbor, with upward spread disabled. Enqueue an eligible lower cell for a later pop. Explicitly opt into upward connectivity or a pressure rule if the design needs it. Bound enqueue attempts by the same fixed degree. Avoid recursive fills or whole-column walks inside a pop.
- A candidate can be stale, already satisfied, blocked, temporarily unavailable or permanently outside the stage. Drop stale, blocked and satisfied entries after checking the current world revision and medium policy. For temporarily missing logical data, defer to a per-region waiter and resume on readiness. Drop work permanently outside the stage. On saturation, retain a region flag and a bounded cursor so recent work can be rediscovered without a full-map scan.
- Evaluate displacement or medium restrictions using shared world data. Apply changes as one batch with an explicit typed change set. Navigation or room recognition subscribes only if its declared contract depends on the medium. Rendering can lag. Crop clocks query the committed fluid layer.
- Dirty the affected render section and any neighbor that samples its border. Deduplicate mesh requests by section and reject completed meshes with stale revisions. Give scanning, mesh emission and upload their own budgets. Derive collision or gameplay hazard policy from committed medium. Treat detailed water surfaces and optional mesh colliders as separate products.
- Save world fluid and either save the frontier with the same generation or rebuild from durable sources. Save durable source identity only when play depends on it, for example explicit drainage when the last source serving a pool is removed. A replacement retires frontier entries from the old generation. Revalidate candidates at retained edges after the replacement becomes queryable.

```mermaid
flowchart TD
    accTitle: Proposed fluid ownership and work budgets
    accDescr: Terrain and source edits queue bounded fluid work. The worker commits medium for queries and saves. Dirty render regions rebuild on a separate budget.
    edits["Terrain and source edits"] --> work["Bounded neighbor work"]
    work --> state["Committed medium"]
    state --> queries["Gameplay queries"]
    state --> save["Save checkpoint"]
    state --> dirty["Dirty render regions"]
    dirty --> mesh["Separate mesh budget"]
    work --> save
```

The diagram shows the variant that persists pending work with the committed medium. Test coordinate queries, scheduler behavior, and render publication separately.

## Acceptance scenarios

| Original scenario | Expected proposed behavior |
| --- | --- |
| Open a seam next to a fluid cell | Adjacent mapped cells can fill across the seam without a render handle. |
| Close an opening before its pending item runs | The queued request leaves the new solid cell intact. |
| Queue work in a temporarily unavailable region | The region waits and resumes when logically ready. |
| Replace a region with a pending frontier | Old-generation work does not mutate the replacement. |
| Save midway through filling a synthetic basin | Reloading the saved frontier resumes the same end state. |
| Drain a plant's cell before daily growth | Growth checks the committed medium and follows its profile. |
| Fill a raised basin over a dry region | The chosen storage policy allocates only its promised extent, and the supported height is checked before any write. |
| Open a vertical shaft during horizontal fill | Downward work enters the queue with the same pop limit. The renderer can display the column after its own dirty section work. |
| Remove the last wet cell near a section boundary | A sparse store can reclaim an empty plane after the edit commits. Both sections see the seam change and rebuild as needed. |

[Reference fill behavior](../../current-functionality/dynamic-environment/README.md) · [World transition restoration](../world-residency/transition-restoration.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

[Comparative gameplay and storage evidence](../../../DQB2%20Gameplay%20Evolution/fluid-evidence.md)

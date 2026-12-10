# World coordinates, data lifetime and render work

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** [Residency overview](README.md) · [Collision and world queries](collision-queries.md)

## Coordinate and data model

A stage supplies X/Z dimensions and a centered horizontal world origin. Ordinary position conversion subtracts that origin and converts to block coordinates. The inspected conversion truncates and adds a small positive tolerance to the height input. A checked query rejects an invalid address. For nonnegative X/Z block coordinates, divide by 32 for the grid coordinates and take the remainder for local X/Z. Height stays in the same record. Multiply grid Z by the stage's grid width and add grid X to address the mapping.

| Record | Contents and lifetime |
| --- | --- |
| Stage grid map | Row-major horizontal coordinates with an unmapped sentinel or an index into backed grid records. Capacity is 2,304 map entries. Actual stage dimensions and mapped footprint vary. |
| Backed grid record | One 32×32×64 grid, associated block and fluid arrays, placed-part ownership and derived collision. The stage can map up to 700 records. Dense creation can fill a rectangle. Sparse creation supports holes and rejects already-mapped cells or exhausted records. |
| Backing for a mapped grid | Dense 65,536-byte block storage, separate 1,024-byte fluid backing and placed-part records. The runtime block record binds to this stage/save backing. |
| Render cache | Separate pool of 800 entries. An assigned handle represents presentation state, with its own dirty update and culling. The underlying grid is queryable without a handle. |
| Regional metadata | Biome and area membership serve terrain generation or area rules and have their own addressing. They do not replace the grid mapping. |

## Initialization and stage changes

- **New world or explicit regeneration.** The generator can execute as staged coroutine and worker work. It sets stage dimensions and maps the grids it needs. Generation jobs use ranges of backed records. There are alternative dense and biome-based generation paths. Full initialization and teardown can reset the map and clean the grid-owned state. Stage reconstruction does not require the player to approach each mapped grid.
- **Load.** The outer world initializer waits for game-data readiness, then calls a synchronous logical world load. The loader restores the map from the saved stage state and binds records to backing arrays. It clears used collision records before rebuilding them, allowing the later part pass to stamp occupied cells across valid adjacent grids. A render handle can still be absent when the logical record becomes useful. The saved world data and committed room records have separate save hooks.
- **Explicit area rebuild.** The representative reset keeps mapped backing, retires selected rooms, relocates eligible live residents and mutates selected terrain through ordered jobs. The event pauses ordinary simulation, waits for game-manager readiness, then completes its presentation and releases its own suspension. The collision bits change as eligible block and part writes run. [Explicit replacement sequence](area-replacement.md)
- **Absent data.** A valid address in the rectangle can lack a mapping. Checked gameplay queries return their missing-value defaults. The inspected ordinary render pass does not fill that logical hole, and its eviction does not write modified terrain to disk. During in-place replacement, a mapped address can instead return current intermediate data. Exact in-play observations on those paths are **Unresolved**.

## Render residency and deferred work

1. On the ordinary world post-update path, select the current player or camera position. Camera mode/state or an unavailable eligible player can use a camera-derived center. Graphics settings and vertex pressure influence the effective radius. One normal branch adds 45 world units under a camera-state condition. The pressure-limited branch can hold a reference position and reconsider the limit after movement greater than 32 units under its other checks. These decisions apply to render residency.
2. Check mapped grids against squared horizontal distance from their centers. The normal pass checks releases before new allocations. An existing handle survives a buffer of 16 world units beyond the allocation radius. A missing handle can be tried on a later pass. The availability check tests the stage mapping separately. An unmapped coordinate can still feed a separate water presentation path.
3. Initialize or terminate pooled render records as needed. Dirty render-block and render-part lists are collected and prioritized. The comparator handles an additional render state before checking distance. In the inspected block pass, at most four selected render grids advance per manager call. A separate parts pass processes its selected candidates. Geometry/render production and visibility can therefore lag allocation.
4. The next pass uses the updated position. A camera displacement greater than 25 units sets a render-manager flag. The exact visual catch-up time and the full set of consequences of that flag remain **Unresolved**. A worker grid update delegates to render handle helpers too. These do not establish per-region gameplay I/O from player movement.

The 700 and 800 limits belong to different pools. A shortage of render handles does not make a mapped block query fail. The static caps do not establish actual memory use, normal per-frame time, or the user-selected effective view distance.

## Verification scenarios

- Change the streaming center across the allocation and release radii while holding one mapped grid's data constant. Verify separate handle lifetime, terrain reads and collision results.
- Warm a queue of dirty render grids and move the camera. Confirm the block phase advances only its scheduled slice. Test eviction before a pending visual update and verify that reallocation can reconstruct from current backing data.
- Load stage backing that contains a part straddling a mapped seam. Bind both grid records before rebuilding collision. Verify both halves become usable even if only one has render state.
- Compare a coordinate outside the stage with a hole inside a sparse stage. Neither supplies a logical grid. Ordinary render allocation cannot create either one as gameplay data.

[Research method](../../../Gameplay%20Design%20Insights/current-functionality/research-method.md) · [Attribution](../../../ATTRIBUTION.md)

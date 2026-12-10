# Voxel collision, seams and unavailable data

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** [World layout](world-lifecycle.md) · [Gameplay consumers](gameplay-integration.md)

## Stored inputs and derived occupancy

Terrain and fluid have separate backing storage. The dense terrain byte for a voxel is addressed by local X, then local Z, then Y. A part has an anchor and an owning grid record. Its footprint can cross a grid seam. Local part queries can use an occupancy index when one has been built and can also search recorded anchors. The reference caps an owner grid at 1,024 part records.

Coarse collision packs local X into bits of a 32-bit word for each (Y, local Z) row. A full 32×32×64 grid uses 8 KiB of bit data. A rebuild samples authored block collision rules and adds qualifying placed-part extents. A part cell across a valid seam is stamped by its world coordinate in the neighbor record. Specialized terrain, part and actor checks can refine the bit using shapes, slopes, clearance, hazards and interaction state. A room's wall test reads block types independently of the collision mask.

## Query path and missing-data results

| Read | Addressing and result | Missing-data consequence |
| --- | --- | --- |
| Logical grid | Validate stage coordinate and resolve mapping entry | Checked lookup returns no record. Use this layer to distinguish a missing map entry from present empty terrain. |
| Block ID | Validate voxel, resolve its grid and read local byte | Checked reads can return zero for missing or invalid address as well as for empty space. |
| Part at voxel | Resolve the relevant grid and check its block/part occupancy representation | A missing grid or no matching part returns no usable part. Render models are irrelevant to this query. |
| Coarse collision | Resolve logical grid and query its local occupancy bit | Absent mapping can return false. False alone does not establish an available, safe or supported destination. |
| Padded grid accessor | Gather mapped grids intersecting a clamped rectangle and find the owner of each queried column | Up to 81 records. A sample outside the accessor coverage can return zero even if its stage grid exists. It neither requests nor pins data. |

Some direct internal paths assume valid mappings or handles. Use the checked contract for bounds and missing-case tests. A mapped neighbor can be read even without a render handle. An unmapped neighbor gives the API's missing result. Querying an adjacent grid is distinct from increasing the search radius or opening a part.

## Edit propagation

1. A normal block edit writes the world backing. On eligible paths the same call recalculates that cell's coarse collision bit. Certain special block markers bypass this direct bit update. Part placement owns the marker and footprint writes and its collision updates. Part removal processes its affected cells.
2. A whole-grid rebuild is also used on load and for certain area or backup restores. The load path clears the relevant collision arrays as a group before repopulating them. A restored block or part can affect a neighbor even when its visual cache is absent.
3. Presentation uses dirty flags at affected render handles, including geometric neighbors reached through an edit dependency table. No handle means no dirty flag on that record. Reallocation reconstructs its visuals from current data. Collision on ordinary eligible writes does not wait for that render work.
4. Room bounds notification drives a separate deferred room cycle. Navigation probes live data in search and traversal. This trace did not establish a world-edit broadcast to every route or a path generation tied to rendering.

## Verification scenarios

- Query local X=31 and the next world column at X=32. Confirm they resolve to different grid rows with independent handles. Place an eligible multi-cell part across the seam and observe both collision contributions when both grids are mapped.
- Compare a present empty voxel, an unmapped column and a mapped column omitted by a narrow accessor. The low-level results can coincide. An independent implementation can expose separate available-empty and unavailable results.
- Edit a blocking voxel before any render rebuild. A subsequent coarse read reflects the new eligible collision bit. Verify deferred room reclassification and render update separately.
- Clear and rebuild a neighborhood that contains an object spanning two grids. Rebuilding one grid must not erase other contributions. Shape details of every overlapping or rotated reference part remain **Unresolved**.

The representative [area replacement](area-replacement.md) clears selected cells and updates collision while rebuilding mapped data in place. The checked query path still addresses current backing during that work. Generator completion and manager readiness govern the transition, while the query result itself carries no transition state.

[Independent collision and residency design](../../potential-improvements/world-residency/README.md) · [Research method](../../../Gameplay%20Design%20Insights/current-functionality/research-method.md) · [Attribution](../../../ATTRIBUTION.md)

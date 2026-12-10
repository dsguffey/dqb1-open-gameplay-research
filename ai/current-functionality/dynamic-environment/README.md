# Edit-driven inland fluid propagation

**Statically verified** for Steam PC build 20265588. This is the scheduled inland fluid fill and its recorded dependencies. The sea is a separate world query used when admitting and seeding requests. No general fluid velocity, pressure or conserved volume state is present in the traced scheduler or cell representation.

## Representation and lifetime

Each mapped horizontal grid has a separate fluid buffer for two low vertical layers, at heights one and two. Every fluid sample is a four-bit type. A 32 by 32 grid therefore uses 1,024 bytes for fluid, separate from its dense terrain, placed parts and render handles. Saved world backing retains committed fluid even when a visual grid is evicted. Pending work uses coordinate plus fluid block type, with 512 saved slots. Fluid load setup clears the working queue and restores saved requests up to the first empty slot or the capacity. Save/load atomicity and full-queue eviction policy remain unresolved.

## Scheduled propagation

1. Eligible low terrain removal checks four adjacent columns and the other low layer for fluid; an adjacent sea column can seed a water request. The removal callback is a producer of flood work. Eligible part creation can also submit an explicit source through the object layer.
2. On a positive-elapsed update, the simulator takes the smaller of sixteen and the queue count at entry. Newly discovered work does not increase that budget. It checks whether the coordinate can accept fluid before an ordinary write.
3. Admission rejects sea columns and already occupied fluid cells in the mapped fluid layer. It applies ordinary terrain-type exceptions, including allowed fixture-marker and special terrain cases. The inspected predicate uses ordinary world defaults after a missing mapping instead of returning a separate pending state. This does not prove a missing grid can hold a successful write.
4. A successful write uses world block mutation and checks four same-height neighbors, queueing candidates that pass eligibility. The worker also tests the alternate height in the same column, even when the primary destination was rejected. An eligible alternate cell can be written immediately and produce its own horizontal candidates. A single pop can therefore change two cells. Terrain writes can clear existing fluid through the block-grid path. No reference claim is made about removing water by disconnecting a source.
5. The world edit uses logical grid lookup, not current render residency. Rendering is dirtied by the world path. Crop growth reads the saved type directly at the plant. The checked flood worker has no direct room or navigation notification. A particular room definition may still read environmental data through its own lookup. The traced branch for the hot-spring type also signals a simulator update.

## Engineering implications and open boundaries

Queue entries describe work, not committed water. Enqueue-time and execution-time checks protect against some stale requests. The fixed work slice limits pops, including rejected work, and one pop can write in both supported layers. Backlog and visible latency can vary with fill area and occupied targets. Actual duplicate suppression, queue overflow, invalid coordinates, and recovery from missing logical mappings require further evidence. Path traversal over fluid, room classification during a fill and operation order during area replacement were not resolved. [Environmental growth consumer](../agriculture/README.md) · [World backing and render residency](../world-residency/README.md) · [Proposed fluid service](../../potential-improvements/dynamic-environment/README.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

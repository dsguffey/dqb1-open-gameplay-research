# Why inland fluid has two supported heights

**Statically verified** for Steam PC build 20265588. The ordinary inland representation supports world Y=1 and Y=2. The terrain behind it spans 64 cells vertically. A shallow, typed overlay gives edits, crops, collection and hazards one committed world state and keeps inland filling independent of visual residency. The overlay stores neither partial fill level nor direction, velocity or per-cell source identity. See the [propagation and consumer handoff](README.md) for the queue and its gameplay entry points.

## Allocation and vertical mapping

The stage maps horizontal grid coordinates through a table with 2,304 entries. A mapped entry selects one of 700 logical backing slots. Each slot covers 32 × 32 columns and has a 32 × 32 × 64 terrain byte array, a 1,024-byte inland fluid array, and separate placed-part records. The world save backing constructor creates all 700 fluid arrays for each constructed backing instance. A grid object binds to its slot's arrays by reference. The used mapping count varies by stage. Render handles are separately managed, with a different capacity and lifetime. Their count is irrelevant to the number of fluid backing arrays. [World backing lifecycle](../world-residency/world-lifecycle.md)

A 32 × 32 inland plane occupies 512 bytes. Index first by plane (Y minus one), then by Z row, then by the X pair. Even X occupies the low four bits and odd X the high four bits. A write preserves the other cell in the same byte. The type distinguishes dry and the supported media. The inspected getter returns dry outside the two storage heights, and direct put and remove operations skip the packed buffer there. One world-level fluid-to-block lookup also applies the height rule while unpacking independently. The checked world lookup resolves the horizontal grid and local indices, then uses the height-selected cell. A coordinate lookup is independent of a visual grid. The combined terrain-or-fluid surface query starts one cell below its supplied upper bound and searches downward. It calls the height-aware fluid getter and returns the upper boundary of the first qualifying cell. Its search can cost up to the column height. [World query contracts](../world-residency/README.md)

The general world setter translates a fluid-valued edit into an overlay write at a supported height. It can clear ordinary dense terrain or preserve a placed-part marker. Solid replacement and eligible air writes can clear an overlay cell. Some marker paths preserve it. The fluid branch bypasses the ordinary solid collision-bit setter, and the normal world edit can dirty the current render grid and affected neighbors at boundaries. Use solid support, medium contact and render surfaces as distinct query concerns. These branches do not prove that every arbitrary fluid write and solid collision situation produces a consistent state without its normal admission checks.

| Where the height rule appears | Role |
| --- | --- |
| Backing construction and local copies | Fixed storage length and fixed-length backup copy. |
| Cell helpers and ordinary block mutation | Independent range guards and nibble mapping. |
| Source, removal and propagation | Producers reject heights above two. The worker pairs a candidate at two with the layer below and otherwise probes one above. The final packed write has the stricter Y=1/2 guard. Producer rejection by itself does not define the full valid storage range. |
| Fluid mesh preparation | Fixed three-slice render scratch and explicit scans through Y=2. Local culling, vertex generation and shoreline effects have their own assumptions. |

The traces establish no single setting that drives all these boundaries. The horizontal stage map, general coordinate types, world mutation interface, typed cells, fixed-capacity queue and face emitters remain useful building blocks. The renderer's three-slice buffer includes a bottom slice used by visible sea or boundary treatment. It supplies no third inland storage layer.

## Persistence and replacement

The active world backing keeps the grid map, dense terrain, fluid and placed parts as distinct fields. The PC save writer serializes the fluid arrays in a separate world segment. The reader restores that segment to the save backing, and ordinary stage load binds grid objects to the restored buffers before reconstructing coarse collision. Already wet cells therefore need no new source or propagation to reappear. Save/load separately snapshots and restores pending flood coordinates in queue order. The 512 saved work records are a separate capacity from the fluid arrays. The generic serialization can carry lengths, but the backing allocation, reader assumptions, mapping and local copy sizes would all need an explicit schema and compatibility review before changing those lengths. Compressed file size and temporary serializer memory are unmeasured.

**Explicit replacement.** The representative in-place area rebuild reuses mapped backing. Its cleanup visits the selected columns through all 64 heights and issues ordinary world writes, including air writes. Eligible low cells lose their packed fluid through the regular clear path. A temporary world backup path separately copies exactly 1,024 fluid bytes for a backed grid. Neither routine proves a general drain or universal reset of already queued regional flood work. Frontier survival across every replacement variant, special marker case and exact first post-rebuild fill remains **unresolved**. Ordinary render eviction keeps both world backing and the fluid value. [Representative replacement lifecycle](../world-residency/area-replacement.md)

## Calculated dense payload

These figures use 512 bytes per layer per backing slot. The two-layer row describes the constructed array payload. The other rows are **calculations** for hypothetical layouts using the same pool and four bits per cell. The 64-layer row measures the full terrain address space, Y=0–63, without assuming every coordinate can hold fluid under the game's terrain rules.

| Inland layers | Bytes per slot | Bytes per 700-slot backing | MiB per backing |
| ---: | ---: | ---: | ---: |
| 2 | 1,024 | 716,800 | 0.684 |
| 4 | 2,048 | 1,433,600 | 1.367 |
| 8 | 4,096 | 2,867,200 | 2.734 |
| 16 | 8,192 | 5,734,400 | 5.469 |
| 64 | 32,768 | 22,937,600 | 21.875 |

The shallow representation uses 1/32 of the full-height dense fluid payload and saves about 21.19 MiB per backing instance. The separate one-byte terrain pool accounts for 43.75 MiB of array payload per instance. Actual fluid use may be below the preallocated payload because some mapped cells are dry and some backing slots are unused. Allocation is established by the constructor. Process memory, the number of simultaneous backing instances, headers, save staging and GPU costs are outside these totals.

## Rendering and the cost of additional height

Fluid geometry has a distinct render path under normal render-grid updates. Water, warm spring water, poison and lava have separate render rebuild branches and appearance or material handling. The Unity-facing path stores fluid renderers by grid, material and face direction. Its mesh update can assign a mesh to an attached collider when one exists. Movement and support continue to use their own logical world probes. A render collider's presence does not establish when or where player or resident gameplay uses it.

The water build reads committed local samples plus a one-cell border from neighboring logical grids. The prepared volume uses **3 × 34 × 34** bytes for classification and **3 × 32 × 32** bytes for visible-face masks, or 6,540 bytes of array elements per initialized descriptor before counts, vertex work and object overhead. The classification can distinguish matching water, an occluder such as solid terrain or another medium, and empty space. Its sea and missing-edge cases apply visual boundary rules distinct from flood admission. A top face is suppressed by matching water above. The upper scan slice is treated as exposed at the top. A horizontal side emits when the corresponding adjacent classification is empty, which removes internal seams between matching water cells and hides sides against solid terrain. The inspected water mask emits a top and four side directions. Per-face vertex builders consume those masks and prepare subgrid bounds for culling. The side faces already render exposed depth. A waterfall that follows gravity, narrows as it falls and forms a lower pool needs additional behavior and surface rules. Simple vertical strips could reuse face or mesh infrastructure.

Changing terrain height support alone leaves the three-slice buffers, scans, top-boundary treatment, vertical vertex quantization and shoreline sampling unchanged. Water face positions use a packed vertical coordinate with quarter-cell steps and a special case at the upper inland layer. A full-height design must represent the highest exposed surface, including the top boundary, within its chosen vertex format. Expand and test mesh face counts, bounds, border handling, collider publication and material changes along with the scan height. There is no measured mesh rebuild or draw-time cost.

| Work | Existing bound or dependency | Implication when adding layers |
| --- | --- | --- |
| Flood worker | At most 16 starting requests per eligible call. Each performs two destination checks and up to eight horizontal candidate checks. At the traced branch level this caps work at 32 world-set calls, 160 admission checks and 128 enqueue attempts per call. It includes rejected writes and does not represent elapsed time. | A bounded set of neighbors per popped cell preserves bounded per-call work. Scanning or filling an entire column per pop scales the work with height. The special hot-spring branch signals a separate follow-up after the batch. |
| Frontier and seams | Fixed FIFO, duplicates allowed, newest request rejected at saturation. Mapping uses X/Z and accepts only eligible mapped inland columns. | More reachable cells allow more total work and may create a larger frontier. The same cap can increase latency or leave incomplete fill when requests are dropped. No extra horizontal map entries are required to extend a mapped column. |
| Edits and queries | Direct medium access and nibble update are constant-size operations. Some consumers already scan bounded columns or object lists. | A coordinate query can stay constant-time. Per-edit displacement, dirty region size, source reconciliation and any height scans need their own bounds. A larger medium range does not automatically expand the ordinary coarse solid support map. |
| Meshes and effects | A separate inspected render pass advances up to four dirty block-render grids per call, and a grid may rebuild relevant fluid types. Its fixed-height scans and visible face work are independent of the flood queue count. Other visual work can be scheduled separately. | Dense rescans scale with sampled height and the grid area. Face emission and upload depend on exposed geometry. Give those operations separate budgets. |
| Save and load | Dense fluid bytes, map binding and bounded pending records are separate work. Backup and reconstruction can traverse larger regions in batch. | Increasing dense height increases uncompressed fluid bytes per copied grid. Pending request cost stays fixed while its capacity stays fixed. Compression, load priority and I/O need separate review. |

## Consumer review

| Consumer | What it assumes |
| --- | --- |
| Crops and filtration | Coordinate-based medium queries. A crop checks the local medium under its authored profile. The collection action samples a point and can apply a spatial filtration rule. Expanding the field could expose higher cells to these consumers wherever their other placement or action rules permit it. |
| Rooms | The traced geometry and contents classifiers read terrain and placed parts. They do not sample the packed plane as a general room-membership input. Changes to dense terrain or fixtures can still affect rooms. |
| Navigation and actor contact | The inspected local query can report a fluid danger separately from solid support. Foot effects have their own contact and eligibility rules. The traced pathfinder branch does not inherit the local hazard result as general route policy. Other actor states and exact underwater transitions were outside this trace. |
| Placement | The part validator distinguishes sea and authored medium permissions. It also checks support, occupancy and the item's footprint. Its world-coordinate probes inherit packed reads; a source-producing part separately meets the flood producer's low-height guard. Accepting an object placement does not by itself establish a valid inland fluid write. |
| Sea | The traced inland admission uses a horizontal sea classification from bounds, absent mappings and the base column rule. Extending inland height while retaining that predicate would still reject the entire classified column. A raised inland pool in a coastal or sea column needs an explicit policy. |
| Area reconstruction | Bulk edits use ordinary cell rules within the selected region. The restored stage must also know which queued work still belongs to that world. No generalized source retirement or transition-generation check was established for the reference queue. |

## Evidence and historical context

**Recovered constraint.** Layout, height guards, propagation pairing and rendering all encode the shallow domain. Adding a handful of supported elevations is feasible while retaining the stage map, overlay concept, world queries and scheduled cell processing. It requires coordinated data and behavior changes. Source ownership, general drainage and flowing waterfalls are additional gameplay features.

**Documented context.** PlayStation Japan’s developer interview documents the original’s PS4, PS3 and PS Vita platforms. **Sal Romano’s Gematsu report** on a February 2018 Famitsu developer interview records requests for water to flow from higher places and the team’s desire to reduce hardware limitations in the sequel. The specific DQB1 memory, renderer and CPU tradeoffs remain unknown. [PlayStation developer interview](https://blog.ja.playstation.com/2015/09/19/20150919_tgs2015_dqh/) · [Gematsu’s Famitsu interview coverage · F03](../../../DQB2%20Gameplay%20Evolution/sources.md#f03)

**Inferred rationale.** A 32-fold reduction in the overlay payload compared with a full-height dense field, fewer vertical mesh samples and a small local propagation neighborhood make resource conservation plausible. A four-layer overlay adds about 0.684 MiB to a single backing. That modest change on the recovered PC build would still leave save and rendering work to change. The evidence supports a resource consequence and an engineering tradeoff. The relative weight of memory, performance, gameplay scope and production constraints remains unknown.

[Independent architecture choices](../../potential-improvements/dynamic-environment/README.md) · [Unresolved questions](../../../Supporting%20Resources/unresolved-questions.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

[DQB2 — Gameplay Evolution](../../../DQB2%20Gameplay%20Evolution/fluid-evidence.md)

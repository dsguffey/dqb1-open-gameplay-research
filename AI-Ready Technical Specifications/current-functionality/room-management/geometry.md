# Door discovery and bounded room geometry

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** This page specifies the observed geometric rules. Supply an original table of eligible blocks and parts for a new project. [Room service overview](README.md) · [Independent geometry and invalidation choices](../../potential-improvements/room-management/README.md)

## Inputs, record and lookups

World queries provide parts and occupied cells from logically mapped grids, including grids without render handles. Each door candidate has an anchor, horizontal orientation, width and a selectable side. A footprint records the door and side, search height, minimum X/Z corner, dimensions and occupied interior offsets. A compact bit mask maps local X/Z to membership by row and column. The rectangle is a quick rejection test. The mask preserves irregular outlines and holes. Offsets reconstruct the mask on load.

Strict membership checks an occupied live slot with a recognized type, the X/Z rectangle and mask, and height from one block below the search plane through one above it. Settlement position lookup adds an eligibility requirement and can probe the point plus its four horizontal cardinal neighbors. It can therefore succeed outside the strict footprint. That query padding does not alter the room or how it was flooded. Slot lookup and position lookup are separate interfaces.

## From a door to a footprint

1. The locality scan enumerates parts in loaded 32-by-32 horizontal world grids and then filters their anchors against its discovery volume. An eligible door can be tested independently from either side. Revalidation starts at the saved anchor and side and excludes the record being rechecked from its overlap veto.
2. Resolve the width and orientation. Both end columns just beyond the opening must qualify at the door height and one above it. On the attempted side, the first traversable tile immediately along the opening's face becomes the seed. Another work room occupying the test locations can reject that side early. Missing door data, unsuitable jambs or no open seed reject it.
3. Flood at the door's fixed height using a FIFO and separate seen and wall bits. A wall column has qualifying blocks at both sampled levels. A one-block obstacle alone can still be inside the geometry. Test the eight horizontal neighboring columns. Diagonals check the destination without requiring either orthogonal flank to be open.
4. Stop with failure if an insertion would exceed the search envelope, capacity or traversable-cell limit. The envelope applies to encountered walls as well as interior cells. Exhausting the queue normally yields a candidate to validate. An open enclosure can fail by reaching a bound without an explicit outdoor test.
5. Validate both size constraints and the aperture. On the attempted side, the strip spanning the opening and its two end columns must be visited or wall. Across the opening, a strip position visited as open rejects the attempt, preventing a room from wrapping around its own entrance. With other valid working rooms, reject on actual shared cells after rectangle and relevant overlapping height checks. Some protected building areas veto an otherwise valid result.
6. Require at least one placed part with the authored room-qualification flag in the accepted footprint, sampled at the search plane and one level either side. This is a property of the object definition. Continuous flooring, roofing and measured brightness are absent from these recognition checks. Surfaces are scored during [classification](classification.md).

## Limits and boundary outcomes

| Bound | Reference behavior |
| --- | --- |
| Four through 100 traversable cells | Shipped count filter. Blocked interior pillars and holes do not inflate the count to the rectangle area. |
| One through 32 cells on each horizontal axis | Shipped span filter. Count and span can fail independently. |
| ±32 cells on each horizontal axis from the seed | Shipped insertion bound, using the same width setting. It constrains coordinates, independent of the length of the flood path. |
| ±50 temporary addressing extent and 200 FIFO entries | Fixed scratch bounds. The tighter shipped insertion setting normally applies first. The saved footprint also has room for up to 200 offset pairs. |

A shared door can serve two disjoint rooms if both sides qualify. Two doors into the same component do not need two room records. The stored anchor can disappear and another can rediscover the component on a later pass, depending on loaded coverage, space in the registry and identity reconciliation. Rectangles can overlap without their masks overlapping. Overlap rejection for recognition considers nearby planes, while identity comparison uses equal room planes. A missing grid produces no door and its checked block samples do not qualify as walls. These can enter ordinary recognition failure when a check is selected. [Residency and missing data](../world-residency/gameplay-integration.md) explains the failure and retained-mask cases. Exact in-play open/closed-door outcomes and every multi-cell door encoding are **Unresolved**.

## Verification scenarios for a comparable implementation

- Compare a three-cell footprint with a four-cell footprint and a valid 32-cell span with a 33-cell span at low total area. Use fixtures with the same qualified doorway and placed part. A failed search leaves the previous committed record intact until [lifecycle processing](lifecycle.md) retires it.
- Compare one qualifying block in a wall column with two. Test a diagonal-only leak and a two-high interior pillar. Use an L-shaped room to check that its rectangle alone never asserts membership.
- Put the qualifying part inside at an allowed sample height, outside the mask, and above the allowed band. Change an ordinary floor tile while keeping the door and part supported. Check recognition separately from score.
- Exercise both door sides, a second entrance to a known room, two footprints with overlapping rectangles, and a padded settlement query just beyond the strict footprint.

[Machine-readable recognition pilot](../../potential-improvements/room-management/pilot/README.md) · [Research method](../../../Gameplay%20Design%20Insights/current-functionality/research-method.md) · [Attribution](../../../ATTRIBUTION.md)

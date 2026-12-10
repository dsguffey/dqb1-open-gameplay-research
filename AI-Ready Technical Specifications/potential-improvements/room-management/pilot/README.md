# Room-recognition implementation pilot

This pilot specifies a small door-seeded recognition boundary an original game can implement independently. The versioned JSON describes how to pass a synthetic world sample to a geometry check and compare the result. It uses one door supplied by the caller, one selected side and original fixture data. [JSON Schema](room-recognition.schema.json) · [Synthetic cases](room-recognition.fixtures.json)

## Reference-derived geometry and proposed defaults

| Policy | Reference-derived subset | Proposed independent baseline |
| --- | --- | --- |
| Entrance and wall columns | The caller supplies a qualifying single-cell entrance and a selected side. Check the jambs and seed, then use the fixed search plane. A column qualifies as a wall through two sampled heights. | Use the same test in the pilot. Choose supported door types and authored flags for your own game. |
| Connectivity | Examine all eight neighbors. The two flanks of a diagonal need not be open. | Examine the four cardinal neighbors. A corner touch cannot leak through the wall. |
| Unavailable world data | The cases in this profile use known data. Missing mapping in the recovered game can enter ordinary failure, which this profile leaves outside its input domain. | If a required query is unavailable, return `unavailable` and retry after data arrives. Preserve the prior committed result under a policy that prevents new work on an unverified provider. |
| Bounds and part requirement | Flood within the supplied count, span, insertion and queue limits. Require a qualifying part at an interior cell within one level of the search plane. | Use the same fixture limits for comparison. Tune the limits and part predicate to the game's needs. |

The static expectations apply recovered predicates to synthetic samples through a fully specified adapter. They make no claim about the exact in-game behavior of every closed or open door, overlap, protected area, multi-cell object, or edit-time scheduling. Enclosure recognition here returns a candidate footprint. Classification, settlement eligibility, record allocation, identity, and publication are subsequent decisions. [Recovered geometry](../../../current-functionality/room-management/geometry.md) · [Room lifecycle](../../../current-functionality/room-management/lifecycle.md) · [Independent room design](../README.md)

## Read the contract

- The fixture rows map increasing Z and contain increasing X columns. Row zero and column zero are local to the fixture. World sampling uses `origin + (x, z)`. The entrance `anchor` uses local coordinates and its `side` points from the entrance into the tested space. The entrance Y is the search plane. North decreases Z and east increases X.
- A `#` denotes an authored wall at the search plane and one above. A `.` is a traversable column. The single `D` marks the entrance and is an opaque boundary for interior flood in this synthetic adapter. A `?` marks unavailable column data. Beyond the rows, the fixture supplies known open space in every direction. A fixture with missing data uses the independent profile.
- A listed `qualifyingPart` is already filtered by the caller's authored part rules. The list is complete for the known columns. Each entry supplies a local cell and a world Y. A part qualifies only if its column is in the footprint and its Y is within one of the search plane.
- A successful result contains the entrance height, the minimum world X/Z of the footprint, its inclusive X/Z spans and all occupied X/Z offsets from that minimum. Sort offsets by Z and then X. The rectangle by itself makes no membership guarantee.
- A rejected result has a reason and no footprint. `search_limit` groups maximum area, span, insertion and queue bounds. An `unavailable` result names the missing-world condition and leaves room retirement to the caller. The schema uses version `1.0.0` and rejects extra fields. Rectangular rows, unique case and part keys, cross-field limits and entrance consistency also need semantic checks.

## Original pseudocode

The core follows the reference-derived subset above. The two profile decisions change connectivity and missing-data handling. The order defines this pilot's decisions, including its grouped failure reasons.

```text
recognize(world, entrance, limits, profile)
    validate the synthetic input and the supported entrance kind
    face = offset for the selected side
    flank = a horizontal direction perpendicular to face
    seed = entrance.cell + face

    query entrance, both jambs at entrance.cell ± flank, and seed
    on missing required samples return unavailable under the independent profile
    reject invalid_entrance unless token, jambs and open seed qualify

    queue = FIFO starting at seed
    seen = empty set of examined columns
    interior = set containing seed
    mark seed examined
    while queue has a column
        for each offset in the profile's neighbor set around the dequeued column
            skip a column already examined
            reject search_limit when outside the insertion envelope about seed
            query its column type and mark it examined
            on required missing data return unavailable under the independent profile
            leave wall or entrance columns out of interior and queue
            otherwise add the open column to interior and queue
            reject search_limit if area or queue capacity is exceeded

    reject too_small if interior count is below the minimum
    compute inclusive spans and reject search_limit if either exceeds maxSpan
    check the opening strip from jamb to jamb on both faces
    on missing required strip data return unavailable under the independent profile
    reject invalid_opening if the near strip has an unvisited open column
    reject invalid_opening if any far strip column is in interior
    reject qualifying_part_missing if no listed part matches interior and height
    return recognized with canonical footprint offsets
```

For a reference-subset input, `?` is outside the supported domain and fails input validation before this procedure. Use a deterministic neighbor order, such as ascending delta Z then delta X, for consistent diagnostics in original fixtures. The grouped `search_limit` result avoids claiming which bound fails first in a leak.

## Cases and evidence labels

| Case | Expected result and source |
| --- | --- |
| Small enclosed workshop | Recognize four interior columns. **Derived from static reference evidence.** |
| Broken outer wall | Reject when open space drives the bounded search past a limit. **Derived from static reference evidence.** |
| Three interior columns | Reject the sealed room below the minimum. **Derived from static reference evidence.** |
| Diagonal escape | Under eight-neighbor traversal, reject at a bound. **Derived from static reference evidence.** Under cardinal traversal, recognize the same four-column room. **Proposed independent behavior.** |
| Unknown boundary | Return unavailable under the independent profile when a required boundary sample is missing. **Proposed independent behavior.** |

Each JSON expectation carries its own evidence label. **Independently executed verification** is reserved for results that identify the implementation and check that actually ran. Syntax, schema and semantic fixture checks are separate from gameplay execution. None of these fixtures was run against the reference game.

### What a diagonal corner changes

| Eight-neighbor traversal from the recovered rule | Four-neighbor traversal in the proposed design |
| --- | --- |
| [![An arrow crosses the southeast corner from an interior cell to the outside cell. The orthogonal columns between them are walls.](figures/corner-eight-neighbors.svg)](figures/corner-eight-neighbors.svg) | [![A slash marks the blocked diagonal at the southeast corner. The two cardinal directions from the interior cell lead to walls.](figures/corner-four-neighbors.svg)](figures/corner-four-neighbors.svg) |

*Original conceptual diagrams of the same corner. The door and other fixture inputs are omitted. Under the recovered rule, only the destination of the diagonal step is tested for wall qualification. Under the proposed four-neighbor rule, that step is outside the allowed neighbor set.*

## Minimum viable implementation

| Level | Work to do |
| --- | --- |
| Essential | Read a consistent logical world, check one door side, search a bounded plane, test the enclosure and qualifying part, and return a footprint or typed failure. Test recognition separately from classification. |
| Recommended safeguards | Distinguish missing data from empty terrain. Validate live input revisions before committing and reject stale requests. Keep a generation on reused handles. Give unavailable results an explicit retry and claims policy. |
| Optional optimizations | Use compact masks, dirty-region indexing and a resumable budget when representative edits justify the cost. |
| Reference choices to revisit | Eight-neighbor connectivity, a 32-cell span and insertion limits, four-to-100 interior columns and the fixed queue capacity serve the recovered implementation. Choose bounds and a connectivity rule that suit your world and use cases. |

[Acceptance scenarios for integration](../../integration.md) · [AI-Ready Technical Specifications](../../../README.md) · [Evidence labels](../../../../Gameplay%20Design%20Insights/current-functionality/research-method.md)

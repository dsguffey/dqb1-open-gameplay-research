# Designing context-sensitive placement

**Proposed improvement.** A useful baseline treats orientation, occupancy, collision and support as separate aspects of a placement. Store one original placement ID, kind, anchor cell and normalized orientation. Derive the footprint, collision cells and support probes from definitions. Index covered cells by placement ID and support cells separately by dependent placement ID. Use half-open bounds and consistent world-to-chunk division for negative coordinates.

## Placement sequence

1. Convert aim hit and orientation into a small deterministic candidate list. Preview may show a legal alternative or one typed failure. It reads world authority and creates no state.
2. Test the final pose. Validate dimensions, every touched chunk's readiness, logical occupancy, support, actor intersections, area restrictions and capacity. Declare required support as explicit contact cells and a predicate such as all solid cells on the floor plane. Validate authored rotations before use.
3. Recheck under the mutation boundary. Reserve inventory and placement capacity only after all chunks can commit. Write the placement record, occupancy and support indexes, and collision before publishing a revision and one change set containing old and new bounds and identities. A failed edit leaves inventory and world unchanged.
4. On a supporting-cell edit, look up only indexed dependents. Reevaluate against the final state of the batch, so replacing a foundation in one transaction can preserve a supported object. Remove invalid dependents once and release fixture ownership. For bounded cascades use a queue; prevent use of a fixture whose support is pending adjudication.
5. Send the change set to room, blueprint, navigation and rendering consumers. Each schedules only intersecting work. If visual variants join neighbors, derive those variants from explicit adjacent cell relationships and dirty both sides of the seam. Add logical connections only when they affect rules and have explicit ownership.

## Acceptance scenarios

| Original scenario | Expected proposed result |
| --- | --- |
| Rotate a two-by-one fixture at a chunk seam | Both cells refer to one placement. An edit at either cell resolves full bounds. |
| One occupied cell or a support cell is unavailable | Placement remains pending or rejected. No ghost occupancy, missing inventory or partial collision. |
| A decoration reserves a cell but has no solid collision | Placement overlaps fail while actors can traverse the allowed collision space. |
| Remove the fixture's only wall support | One dependent removal commits. Room or blueprint sees the same revision and correct old bounds. |
| Change a protected cell or cover an actor | Validator returns the policy reason. Preview and authoritative commit enforce the same rule. |
| Replace support in one batch | Validate the final support state before removing a dependent. |

[Mutation and residency contracts](../world-residency/simulation-contracts.md) · [Reference placement behavior](../../current-functionality/construction-placement/README.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

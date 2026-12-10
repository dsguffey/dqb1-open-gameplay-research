# Furniture membership, recipes and room consumers

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** [Room service overview](README.md) · [Independent contents model](../../potential-improvements/room-management/README.md)

## Spatial review and classification

Edits report bounds, then [room scheduling](lifecycle.md) selects a recheck. Review uses the accepted working footprint. The room caches shape, type, score and effects. The per-review object quantities are scratch and there is no persistent array of object handles on the room in this path.

1. Determine settlement eligibility separately from geometry. The observed review tests two padded bounds corners against the active settlement policy. Capture eligibility changes even if no object changed.
2. Traverse the footprint's rectangle padded by one horizontal cell. Interior membership at the sample column and its eight neighbors limit the positions that need work. Query occupied block and part samples in a vertical band around the room plane. Recipe contributions require the sample's center X/Z to be in the mask. Relevant border columns and lower layers can affect wall or floor scores.
3. Resolve world samples to authored classifications. Block and part types normalize to room-object categories before counting. The observed histogram can track up to 600 distinct normalized IDs. Recognized signs have separate flags. The review counts eligible spatial samples and does not deduplicate instances in that loop. A multi-cell object's count depends on the world's sample encoding and category rules. Exact counts for individual fixtures are **Unresolved**.
4. Evaluate each authored recipe against its own allocation scratch. A definition can contain up to ten requirements. Allocate only quantities still unused within that recipe, including for category substitutions. An allowed ranked substitution can use eligible material of the required rank or above. Reset allocations before testing another recipe. If multiple recipes pass, a strictly greater base score replaces the current choice. Ties keep the incumbent in traversal order. A generic room is the fallback.
5. Compute final score separately. Add the recipe's base score to weighted furniture, wall and floor contributions. The first furniture unit of a normalized type counts at full weight within the furniture subtotal. Additional units use a repeat rate before the furniture weight. The shipped repeat setting is 100%, and furniture, wall and floor rate settings are each 500%. Integer arithmetic is used. Neither surface score nor final weighted score is the recipe tie-break.

## Committed consumer contracts

| Consumer | Reads and consequences |
| --- | --- |
| Room system | Publishes footprint, eligibility, class, score and sign information. Ordinary membership, settlement-expanded position lookup and eligible slot lookup are distinct. |
| Resident tasks | Enumerate committed eligible rooms, then apply access and capability rules. Move to the saved entrance and use room membership as one arrival condition. The room service does not supply a route. New-room reactions are targeted and do not replace validation of active tasks. |
| Deferred production | The resident checks a room capability during its [qualifying action](../autonomous-production/README.md). The room owns pending output and uses world storage later. |
| Settlement progression and effects | Eligible score changes can feed progression and quest notifications. A separate reduction over eligible live rooms recomputes capabilities and keeps the highest supported parameter per type. Losing the eligible room removes its contribution when recalculated. |
| HUD and mode rules | After room phase processing, player/title lookup reads committed eligible state. Slot and type changes feed title transitions. The UI can apply a refresh later, and a score-only change can leave the title unchanged. Mode policy can independently gate title, settlement eligibility or progression while room recognition and some capabilities remain active. |

The separation of these consumers is statically verified. How the title, score and other feedback line up in real time is **Unresolved**. For an independent design, keep visibility separate from authority and expose the policy decisions needed by each reader.

The dressing-room trace follows one authored capability through live provider selection, actor completion and historical recipe discovery. [Live room capabilities and durable resident outcomes](../room-capabilities/README.md)

## Verification scenarios

- On a fixed footprint, move a fixture from an interior cell to a border-only sample. Inspect recipe quantity and surface score separately. Control object encoding when probing multiple samples from one fixture.
- Give a recipe two requirements that could use the same unit. It must fail with only one unit. Test an eligible higher rank, an ineligible lower rank, two equal-scoring recipes and the generic fallback.
- Change only a surface score. The winning type can remain stable while score and settlement contribution change. Remove the highest source of a shared bonus and recompute from the remaining rooms.
- Toggle a settlement or title policy while preserving an otherwise valid footprint. Verify strict membership, eligible lookup, resident access and UI visibility as separate outcomes.

[Research method](../../../Gameplay%20Design%20Insights/current-functionality/research-method.md) · [Attribution](../../../ATTRIBUTION.md)

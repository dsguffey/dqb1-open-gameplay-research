# Independent voxel room design

**Proposed improvement.** This is a complete baseline for an original editable voxel world. Its generations, revision checks and queue are design choices. [Reference room behavior](../../current-functionality/room-management/README.md)

See one published room retain its identity across a revision and receive a new identity after retirement and rebuilding. [Workshop event trace](../../../Supporting%20Resources/integration-event-trace.md)

## Pick a geometry and publication contract

Use door-seeded rooms when a doorway is part of the design and an entrance is useful for agents. A workable default is a fixed-height, four-connected flood. Require qualifying columns at the door-height block and the block above, validate the jambs, and stop on cell-count, span or seed-envelope caps. For a first acceptance fixture, allow 4–100 cells, at most 32 along either horizontal axis and ±32 from the seed. Treat these as configurable prototype settings. Author one qualifying furnishing and allow missing continuous flooring in this baseline. For eight-connected traversal, require both orthogonal flanks to be passable if touching corners should remain sealed. Validate traversal count and axis span independently. If doorless enclosures are required, seed relevant passable regions from edited cells or chunk boundaries. Treat loaded component fragments as provisional until their cross-boundary connections are known.

Keep a committed record with a stable ID, generation, entrance candidates, plane, footprint, geometry and contents revisions, object inventory, class, score and capability set. Make committed snapshots readable while work is in progress. Use world queries that can distinguish occupied, empty and unavailable data. Represent missing chunks as unresolved boundaries and defer geometry decisions that depend on them. Persist durable identities, reconstruction data and schema versions at a coherent committed revision. Rebuild indexes and enqueue validation on load. Persist production promises separately under the [production contract](../autonomous-production/README.md).

## Classify and route edit events

| Input | Default effect |
| --- | --- |
| Boundary block, support, door placement/removal/rotation, or exterior access changes | Geometry and contents. Include old and new occupied cells and the neighborhood required by the wall and door rules. |
| Furniture add/remove/move with unchanged boundary support and geometry predicates | Contents only. Geometry also becomes dirty if the edit affects a recognition predicate, such as presence of a required qualifying object. |
| Recipe, score or access rule revision | Recompute the outputs depending on the changed rule. Recheck geometry only if recognition rules changed. |
| Chunk loads, unloads or uncertain bulk edits | Reconcile dependent geometry and contents. Keep unresolved records provisional or suspend service claims under a documented policy. |

Notify with old and new bounds, availability and reason. Consult a chunk-to-room index covering interiors, boundaries, relevant height bands and entrance dependencies. Union the affected IDs from both sides of a move. Also queue discovery seeds near changed boundaries and new doors, including areas with no current room. Use a bounded local door index or fallback scan to discover new components. An index of interiors alone misses new rooms and edits immediately outside an existing border.

## Deduplicate, budget and commit

1. Maintain a dirty entry keyed by room ID and generation, plus discovery entries keyed by a normalized spatial seed. Merge dirty reasons and record the newest edit sequence. Geometry supersedes contents-only work, while preserving the obligation to classify the resulting footprint. Use one active or queued job per key and retain resumable cursors. Multiple seeds can reach the same component. Reconcile them before creating a second record.
2. At start, capture a compatible committed room revision and the world read versions. Record every queried chunk/version, including relevant missing ranges, and the rules in use. For contents-only work, also capture the base geometry revision and the authoritative contents input. If an affected job is already in flight, update its dirty entry rather than duplicating it.
3. Schedule logical work in measured slices under a global time and operation budget. Charge collision queries and scans, yield between bounded units, and track age. Choose near or visible rooms first only within an aging policy that reserves service for old work. Batch a burst by dirty region, and put low-priority verification through the same budget.
4. Evaluate independent of live readers. Before commit compare the captured versions, rule versions, identity generation and relevant dirty revision to current state. Missing data or version changes invalidate the candidate. Drop obsolete results, merge their outstanding reason back into the deduplicated entry and restart from a newer view. Use a serialized commit or an equivalent atomic compare-and-swap so an edit cannot slip between validation and publication.
5. For geometry, reconcile all affected old and new footprints as a group. Preserve a handle for a reciprocal one-to-one relationship if its logical contract persists. Default to retiring all ambiguous split/merge sources and creating successors with fresh identities. A lineage event may list candidate successors, but referenced tasks must reselect or explicitly migrate. If IDs are reused, bump their generation. Swap the affected records, indexes and eligibility deltas at one commit boundary. Deliver ordered, revisioned notifications after the swap.
6. Route geometry and capability events to simulation. Let the HUD sample or animate published state on its own schedule. Consumers discard duplicate/older events and re-read after a gap. On retirement, revoke room-dependent claims. Persist the last committed view and rebuild pending validation from source data on startup.

## Count contents with an explicit ownership rule

Choose anchor-inside membership for a simple deterministic baseline. Key each placed item by a durable instance handle and count it once in the eligible room containing its designated anchor. Use explicit allocations if one object must contribute to more than one space. A contents job may apply old/new contributions when both versions and the cached membership are trustworthy, including removal and moves across rooms. Otherwise rebuild from the committed footprint. Re-evaluate scores and capabilities under the same world/rule snapshot.

Choose a stable ranking for recipes. Reserve quantity only once per candidate. If substitutions overlap, model requirements and available types as a small capacity allocation problem so a greedy substitution does not steal a unit needed for an exact rule. Deterministically rank valid recipes by authored priority and stable ID. Score surfaces separately. Make overflow explicit so partial occupancy or a truncated histogram cannot silently publish an incorrect classification.

## Support a live capability and a durable outcome

Use the committed room snapshot and existing resident attempt contract. Give a room definition a capability key and, if needed, a parameter and allowable fixture tags. Derive a settlement summary on commit by reducing eligible providers. Use presence for boolean opportunities and maximum only where stronger providers are meant to replace weaker ones. Keep a ready-provider set or scan the bounded room collection. A provisional room cannot authorize a new interaction. Keep discovery independent of provider count.

A controller first checks capability presence, then chooses an accessible provider and compatible fixture. Apply the existing resident, schedule, collision, route and fixture lease checks. Bind the attempt to resident ID, room generation and fixture identity. At the completion boundary, recheck those identities, the active attempt and fixture lease, the live room capability and access, fixture validity, and the resident's current eligibility and completed outcome. Cancel or reselect if a dependency is unavailable or changed. Use the same completion boundary to write any durable outcome. For example, a one-time clothing upgrade is a saved field on the resident. Save the outcome and stable attempt receipt together when completion has side effects. Closing a facility invalidates current work and derived availability. It leaves completed field changes in place under this policy.

Add a discovery entry once per room recipe when an eligible room result commits. Persist it under its chosen catalog scope even if no provider remains. Grant item recipes, inventory and quest progression only through explicit authored effects and their owning state. On reload rebuild capability availability from reconciled rooms and read completed outcomes and catalog history from their own records. Cancel unfinished attempts on reload and let controllers choose again. Use the saved completion receipt to reject replay of completed attempts. Per-mode room authority, catalog and title policies remain separately configurable. [Reference lifecycles](../../current-functionality/room-capabilities/README.md) · [Resident attempt contract](../npc-lifecycle/README.md) · [Quest reward contract](../construction-objectives/README.md) · [Production contract](../autonomous-production/README.md)

## Keep free building, recruitment and presentation configurable

Reuse room validation and resident attempts in each mode. Give the mode policy independent settings for settlement membership, playable advancement and presentation. For a single bounded settlement use a map tag and a valid spawn anchor. Reuse the same membership predicate in the room result and UI inspection. Publish read-only room class, eligibility and capabilities from one committed revision. Report missing world data explicitly. A derived eligible-room score has a distinct label from saved campaign progress.

Let an independent recruitment policy own the saved roster, cooldown and unlock inputs. For an original game, default to a uniform draw among eligible templates if no weighting is intended. Attempt recruitment at a predictable event after world readiness. At full capacity, reserve a replaceable unfavored slot and prepare the actor and location before committing the swap and resetting the counter. A failed attempt keeps the roster and cooldown unchanged. Expose cooldown, capacity and trigger readiness separately from creation outcomes. Reuse the world transition barrier to avoid processing recruitment during reconstruction. [Recovered sandbox lifecycle](../../current-functionality/sandbox-settlement/README.md) · [World readiness](../world-residency/transition-restoration.md)

The [machine-readable recognition pilot](pilot/README.md) specifies a single-door geometry boundary, with original fixture cases and labeled reference-derived and independent expectations.

## Acceptance scenarios

| Scenario | Expected result |
| --- | --- |
| Move a chair within an already validated room | One contents refresh, no geometry flood and no net quantity double-count. A move between rooms updates both memberships. |
| Interrupt an in-flight contents job with a wall or recognition edit | Old publication rejected, geometry work absorbs contents and both outputs reflect the newer revision. |
| Discover one component from two doors, then divide it | One record before division. Reconciliation produces two valid records only if both qualify, and stale room references are rejected or explicitly migrated. |
| Cross an unavailable chunk boundary, then load it | Provisional geometry stays subject to the chosen claims policy. Revalidation converges without duplicate rooms. |
| Generate near edits every tick while an old distant request waits | Work is bounded by both budgets and the distant request receives service. Compare p95/p99 tick time and queue age under identical workloads. |
| Save after a commit, while the HUD still displays the old title | Reload and NPC lookup see the committed revision. HUD catches up without another geometry result. |
| Remove the active fixture, then commit a reclassification that removes the last provider | The missing fixture blocks completion immediately. An eligible second provider can still serve the resident. The aggregate becomes false when the last provider is retired or reclassified. |
| Complete the action, remove the last provider, save/reload and rebuild | The outfit and discovery survive. The capability returns after recognition. A previously completed resident does not repeat the one-time outcome. An unfinished attempt chooses again after reload. |
| Hide a title in a sandbox and build a qualifying room | Capability selection and catalog discovery follow their own policies. Closing the room does not revoke a prior catalog entry or alter item recipe learning. |
| Fill an unfavored slot and fail the incoming resident's placement | The original resident, cooldown and committed count remain intact. A valid later attempt can replace the resident once. An all-favorite roster is ineligible for replacement. |

For a small fixed settlement, retain periodic inspection and fixed live storage if measured cost and latency meet requirements. Factor the same interfaces so a deduplicated scheduler can replace full scans later. [Human design tradeoffs](../../../Gameplay%20Design%20Insights/potential-improvements/room-management/README.md) · [Attribution](../../../ATTRIBUTION.md)

# Autonomous construction and material logistics

**Proposed independent architecture.** This handoff specifies one original design for a bounded settlement-building game. Acceptance scenarios use synthetic data and describe proposed outputs. [DQB1 recognition and quests](../../current-functionality/construction-objectives/README.md) · [DQB2 gameplay comparison](../../../DQB2%20Gameplay%20Evolution/blueprint-evidence.md)

## Scope and ownership

Start with one active site per settlement, manually stocked construction chests and builders who collect their own cargo. Keep actors autonomous and preserve ordinary player placement. Expand to simultaneous sites and separate couriers only after material conservation and reload are reliable.

| Owner | Durable state | Work or outputs |
| --- | --- | --- |
| Blueprint catalog | Versioned definition snapshots and migration rules | Compile a transformable sparse requirement graph and reject invalid definitions. |
| Project service | Site ID, definition version, area ID, transform, configuration, project generation, pause policy and completion receipts | Maintain cached matches, candidate placements, blockers and site membership by region. Expose a live objective to quests. |
| World edit service | Committed terrain, objects and logical area generations | Validate a placement with current support, occupancy, collision and rules. Commit typed deltas and publish resulting revisions. |
| Settlement inventory | Containers with stable IDs and revision, stock and authoritative in-transit escrow | Reserve, transfer, debit, return and expose stock availability. |
| Resident and navigation services | Resident identity and durable policy | Schedule activity, claim a task and a work position, route and report loss of access. |
| Quest or reward service | Its own committed progress and event receipt IDs | Consume project results idempotently. Completion of a build supplies evidence for a quest to evaluate. |

Keep render meshes and HUD state out of these authorities. Both can subscribe to committed revisions and fall behind without delaying work.

## Blueprint and project contracts

- A definition contains stable requirement IDs, local transforms and orientation, a material or accepted-material predicate, one placement operation per required voxel or fixture footprint, cost by concrete material, and support dependencies. Optional fixtures have explicit completion semantics. Turn material aliases into stable registry predicates. Use the same matcher for world reads and placement results. Reject conflicting occupancy, invalid transforms and cycles in declared dependencies before activation.
- A site chooses an area, anchor, rotation and a definition version. Translate voxel coordinates and fixture footprints using integer transforms. Include orientation in strict matching where play or appearance requires it. Give each activation a unique site ID, and increment its project generation for moves, replacements and any definition edit that invalidates work. Capture inactive or unloaded area state separately from the project’s generation.
- Index footprint cells and support or access dependencies by logical chunk. A pure match reads the world even if a resident cannot reach it. A placement eligibility check separately requires support, permitted modification, ready dependencies, available stock and at least one valid approach. Represent unready, unknown and obstructed cells distinctly from empty cells.
- Maintain a cached match bit and validation revision for each required operation, plus remaining count by material. For a multi-cell fixture, all occupied cells and its orientation form one operation; count its materials once. Derive a candidate task only for an unsatisfied, eligible operation. Report missing supply, disallowed obstruction and no route separately. Keep per-material and per-region wait sets for targeted wakeups.
- For the first version, reject overlapping active plan footprints across sites in the same logical area. Allow direct player edits through the normal world service. An automatic clearance policy must be opted in. Give clearance its own task, safe-removal checks and salvage record.

## Execution and contention

1. **Reconcile edits.** After committed world edits, mark intersecting requirements, dependent support and relevant access regions dirty. Coalesce by site generation and requirement ID. An initial scan validates a bounded slice of the plan. Retire tasks whose requirements are already satisfied, move blocked tasks to the correct wait set and offer ready ones. A typed logical readiness event wakes deferred regions. A full rescan is available for restore and recovery.
2. **Offer and claim.** The resident scheduler picks construction alongside its existing needs and jobs. Filter offers by site permission, role, availability and area. First check cheap component/reachability hints for a permitted chest and work position. Rank within priority bands by waiting time, same-region access and estimated travel; use stable IDs as tie breakers. Atomically claim the requirement and lease a valid work position. Use a short expiry, renewable while making progress, with a separate maximum time without progress. One actor owns at most one active construction claim.
3. **Reserve and collect.** Atomically reserve one recipe’s concrete stock from an allowed same-settlement chest, respecting outstanding reservations and minimum stock earmarked for other occupations. Explicit permissions select eligible storage. Order local choices by accessibility estimate, then stable ID. On collection, move the reserved stock from the chest into durable escrow keyed by task ID and actor. Before collection, cancelling a reservation simply frees availability. After collection, cancellation must return escrow once or move it to a settlement lost-and-found inventory. Never invalidate the only durable owner of a carried unit.
4. **Travel and work.** Route to a permitted stance with the required reach and offsets. Use current collision and navigation revisions. Check clearance for the whole fixture, the actor and any other occupant. Avoid cutting off a required approach; add a declared order, approach variant or scaffolding task where needed. Replan after a route edit. If all approaches fail, release claims, return cargo and wait on nearby navigation changes or a bounded retry delay.
5. **Commit a placement.** Send site and area generation, requirement ID, task and escrow IDs, expected world revision and placement intent to an authoritative simulation update. Recheck site status and eligibility, target match, support, conflicting occupancy and the currency of the escrow. If the player already satisfied the requirement, close the task and return the unit. For a valid placement, debit escrow and perform the world edit in one commit. A rejected operation leaves world and stock as before. Retry or return unused cargo. Treat duplicate task commits as idempotent, using a durable commit receipt when accepted commands can be replayed after reload. Only the committed world edit updates match status and notifies collision, room, navigation, progression and render subscribers.
6. **Publish progress.** Track live completeness from reconciled required placements. Before emitting a complete edge, ensure its project and area generations are current and its validation covers every relevant committed edit through the publication revision. Publish live completeness with site ID, project generation and world revision. Store a first-completion receipt keyed by site ID when it first qualifies. Moving or editing the same site keeps that first receipt. Creating a new site gets a new identity. Later edits can reopen the live objective. Consumers ignore receipt replay, and a quest requiring a live result rechecks completeness before its own commit.

For a single-process game, serialize commits on the simulation thread. Save the world edit, escrow debit and completion receipts in the same durable checkpoint. If the engine persists them separately, implement a replayable journal with commit receipts and recovery before supporting background saves. Losing a placed unit, duplicating it or awarding completion early are correctness failures.

```mermaid
flowchart TD
    accTitle: Proposed autonomous construction lifecycle
    accDescr: A world or inventory edit wakes work. The resident claims an operation and collects escrowed stock. The commit rechecks live state. Success advances progress and failure releases or returns stock.
    edit["World or stock changes"] --> ready["Reconcile affected work"]
    ready --> claim["Claim a task and reserve stock"]
    claim --> pickup["Collect stock and reach stance"]
    pickup --> check{"Placement still needed and valid?"}
    check -->|Yes| commit["Commit placement and debit"]
    check -->|No| returnStock["Return unused stock"]
    commit --> ready
    commit --> completion["Publish eligible completion"]
    returnStock --> ready
```

## Interruption, persistence and competing work

Suspend offers before area replacement, stop old navigation requests and cancel leases tagged with the obsolete area generation. Freeze a merely inactive region according to gameplay policy. Keep placed world state and the project record. At load, restore world and inventory first, dispose of orphaned escrow into lost-and-found, revalidate the still-present project from committed world state, then allow offers. A simple policy returns all cargo held for cancelled attempts before resuming construction. Preserve receipt IDs across all saves so quest effects are replay-safe. A destroyed or moved chest must reconcile reservations and use the same fallback for returned stock.

When adding a second site, rotate eligible sites within a priority band and age waiting work across bands. Cap active claims by site and resident, and let a site with no eligible work yield the budget immediately. Two projects can compete for stock with an atomic shared inventory claim. Keep a minimum reserve for essentials and use an explicit priority change for authored emergencies rather than silently starving farm, kitchen or room work. Stock at an inaccessible chest and promises from future production should never be counted as immediately collectible supply.

To add worker production or dedicated hauling, expose item demand by permitted item and destination. Leave manufacture with its existing production service. Workers can deliver to a site-local supply chest using the same reservation and durable in-transit rules. A courier owns a delivery claim, a builder owns a placement claim, and the latter wakes only after a committed delivery. Coalesce repeated requests into bounded quantities, subtract already allocated stock and inflight deliveries, and prevent a job depending on its own downstream output.

## Budgets and build order

Start with a configurable limit per simulation tick of 64 requirement inspections, 16 task offers and 4 new route requests across the settlement. These are starter defaults for profiling, with no claim about reference timings. Count route-search expansions as a separate shared budget. Cap an authored placement operation at 64 touched cells in the starter rules. Split larger modules into independent operations or give their validation a separate resumable budget before increasing that cap. Use per-site cursors and deduplicated dirty region keys. On an edit burst, keep a dirty region marker with a restartable bounded cursor so saturated queues cannot lose work. Prefer idle subscriptions for shortages and logical readiness. Record oldest deferred work, budget use, reroute count, lease expirations, and the number and time of inventory recovery operations. One blocked priority site must not consume every tick.

Implement the matcher and direct edits first. Add one builder and one chest with claim, pickup and guarded commit. Add player contention and cancellation before multiple workers. Then add save/reload, room and quest consumers, and finally multi-site arbitration or production-fed supply. [Original placement design](../construction-placement/README.md) · [World readiness and generation design](../world-residency/transition-restoration.md) · [Production and deliveries](../autonomous-production/README.md) · [Durable quest progression](../construction-objectives/README.md)

## Proposed acceptance scenarios

| Synthetic input | Expected outcome |
| --- | --- |
| Shed needs two wall panels and one supported roof tile. Chest has the panels only. | Build both panels. Leave roof waiting for stock after support is met. Restocking wakes it without a full-site rescan. |
| Two builders reach the same requirement with one panel available. | One claim and withdrawal. The other actor chooses another task or waits. Exactly one debit for the placement. |
| The player installs the roof while an actor holds a tile. | Recheck sees a match. Return the actor’s tile once. Only the player’s normal inventory payment applies. |
| A player removes a supporting panel or creates a blockage during travel. | The roof attempt rechecks and fails safely. Recover unused escrow. Reoffer when a relevant edit or route condition clears the blocker. |
| Two sites compete with a kitchen for shared stock, and one site has no route. | Shared reservations preserve the kitchen minimum and prevent double use. The blocked site yields offers. |
| Save after pickup and restore before placement. Separately, reload a checkpoint containing a completed placement and replay its accepted command ID. | On the first path, cancel the attempt and return cargo once. On the second path, the recovered inventory and world reflect one debit and one placement. Replay changes neither. |
| Replace the area while travel is pending. | A stale route or placement cannot change the replacement. Return or recover carried stock. Reconcile only after logical world readiness. |
| Complete a project, consume its quest event, then demolish and repair it. | Live completeness tracks both edits. The committed quest receipt prevents a second award. |
| Edit more cells than a tick can inspect and briefly saturate the work queue. | No premature completion. Dirty-region cursors eventually visit all affected requirements within the configured budget. |

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

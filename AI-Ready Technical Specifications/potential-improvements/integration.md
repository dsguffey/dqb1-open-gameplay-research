# Integrating rooms, resident tasks, navigation and production

**Proposed improvement.** This walkthrough specifies an original baseline connecting the four handoffs. It uses synthetic game rules. [Handbook index](../../README.md)

The shared workshop trace follows named room, fixture, activity and durable records through one executed scenario. It labels the optional separate storage receipt as a proposal. [Integration event trace](../../Supporting%20Resources/integration-event-trace.md)

## Start with testable rules

Use a bounded loaded voxel world and single authoritative simulation tick. Recognize rooms from doors using four-connected horizontal interiors and two-block wall columns. Start with a rectangular enclosure whose interior has three by four open columns, one entrance and a tagged furnishing. Give the authored fixture a usable standing position, an exclusive operation and a capability provided by the room's selected recipe. Use one resident whose role allows that capability during the current work period. Use an ordinary inventory as storage with enough space for at least one unit.

Choose a policy for residence and production up front. In this walkthrough, unloading cancels transient activity and walking, while a completed material-backed order becomes a durable settlement promise. The world continues to own voxel data and availability. No actor walks through unavailable terrain. The [streamed-world extension](world-residency/simulation-contracts.md) specifies provisional rooms, routing waits and resource reservation timing under that policy. A separate ambient-only configuration can set quantity to one, omit ingredients and permit discarded output on a full or missing cabinet.

For an explicit reset, use the [area replacement sequence](world-residency/transition-restoration.md). It cancels obsolete attempts at suspension, verifies new collision before motion, and keeps the same completion and receipt identities across the swap.

## Wire the service boundaries

| Owner | Publishes or accepts |
| --- | --- |
| World | Material, placed-part geometry, durable fixture handle, authored rule revisions, edit events with before/after bounds and collision versions |
| Room service | Committed footprint, capabilities, entrance and eligibility; changed/retired events with ID, generation and revision |
| Resident controller | Activity attempt and authorized interaction receipt; asks for room and fixture resolution, lease acquisition, and movement |
| Navigation | Request scoped to actor and generation; progress, arrival or failure; consults current collision and door permission |
| Production | Accepts a validated completion once, acquires/consumes material reservations and creates a stable output ID |
| Clock and storage | Clock supplies ordered simulator day/tick and crossing identities. Storage returns accepted quantity and maintains insert receipts where required. |
| Presentation | Samples committed room and work outcomes without controlling progression or transactions |

Supply initial rooms and actors from authored data or durable saves. Rebuild room indexes and navigation search state. Resolve spawn and task prerequisites only when the necessary world and room records are available. Unknown data defers operations that depend on it. On teardown, cancel outstanding requests and leases, release unspent reservations and retain durable promises under the configured owner.

## Choose a reproducible tick order

1. Apply world edits and update collision versions. Deliver availability and edit messages to interested services. Contact with freshly edited collision is already unsafe even if an older room remains committed.
2. Give the room queue a bounded slice. Publish fully validated mutations and ordered room/capability events. A consumer can re-read the latest committed data even when it missed an event.
3. Update resident priorities and invalidations. Ask the fixture service for a lease, and issue or cancel movement with an attempt-linked generation. Revalidate fixture existence and required room capabilities before interaction. When a room result is still pending after a relevant boundary edit, reject unsafe movement immediately and either wait for room revalidation or cancel according to the activity policy.
4. Give navigation a global slice and advance motion. Deliver terminal results under their request generation. The next decision step consumes only results matching the active attempt.
5. Advance interactions and close completed attempts. The completion boundary rechecks the relevant room/rule, fixture, owner and resource claims, then issues a receipt. Resource consumption and creation of the durable output record commit together. Fresh actions or outputs arriving after the closed clock-event snapshot can be scheduled for a later eligible tick according to the due-time policy.
Under the material-backed baseline, production reserves inputs at execution start once the actor has a valid fixture lease and a usable execution context. Candidate ranking or waiting for collision does not spend resources. Before completion, cancellation releases the reservation. Completion is owned by production. Physical storage insertion is owned by storage, with durable receipt semantics when an output is delivered separately.

6. Process due production under a separate budget. Insert accepted storage units idempotently and retain partial promises under the reliable policy. Expose versioned outcomes and drive the HUD independently. Persist room IDs, resident durable data, clock position and inventory promises at a coherent save boundary.

This is one scheduling order. Other engines can use independent rates or queues if they preserve ownership, version checks and the transaction boundaries.

Before a gameplay commit uses affected structure or room facts, make invalidated facts ineligible. For authored building goals, give blueprint validation its own bounded slice alongside the room service in step 2. Update score and capabilities from room results, then evaluate quest conditions and report commands before resident task selection. Durable quest rewards run at the effect stage alongside production with their own entitlement identities. [Construction objective and quest integration](construction-objectives/README.md)

## End-to-end acceptance walkthrough

1. Place the door and furnishing. Fix the world availability and authored rules, then advance room work until the footprint and capability commit. Confirm that the resident selects the room only after publication.
2. Place a wall across the direct route to the room, with an alternate route to the same doorway. The resident's direct movement stalls and plans an alternate path. Check that an old navigation callback cannot advance a newer request.
3. During fixture approach replace the fixture with the same kind at the same position. The fixture generation changes. The old attempt fails validation and releases its lease and any unspent inputs. Let a new attempt select and complete once.
4. Produce three units against one valid order, with only two units of free storage. Confirm one input debit and two inserted units, with one durable unit still pending. Simulate save/reload before freeing storage. Replaying the same completion or clock event must not duplicate material consumption, inserted items or the pending unit.
5. Destroy the source room after completion. Retire its identity and invalidate active resident tasks. The remaining product belongs to the settlement under this policy, so delivery can continue through another valid cabinet. The HUD can catch up without affecting any of these results.

[Room invalidation and commit](room-management/README.md) · [Resident ownership](npc-lifecycle/README.md) · [Navigation](navigation/README.md) · [Production](autonomous-production/README.md) · [Attribution](../../ATTRIBUTION.md)

## Organize several settlements

**Proposed independent extension.** Keep the bounded island, one authoritative tick, and the existing room, inventory, navigation and production services. Add settlement affiliation and access policy when the game needs multiple communities. Keep the single-settlement defaults for existing worlds. [Settlement comparison and evidence](../../DQB2%20Gameplay%20Evolution/settlement-evidence.md)

- Persist an island ID and stable settlement IDs. Resolve authored districts by world coordinates from a versioned map with an explicit neutral result. Keep that spatial resolver independent of collision. Persist each resident's home settlement ID and affiliation revision. Companions can have a temporary travel context without a home change. An unloaded home keeps its roster.
- Give each facility a primary owner and an explicit set of settlements allowed to work there. Default to the primary owner and its residents. Keep recognition unchanged when zoning or access policy changes. Derive candidate availability from a committed room revision, facility service permissions, occupational eligibility, current residency and a valid route to the interaction point. Store with or reference the facility's canonical inventory ID. For a shared facility, check storage grants separately for withdrawal, deposit and player collection. One inventory keeps one stock ledger and one reservation service even when several settlements have access. Treat blueprint labor and stock, farm deposits, and production inputs and outputs as separate grants.
- Place work in the scheduler under its owning settlement. Within a global budget, rotate across active settlements and preserve cursor state while running. A per-settlement slice prevents a busy district from starving another. Charge shared work to its owner once. Use the [residency rules](world-residency/simulation-contracts.md) to pause unsafe activity where its world, collision or room state is unavailable. The bounded default can keep the current island active off-camera and suspend ordinary actor work on unloaded islands. Reuse the existing clock and durable output policy, with any catch-up explicit and idempotent.
- On a transfer, validate eligibility, district and island capacity, and a usable destination or an explicit pending placement. Atomically remove the old roster entry, add the new one, increment the affiliation revision, and persist a receipt keyed by transfer command ID. Invalidate outstanding work and movement from the former affiliation, release transient leases and unspent reservations, and make late callbacks reject the old revision. A deferred placement reserves roster capacity and becomes active only when collision and placement are ready. Before trade, interaction or completion commits, recheck affiliation revision, facility grants and any required room state. Durable production completed before transfer stays with the settlement that accepted the work.
- Give objectives and Gratitude operations explicit scopes. A local collection operation can consume local drops while crediting an island-wide balance. An island-wide objective can count qualifying results across settlements without changing worker affiliation, facility access or storage permissions.

**Proposed acceptance cases.** A room across a district border stays classified after one district's work grant is revoked. A permitted worker can still use it. An actor with a valid path but no grant cannot. Two workers from different homes competing for one unit in a granted shared chest produce at most one reservation. A transfer rejected for capacity leaves the former affiliation intact. An accepted transfer remains single across save and replay, cancels old approaches and preserves completed orders. Work in two active districts makes progress under sustained demand. Work on an unloaded island pauses and resumes under the selected policy without duplicate input debits or outputs.

[Construction logistics](blueprint-logistics/README.md) · [Farm work](agriculture/README.md#extend-growth-into-working-farms) · [Stock and demand](autonomous-production/README.md#connect-production-to-settlement-stock)

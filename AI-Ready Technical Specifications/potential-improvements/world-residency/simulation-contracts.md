# Independent simulation contracts across residency boundaries

**Proposed improvement.** This applies the [world residency design](README.md) to rooms, resident tasks, routing and production. It provides a safe, testable baseline for a streamed editable world. A [coordinated replacement](transition-restoration.md) uses these same ownership contracts and adds a suspension and publication boundary.

## Rooms and classification

Use the complete derived-footprint dependencies as the authoritative read set. Include the door, shell, ceiling assumptions, room-required fixtures, contents height bands and relevant neighbor boundaries. Treat a missing required cell as an incomplete observation. Default to keeping the last known committed room mask as **provisional** for UI or diagnostics. Suspend new claims and avoid publishing a new class until the dependencies are ready. Preserve trusted queries with explicit freshness metadata. Retire only from complete evidence or an explicit administrative deletion.

On region availability or changed collision/contents, deduplicate affected room keys and rediscover anchors at the seam. Consolidate multiple seeds by footprint/identity in a region-scoped commit. Validate all read revisions before publishing a full geometry and classification result. Record an explicit destruction/lineage decision before releasing any durable references. [Room update procedure](../room-management/README.md)

## Actor and navigation policy

Separate the saved roster from live actor instances and controller registration. Use independent interest bands for full physical simulation and optional coarse background work. Default to having inactive actors preserve durable identity and role while transient movement and fixture leases are canceled. A resume event verifies logical readiness and relevant collision, recreates actor/controller state, and reselects a valid activity. Pin only the working region and current movement horizon under a bounded lease. A long route through unavailable areas should keep a request with a separate data-wait status or select a currently reachable alternative.

A path request owns an actor and attempt generation plus region dependencies. Distinguish **Unavailable**, **Blocked**, **Unreachable**, **Budget exhausted** and **Arrived**. Recheck the next swept edge and relevant generation before motion. Changes affect dependent edges and requests. Ready notifications can advance a retry after backoff. A path that was valid before eviction cannot authorize movement through unavailable collision. If coarse work is enabled, schedule it explicitly with job eligibility, resource accounting and an idempotent time checkpoint. Abstract work cannot require a physical fixture or invent a route. [Resident design](../npc-lifecycle/README.md) · [Navigation design](../navigation/README.md)

## Resource reservation and durable effects

| Phase | Owner and allowed effect |
| --- | --- |
| Select room, fixture and route | Resident owns an attempt and may request a short fixture lease if available. Candidate selection and waiting for collision do not spend ingredients. |
| Prepare a material-backed action | Once eligibility, a valid fixture lease and a usable execution context are confirmed, production acquires a bounded input reservation under the order/attempt. This baseline reserves at execution start. Earlier input reservations are optional if they have deadlines and release on cancellation or data-wait expiry. |
| Complete | Production validates the current attempt, region/fixture/room identities, ownership and reservation. It atomically consumes inputs and records one durable output promise. Retrying the same completion ID returns the already-known result. Before this boundary, cancellation releases unspent reservations. After it, output follows the durable owner. |
| Deliver | Storage owns accepted stack writes. Output owner keeps remaining quantity and a retryable status. A missing home region or cabinet defers delivery, or triggers explicit reroute policy. An atomic update or idempotent storage receipt records accepted quantity exactly once. |
| Save, unload and resume | Persist authoritative order, output, timing and receipt state. Unloading cancels transient execution; durable output survives. On ready, retry once per event/key or under controlled backoff. A room retirement can transfer settlement-owned output under a documented destination policy. |

An ambient room reward can adopt a simpler loss policy when that matches player expectations. Decide whether it survives room destruction and load, and whether absence is terminal. The material-backed baseline never removes paid-for output merely because its destination is temporarily unavailable. [Production design](../autonomous-production/README.md)

## Cross-system acceptance

- Delay a seam region during a wall edit. Old membership is visible as provisional, new task claims wait, and the old path cannot cross unknown collision. When both sides become ready, one room commits with no duplicate.
- Inactivate a resident waiting for route data. Its fixture lease expires and no input is debited. Reload with the same fixture type but a fresh generation. Only a new attempt can use it.
- Interrupt a task after input reservation and before completion. Its reservation is released. Interrupt after completion and before delivery. The output survives in the settlement ledger.
- At payout, keep destination storage unavailable through a save and reload. Replaying the clock event cannot duplicate the promise. After a partial delivery, replay the storage receipt and verify exactly-once acceptance and preservation of the remainder.
- Overload requests by moving the player faster than they can complete. Never publish a stale room, actor or completion against reused data. Track work age, missed deadlines, dirty memory and retry counts to see which budget failed.

[Integration walkthrough](../integration.md) · [Reference consumer behavior](../../current-functionality/world-residency/gameplay-integration.md) · [Attribution](../../../ATTRIBUTION.md)

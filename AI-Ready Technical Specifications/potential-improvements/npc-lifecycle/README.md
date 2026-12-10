# Independent resident activity and ownership design

**Proposed improvement.** Build an explicit resident state machine over committed room data. The following defaults define one original implementation. [Reference resident behavior](../../current-functionality/npc-lifecycle/README.md)

Follow a fixture lease from claim through rerouting, cancellation and fresh work after reload. [Workshop event trace](../../../Supporting%20Resources/integration-event-trace.md)

## State and contracts

Keep a durable resident identity and saveable role, schedule and home assignment separate from the transient actor and controller. A live activity has a unique attempt ID, room handle and required capabilities, fixture handle, standable destination, rule revision, phase, deadlines and cancellation reason. Use separate stable identities with generations for rooms and fixtures. Position or type alone cannot distinguish replacements.

Read committed eligible rooms and world interaction affordances. Supply navigation with a destination and movement policy, and require arrival/failure associated with that request. The interaction service owns fixture claims and the completion receipt. Submit that receipt to production once if a rule produces an award. Animation observes state and reports defined completion signals, with a timeout.

## Select, claim, execute and cancel

1. On spawn or safe restoration, bind the controller and start ordinary thinking. Partition the day into data-authored periods with priorities and allowed activities. In ordinary thinking, prefer urgent safety and sleep transitions, then scheduled work. Check required capabilities and access. Rank rooms by role, current schedule, then stable tie-break or seeded random choice. Mark unreachable candidates temporarily so retries do not repeat the same failure every tick.
2. Request room entry at a current valid entrance. Accept an appropriate position or membership result and reject stale callbacks. Sample or index furniture affordances in the committed room. Check room capability, permission, role and fixture rules. Resolve a candidate stand tile from current collision and pass it to movement.
3. For exclusive use, atomically acquire a lease tied to the fixture handle, actor and attempt. Grant a finite approach deadline and renew only while the task makes valid progress. Multi-user fixtures can expose explicit capacity. Holding a claims lease neither proves reachability nor consumes materials. At arrival recheck the room, fixture, lease, standability and action policy before starting.
4. At each tick apply invalidation and safety checks before progression. This baseline permits at most one transition per decision tick, with priority for actor deletion or urgent safety, lost room/fixture/lease, schedule policy, movement or interaction completion, then new opportunities. Cancel on schedule end before execution. Let a short active interaction finish unless invalidated, or opt into an explicit interruptible rule. Tie asynchronous events to the attempt ID so old arrival and animation events cannot advance replacement work.
5. Move through planning, room entry, fixture approach, executing, finishing and thinking or recovery. An unreachable room returns to reconsideration after backoff. A failed fixture releases its lease and lets room thinking try another. A timeout cannot complete work. Revalidate before publishing a completion; emit one receipt and release the lease on success, failure, interruption, expiry, deletion or unload.
6. On room change, compare expected generation and required capabilities. Replanning can preserve an attempt after an in-place change if all dependencies remain valid. For a split/merge, the default releases claims and selects again. A migration policy may issue a fresh attempt against an explicit successor after verifying access, fixture and location. Same-type replacement never silently inherits the previous claim.

## Scale and restore

A small list of ambient residents can discover activities independently from room and world views. For competing scarce jobs, use a board of versioned orders with owner/lease, priority, prerequisites and lifecycle. Submit candidates through the same claim transaction as fixtures, handle expiry, and reinsert eligible orders once on cancellation. Stagger routine scans across actors or queue on capability changes. Keep cancellation and renewal checks responsive even when expensive decisions are postponed. Measure time to assign, starvation and contention.

A reliable baseline saves resident identity and durable work decisions, terminates transient motion and claims on unload, and re-enters thinking on return. If exact in-flight resume is required, persist the attempt and leases coherently or re-acquire after resolving all handles. Delivering durable output is an independent policy. If distant simulation is desired, schedule bounded coarse events with explicit world and resource inputs, an elapsed-time cursor and unique event IDs. Advance only activities whose abstraction permits unavailable collision. Reconcile current room and resource state once on return. Avoid inventing physical paths or silently awarding duplicate catch-up output.

## Acceptance scenarios

- Two same-tick claims choose one owner. Lease expiry, actor deletion and movement failure release ownership. A delayed old callback cannot claim again.
- A room keeps its ID during a harmless edit but loses the required capability during a different edit. The active attempt survives only the former. Recycled room and fixture IDs with different generations fail validation.
- Schedule end cancels approach and permits the configured execution policy. A higher-priority invalidation or safety guard still cancels. Verify a late animation signal cannot complete.
- An unavailable destination produces recoverable failure. Repeated failure avoids a busy loop and eventually permits retry after backoff or a topology revision.
- Save, unload and reload an actor with a claim. Verify cleanup and one valid new attempt, or a correctly recovered lease under the alternative policy.

[Independent navigation](../navigation/README.md) · [Independent production](../autonomous-production/README.md) · [Attribution](../../../ATTRIBUTION.md)

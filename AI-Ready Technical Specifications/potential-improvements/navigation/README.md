# Independent dynamic voxel navigation design

**Proposed improvement.** This design adds global budgeting and revision-safe routes. [Reference navigation](../../current-functionality/navigation/README.md)

The workshop example shows a route that changes while the room and resident attempt retain their identities. [Workshop event trace](../../../Supporting%20Resources/integration-event-trace.md)

## Request, collision and scheduling contracts

A request identifies the actor, request generation, goal or arrival region, optional target handle, movement permissions and actor collision profile. Responses identify the same generation and carry arrived, route ready, retryable unavailable, unreachable, budget exhausted or superseded status. Keep the current intent and waypoint cursor on the actor. Persist a durable goal only if the actor design requires it. Recompute transient paths after load against current collision.

World queries return clearance, support, connection type and collision version. Differentiate unknown data from blocked cells. Define cardinal moves, legal elevation transitions, actor height/width, fall/jump rules and hazard policy. For diagonals, apply a deliberate flank rule using the swept footprint. Give closed usable doors explicit transitions and pressure or permission checks. Keep door use separate from motion steering.

1. On a new request, cancel any older queue item for that actor. Try direct steering only against validated local swept collision. Use a progress timer and explicit thresholds to escalate when an actor stalls. An appropriate initial policy can require meaningful progress within one second and a new route after a second stall, with tuning through fixtures and telemetry. Treat these as project parameters.
2. Add one outstanding search per actor and generation to a global round-robin queue. Allow a short per-actor slice and cap total time or expansions for the frame. Apply priority weights with aging. Work units should charge neighbor probes and data-structure overhead, not simply actor count. Bound active frontier/node storage, reconstruction length and search horizon independently.
3. Use a coordinate-to-node map, open priority queue, cost and predecessor fields. For shortest paths under the chosen motion cost model, use cost-plus-heuristic with an admissible heuristic, zero when uncertain, nonnegative edges and proper cheaper-arrival handling. Goal-distance-first is a cheaper alternative for ambient motion without an optimality promise. Use a stable tie-break and stop explicitly when the frontier empties or limits are exceeded.
4. Capture world chunk revisions for probed edges and the route footprint, including relevant nearby collision. Before using a completed route, check the request and target generations and revalidate affected route dependencies. Discard an obsolete request. On topology changes affecting a ready route, validate threatened edges and repair locally or request a new route. At execution, recheck the next edge and door interaction; a route cannot authorize a move through a freshly blocked cell.
5. If the next step goes through a door, request use with an ownership or capacity policy, wait under a timeout, recheck access and then traverse. If opening fails or the actor stops progressing toward the waypoint, release, wait/back off or replan. Exhaust the retry budget with a reason the behavior controller can act on. Resume distant/unknown routes on available data instead of retrying every tick.
6. Advance or clear the waypoint cursor on arrival, failure, cancellation or target replacement. Remove or retire stale chunk dependencies at the same time. Report the terminal status once for the current generation. Workload metrics should distinguish search latency, actor stall latency, memory caps and globally consumed frame time.

## Acceptance scenarios

| Scenario | Expected result |
| --- | --- |
| Target replaced while an earlier search is in the queue | Only the new request can steer the actor or report arrival. |
| Wall or locked door appears along a ready route | Unsafe edge rejected before traversal. The actor repairs, replans or reports a bounded failure. |
| Search touches an unavailable chunk | Wait for availability or report retryable data absence. Do not return a final geometry-impossible result solely for missing data. |
| Burst of searches on a busy edit tick | Global and per-actor caps hold, waiting requests age, and no single actor dispatches more than one active search. |
| Diagonal corner, low ceiling, one-way drop and door contention | The chosen collision profile and explicit movement rules determine each outcome. Door failure releases use and permits recovery. |
| Frontier or waypoint memory cap hits | Return a reasoned status and clean up. A prefix may be followed only if the system explicitly permits partial routes. |

[Resident activity contract](../npc-lifecycle/README.md) · [Attribution](../../../ATTRIBUTION.md)

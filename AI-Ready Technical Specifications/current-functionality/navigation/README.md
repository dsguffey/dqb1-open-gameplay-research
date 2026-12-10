# NPC movement and bounded voxel navigation

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** This describes the per-resident movement path, with local topology and collision supplied by the world. [Independent navigation design](../../potential-improvements/navigation/README.md)

## Inputs, outputs and state

Behavior supplies a world-space destination and movement permissions. Movement owns that target, current mode, progress tracking, pending reset/failure state, a search and a waypoint cursor. It outputs direction, jump intent and arrival or failure to the actor and behavior controller. Collision queries supply support, actor clearance and placed-part state. Door interaction is a movement-side concern, and furniture ownership remains in [NPC behavior](../npc-lifecycle/README.md).

The planner uses integer XYZ keys, an open and closed collection, a goal-distance value, accumulated step cost and predecessor indices. Reconstructed waypoints are world-space positions. One actor owns one search and one waypoint buffer. Each holds up to 400 entries in the inspected system.

The open-entry choice scans the frontier linearly, and duplicate handling adds lookup work. The 15-iteration slice therefore bounds search steps per actor but does not impose a fixed cost per step or a settlement-wide budget. At the behavior boundary, the inspected furniture-approach state explicitly suppresses jumping for its move request. Room entry is a separate movement request. A room can be reachable while the standing position for a particular action still fails its approach policy.

## Request, traversal and recovery

1. Receive a target. A changed target raises reset. A positional request can begin with direct steering. Movement can choose direct, jump, search-assisted modes with different jump permissions, or warp in paths whose policy permits it. Warp is not an established ordinary remedy for a blocked fixture.
2. When direct motion makes insufficient progress, initialize search for the current request. Retain frontier and node data between update slices. One pathfinder update requests up to 15 search iterations per actor. That count limits expansions, while frontier and duplicate scans add variable work.
3. Prefer the open entry with the smallest stored integer-truncated Euclidean distance to the goal. Strict comparison keeps the first encountered entry when values tie. Accumulated travel cost is tracked separately and cheaper arrivals to known coordinates can update their predecessor. The observed priority rule does not establish a cost-plus-heuristic frontier or a shortest-path guarantee.
4. Evaluate four cardinal offsets and consider diagonals conditionally using cardinal clearance results. Probe live collision, support, actor height and the permissions for jumping or crossing elevation changes. The inspected support branch can search down four cells below the source height. Slopes, fluid hazards and placed-object collision participate. This is a different diagonal rule from room recognition. Exact authored traversal behavior for every shape and actor is **Unresolved**.
5. Use predecessor links to reconstruct the route into the bounded waypoint array. Advance along waypoints using movement and jump intent. Check progress per target or waypoint, and re-read relevant local collision and slope data during movement. Near doors a separate check can invoke the interactive door helper. Search traversability and ability to use a particular door are different checks.
6. Report arrival, failure or reset through movement. A waypoint that remains stalled can flag failure and reset. The behavior state owns what comes after failure. Room-entry failure can enter error wandering, while a failed furniture approach returns to room thinking. Changing the request invalidates its old route. A room entrance or fixture approach still needs appropriate actor-side checks.

## Mutable-world boundary

Search expansions read logical world collision even when a grid has no render handle. A genuinely missing grid can produce a false coarse collision result. Ordinary neighbor expansion still requires ground support, so an entirely unmapped candidate column supplies no valid ground neighbor through that path. Traversal can discover a new obstruction before arrival. [World query and availability details](../world-residency/collision-queries.md) The inspected edit path showed changes to world/grid data and room invalidation. No direct fanout to all NPC paths, revision stamp or precomputed navigation mesh was identified in that path. A terrain change can produce a mixture of old and new search observations across slices. Exact stale-route abandonment latency and precise stall thresholds are **Unresolved** in the documented trace. The recovery pattern does not require exact thresholds to implement independently.

The [explicit replacement event](../world-residency/area-replacement.md) holds ordinary resident route ticks through its pause reason. Its resident relocation writes positions without issuing path cancellation. When movement resumes, the ordinary destination, probe and progress logic still apply. A complete request-by-request outcome is **Unresolved**.

The active controller loop supplies per-resident ticks. Local search caps are useful for bounded actor populations. A global path budget, global crowd planner and exact in-flight movement behavior at genuine mapping changes remain **Unresolved** for the reference.

## Verification scenarios

- Send the actor through unobstructed floor, then around a wall. Check direct movement, search escalation, incremental progress, route reconstruction and arrival.
- Put two frontier candidates at the same truncated distance. Establish a stable tie in a fixed order. Give a coordinate a cheaper predecessor and verify the update without changing the priority rule to cost-plus-distance.
- Exercise cardinal-dependent diagonals, head clearance, drop depth, slopes, fluid and jump disallowance, using distinct fixtures for topology and actor permission.
- Replace a target mid-search and block a doorway after a route is ready. Old results must not advance the new request in an independent implementation. Check bounded replanning or failure when the actor stops making progress.
- Cap an impossible search, force waypoint overflow in a synthetic planner, and load several searches together. Account for per-search limits separately from total time.

[Room entry and furniture approach](../npc-lifecycle/README.md) · [Research method](../../../Gameplay%20Design%20Insights/current-functionality/research-method.md) · [Attribution](../../../ATTRIBUTION.md)

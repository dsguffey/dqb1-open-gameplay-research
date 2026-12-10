# How voxel NPCs navigate terrain that players can edit

Send a resident to the far side of a room. With a clear floor it can walk there directly. Put a wall in its way and it needs a route around it. Add another wall halfway through the trip and even a previously good route can become unsafe. That second edit is the engineering problem I want to focus on. A search is one decision in an ongoing movement request.

**Statically verified · Dragon Quest Builders 1 on Steam PC, build 20265588.** [AI navigation handoff](../../../AI-Ready%20Technical%20Specifications/current-functionality/navigation/README.md) · [Independent navigation designs](../../potential-improvements/navigation/README.md)

```mermaid
flowchart TD
    Target["Current destination"] --> Steer["Try local steering"]
    Steer --> Progress{"Making progress?"}
    Progress -->|Yes| Direct["Steer until the destination is reached"]
    Progress -->|No| Search["Advance bounded voxel search"]
    Search --> Route["Reconstruct waypoints"]
    Route --> Follow["Follow next waypoint and handle doors"]
    Follow -->|Obstructed or stalled| Recover["Reset, retry or report failure"]
    Follow -->|Arrived| Arrive["Report arrival"]
    Direct --> Arrive
    classDef work fill:#173d52,stroke:#70b8d6,color:#ffffff
    class Search,Route work
```

Direct movement handles the cheap case first. The planner reads live support, actor clearance and obstacles. Diagonal navigation depends on neighboring cardinal clearance, which differs from the diagonal rule used to recognize rooms. Doors also have two roles. Their collision affects the route, and a local interaction decides what the actor does at a door.

[![Top-down plans show an unobstructed route, a detour around a partition, and a later edit that closes the detour.](../../assets/illustrations/09-navigation-rerouting.svg)](../../assets/illustrations/09-navigation-rerouting.svg)

*Synthetic routes illustrating direct steering, search escalation and recovery. The actual outcome depends on support, clearance, movement rules and the search budget.*

The reference remembers the distance to the goal and the cost already traveled. It picks the open node with the smallest stored goal distance and can retain a cheaper way to reach a known node. Consider a goal across a wall where the usable doorway is off to the side. Nodes closest to the goal can lead into a dead end, and the search can spend some of its limited budget there before exploring the useful detour. The reported ordering supplies no shortest-path guarantee.

Getting into the room and getting to a work position are separate promises. The traced furniture approach suppresses jumping. A resident can enter the workshop and still fail to reach a press placed behind a small step. That distinction gives a designer a place to enforce a controlled approach to a fixture without changing which routes the same resident can use elsewhere.

**Inferred rationale.** Small searches and direct movement make sense when routes are short and actor counts are modest. A local cap is simple to reason about for one resident. Many simultaneous searches still multiply the load. A global budget helps when construction can invalidate several routes at once. Sharing collision revisions helps distinguish an unaffected actor from one whose next step is now blocked.

When a route stalls, movement can flag a reset or failure. [Resident behavior](../npc-lifecycle/README.md) decides whether that means trying another fixture, choosing a new room or entering recovery. A grid can keep its collision after leaving the view. A genuinely missing column can look clear to a Boolean probe and still supplies no reachable ground step. Exact stale-route timing during special transitions remains **Unresolved**. [Illustrated grid seam](../world-residency/README.md) [Independent routing and recovery tradeoffs](../../potential-improvements/navigation/README.md)

[Research method and evidence labels](../research-method.md) · [Attribution](../../../ATTRIBUTION.md)

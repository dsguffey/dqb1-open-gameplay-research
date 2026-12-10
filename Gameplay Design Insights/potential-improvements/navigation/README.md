# Routing choices for settlements with many moving actors

**Proposed improvements.** Compare solver guarantees and how actors recover while a voxel world is edited. [Reference navigation case study](../../current-functionality/navigation/README.md) · [AI navigation design](../../../AI-Ready%20Technical%20Specifications/potential-improvements/navigation/README.md)

Start with local steering for clear short routes. Give it a progress condition so the actor knows when to ask for a search. A small per-actor search supports ambient walking, where a slightly longer detour is acceptable. When travel time affects logistics, choose a planner whose priority and heuristic match the movement-cost guarantee you need.

A private limit per actor does not control aggregate work. If several residents lose their routes when the player builds a partition, a global queue can advance each in a short slice. Queue aging keeps unseen residents from waiting forever. Cache only what can be revalidated. A changed chunk can flag affected paths, while the next step is still checked locally before traversal.

[![Four actors can each request fifteen search iterations. A proposed shared queue gives each a slice from one global cap.](../../assets/illustrations/10-navigation-budget.svg)](../../assets/illustrations/10-navigation-budget.svg)

*Four illustrative pathfinders use the reference per-update request limit for comparison. The shared budget is proposed. Bar lengths represent example work, with CPU time and a tuned cap left for measurement.*

At a door, decide whether the actor may open it, whether another actor owns its use, and how long to wait. A blocked route should end with a useful reason so resident behavior can try a different fixture, delay or ask for a new route. Missing terrain needs a retry or a separate status. Treating it as permanently blocked can make an actor abandon valid destinations as chunks become available.

Test an unobstructed destination, a route around a wall, a door locked during traversal, and a burst of tenants rerouting together. Compare route quality, actor recovery delay and peak search time separately. [AI request, budgeting and validation contract](../../../AI-Ready%20Technical%20Specifications/potential-improvements/navigation/README.md) · [Attribution](../../../ATTRIBUTION.md)

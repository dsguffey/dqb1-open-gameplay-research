# What makes an object fit

A builder rotates a long counter beside a wall. The cursor has to offer a useful position, the world has to decide whether the counter fits, and a later edit must still recognize the counter as one object. Those decisions use different information. The point the player looks at helps place it, while its logical footprint and support rules determine whether it belongs there.

**Statically verified.** A candidate placement uses the item's dimensions and facing to adjust its origin. Validation walks the oriented occupied volume and applies the item's support rule. A floor-mounted item and an item with a different required contact surface can use different checks. The action layer can also reject a physically fitting placement because an actor, a protected area, a special encounter or another contextual policy disallows it. These checks produce distinct failure reasons.

Once placed, the fixture has one owner and a base coordinate. Occupied cells can carry markers that lead back to it. That lets an edit hit the far end of a fixture, including a cell in a neighboring mapped grid, without treating the fixture as several objects. Collision is written from the part's collision eligibility and extent. Render updates, room recognition and blueprint validation use their own paths. An eligible support break can find dependent pieces on a neighboring surface and remove them through the break flow. The traced dependency checks are spatial and rule-based.

**Inferred rationale.** Separating aiming from authority lets the cursor find a nearby sensible snap position without relaxing the support or clearance rules. Updating only touched grids and nearby consumers keeps world scale out of the immediate placement decision. These properties let a small action have consistent consequences across the settlement.

The useful player-facing distinction is the reason a placement fails. A counter that lacks support needs a different repair from one whose far end hits another fixture. A preview can point to the failed condition while the world continues to enforce the same rule when placement is confirmed.

**Unresolved.** The exact support and removal policy for every object category, and a general automatically connecting furniture system, were outside the confirmed trace. Render-neighbor invalidation alone does not establish auto-joining gameplay. [Technical handoff](../../../AI-Ready%20Technical%20Specifications/current-functionality/construction-placement/README.md) · [Independent placement design](../../../AI-Ready%20Technical%20Specifications/potential-improvements/construction-placement/README.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

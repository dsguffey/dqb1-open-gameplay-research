# v0.4 — Area Transitions and Simulation Restoration

A resident is on the way to a bench when the player confirms an area reset. The room may have a bonus pending, and the terrain supporting the route is about to change. This release follows which systems stop, which still run and what has to happen before ordinary gameplay resumes. [Illustrated world case study](world-residency/README.md)

## Recovered behavior

- **World reconstruction and collision.** The event retires selected rooms and repositions eligible residents before generation. Ordered jobs clear and rebuild selected terrain and parts in the existing backing. Eligible writes update collision as the work proceeds. [Area replacement reference](../../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/area-replacement.md) · [Collision and world queries](../../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/collision-queries.md)
- **Simulation suspension and readiness.** Ordinary resident decisions and clock advancement pause. The game manager also withholds town updates during reconstruction. Some actor ground reads remain reachable, and the outer frame still dispatches physics. [World and gameplay integration](../../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/gameplay-integration.md)
- **Restoration and rendering.** Manager readiness lets render-grid work resume while fade-in and the completion message can still hold the event pause. Retired rooms can be rediscovered through ordinary recognition. The relocation trace updates positions without a blanket reset of routes and activities. Retiring a room clears its pending bonus. [World lifecycle](../../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/world-lifecycle.md) · [Resident lifecycle](../../AI-Ready%20Technical%20Specifications/current-functionality/npc-lifecycle/README.md)
- **Illustrated research highlights.** The updated overview connects door-seeded rooms and update latency to resident tasks, routes, delayed rewards, world residency and explicit reconstruction. [Accumulated research highlights](research-highlights.md)

## Independent design

For a bounded settlement, suspend ordinary simulation, stage the new terrain and seam collision, reject obsolete work by generation, and reconcile room identities and actor placements at a coherent cutover. Keep committed orders, outstanding output and delivery receipts in the durable checkpoint. Presentation can catch up independently. [Transition restoration handoff and acceptance cases](../../AI-Ready%20Technical%20Specifications/potential-improvements/world-residency/transition-restoration.md)

## Evidence and scope

The reference findings come from static analysis of Dragon Quest Builders 1, Steam PC build 20265588, and describe one successful reset path. Calling paths for actor queries are established. Exact physical contacts during mutation and the fate of individual suspended activities remain unresolved. The case study labels inferred rationale, and the independent architecture is a proposal. [Research method](research-method.md)

Directed by **David Guffey, Technical Design Consultant**, with AI-assisted investigation, verification and drafting. [Handbook index](../../README.md) · [Attribution and CC BY 4.0](../../ATTRIBUTION.md) · [v0.3 release notes](world-residency-release.md)

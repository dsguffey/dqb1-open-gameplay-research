# v0.3 — World Residency and Persistent Simulation

When you walk away from a voxel workshop, its walls can leave the screen while a resident is still working and a cabinet is still eligible for delivery. Version 0.3 traces the systems that decide what continues to work and what changes when the logical grid itself is unavailable. [Human case study](world-residency/README.md)

## What changed

- **World and render lifetimes.** The inspected stage holds logical grid data independently of the proximity-driven render cache. An ordinary render eviction leaves mapped blocks, parts and collision available to gameplay. [World layout and lifecycle](../../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/world-lifecycle.md)
- **Collision architecture.** Follow packed collision cells, cross-grid part contributions and the eligible edit path that updates collision inline. Room reevaluation and mesh updates advance on their own schedules. [Collision and world queries](../../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/collision-queries.md)
- **Cross-system behavior.** The inspected live-resident dispatch uses actor and controller state. Room rechecks, navigation support probes and timed deliveries each handle missing logical data differently. [Gameplay integration](../../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/gameplay-integration.md)
- **Independent designs.** Use explicit availability states, revision-checked world updates and bounded scheduling. Consumer contracts cover provisional rooms, resident activity, navigation and durable output across save and reload. [Streamed world design](../../AI-Ready%20Technical%20Specifications/potential-improvements/world-residency/README.md) · [Simulation contracts](../../AI-Ready%20Technical%20Specifications/potential-improvements/world-residency/simulation-contracts.md)
- **Illustrated explanations.** The workshop opening and diagrams throughout the Human handbook show how a room is recognized, why a title can lag an edit, when a resident abandons a task, how routing recovers and what happens when a delivery only partly fits. Captions identify synthetic examples, static findings and proposals. [Illustrated handbook index](../../README.md)

## Evidence and scope

Current Functionality covers statically inspected paths in Dragon Quest Builders 1, Steam PC build 20265588. Exact transition ordering, some distant actor lifecycles and runtime latency remain unresolved. Potential Improvements contain independent designs and acceptance scenarios. [Research method](research-method.md) · [AI world residency handoff](../../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/README.md)

Directed by **David Guffey, Technical Design Consultant**, with AI-assisted investigation, verification and drafting. [Attribution and CC BY 4.0](../../ATTRIBUTION.md) · [v0.2 handbook expansion](handbook-expansion.md) · [v0.1 release notes](release-notes.md)

# v0.1 — Room Management and Gameplay Architecture

This release is an illustrated engineering handbook for people building editable worlds and settlement simulations. Each topic has a Human chapter and an AI reference, with independent designs grouped under Potential Improvements.

- **Room recognition and management.** Follow a doorway-seeded flood search through bounds checks, furniture classification and committed room state. Learn why an edit can require geometry and content work and how the HUD reads the result. [Room management case study](room-management/README.md)
- **NPC decisions and navigation.** See how state interrupts, room and fixture validation, direct movement and a bounded voxel search divide the work. [NPC case study](npc-lifecycle/README.md)
- **One room-bonus production path.** Trace a qualifying furniture action through timed delivery to storage. Compare what an in-memory backup retains with what a fresh save load restores. [NPC case study](npc-lifecycle/README.md)
- **Independent designs.** Evaluate spatial invalidation, versioned room and fixture identity, routing budgets and persistent production. [Room design alternatives](../potential-improvements/room-management/README.md) · [NPC design alternatives](../potential-improvements/npc-lifecycle/README.md)

The inspected reference is Dragon Quest Builders 1 on Steam PC, build **20265588**. The recovered findings are static and scoped to the inspected paths. Runtime latency, fully unloaded NPC behavior and the consequences of stale targets in play remain unresolved. [Research method](research-method.md)

Directed by **David Guffey, Technical Design Consultant**, with AI-assisted investigation, verification and drafting. [Handbook index](../../README.md) · [License and attribution](../../ATTRIBUTION.md)

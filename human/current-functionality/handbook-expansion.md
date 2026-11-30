# v0.2 · Gameplay Engineering Handbook — Expanded Design Specifications

Version 0.2 expands the v0.1 case studies into a handbook for teams building editable voxel worlds and settlement simulations. The Human chapters start with a concrete gameplay problem and show why the design decision matters. The standalone AI handoffs spell out the data, inputs, outputs, processing order, failure handling and acceptance scenarios for a comparable system.

## Design and implementation topics

- **Rooms that survive edits.** Follow a doorway through geometry validation, object classification, scheduling and publication. The breakdown shows when a room can retain its identity, how residents read committed state, and where separate geometry and contents invalidation can save work. [Human case study](room-management/README.md) · [AI room handoff](../../ai/current-functionality/room-management/README.md) · [Independent room design](../../ai/potential-improvements/room-management/README.md)
- **Resident activity and ownership.** Trace room and fixture selection, eligibility, movement handoff and interruption. Compare coordinate checks with leases and versioned identities for tasks that must survive construction edits. [Human case study](npc-lifecycle/README.md) · [AI resident handoff](../../ai/current-functionality/npc-lifecycle/README.md) · [Independent resident design](../../ai/potential-improvements/npc-lifecycle/README.md)
- **Navigation through changing terrain.** See how direct steering, a bounded voxel search and live collision checks cooperate. The alternative design specifies request generations, a global search budget and recovery when terrain or targets change. [Human case study](navigation/README.md) · [AI navigation handoff](../../ai/current-functionality/navigation/README.md) · [Independent navigation design](../../ai/potential-improvements/navigation/README.md)
- **Production and delivery.** Follow one room bonus from a completed activity to a clock-triggered storage attempt. Use the independent designs to choose between ambient rewards and resource-backed orders with durable delivery and partial capacity. [Human case study](autonomous-production/README.md) · [AI production handoff](../../ai/current-functionality/autonomous-production/README.md) · [Independent production design](../../ai/potential-improvements/autonomous-production/README.md)

The integration walkthrough connects room commits, NPC claims, navigation and delivery in one test scenario. It covers replacing a fixture during approach, accepting only part of a delivery, and loading the save without duplicating output. [End-to-end walkthrough](../../ai/potential-improvements/integration.md)

## Evidence and scope

The reference findings come from static analysis of Dragon Quest Builders 1 on Steam PC, build 20265588. The independent designs and acceptance scenarios specify choices for new games. The assessment used documentation walkthroughs. It did not build a gameplay framework or measure runtime parity. Exact edit-to-HUD timing, all fixture/door cases, mid-action restore and fully unloaded-world behavior remain open. [Research method](research-method.md)

Directed by **David Guffey, Technical Design Consultant**, with AI-assisted investigation, verification and drafting. Original documentation is licensed under CC BY 4.0 to the extent of the project's rights. [Handbook index](../../README.md) · [v0.1 release notes](release-notes.md) · [Attribution](../../ATTRIBUTION.md)

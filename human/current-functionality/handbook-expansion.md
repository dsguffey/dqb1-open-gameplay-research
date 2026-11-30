# Expanded engineering handoffs

This handbook update restores implementation details to the build 20265588 case studies and gives each gameplay system a reusable independent design. [Handbook index](../../README.md)

- [Rooms](room-management/README.md) now have dedicated AI references for [geometry](../../ai/current-functionality/room-management/geometry.md), [scheduling and identity](../../ai/current-functionality/room-management/lifecycle.md), and [classification](../../ai/current-functionality/room-management/classification.md).
- [Resident behavior](npc-lifecycle/README.md) explains where task state, room permissions, fixture ownership and interruption meet.
- [Navigation](navigation/README.md) has its own movement and search case study, including changes to terrain during a route.
- [Autonomous production](autonomous-production/README.md) follows one bonus from activity completion to timing, storage, destruction and save/load outcomes.
- Each topic has an independent design and synthetic acceptance scenarios. The reference evidence remains static. [Research method](research-method.md)

[Original v0.1 release notes](release-notes.md) · [Attribution](../../ATTRIBUTION.md)

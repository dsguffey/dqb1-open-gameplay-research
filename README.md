# DQB1 Open Gameplay Research

**v0.1 — Room Management and Gameplay Architecture**

How does a voxel game decide that a few walls and a door form a room? What happens when the player moves a chair, breaks a wall, or changes a room an NPC is already walking toward? This independent engineering handbook uses Dragon Quest Builders 1 as a case study in keeping simulation cost bounded while players edit the world.

**Start with [How to update rooms efficiently in a voxel game](human/current-functionality/room-management/README.md).** The illustrated chapter follows a doorway-seeded search from discovery to classification, then shows how NPCs and the HUD consume committed room state. The companion NPC study follows activity selection, navigation and one deferred production path.

[Illustrated research highlights](human/current-functionality/research-highlights.md) · [Release notes](human/current-functionality/release-notes.md) · [Research method](human/current-functionality/research-method.md)

## Room recognition and management

| Audience | Current Functionality | Potential Improvements |
| --- | --- | --- |
| Human | [Voxel room recognition, update budgets and identity](human/current-functionality/room-management/README.md) | [Spatial invalidation, stable room IDs and adaptive work budgets](human/potential-improvements/room-management/README.md) |
| AI | [Room data model and scheduling reference](ai/current-functionality/room-management/README.md) | [Independent room design and acceptance criteria](ai/potential-improvements/room-management/README.md) |

## NPC decisions, navigation and production

| Audience | Current Functionality | Potential Improvements |
| --- | --- | --- |
| Human | [Settlement NPCs in an editable world](human/current-functionality/npc-lifecycle/README.md) | [Navigation and production for larger settlements](human/potential-improvements/npc-lifecycle/README.md) |
| AI | [NPC task and navigation reference](ai/current-functionality/npc-lifecycle/README.md) | [Independent NPC design and acceptance criteria](ai/potential-improvements/npc-lifecycle/README.md) |

## Evidence and scope

The reference is **Dragon Quest Builders 1, Steam PC, App ID 2436570, build 20265588**. The current-functionality chapters report static evidence from that build. Player-visible timings and other runtime outcomes remain unmeasured. The handbook distinguishes **Statically verified**, **Runtime verified**, **Externally reported**, **Inferred**, **Unresolved** and **Proposed improvement**. [Research method and evidence labels](human/current-functionality/research-method.md)

## Authorship and reuse

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation, set research priorities and evidence requirements, and evaluated architecture and design alternatives. AI-assisted work included static investigation, automation, verification, interpretation and drafting. Developers and coding agents can use these case studies to design independent systems.

This independent educational project has no affiliation with or endorsement from Square Enix or Valve. Original material is available under CC BY 4.0 to the extent of the project’s rights. [Attribution, third-party rights and voluntary in-game credit](ATTRIBUTION.md) · [License](LICENSE) · [Instructions for coding agents](AGENTS.md)

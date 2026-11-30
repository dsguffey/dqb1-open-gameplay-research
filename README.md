# DQB1 Open Gameplay Research

## Gameplay Engineering Handbook

How does a voxel game decide that walls and a door form a room? What happens when the player moves a chair, blocks an NPC's path or changes a room after a resident has used it? This independent engineering handbook uses Dragon Quest Builders 1 to examine how editable worlds and settlement simulations fit together.

**Start with [How to update rooms efficiently in a voxel game](human/current-functionality/room-management/README.md).** The Human handbook explains mechanisms and tradeoffs. The AI handoffs specify service contracts, state, algorithms, failure handling and verification scenarios. Start a new implementation with the independent design for your topic.

[![An imagined voxel workshop with walls, a door, workbench, chair, storage and two residents.](human/assets/illustrations/01-conceptual-voxel-workshop.png)](human/assets/illustrations/01-conceptual-voxel-workshop.png)

*AI-generated conceptual scene of a fictional voxel settlement. It illustrates the setting for the case study.*

## New in v0.3 · World Residency and Persistent Simulation

Walk away from a workshop and its terrain can leave the screen while the stage still holds its blocks, parts and collision. The new case study follows what that separation means for room checks, resident activity, navigation and timed deliveries. The AI handoffs cover the world lifecycle, collision across grid boundaries and how each consumer responds when data is unavailable. The independent design gives developers explicit readiness, scheduling and persistence contracts for a world that also streams gameplay data.

New conceptual diagrams make the Human chapters easier to follow from a doorway flood and a delayed room update to route recovery and partial delivery. Select an illustration to open it at full size where a link is provided.

[What's new in v0.3](human/current-functionality/world-residency-release.md) · [World residency case study](human/current-functionality/world-residency/README.md) · [What changed in v0.2](human/current-functionality/handbook-expansion.md) · [Illustrated research highlights](human/current-functionality/research-highlights.md) · [Research method](human/current-functionality/research-method.md)

## Human handbook

| System | Current Functionality | Potential Improvements |
| --- | --- | --- |
| Room management | [Room recognition, updates and identity](human/current-functionality/room-management/README.md) | [Choosing a room architecture](human/potential-improvements/room-management/README.md) |
| Resident behavior | [How residents choose work](human/current-functionality/npc-lifecycle/README.md) | [Activity ownership and interruption](human/potential-improvements/npc-lifecycle/README.md) |
| Navigation | [How voxel NPCs navigate edits](human/current-functionality/navigation/README.md) | [Routing at settlement scale](human/potential-improvements/navigation/README.md) |
| Autonomous production | [Why room rewards arrive later](human/current-functionality/autonomous-production/README.md) | [Ambient rewards and reliable orders](human/potential-improvements/autonomous-production/README.md) |
| World residency | [What remains when terrain leaves the screen](human/current-functionality/world-residency/README.md) | [Designing streamed worlds](human/potential-improvements/world-residency/README.md) |

## AI engineering handoffs

| System | Current Functionality | Potential Improvements |
| --- | --- | --- |
| Room management | [Service overview](ai/current-functionality/room-management/README.md), [geometry](ai/current-functionality/room-management/geometry.md), [lifecycle](ai/current-functionality/room-management/lifecycle.md), [classification](ai/current-functionality/room-management/classification.md) | [Revision-safe room design](ai/potential-improvements/room-management/README.md) |
| Resident behavior | [Actor lifecycle, state guards and fixture actions](ai/current-functionality/npc-lifecycle/README.md) | [Task ownership, leases and recovery](ai/potential-improvements/npc-lifecycle/README.md) |
| Navigation | [Movement requests, collision, search and recovery](ai/current-functionality/navigation/README.md) | [Global work budgets and revision-safe paths](ai/potential-improvements/navigation/README.md) |
| Autonomous production | [Arming, delivery and persistence](ai/current-functionality/autonomous-production/README.md) | [Ambient or resource-backed outputs](ai/potential-improvements/autonomous-production/README.md) |
| World residency | [World layout, collision and consumers](ai/current-functionality/world-residency/README.md) · [Area replacement trace](ai/current-functionality/world-residency/area-replacement.md) | [Streamed world design](ai/potential-improvements/world-residency/README.md) · [Simulation contracts](ai/potential-improvements/world-residency/simulation-contracts.md) · [Transition restoration](ai/potential-improvements/world-residency/transition-restoration.md) |

[End-to-end independent implementation and acceptance walkthrough](ai/potential-improvements/integration.md)

## Evidence and scope

The reference is **Dragon Quest Builders 1, Steam PC, App ID 2436570, build 20265588**. Recovered functionality comes from static analysis of that build. Player-visible timing and several runtime outcomes remain unmeasured. Potential Improvements contain engine-independent designs and test scenarios. [Verification terminology](human/current-functionality/research-method.md)

## Authorship and reuse

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation, set research priorities and evidence requirements, and evaluated architecture and design alternatives. AI-assisted work included investigation, automation, verification, interpretation and drafting.

This independent educational project has no affiliation with or endorsement from Square Enix or Valve. Original material is available under CC BY 4.0 to the extent of the project’s rights. [Attribution and voluntary in-game credit](ATTRIBUTION.md) · [License](LICENSE) · [Instructions for coding agents](AGENTS.md)

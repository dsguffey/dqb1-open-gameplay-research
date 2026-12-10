# DQB1 Open Gameplay Research

## Gameplay Engineering Handbook

Build settlements where a room can give a resident a job, a blueprint can advance a quest, and construction decisions matter after the player remodels. This independent handbook studies the engineering behind those systems in Dragon Quest Builders 1. It is for game developers building editable worlds and for teams using coding agents to design, implement or review comparable gameplay.

- **Understand the design.** Follow a room from its first door to resident activity, production and progression. [Start the Human case studies](human/README.md)
- **Implement with a coding agent.** Choose a service contract, give the agent the relevant dependencies, and verify an original implementation with acceptance scenarios. [Start the AI implementation guide](ai/README.md) · [Copyable prompts](ai/prompt-examples.md)
- **Explore a system.** See how world edits, rooms, residents, quests, persistence and presentation connect. [Architecture map](handbook/architecture.md) · [Human chapter index](#human-handbook) · [AI chapter index](#ai-engineering-handoffs)

[![An imagined voxel workshop with walls, a door, workbench, chair, storage and two residents.](human/assets/illustrations/01-conceptual-voxel-workshop.png)](human/assets/illustrations/01-conceptual-voxel-workshop.png)

*AI-generated conceptual scene of a fictional voxel settlement. It illustrates the setting for the case study.*

## New in v0.9 · Living Settlements

A fixture placed across a grid seam can still be one object. A broken wall can change both a route and a room's functions. A low opening can start a flood that changes a crop's next growth check. These chapters follow the world and the services that react to its edits. [Construction placement](human/current-functionality/construction-placement/README.md) · [Settlement defense](human/current-functionality/settlement-defense/README.md) · [Crop growth](human/current-functionality/agriculture/README.md) · [Inland fluid](human/current-functionality/dynamic-environment/README.md)

An original headless workshop built from the public v0.8 handbook exercised recognition, movement, production, quest progression and reload. Use the case study to see what ran, then follow the same room, fixture, attempt, order and quest through the integration trace. [Implementation case study](handbook/workshop-implementation.md) · [Integration event trace](handbook/integration-event-trace.md) · [What's new in v0.9](human/current-functionality/living-settlements-release.md)

## v0.8 · Developer and AI Implementation Toolkit

Use the architecture map to see which services exchange state, then use the reading guides to find the mechanism or contract you need. The glossary and unresolved-question register show where the reference evidence ends and an independent implementation choice begins.

The room-recognition pilot pairs a versioned JSON contract with original pseudocode and synthetic expected results. The coding-agent examples turn the handbook into bounded tasks for implementing or reviewing rooms, resident activities and construction-aware progression.

[What's new in v0.8](human/current-functionality/toolkit-release.md) · [Room-recognition pilot](ai/potential-improvements/room-management/pilot/README.md) · [Illustrated research highlights](human/current-functionality/research-highlights.md) · [Research method](human/current-functionality/research-method.md)

Earlier releases cover [gameplay discovery and sandbox settlements](human/current-functionality/gameplay-discovery-release.md), [rooms, residents and settlement progression](human/current-functionality/settlement-progression-release.md), [blueprint recognition and construction-aware quests](human/current-functionality/construction-objectives-release.md), [area reconstruction and simulation restoration](human/current-functionality/area-transitions-release.md), [world residency and collision](human/current-functionality/world-residency-release.md), and [the expanded engineering handbook](human/current-functionality/handbook-expansion.md).

## Human handbook

| System | Current Functionality | Potential Improvements |
| --- | --- | --- |
| Construction objectives | [When a construction becomes a quest accomplishment](human/current-functionality/construction-objectives/README.md) | [Designing construction-aware quests](human/potential-improvements/construction-objectives/README.md) |
| Room management | [Room recognition, updates and identity](human/current-functionality/room-management/README.md) | [Choosing a room architecture](human/potential-improvements/room-management/README.md) |
| Settlement progression | [How a room becomes a campaign milestone](human/current-functionality/settlement-progression/README.md) | [Keeping earned progress through rebuilding](human/potential-improvements/construction-objectives/README.md) |
| Settlement defense | [When a settlement becomes the battlefield](human/current-functionality/settlement-defense/README.md) | [Designing editable-world encounters](ai/potential-improvements/settlement-defense/README.md) |
| Construction placement | [What makes an object fit](human/current-functionality/construction-placement/README.md) | [Designing context-sensitive placement](ai/potential-improvements/construction-placement/README.md) |
| Crop growth | [Growing crops as part of the town](human/current-functionality/agriculture/README.md) | [Designing scheduled crop growth](ai/potential-improvements/agriculture/README.md) |
| Dynamic environment | [How an edit starts a flood](human/current-functionality/dynamic-environment/README.md) | [Designing bounded environmental propagation](ai/potential-improvements/dynamic-environment/README.md) |
| Room-gated capabilities | [How a dressing room changes resident behavior](human/current-functionality/room-capabilities/README.md) | [Live facilities and lasting outcomes](human/potential-improvements/room-management/README.md) |
| Resident behavior | [How residents choose work](human/current-functionality/npc-lifecycle/README.md) | [Activity ownership and interruption](human/potential-improvements/npc-lifecycle/README.md) |
| Navigation | [How voxel NPCs navigate edits](human/current-functionality/navigation/README.md) | [Routing at settlement scale](human/potential-improvements/navigation/README.md) |
| Autonomous production | [Why room rewards arrive later](human/current-functionality/autonomous-production/README.md) | [Ambient rewards and reliable orders](human/potential-improvements/autonomous-production/README.md) |
| Recipe discovery | [How crafting teaches the next recipe](human/current-functionality/recipe-discovery/README.md) | [Designing discovery through play](human/potential-improvements/autonomous-production/README.md#teaching-recipes-through-play) |
| Sandbox settlement | [How a sandbox settlement grows without a town level](human/current-functionality/sandbox-settlement/README.md) | [Room and settlement policies](human/potential-improvements/room-management/README.md) |
| World residency | [What remains when terrain leaves the screen](human/current-functionality/world-residency/README.md) | [Designing streamed worlds](human/potential-improvements/world-residency/README.md) |

## AI engineering handoffs

| System | Current Functionality | Potential Improvements |
| --- | --- | --- |
| Construction objectives | [Blueprint recognition and quest state](ai/current-functionality/construction-objectives/README.md) | [Spatial validation, quest conditions and durable rewards](ai/potential-improvements/construction-objectives/README.md) |
| Room management | [Service overview](ai/current-functionality/room-management/README.md), [geometry](ai/current-functionality/room-management/geometry.md), [lifecycle](ai/current-functionality/room-management/lifecycle.md), [classification](ai/current-functionality/room-management/classification.md) | [Revision-safe room design](ai/potential-improvements/room-management/README.md) |
| Settlement progression | [Room quests, town and flag levels, and resident eligibility](ai/current-functionality/settlement-progression/README.md) | [Durable outcomes and current use](ai/potential-improvements/construction-objectives/README.md) |
| Settlement defense | [Wave, damage and resident contracts](ai/current-functionality/settlement-defense/README.md) | [Construction-aware defense design](ai/potential-improvements/settlement-defense/README.md) |
| Construction placement | [Pose, support, occupancy and edits](ai/current-functionality/construction-placement/README.md) | [Independent placement contract](ai/potential-improvements/construction-placement/README.md) |
| Crop growth | [Enrollment, environmental gates and persistence](ai/current-functionality/agriculture/README.md) | [Independent crop growth contract](ai/potential-improvements/agriculture/README.md) |
| Dynamic environment | [Inland fluid queue, cell storage and save](ai/current-functionality/dynamic-environment/README.md) · [Height limits and rendering](ai/current-functionality/dynamic-environment/fluid-architecture.md) | [Independent fluid architectures](ai/potential-improvements/dynamic-environment/README.md) |
| Room-gated capabilities | [Live facilities, resident outfits and recipe discovery](ai/current-functionality/room-capabilities/README.md) | [Capability ownership and persistence](ai/potential-improvements/room-management/README.md) |
| Resident behavior | [Actor lifecycle, state guards and fixture actions](ai/current-functionality/npc-lifecycle/README.md) | [Task ownership, leases and recovery](ai/potential-improvements/npc-lifecycle/README.md) |
| Navigation | [Movement requests, collision, search and recovery](ai/current-functionality/navigation/README.md) | [Global work budgets and revision-safe paths](ai/potential-improvements/navigation/README.md) |
| Autonomous production | [Arming, delivery and persistence](ai/current-functionality/autonomous-production/README.md) | [Ambient or resource-backed outputs](ai/potential-improvements/autonomous-production/README.md) |
| Recipe discovery | [Item histories, inspiration and station eligibility](ai/current-functionality/recipe-discovery/README.md) | [Independent discovery and recovery](ai/potential-improvements/autonomous-production/README.md#optional-recipe-unlocks-and-recovery) |
| Sandbox settlement | [Recruitment, functional construction and hidden state](ai/current-functionality/sandbox-settlement/README.md) | [Independent room and settlement policies](ai/potential-improvements/room-management/README.md) |
| World residency | [World layout, collision and consumers](ai/current-functionality/world-residency/README.md) · [Area replacement trace](ai/current-functionality/world-residency/area-replacement.md) | [Streamed world design](ai/potential-improvements/world-residency/README.md) · [Simulation contracts](ai/potential-improvements/world-residency/simulation-contracts.md) · [Transition restoration](ai/potential-improvements/world-residency/transition-restoration.md) |

[End-to-end independent implementation and acceptance walkthrough](ai/potential-improvements/integration.md)

[Shared glossary](handbook/glossary.md) · [Unresolved research questions](handbook/unresolved-questions.md) · [Room-recognition schema and fixture pilot](ai/potential-improvements/room-management/pilot/README.md)

## Evidence and scope

The reference is **Dragon Quest Builders 1, Steam PC, App ID 2436570, build 20265588**. Recovered functionality comes from static analysis of that build. Player-visible timing and several runtime outcomes remain unmeasured. Potential Improvements contain engine-independent designs and test scenarios. [Verification terminology](human/current-functionality/research-method.md)

## Authorship and reuse

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation, set research priorities and evidence requirements, and evaluated architecture and design alternatives. AI-assisted work included investigation, automation, verification, interpretation and drafting.

This independent educational project has no affiliation with or endorsement from Square Enix or Valve. Original material is available under CC BY 4.0 to the extent of the project’s rights. [Attribution and voluntary in-game credit](ATTRIBUTION.md) · [License](LICENSE) · [Instructions for coding agents](AGENTS.md)

[Research acknowledgments](handbook/research-acknowledgments.md)

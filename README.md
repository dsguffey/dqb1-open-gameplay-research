# DQB1 Open Gameplay Research

## The Gameplay Engineering Handbook

Build settlements where a room gives an autonomous resident something to do, a blueprint can advance a quest, and remodeling changes what the town can do while preserving earned progress. This independent handbook studies how Dragon Quest Builders 1 makes those systems work in an editable world. It is for game developers and teams using coding agents to design, implement or review comparable gameplay.

**DQB1 — Current Functionality** traces systems through static analysis of Steam PC build 20265588. **DQB2 — Gameplay Evolution** draws on publisher documentation, attributed gameplay reports and public save-format research. **Potential Improvements** contains original designs and proposed verification scenarios. [Research method](human/current-functionality/research-method.md) · [DQB2 source notes](comparative/sources.md)

- **Understand the design.** Follow a room from its first door to resident activity, production and progression. [Gameplay Design Insights](human/README.md)
- **Implement with a coding agent.** Choose a service contract, give the agent the relevant dependencies, and verify an original implementation with acceptance scenarios. [AI-Ready Technical Specifications](ai/README.md) · [Copyable prompts](ai/prompt-examples.md)
- **Explore a system.** See how world edits, rooms, residents, quests, persistence and presentation connect. [Architecture map](handbook/architecture.md) · [DQB2 — Gameplay Evolution](comparative/README.md)

[![An imagined voxel workshop with walls, a door, workbench, chair, storage and two residents.](human/assets/illustrations/01-conceptual-voxel-workshop.png)](human/assets/illustrations/01-conceptual-voxel-workshop.png)

*AI-generated conceptual scene of a fictional voxel settlement. It illustrates the setting for the case study.*

## How the systems fit

- **Functional construction.** Recognize rooms and blueprints after edits, give nearby objects gameplay meaning, and turn a live building condition into a lasting quest accomplishment. [Room recognition](human/current-functionality/room-management/README.md) · [Construction-aware quests](human/current-functionality/construction-objectives/README.md)
- **Intelligent settlements.** Give residents reasons to choose a workspace, navigate to it, abandon invalid work, and deliver output. Let facilities matter without requiring the player to assign every task. [Resident behavior](human/current-functionality/npc-lifecycle/README.md) · [Autonomous production](human/current-functionality/autonomous-production/README.md) · [Settlement progression](human/current-functionality/settlement-progression/README.md)
- **Resource-conscious simulation.** Keep mapped world state available outside the camera, budget deferred work, and let a broken wall or opened channel affect the systems that depend on it. [World residency](human/current-functionality/world-residency/README.md) · [Settlement defense](human/current-functionality/settlement-defense/README.md) · [Inland fluid](human/current-functionality/dynamic-environment/README.md)

## Build and verify

The AI handoffs specify state, ownership, update ordering, failure paths, and independent design choices. The room-recognition pilot supplies a versioned contract, original pseudocode, and synthetic inputs with expected results. [Room-recognition pilot](ai/potential-improvements/room-management/pilot/README.md) · [Coding-agent examples](ai/prompt-examples.md)

An original headless workshop built from the public v0.8 handbook ran recognition, route replanning, partial production delivery, quest report-back, and reload checks against synthetic data. The case study records what ran and where its results apply. The DQB1 gameplay findings come from static investigation. [Executed implementation case study](handbook/workshop-implementation.md) · [Integration event trace](handbook/integration-event-trace.md)

## v1.1 — Gameplay Evolution

The new DQB2 section compares two engineering problems across the games. One concerns how residents take on a construction project. The other concerns how taller fluid features change the needs of world storage and gameplay. The separately labeled construction specification puts those lessons to work in an original design. [v1.1 release notes](human/current-functionality/gameplay-evolution-release.md) · [DQB2 — Gameplay Evolution](comparative/README.md) · [Construction logistics specification](ai/potential-improvements/blueprint-logistics/README.md)

## v1.0 and earlier releases

v1.0 completes the primary DQB1 research program. It restores implementation details from the coverage audit, expands defense and environmental simulation, and documents the costs and alternatives of the shallow fluid design. The unresolved-question register records where further evidence is needed. [v1.0 release notes](human/current-functionality/handbook-v1-release.md) · [Illustrated research highlights](human/current-functionality/research-highlights.md) · [Unresolved questions](handbook/unresolved-questions.md)

Earlier releases cover [editable settlements and the workshop implementation](human/current-functionality/living-settlements-release.md), [the Developer and AI Implementation Toolkit](human/current-functionality/toolkit-release.md), [gameplay discovery and sandbox settlements](human/current-functionality/gameplay-discovery-release.md), [rooms, residents and settlement progression](human/current-functionality/settlement-progression-release.md), [blueprint recognition and construction-aware quests](human/current-functionality/construction-objectives-release.md), [area reconstruction and simulation restoration](human/current-functionality/area-transitions-release.md), [world residency and collision](human/current-functionality/world-residency-release.md), and [the expanded engineering handbook](human/current-functionality/handbook-expansion.md).

<a name="human-handbook"></a>

## Gameplay Design Insights

- **DQB2 — Gameplay Evolution** · [When residents build the plan](comparative/blueprint-construction.md) · [Water at different heights](comparative/fluid-architecture.md)
- **Potential Improvements** · [Delegating construction](human/potential-improvements/construction-objectives/README.md#let-residents-build-the-plan) · Additional original designs appear in the index below.

| System | DQB1 — Current Functionality | Potential Improvements |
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

<a name="ai-engineering-handoffs"></a>

## AI-Ready Technical Specifications

- **DQB2 — Gameplay Evolution** · [Construction and logistics evidence](comparative/blueprint-evidence.md) · [Fluid representation evidence](comparative/fluid-evidence.md)
- **Potential Improvements** · [Autonomous construction and material logistics](ai/potential-improvements/blueprint-logistics/README.md) · Additional original specifications appear in the index below.

| System | DQB1 — Current Functionality | Potential Improvements |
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

The reference is **Dragon Quest Builders 1, Steam PC, App ID 2436570, build 20265588**. Recovered functionality comes from static analysis of that build. Player-visible timing and several runtime outcomes remain unmeasured. DQB2 — Gameplay Evolution uses eligible public evidence with claim-level citations. Potential Improvements contain original designs and test scenarios. [Verification terminology](human/current-functionality/research-method.md) · [DQB2 source notes](comparative/sources.md)

## Authorship and reuse

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation, set research priorities and evidence requirements, and evaluated architecture and design alternatives. AI-assisted work included investigation, automation, verification, interpretation and drafting.

This independent educational project has no affiliation with or endorsement from Square Enix or Valve. Original material is available under CC BY 4.0 to the extent of the project’s rights. [Attribution and voluntary in-game credit](ATTRIBUTION.md) · [License](LICENSE) · [Instructions for coding agents](AGENTS.md)

[Research acknowledgments](handbook/research-acknowledgments.md)

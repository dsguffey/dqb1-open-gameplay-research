# DQB1 Open Gameplay Research

## The Gameplay Engineering Handbook

Build settlements where a room gives an autonomous resident something to do, a blueprint can advance a quest, and remodeling changes what the town can do while preserving earned progress. This independent handbook studies how Dragon Quest Builders 1 makes those systems work in an editable world. It is for game developers and teams using coding agents to design, implement or review comparable gameplay.

**DQB1 — Current Functionality** traces systems through static analysis of Steam PC build 20265588. **DQB2 — Gameplay Evolution** draws on publisher documentation, attributed gameplay reports and public save-format research. **Potential Improvements** contains original designs and proposed verification scenarios. [Research method](Gameplay%20Design%20Insights/current-functionality/research-method.md) · [DQB2 source notes](DQB2%20Gameplay%20Evolution/sources.md)

- **Understand the design.** Follow a room from its first door to resident activity, production and progression. [Gameplay Design Insights](Gameplay%20Design%20Insights/README.md)
- **Implement with a coding agent.** Choose a service contract, give the agent the relevant dependencies, and verify an original implementation with acceptance scenarios. [AI-Ready Technical Specifications](AI-Ready%20Technical%20Specifications/README.md) · [Copyable prompts](AI-Ready%20Technical%20Specifications/prompt-examples.md)
- **Explore a system.** See how world edits, rooms, residents, quests, persistence and presentation connect. [Architecture map](Supporting%20Resources/architecture.md) · [DQB2 — Gameplay Evolution](DQB2%20Gameplay%20Evolution/README.md)

[![An imagined voxel workshop with walls, a door, workbench, chair, storage and two residents.](Gameplay%20Design%20Insights/assets/illustrations/01-conceptual-voxel-workshop.png)](Gameplay%20Design%20Insights/assets/illustrations/01-conceptual-voxel-workshop.png)

*AI-generated conceptual scene of a fictional voxel settlement. It illustrates the setting for the case study.*

## How the systems fit

- **Functional construction.** Recognize rooms and blueprints after edits, give nearby objects gameplay meaning, and turn a live building condition into a lasting quest accomplishment. [Room recognition](Gameplay%20Design%20Insights/current-functionality/room-management/README.md) · [Construction-aware quests](Gameplay%20Design%20Insights/current-functionality/construction-objectives/README.md)
- **Intelligent settlements.** Give residents reasons to choose a workspace, navigate to it, abandon invalid work, and deliver output. Let facilities matter without requiring the player to assign every task. [Resident behavior](Gameplay%20Design%20Insights/current-functionality/npc-lifecycle/README.md) · [Autonomous production](Gameplay%20Design%20Insights/current-functionality/autonomous-production/README.md) · [Settlement progression](Gameplay%20Design%20Insights/current-functionality/settlement-progression/README.md)
- **Resource-conscious simulation.** Keep mapped world state available outside the camera, budget deferred work, and let a broken wall or opened channel affect the systems that depend on it. [World residency](Gameplay%20Design%20Insights/current-functionality/world-residency/README.md) · [Settlement defense](Gameplay%20Design%20Insights/current-functionality/settlement-defense/README.md) · [Inland fluid](Gameplay%20Design%20Insights/current-functionality/dynamic-environment/README.md)

## Build and verify

The AI handoffs specify state, ownership, update ordering, failure paths, and independent design choices. The room-recognition pilot supplies a versioned contract, original pseudocode, and synthetic inputs with expected results. [Room-recognition pilot](AI-Ready%20Technical%20Specifications/potential-improvements/room-management/pilot/README.md) · [Coding-agent examples](AI-Ready%20Technical%20Specifications/prompt-examples.md)

An original headless workshop built from the public v0.8 handbook ran recognition, route replanning, partial production delivery, quest report-back, and reload checks against synthetic data. The case study records what ran and where its results apply. The DQB1 gameplay findings come from static investigation. [Executed implementation case study](Supporting%20Resources/workshop-implementation.md) · [Integration event trace](Supporting%20Resources/integration-event-trace.md)

## Multiple settlement organization

Follow the boundary between a resident's home, a room's footprint and the facilities or supplies a worker can use. The comparison also examines district construction goals and evidence for activity during travel. [How one island becomes several settlements](DQB2%20Gameplay%20Evolution/settlement-organization.md) · [Settlement organization and activity boundaries](DQB2%20Gameplay%20Evolution/settlement-evidence.md)

## Autonomous production and resource logistics

Follow what happens to a stocked kitchen, a timed workshop job, and a merchant’s goods. The comparison shows where local storage lets jobs feed each other and where a player-managed handoff still matters. [When residents turn supplies into meals and goods](DQB2%20Gameplay%20Evolution/autonomous-production.md) · [Production and resource logistics evidence](DQB2%20Gameplay%20Evolution/production-evidence.md)

## Autonomous agriculture

The agriculture comparison follows the route from field designation and seed supply to resident work, harvest and kitchen stock. The independent design extends the existing crop service with field jobs and material handoffs. [Gameplay Design Insights](DQB2%20Gameplay%20Evolution/agriculture.md) · [Agriculture evidence](DQB2%20Gameplay%20Evolution/agriculture-evidence.md) · [Potential Improvements](AI-Ready%20Technical%20Specifications/potential-improvements/agriculture/README.md#extend-growth-into-working-farms)

[Find chapters after the directory move](Supporting%20Resources/navigation-migration.md)

## v1.1 — Gameplay Evolution

The new DQB2 section compares two engineering problems across the games. One concerns how residents take on a construction project. The other concerns how taller fluid features change the needs of world storage and gameplay. The separately labeled construction specification puts those lessons to work in an original design. [v1.1 release notes](Gameplay%20Design%20Insights/current-functionality/gameplay-evolution-release.md) · [DQB2 — Gameplay Evolution](DQB2%20Gameplay%20Evolution/README.md) · [Construction logistics specification](AI-Ready%20Technical%20Specifications/potential-improvements/blueprint-logistics/README.md)

## v1.0 and earlier releases

v1.0 completes the primary DQB1 research program. It restores implementation details from the coverage audit, expands defense and environmental simulation, and documents the costs and alternatives of the shallow fluid design. The unresolved-question register records where further evidence is needed. [v1.0 release notes](Gameplay%20Design%20Insights/current-functionality/handbook-v1-release.md) · [Illustrated research highlights](Gameplay%20Design%20Insights/current-functionality/research-highlights.md) · [Unresolved questions](Supporting%20Resources/unresolved-questions.md)

Earlier releases cover [editable settlements and the workshop implementation](Gameplay%20Design%20Insights/current-functionality/living-settlements-release.md), [the Developer and AI Implementation Toolkit](Gameplay%20Design%20Insights/current-functionality/toolkit-release.md), [gameplay discovery and sandbox settlements](Gameplay%20Design%20Insights/current-functionality/gameplay-discovery-release.md), [rooms, residents and settlement progression](Gameplay%20Design%20Insights/current-functionality/settlement-progression-release.md), [blueprint recognition and construction-aware quests](Gameplay%20Design%20Insights/current-functionality/construction-objectives-release.md), [area reconstruction and simulation restoration](Gameplay%20Design%20Insights/current-functionality/area-transitions-release.md), [world residency and collision](Gameplay%20Design%20Insights/current-functionality/world-residency-release.md), and [the expanded engineering handbook](Gameplay%20Design%20Insights/current-functionality/handbook-expansion.md).

<a name="human-handbook"></a>

## Gameplay Design Insights

- **DQB2 — Gameplay Evolution** · [When residents build the plan](DQB2%20Gameplay%20Evolution/blueprint-construction.md) · [Water at different heights](DQB2%20Gameplay%20Evolution/fluid-architecture.md) · [From a watered plot to a working farm](DQB2%20Gameplay%20Evolution/agriculture.md) · [When residents turn supplies into meals and goods](DQB2%20Gameplay%20Evolution/autonomous-production.md) · [How one island becomes several settlements](DQB2%20Gameplay%20Evolution/settlement-organization.md)
- **Potential Improvements** · [Delegating construction](Gameplay%20Design%20Insights/potential-improvements/construction-objectives/README.md#let-residents-build-the-plan) · Additional original designs appear in the index below.

| System | DQB1 — Current Functionality | Potential Improvements |
| --- | --- | --- |
| Construction objectives | [When a construction becomes a quest accomplishment](Gameplay%20Design%20Insights/current-functionality/construction-objectives/README.md) | [Designing construction-aware quests](Gameplay%20Design%20Insights/potential-improvements/construction-objectives/README.md) |
| Room management | [Room recognition, updates and identity](Gameplay%20Design%20Insights/current-functionality/room-management/README.md) | [Choosing a room architecture](Gameplay%20Design%20Insights/potential-improvements/room-management/README.md) |
| Settlement progression | [How a room becomes a campaign milestone](Gameplay%20Design%20Insights/current-functionality/settlement-progression/README.md) | [Keeping earned progress through rebuilding](Gameplay%20Design%20Insights/potential-improvements/construction-objectives/README.md) |
| Settlement defense | [When a settlement becomes the battlefield](Gameplay%20Design%20Insights/current-functionality/settlement-defense/README.md) | [Designing editable-world encounters](AI-Ready%20Technical%20Specifications/potential-improvements/settlement-defense/README.md) |
| Construction placement | [What makes an object fit](Gameplay%20Design%20Insights/current-functionality/construction-placement/README.md) | [Designing context-sensitive placement](AI-Ready%20Technical%20Specifications/potential-improvements/construction-placement/README.md) |
| Crop growth | [Growing crops as part of the town](Gameplay%20Design%20Insights/current-functionality/agriculture/README.md) | [Designing scheduled crop growth](AI-Ready%20Technical%20Specifications/potential-improvements/agriculture/README.md) |
| Dynamic environment | [How an edit starts a flood](Gameplay%20Design%20Insights/current-functionality/dynamic-environment/README.md) | [Designing bounded environmental propagation](AI-Ready%20Technical%20Specifications/potential-improvements/dynamic-environment/README.md) |
| Room-gated capabilities | [How a dressing room changes resident behavior](Gameplay%20Design%20Insights/current-functionality/room-capabilities/README.md) | [Live facilities and lasting outcomes](Gameplay%20Design%20Insights/potential-improvements/room-management/README.md) |
| Resident behavior | [How residents choose work](Gameplay%20Design%20Insights/current-functionality/npc-lifecycle/README.md) | [Activity ownership and interruption](Gameplay%20Design%20Insights/potential-improvements/npc-lifecycle/README.md) |
| Navigation | [How voxel NPCs navigate edits](Gameplay%20Design%20Insights/current-functionality/navigation/README.md) | [Routing at settlement scale](Gameplay%20Design%20Insights/potential-improvements/navigation/README.md) |
| Autonomous production | [Why room rewards arrive later](Gameplay%20Design%20Insights/current-functionality/autonomous-production/README.md) | [Ambient rewards and reliable orders](Gameplay%20Design%20Insights/potential-improvements/autonomous-production/README.md) |
| Recipe discovery | [How crafting teaches the next recipe](Gameplay%20Design%20Insights/current-functionality/recipe-discovery/README.md) | [Designing discovery through play](Gameplay%20Design%20Insights/potential-improvements/autonomous-production/README.md#teaching-recipes-through-play) |
| Sandbox settlement | [How a sandbox settlement grows without a town level](Gameplay%20Design%20Insights/current-functionality/sandbox-settlement/README.md) | [Room and settlement policies](Gameplay%20Design%20Insights/potential-improvements/room-management/README.md) |
| World residency | [What remains when terrain leaves the screen](Gameplay%20Design%20Insights/current-functionality/world-residency/README.md) | [Designing streamed worlds](Gameplay%20Design%20Insights/potential-improvements/world-residency/README.md) |

<a name="ai-engineering-handoffs"></a>

## AI-Ready Technical Specifications

- **DQB2 — Gameplay Evolution** · [Construction and logistics evidence](DQB2%20Gameplay%20Evolution/blueprint-evidence.md) · [Fluid representation evidence](DQB2%20Gameplay%20Evolution/fluid-evidence.md) · [Autonomous agriculture evidence](DQB2%20Gameplay%20Evolution/agriculture-evidence.md) · [Production and resource logistics evidence](DQB2%20Gameplay%20Evolution/production-evidence.md) · [Settlement organization and activity boundaries](DQB2%20Gameplay%20Evolution/settlement-evidence.md)
- **Potential Improvements** · [Autonomous construction and material logistics](AI-Ready%20Technical%20Specifications/potential-improvements/blueprint-logistics/README.md) · Additional original specifications appear in the index below.

| System | DQB1 — Current Functionality | Potential Improvements |
| --- | --- | --- |
| Construction objectives | [Blueprint recognition and quest state](AI-Ready%20Technical%20Specifications/current-functionality/construction-objectives/README.md) | [Spatial validation, quest conditions and durable rewards](AI-Ready%20Technical%20Specifications/potential-improvements/construction-objectives/README.md) |
| Room management | [Service overview](AI-Ready%20Technical%20Specifications/current-functionality/room-management/README.md), [geometry](AI-Ready%20Technical%20Specifications/current-functionality/room-management/geometry.md), [lifecycle](AI-Ready%20Technical%20Specifications/current-functionality/room-management/lifecycle.md), [classification](AI-Ready%20Technical%20Specifications/current-functionality/room-management/classification.md) | [Revision-safe room design](AI-Ready%20Technical%20Specifications/potential-improvements/room-management/README.md) |
| Settlement progression | [Room quests, town and flag levels, and resident eligibility](AI-Ready%20Technical%20Specifications/current-functionality/settlement-progression/README.md) | [Durable outcomes and current use](AI-Ready%20Technical%20Specifications/potential-improvements/construction-objectives/README.md) |
| Settlement defense | [Wave, damage and resident contracts](AI-Ready%20Technical%20Specifications/current-functionality/settlement-defense/README.md) | [Construction-aware defense design](AI-Ready%20Technical%20Specifications/potential-improvements/settlement-defense/README.md) |
| Construction placement | [Pose, support, occupancy and edits](AI-Ready%20Technical%20Specifications/current-functionality/construction-placement/README.md) | [Independent placement contract](AI-Ready%20Technical%20Specifications/potential-improvements/construction-placement/README.md) |
| Crop growth | [Enrollment, environmental gates and persistence](AI-Ready%20Technical%20Specifications/current-functionality/agriculture/README.md) | [Independent crop growth contract](AI-Ready%20Technical%20Specifications/potential-improvements/agriculture/README.md) |
| Dynamic environment | [Inland fluid queue, cell storage and save](AI-Ready%20Technical%20Specifications/current-functionality/dynamic-environment/README.md) · [Height limits and rendering](AI-Ready%20Technical%20Specifications/current-functionality/dynamic-environment/fluid-architecture.md) | [Independent fluid architectures](AI-Ready%20Technical%20Specifications/potential-improvements/dynamic-environment/README.md) |
| Room-gated capabilities | [Live facilities, resident outfits and recipe discovery](AI-Ready%20Technical%20Specifications/current-functionality/room-capabilities/README.md) | [Capability ownership and persistence](AI-Ready%20Technical%20Specifications/potential-improvements/room-management/README.md) |
| Resident behavior | [Actor lifecycle, state guards and fixture actions](AI-Ready%20Technical%20Specifications/current-functionality/npc-lifecycle/README.md) | [Task ownership, leases and recovery](AI-Ready%20Technical%20Specifications/potential-improvements/npc-lifecycle/README.md) |
| Navigation | [Movement requests, collision, search and recovery](AI-Ready%20Technical%20Specifications/current-functionality/navigation/README.md) | [Global work budgets and revision-safe paths](AI-Ready%20Technical%20Specifications/potential-improvements/navigation/README.md) |
| Autonomous production | [Arming, delivery and persistence](AI-Ready%20Technical%20Specifications/current-functionality/autonomous-production/README.md) | [Ambient or resource-backed outputs](AI-Ready%20Technical%20Specifications/potential-improvements/autonomous-production/README.md) |
| Recipe discovery | [Item histories, inspiration and station eligibility](AI-Ready%20Technical%20Specifications/current-functionality/recipe-discovery/README.md) | [Independent discovery and recovery](AI-Ready%20Technical%20Specifications/potential-improvements/autonomous-production/README.md#optional-recipe-unlocks-and-recovery) |
| Sandbox settlement | [Recruitment, functional construction and hidden state](AI-Ready%20Technical%20Specifications/current-functionality/sandbox-settlement/README.md) | [Independent room and settlement policies](AI-Ready%20Technical%20Specifications/potential-improvements/room-management/README.md) |
| World residency | [World layout, collision and consumers](AI-Ready%20Technical%20Specifications/current-functionality/world-residency/README.md) · [Area replacement trace](AI-Ready%20Technical%20Specifications/current-functionality/world-residency/area-replacement.md) | [Streamed world design](AI-Ready%20Technical%20Specifications/potential-improvements/world-residency/README.md) · [Simulation contracts](AI-Ready%20Technical%20Specifications/potential-improvements/world-residency/simulation-contracts.md) · [Transition restoration](AI-Ready%20Technical%20Specifications/potential-improvements/world-residency/transition-restoration.md) |

[End-to-end independent implementation and acceptance walkthrough](AI-Ready%20Technical%20Specifications/potential-improvements/integration.md)

[Shared glossary](Supporting%20Resources/glossary.md) · [Unresolved research questions](Supporting%20Resources/unresolved-questions.md) · [Room-recognition schema and fixture pilot](AI-Ready%20Technical%20Specifications/potential-improvements/room-management/pilot/README.md)

## Evidence and scope

The reference is **Dragon Quest Builders 1, Steam PC, App ID 2436570, build 20265588**. Recovered functionality comes from static analysis of that build. Player-visible timing and several runtime outcomes remain unmeasured. DQB2 — Gameplay Evolution uses eligible public evidence with claim-level citations. Potential Improvements contain original designs and test scenarios. [Verification terminology](Gameplay%20Design%20Insights/current-functionality/research-method.md) · [DQB2 source notes](DQB2%20Gameplay%20Evolution/sources.md)

## Authorship and reuse

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation, set research priorities and evidence requirements, and evaluated architecture and design alternatives. AI-assisted work included investigation, automation, verification, interpretation and drafting.

This independent educational project has no affiliation with or endorsement from Square Enix or Valve. Original material is available under CC BY 4.0 to the extent of the project’s rights. [Attribution and voluntary in-game credit](ATTRIBUTION.md) · [License](LICENSE) · [Instructions for coding agents](AGENTS.md)

[Research acknowledgments](Supporting%20Resources/research-acknowledgments.md)

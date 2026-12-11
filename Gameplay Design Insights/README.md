# Gameplay Design Insights

A workshop can be an enclosure, a workplace, a quest condition and a source of supplies. Each system answers a different question about the same construction. Start with the room chapter to see how a world edit becomes a committed result that those systems can use. [Start with room recognition](current-functionality/room-management/README.md)

## DQB1 — Current Functionality

| If your design question is | Read these case studies |
| --- | --- |
| How do construction and defense share the same world? | [What makes an object fit](current-functionality/construction-placement/README.md), then [when a settlement becomes the battlefield](current-functionality/settlement-defense/README.md). |
| How do edits create environmental consequences? | [How an edit starts a flood](current-functionality/dynamic-environment/README.md) and [growing crops as part of the town](current-functionality/agriculture/README.md). |
| How does construction give residents useful choices? | [Room-gated capabilities](current-functionality/room-capabilities/README.md), then [resident decisions](current-functionality/npc-lifecycle/README.md) and [autonomous production](current-functionality/autonomous-production/README.md). |
| How does building advance a quest or town? | [Construction objectives](current-functionality/construction-objectives/README.md), then [campaign settlement progression](current-functionality/settlement-progression/README.md). |
| How can exploration or free building create progression? | [Recipe discovery](current-functionality/recipe-discovery/README.md) and [sandbox settlements](current-functionality/sandbox-settlement/README.md). |
| What happens when an editable world streams or resets? | [World residency and collision](current-functionality/world-residency/README.md) and [navigation](current-functionality/navigation/README.md). |

The case studies explain observed mechanisms and their player consequences. Inferred rationale is labeled, and linked Potential Improvements discuss choices for an original game. For an implementation plan, use the corresponding AI handoff. [Architecture map](../Supporting%20Resources/architecture.md) · [Research method](current-functionality/research-method.md) · [Chapter index](../README.md#gameplay-design-insights) · [AI-Ready Technical Specifications](../AI-Ready%20Technical%20Specifications/README.md)

For an executed example, follow a headless workshop from construction to resident activity, report-back and reload. [Workshop implementation case study](../Supporting%20Resources/workshop-implementation.md)

## DQB2 — Gameplay Evolution

Follow a system from its DQB1 roots through DQB2's publicly documented changes. Start with the v1.2 agriculture, production and settlement chapters to see how functional construction shapes residents' work. [Autonomous Communities release notes](current-functionality/autonomous-communities-release.md) [When residents build the plan](../DQB2%20Gameplay%20Evolution/blueprint-construction.md) · [Water at different heights](../DQB2%20Gameplay%20Evolution/fluid-architecture.md) · [From a watered plot to a working farm](../DQB2%20Gameplay%20Evolution/agriculture.md) · [When residents turn supplies into meals and goods](../DQB2%20Gameplay%20Evolution/autonomous-production.md) · [How one island becomes several settlements](../DQB2%20Gameplay%20Evolution/settlement-organization.md)

## Potential Improvements

Compare original options for [delegated construction](potential-improvements/construction-objectives/README.md#let-residents-build-the-plan), [functional rooms](potential-improvements/room-management/README.md) and [editable worlds](potential-improvements/world-residency/README.md). For working farms, see [field jobs and material logistics](../AI-Ready%20Technical%20Specifications/potential-improvements/agriculture/README.md#extend-growth-into-working-farms). For fluid simulation, use the [original design choices](../AI-Ready%20Technical%20Specifications/potential-improvements/dynamic-environment/README.md#choosing-the-storage-and-simulation-model).

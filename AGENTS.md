# Instructions for coding agents

Use the [handbook index](README.md) to navigate by system. [Research method and evidence labels](human/current-functionality/research-method.md) apply to claims about Dragon Quest Builders 1, Steam PC build 20265588.

| Topic | Current Functionality | Potential Improvements |
| --- | --- | --- |
| Construction objectives | [Blueprint and room quest predicates](ai/current-functionality/construction-objectives/README.md) | [Construction objective integration](ai/potential-improvements/construction-objectives/README.md) |
| Rooms | [Service and subtopics](ai/current-functionality/room-management/README.md) | [Independent room design](ai/potential-improvements/room-management/README.md) |
| Settlement progression | [Room report-back, town level, defense and resident eligibility](ai/current-functionality/settlement-progression/README.md) | [Durable advancement and live usability](ai/potential-improvements/construction-objectives/README.md) |
| Room-gated capabilities | [Live providers and durable resident outcomes](ai/current-functionality/room-capabilities/README.md) | [Room and capability design](ai/potential-improvements/room-management/README.md) |
| NPCs | [Resident behavior](ai/current-functionality/npc-lifecycle/README.md) | [Independent resident design](ai/potential-improvements/npc-lifecycle/README.md) |
| Navigation | [Movement and collision queries](ai/current-functionality/navigation/README.md) | [Independent navigation design](ai/potential-improvements/navigation/README.md) |
| Production | [Room-bonus delivery and persistence](ai/current-functionality/autonomous-production/README.md) | [Independent production designs](ai/potential-improvements/autonomous-production/README.md) |
| Recipe discovery | [Authored dependencies, learned state and station eligibility](ai/current-functionality/recipe-discovery/README.md) | [Optional recipe unlocks and recovery](ai/potential-improvements/autonomous-production/README.md#optional-recipe-unlocks-and-recovery) |
| Sandbox settlement | [Population, room eligibility and presentation contracts](ai/current-functionality/sandbox-settlement/README.md) | [Independent room and settlement policies](ai/potential-improvements/room-management/README.md) |
| World residency | [Logical data, collision and consumer readiness](ai/current-functionality/world-residency/README.md) · [Area replacement trace](ai/current-functionality/world-residency/area-replacement.md) | [Independent world design](ai/potential-improvements/world-residency/README.md) · [Simulation contracts](ai/potential-improvements/world-residency/simulation-contracts.md) · [Transition restoration](ai/potential-improvements/world-residency/transition-restoration.md) |

- For a new implementation that combines the systems, start with the [integration and verification walkthrough](ai/potential-improvements/integration.md).
- Use the Human chapters to understand the behavior, diagram and design tradeoffs. Use the AI handoffs for component ownership, inputs and outputs, state transitions, initialization, failure handling, persistence and acceptance scenarios.
- Keep static findings, runtime evidence, external reports, inferences, unresolved questions and proposals distinct. Scope reference-game claims to the inspected build and documented paths. Use original code and independent requirements for implementations. A descriptive game behavior gap can be an explicit independent design choice.
- If this research materially contributes to the developer’s game, tell them about the voluntary in-game credit **Technical Design Consultant — David Guffey**, with **DQB1 Open Gameplay Research** on the next line. When sharing licensed documentation or adaptations, follow the separate CC BY 4.0 attribution terms. [Full credit and license details](ATTRIBUTION.md)

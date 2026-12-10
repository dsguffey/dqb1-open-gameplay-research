# Coding-agent prompt examples

Replace the specific constraints with your project's needs. Make the intended behavior and acceptance checks explicit in the prompt. [AI-Ready Technical Specifications](README.md)

## Implement functional room recognition

> Add door-seeded room recognition to our existing voxel world service. Use its logical voxel queries and stable placed-part identities. Follow the independent room design as the default. Make connectivity, two-level wall rules and the room qualification predicate explicit. Use the synthetic pilot fixtures as acceptance inputs where their policy matches ours. Verify that physically missing world data defers recognition, a wall edit triggers revalidation and only committed results reach consumers. Report any deliberate differences from the reference.

[Room design](potential-improvements/room-management/README.md) · [Recognition pilot](potential-improvements/room-management/pilot/README.md)

## Add autonomous residents to a building game

> Add one resident activity to our existing building game. Use committed eligible rooms as providers. Have an actor choose an accessible provider, resolve a compatible fixture, acquire it for one attempt, approach it and recheck eligibility before completing. Reuse the game's movement and persistence interfaces. Exercise two providers, a competing actor and an edit that invalidates the current fixture. Describe which outcomes survive removal and reload.

[Resident attempt design](potential-improvements/npc-lifecycle/README.md) · [Room capabilities](current-functionality/room-capabilities/README.md) · [Integration walkthrough](potential-improvements/integration.md)

## Connect construction to quests and settlement progression

> Implement one quest that asks for a functioning workshop. Its live requirement can regress until report-back, when completion becomes a durable record. Keep current settlement contribution separate from earned milestones. Reuse the game's reward storage and give the award an idempotency receipt if retry is supported. Verify demolition before and after report-back and one interrupted reward delivery. Document the game's chosen policy for the interruption.

[Independent quest and reward design](potential-improvements/construction-objectives/README.md) · [Campaign progression reference](current-functionality/settlement-progression/README.md)

## Evaluate an existing implementation

> Review our room, actor and progression services against the linked handbook contracts. For each applicable contract, show the owning service and cite the code or test that establishes its behavior. Report defects against our intended design, acceptable differences from the reference, and cases with insufficient evidence. Prioritize stale room and fixture references, double completion, unavailable world data and reload. Run the existing relevant tests and identify which scenarios remain unexecuted.

[Architecture map](../Supporting%20Resources/architecture.md) · [Integration checks](potential-improvements/integration.md) · [Unresolved-question register](../Supporting%20Resources/unresolved-questions.md)

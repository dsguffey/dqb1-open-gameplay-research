# Start an implementation with the handbook

Use the handbook to design a comparable system for an original game. Start with the service that owns the state you need, then read the inputs it consumes and the outputs it publishes. The architecture map names those dependencies and the glossary defines shared terms. [Architecture map](../handbook/architecture.md) · [Glossary](../handbook/glossary.md) · [Evidence labels](../human/current-functionality/research-method.md)

## Recommended reading order

| Goal | Read in this order | First check |
| --- | --- | --- |
| Build and defend an editable settlement | [Construction placement](current-functionality/construction-placement/README.md) → [settlement defense](current-functionality/settlement-defense/README.md) | Break one supporting cell and verify fixture removal, collision and room invalidation propagate through the expected service boundaries. |
| Make terrain edits change the environment | [Inland fluid](current-functionality/dynamic-environment/README.md) → [crop growth](current-functionality/agriculture/README.md) | Open a small basin, resume a saved frontier and check the crop's medium at the next eligible day. |
| Recognize a functional room | [World queries](current-functionality/world-residency/collision-queries.md) → [room geometry](current-functionality/room-management/geometry.md) → [classification](current-functionality/room-management/classification.md) → [room lifecycle](current-functionality/room-management/lifecycle.md) | Use the [recognition pilot](potential-improvements/room-management/pilot/README.md) to exercise geometry separately from publishing a committed room. |
| Let residents use what the player builds | [Room capabilities](current-functionality/room-capabilities/README.md) → [resident lifecycle](current-functionality/npc-lifecycle/README.md) → [navigation](current-functionality/navigation/README.md) → [production](current-functionality/autonomous-production/README.md) | Remove the chosen fixture while an actor approaches it. Verify the old attempt cannot complete, then test an alternative provider. |
| Connect construction with progression | [Construction objectives](current-functionality/construction-objectives/README.md) → [settlement progression](current-functionality/settlement-progression/README.md) → [sandbox policy](current-functionality/sandbox-settlement/README.md) or [recipe discovery](current-functionality/recipe-discovery/README.md) as needed | Compare demolition before and after quest commitment. Check the live room, completed quest and reward separately. |
| Stream or replace an active area | [World lifecycle](current-functionality/world-residency/world-lifecycle.md) → [gameplay integration](current-functionality/world-residency/gameplay-integration.md) → [area replacement](current-functionality/world-residency/area-replacement.md) | Evict a render handle and then replace the underlying area in separate tests. Verify the readiness contracts on each path. |

## Implement one subsystem

Choose a narrow outcome and list which service owns each input, result and save record. Read Current Functionality for the recovered rules and limits. Use the relevant Potential Improvements chapter to select an original design and document any reference behavior you intend to match. Keep configuration, error states and acceptance cases explicit. Start with the project's existing interfaces and tests. [Full technical index](../README.md#ai-engineering-handoffs)

## Combine subsystems

Agree on stable identities, committed snapshots, invalidation, readiness and save ownership before connecting consumers. In an original game, a room result can publish a capability that a resident later claims, while a quest evaluates its own live or historical predicate. Test one end-to-end construction, one destructive edit during an attempt and one save and reload. [Integration and verification walkthrough](potential-improvements/integration.md) · [World and simulation contracts](potential-improvements/world-residency/simulation-contracts.md) · [Transition restoration](potential-improvements/world-residency/transition-restoration.md)

Use the shared event trace to carry the same identities through the integrated scenario. Read the case study to distinguish the executed checks from the proposed separate delivery-receipt policy. [Event trace](../handbook/integration-event-trace.md) · [Implementation case study](../handbook/workshop-implementation.md)

## Handle uncertainty and report evidence

When a reference detail is unresolved, identify the behavior the original game needs, make a reversible independent choice and record the chosen test. When exact fidelity matters, report the open question and the observation that would resolve it. A static expectation, a proposed expectation and an executed test result should remain distinguishable in code, fixtures and reports. [Unresolved questions](../handbook/unresolved-questions.md) · [Copyable coding-agent prompts](prompt-examples.md) · [Agent instructions](../AGENTS.md)

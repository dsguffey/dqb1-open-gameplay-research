# v0.8 — Developer and AI Implementation Toolkit

This release improves access to the existing gameplay engineering research. Start with an illustrated case study to understand a mechanism, or give a coding agent the relevant contracts and acceptance scenarios to plan and verify an original implementation. [Human reading guide](../README.md) · [AI implementation guide](../../AI-Ready%20Technical%20Specifications/README.md)

## Find the right contract

- **Start with the design question.** The redesigned landing page offers separate routes for Human readers, implementers and readers looking up a system. The Human guide groups cases by practical questions about rooms, residents, construction objectives and world changes. [Handbook index](../../README.md) · [Human guide](../README.md)
- **Follow dependencies across systems.** The architecture map shows how world edits, rooms, resident activity, production, progression, presentation and persistence connect. The glossary defines shared terms. The unresolved-question register records what is established, what may affect fidelity and what an independent developer can decide now. [Architecture map](../../Supporting%20Resources/architecture.md) · [Glossary](../../Supporting%20Resources/glossary.md) · [Unresolved questions](../../Supporting%20Resources/unresolved-questions.md)
- **Give a coding agent a bounded task.** The AI guide recommends a reading order and first acceptance checks. Four prompts cover room recognition, autonomous residents, construction-aware progression and implementation review. [AI guide](../../AI-Ready%20Technical%20Specifications/README.md) · [Coding-agent examples](../../AI-Ready%20Technical%20Specifications/prompt-examples.md) · [Agent instructions](../../AGENTS.md)

## Compare room-recognition choices

The room-recognition pilot gives implementers a versioned JSON contract, original pseudocode and original layouts with expected results. A diagonal corner illustrates where the recovered eight-neighbor geometry and a proposed four-neighbor rule produce different outcomes. A missing-data fixture shows how an original implementation can defer a result. The checklist distinguishes essential recognition from recommended safeguards and optional optimization. [Room-recognition pilot and illustrations](../../AI-Ready%20Technical%20Specifications/potential-improvements/room-management/pilot/README.md) · [JSON Schema](../../AI-Ready%20Technical%20Specifications/potential-improvements/room-management/pilot/room-recognition.schema.json) · [Synthetic fixtures](../../AI-Ready%20Technical%20Specifications/potential-improvements/room-management/pilot/room-recognition.fixtures.json)

## Evidence and scope

Four fixture expectations derive from static evidence, and two express proposed independent behavior. Executed checks validated the schema and consistency of the synthetic cases. The fixture checks did not run the reference game or implement a game. The original research chapters continue to describe their evidence, inferences and unresolved behavior for the inspected Steam PC build. [Research method](research-method.md) · [Illustrated research highlights](research-highlights.md) · [v0.7 release notes](gameplay-discovery-release.md)

Directed by **David Guffey, Technical Design Consultant**, with AI-assisted investigation, verification and drafting. [Attribution and CC BY 4.0](../../ATTRIBUTION.md)

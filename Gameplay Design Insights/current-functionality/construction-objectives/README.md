# When a construction becomes a quest accomplishment

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** David Guffey · Technical Design Consultant. David directed this AI-assisted case study and evaluated the design alternatives.

A player puts the last piece into an early workshop. The game can recognize the blueprint, classify the enclosure as a room, and tell the quest giver that the player is ready to report back. Each outcome answers a different question. Do the blocks and objects match the plan? Does the enclosure qualify as a functional room? Has the player met the condition of an active quest? The answers can change at different times, even when they come from one edit.

That separation matters on the way back to the quest giver. Consider a player who removes a fixture after meeting the construction requirement. A workshop blueprint can already have earned its quest credit. An objective that asks for a room can lose its qualifying room before the player reports. Each objective makes a different promise about which parts of the world the player needs to maintain.

## The preview and the check

Imagine an original three-cell signal kiosk. The plan calls for a stone base in the first cell and the anchor of a two-cell signal device beside it. The device has a front, and its footprint crosses the last two cells. The plan says nothing about the space above the device. This is a synthetic example.

Placing a plan gives it an origin and a facing. The reference game transforms the plan's local coordinates into world coordinates. Ordinary block requirements compare block types, with special handling for water. Placed objects are checked as objects. A match can require the right object, a footprint in the right place, and the right facing. That last comparison is conditional on the object's rules. An unauthored or zero cell is ignored, so the kiosk could have a decorative canopy in the unconstrained space and still match. A room classifier can reach a separate answer about that same canopy or everything around it.

The game uses edits to mark plans for checking. Local preview feedback can update around the edit. The authority makes a fresh pass over the plan bounds when the plan is eligible for its next update. It stops as soon as a requirement fails. A clean plan can pass through the manager without doing another spatial scan. A nearly finished large plan can cost more to check because it takes longer to find the first failure. The inspected pass completes in one call and carries no cursor into the next frame.

**Inferred rationale.** An edit-triggered full check limits bookkeeping and lets validation depend on what is actually built at the time of the scan. The fixed active collection, fail-fast checks and ordinary edit sizes could make this a reasonable tradeoff. The trace gives no frame timings or measurements of worst-case plans.

## What the quest remembers

For the workshop, the recognition code asks for a completion event and immediately sends the blueprint identifier to the quest system. A matching quest that is already in progress records a saved milestone. The resident can react if eligible and present. The blueprint event handles presentation and removes the placed plan, leaving the construction in the world. The ordinary completion conversation closes the quest and schedules its configured reward. A successor can then become eligible. The traced workshop gives an item reward and gates a later rescue objective. It does not directly recruit the rescue target or award a town level.

The first-room objective uses a live query against committed rooms. A qualifying room can already exist when the player accepts that objective. A room-commit notification and normal quest updates give the predicate chances to run. If the room stops qualifying before the closing conversation, an ordinary quest update can return it to in-progress. Once the quest has closed, its phase records that outcome. Functional room recognition, meanwhile, keeps serving the settlement whether or not a quest needed it.

*Conceptual flow from static evidence. In the blueprint path, an edit can produce a match and saved quest evidence. In the room path, the room service publishes a current fact that the quest can check again. Both can lead to a report-back conversation.*

```mermaid
flowchart TD
    A[Construction edit] --> B[Blueprint match]
    A --> C[Room commit]
    B --> D[Save objective evidence]
    C --> E[Check current rooms]
    D --> F[Ready to report]
    E --> F
    F --> G[Report and close quest]
```

## What keeps serving the settlement

A classified room can contribute to the settlement score and make certain fixtures or activities eligible. The room must meet its own geometry and content rules. Residents still have role, activity, fixture and movement constraints. Town level changes and authored prerequisites provide separate progression gates. The same construction can advance a quest and change resident behavior, with each service owning its own decision.

**Unresolved.** Static evidence establishes the ordinary update and conversation sequence. It leaves player-visible delay, exceptional missing-region behavior and save interruption between quest completion and reward delivery unresolved. The authoring example and findings are scoped to the inspected PC build.

[Recognition and quest handoff](../../../AI-Ready%20Technical%20Specifications/current-functionality/construction-objectives/README.md) · [Independent design case study](../../potential-improvements/construction-objectives/README.md) · [Room engineering](../room-management/README.md) · [Research method](../research-method.md) · [Attribution](../../../ATTRIBUTION.md)

[DQB2 — Gameplay Evolution](../../../DQB2%20Gameplay%20Evolution/blueprint-construction.md) · [Delegating construction in an original game](../../potential-improvements/construction-objectives/README.md#let-residents-build-the-plan)

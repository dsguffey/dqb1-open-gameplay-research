# How a room becomes a campaign milestone

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** David Guffey · Technical Design Consultant. David directed this AI-assisted investigation and evaluated the design conclusions.

In the first campaign chapter, a resident asks the player to build a dressing room. The same room can already be serving the settlement. Residents can visit to change clothes as soon as the room qualifies and they can use its furnishings. The quest giver has a different job. The conversation acknowledges that the player met an authored goal and lets the campaign build on it.

The distinction matters once the player wants to remodel. Making the quest depend on the original room forever would turn the building into a permanent obligation. Treating the room as finished as soon as a player first built it would change the meaning of report-back. The game gives the live proof and the recorded accomplishment their own lifetimes. [How residents use a dressing room](../room-capabilities/README.md)

## The room is evidence until the report closes

The dressing-room request has a prior quest and a minimum settlement level. Once the player accepts, the objective looks for the required room classification in the live registry. A room built before the conversation can qualify. The quest has no requirement to watch a resident change clothes. It also does not use the persistent room catalog as proof the room still stands.

If the room is lost and ordinary quest reevaluation sees that change before the closing conversation, the player can lose readiness to report. Rebuilding or supplying another room of the requested class can restore readiness. When the completion conversation ends, the handler consumes the stored ready phase and records quest completion. The ordinary scene-end handler performs no separate room search. Exactly what a player would observe if a pending edit commits during that scene remains unresolved.

## The settlement grows in two ways

The dressing-room quest is one of three completed requests needed to open a later town development objective. That objective reads the settlement's current saved town level. Eligible rooms contribute score as a separate process. The threshold can be reached with other rooms, and finishing the dressing-room conversation does not itself raise the level. The ordinary room result path can subtract score after demolition while keeping a level the player already reached.

Reporting the town development objective satisfies a prerequisite for a defense encounter. The encounter also has its own level requirement and a separate start. In the selected case, a successful defense can advance the saved flag level. That second level belongs to the settlement and is read by the resident creation logic. A threshold can make a new resident eligible to arrive, and world and spawn checks decide whether an actor can actually be placed. The original dressing room is no longer an input to those steps.

*Conceptual progression from the inspected campaign path. The dressing-room report contributes one prerequisite. Other completed quests and the required town level also matter. Victory and the flag event are later operations.*

```mermaid
flowchart TD
    A[Live dressing room matches] --> B[Report and save quest completion]
    B --> C[Unlock town development objective]
    E[Other quest completions and town level] --> C
    C --> D[Report the level objective]
    D --> F[Make defense encounter available]
    F --> G[Victory and flag event]
    G --> H[Save higher flag level]
    H --> I[Resident eligibility changes]
```

## Rebuilding keeps its meaning

A player can remove the dressing room after report-back. The live opportunity can disappear, and the settlement can lose the room's score contribution. The completed quest still counts toward later progression. Any flag level already advanced by the defense event survives the room edit. When the player rebuilds, ordinary room recognition restores the local opportunity. The game has no need to close the same quest again.

**Inferred rationale.** The approach lets designers write a sequence of goals without dictating every building the player will keep. A usable room affects day-to-day life while it stands. The report gives an authored request a definite ending. Saving that result lets the player experiment with the settlement while preserving the campaign work they have already done.

**Unresolved.** Static analysis establishes the ordinary sequence through the flag-level event. Timing at the exact edit and report boundary, event interruption between victory and flag advancement, and a specific resident's arrival in every world setup remain open. [AI progression handoff](../../../AI-Ready%20Technical%20Specifications/current-functionality/settlement-progression/README.md) · [Independent design](../../potential-improvements/construction-objectives/README.md) · [Research method](../research-method.md) · [Attribution](../../../ATTRIBUTION.md)

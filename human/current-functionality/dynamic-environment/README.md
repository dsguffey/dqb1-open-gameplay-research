# How an edit starts a flood

Take out a low barrier beside an existing pool. At the moment of the edit, the game only has to answer one question about fluid. Is there a neighboring source that can fill the opening? It can then hand the rest of the work to later updates. As new cells fill, they create more local candidates.

**Statically verified.** The reference has separate authored sea behavior and mutable inland fluid. The inland flood scheduler handles two low world layers. It accepts requests from eligible terrain removal and source creation, rechecks the current cell before writing, and samples four horizontal neighbors plus the other supported vertical layer. At most sixteen queued records are processed per eligible update. A large fill can take multiple updates. If a cell is now blocked or already wet, that request cannot overwrite it through the ordinary fill branch.

```mermaid
flowchart TD
    accTitle: How one flood candidate is processed
    accDescr: A terrain edit or source queues a candidate. The primary destination is written or skipped. Both paths test the other supported height separately. Each write can queue nearby candidates.
    edit["Terrain edit or source"] --> queue["Queue candidate"]
    queue --> check["Check current cell"]
    check -->|Eligible| fill["Write fluid"]
    check -->|Ineligible| discard["Skip primary cell"]
    fill --> firstNeighbors["Queue primary neighbors"]
    firstNeighbors --> alternate["Check alternate height"]
    discard --> alternate
    alternate -->|Eligible| fillOther["Write and queue neighbors"]
    alternate -->|Ineligible| keep["Leave alternate cell unchanged"]
```

After checking the primary destination, the simulator probes the other supported height whether it wrote the first cell or skipped it. Each write can queue neighbors. Crop growth reads the resulting world state. Pending fluid work can also survive saving, alongside the fluid cells that were already written.

## How the same water can support different actions

A crop reads water at its own cell on an eligible day. A collection action can read ordinary water and then check whether a filtration fixture covers the point where the player collected it. The fixture can change what goes into inventory while leaving the common pool unchanged. A room review uses terrain and placed objects through its own sampling rules.

The live flood queue can hold 511 pending requests. If it fills, an incoming request can be lost. A queued duplicate can also take time even after its primary cell is filled. These choices bound the worker's load. A different game might preserve all promised updates by deduplicating pending cells and rescanning the affected area when pressure falls.

**Inferred rationale.** Restricting the fill to the layers players can use for pools and crops concentrates the simulation cost where it has gameplay value. A player can change the world around a pool without making every surface stream an active simulation. The resulting tradeoff is that drainage, volume and steep waterfalls need separate rules if an original game promises them.

**Unresolved.** General drainage and exceptional source retirement remain open. The verified navigation hazard query and the room review have narrower contracts than a global fluid subscriber. [Technical handoff](../../../ai/current-functionality/dynamic-environment/README.md) · [Independent fluid design](../../../ai/potential-improvements/dynamic-environment/README.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

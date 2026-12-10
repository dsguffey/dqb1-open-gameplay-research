# How an edit starts a flood

Take out a low barrier beside an existing pool. At the moment of the edit, the game only has to answer one question about fluid. Is there a neighboring source that can fill the opening? It can then hand the rest of the work to later updates. As new cells fill, they create more local candidates.

**Statically verified.** The reference has separate authored sea behavior and mutable inland fluid. The inland flood scheduler handles two low world layers. It accepts requests from eligible terrain removal and source creation, rechecks the current cell before writing, and samples four horizontal neighbors plus the other supported vertical layer. At most sixteen queued records are processed per eligible update. A large fill can take multiple updates. If a cell is now blocked or already wet, that request cannot overwrite it through the ordinary fill branch.

```mermaid
flowchart TD
    accTitle: How one flood candidate is processed
    accDescr: A terrain edit or source queues a candidate. Each candidate is checked against current world state. An eligible cell is written and can queue neighbors. An ineligible cell is skipped.
    edit["Terrain edit or source"] --> queue["Queue candidate"]
    queue --> check["Check current cell"]
    check -->|Eligible| fill["Write fluid"]
    check -->|Blocked| discard["Skip cell"]
    fill --> neighbors["Queue eligible neighbors"]
```

An edit or a source queues a cell. The simulator tests each destination, writes eligible fluid and schedules nearby candidates. It also probes the other supported height. Crop growth reads the resulting world state. Pending fluid work can also survive saving, alongside the fluid cells that were already written.

**Inferred rationale.** Restricting the fill to the layers players can use for pools and crops concentrates the simulation cost where it has gameplay value. A player can change the world around a pool without making every surface stream an active simulation. The resulting tradeoff is that drainage, volume and steep waterfalls need separate rules if an original game promises them.

**Unresolved.** The trace does not establish all source types, full draining behavior, navigation changes for each fluid, or a direct room recipe subscriber to every fluid update. [Technical handoff](../../../ai/current-functionality/dynamic-environment/README.md) · [Independent fluid design](../../../ai/potential-improvements/dynamic-environment/README.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

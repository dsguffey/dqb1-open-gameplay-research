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

## The pool still exists when you walk away

Picture a shallow channel feeding a garden. You can open the channel, leave to collect materials, and come back to find the change still there. The channel crosses the same grid boundaries as the land around it. The game gives that channel a compact home beside the terrain. Each 32 × 32 grid stores two thin layers of inland fluid in 1 KiB. A cell carries a fluid type, and the world can answer what occupies that coordinate even when nobody is drawing the grid.

```mermaid
flowchart TD
    accTitle: A tall terrain grid with two inland fluid layers
    accDescr: A 64-cell-high terrain grid shares coordinates with packed inland fluid at Y one and two. The sea uses its own column rule. The fluid overlay feeds the renderer and point queries.
    ground["Terrain grid, 32 × 32 × 64"] --> shared["Shared world coordinates"]
    shared --> planes["Inland layers Y=1 and Y=2"]
    shared --> sea["Sea column rule"]
    planes --> read["Local gameplay queries"]
    planes --> draw["Fluid surfaces"]
    sea --> draw
```

The sea can supply a spill into an inland opening, but it has its own column rule. Water in a garden channel becomes committed fluid one cell at a time. A save carries the wet cells and the frontier separately, so a partially filled channel can resume. When the game rebuilds a mapped area, eligible air writes can clear fluid at the same coordinates as the land they replace.

## How the same water can support different actions

A crop reads water at its own cell on an eligible day. A collection action can read ordinary water and then check whether a filtration fixture covers the point where the player collected it. The fixture can change what goes into inventory while leaving the common pool unchanged. A room review uses terrain and placed objects through its own sampling rules.

The live flood queue can hold 511 pending requests. If it fills, an incoming request can be lost. A queued duplicate can also take time even after its primary cell is filled. The 16-request limit bounds what the worker starts on one eligible update. Drawing the new surface is separate work. The renderer samples fluid and terrain across grid seams, hides the face between adjoining water cells, and emits the exposed surface and sides. Water, hot springs, poison and lava have distinct rendering paths.

## What a rooftop pool would ask of this architecture

Raising the height means giving the pool somewhere to live, teaching edit and source callbacks to use those coordinates, and changing what the surface build scans. It also means deciding which high openings can spill down and what happens after the player cuts off a source. The two-height worker can jump between its only two choices in a column. An expanded system can keep the same scheduling idea by treating vertical moves as queued neighbor work, with its own limits for mesh construction. Exposed sides are already part of the water mesh. A convincing waterfall also needs rules for sustained downward flow, appearance along a drop, and the pool it feeds.

**Calculated.** At the game's 700-slot backing capacity, two packed layers use about 0.68 MiB. Four layers would use about 1.37 MiB. Giving all 64 layers the same representation would use 21.88 MiB for fluid alone. Those are array payloads. The real cost of taller fluid also depends on what the game has to copy, save, and draw.

**Historical context.** PlayStation Japan’s interview with Yuji Horii and Noriyoshi Fujimoto documents the original’s PS Vita, PS3 and PS4 platforms. **Sal Romano**, reporting for Gematsu on a 2018 Famitsu developer interview, identifies water flow from higher elevations as a player request and reducing hardware limits as a goal for the sequel. **Inferred rationale.** The shallow field reduces memory and mesh scanning while delivering useful pools, crops, hazards and collection. How the developers weighed those savings against gameplay scope and production cost remains unknown. [PlayStation developer interview](https://blog.ja.playstation.com/2015/09/19/20150919_tgs2015_dqh/) · [Gematsu’s Famitsu interview coverage · F03](../../../DQB2%20Gameplay%20Evolution/sources.md#f03)

**Unresolved.** General drainage and pending flood behavior during exceptional replacement remain open. The verified navigation hazard query and the room review have narrower contracts than a global fluid subscriber. [Technical handoff](../../../AI-Ready%20Technical%20Specifications/current-functionality/dynamic-environment/README.md) · [Storage and rendering detail](../../../AI-Ready%20Technical%20Specifications/current-functionality/dynamic-environment/fluid-architecture.md) · [Independent fluid designs](../../../AI-Ready%20Technical%20Specifications/potential-improvements/dynamic-environment/README.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

[DQB2 — Gameplay Evolution](../../../DQB2%20Gameplay%20Evolution/fluid-architecture.md) · [Original fluid simulation choices](../../../AI-Ready%20Technical%20Specifications/potential-improvements/dynamic-environment/README.md#choosing-the-storage-and-simulation-model)

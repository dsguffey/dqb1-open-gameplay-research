# Fluid representation evidence

## DQB1 baseline

DQB1’s backed inland overlay has a narrow elevation range, a fixed queue and a saved frontier. The layout keeps the fluid payload small for low channels. Elevating channels or extending falls into larger vertical builds changes the storage requirements and which player movement queries need to sample the medium. [DQB1 static representation](../AI-Ready%20Technical%20Specifications/current-functionality/dynamic-environment/fluid-architecture.md) · [DQB1 static scheduler](../AI-Ready%20Technical%20Specifications/current-functionality/dynamic-environment/README.md)

## DQB2 evidence at distinct boundaries

| Boundary | Publicly supported evidence | Consequential unknown |
| --- | --- | --- |
| Gameplay | A TGS report describes downward flow and spreading on landing. Dengeki PlayStation describes vertical waterfall swimming and diving. [F01](sources.md#f01) · [F02](sources.md#f02) | Source removal and the exact movement volume and sampling rules. |
| Committed save data | Public tooling describes dense two-byte entries for a full 32 × 32 × 96 saved chunk, a directory with absent slots, and multiple ordinary liquid states. [F04](sources.md#f04) · [F05](sources.md#f05) | Whether the live world uses the same representation, and whether there are transient source, flow or renderer records. |
| Payload | Independent calculation gives 192 KiB per full uncompressed chunk. [F06](sources.md#f06) | Runtime residency, auxiliary memory, propagation cost per update and the compressed byte cost. |
| Work and publication | The reported gameplay shows a changing world and a traversable waterfall. [F01](sources.md#f01) · [F02](sources.md#f02) | Dirty-region protocol, falling-versus-settled state, render and gameplay notifications, and serialization of pending work. |

## Engineering lesson

A durable representation, a bounded propagation scheduler and a gameplay query contract solve different problems. Linking a save format directly to a runtime implementation would obscure those decisions. Determine which promises your game needs at each boundary before adopting a data layout. [Gameplay Design Insights](fluid-architecture.md) · [Potential Improvements](../AI-Ready%20Technical%20Specifications/potential-improvements/dynamic-environment/README.md#choosing-the-storage-and-simulation-model)

# v1.1 — Gameplay Evolution

What changes when a building plan becomes work a settlement can take on? The handbook now puts that question beside the DQB1 blueprint and resident research. A second comparison follows water from shallow, edited terrain to waterfalls the player can interact with. Both chapters identify the engineering decisions a developer can make for an original game.

[Gameplay Design Insights](../README.md) · [AI-Ready Technical Specifications](../../AI-Ready%20Technical%20Specifications/README.md) · [Illustrated research highlights](research-highlights.md)

## DQB2 — Gameplay Evolution

- **Autonomous construction and material logistics.** Nintendo and PlayStation describe a blueprint built by residents using supplied stock. A Switch review documents both a story construction with prepared materials and a copied build supplied by the player. The chapter follows how plan recognition, participation and storage contribute to the player’s experience. [Construction case study](../../DQB2%20Gameplay%20Evolution/blueprint-construction.md) · [Construction evidence](../../DQB2%20Gameplay%20Evolution/blueprint-evidence.md) · [Nintendo documentation · C01](../../DQB2%20Gameplay%20Evolution/sources.md#c01) · [PlayStation documentation · C02](../../DQB2%20Gameplay%20Evolution/sources.md#c02) · [LadiesGamers · C04](../../DQB2%20Gameplay%20Evolution/sources.md#c04)
- **Fluid architecture.** GAME Watch reports water falling and spreading over lower terrain, and Dengeki PlayStation describes swimming up a waterfall. Public save-format research establishes how ordinary voxel entries represent several water states in saved data. The comparison separates the player-facing behavior, the saved representation and the still-unknown live simulation. [Water case study](../../DQB2%20Gameplay%20Evolution/fluid-architecture.md) · [Fluid evidence](../../DQB2%20Gameplay%20Evolution/fluid-evidence.md) · [GAME Watch · F01](../../DQB2%20Gameplay%20Evolution/sources.md#f01) · [Dengeki PlayStation · F02](../../DQB2%20Gameplay%20Evolution/sources.md#f02) · [Saved voxel states · F05](../../DQB2%20Gameplay%20Evolution/sources.md#f05)

## Potential Improvements

The original construction specification gives blueprint matching, inventory and world edits separate responsibilities. It covers worker claims, material reservations, placement conflicts, bounded scheduling and recovery after reload, with proposed synthetic acceptance cases. [Construction logistics specification](../../AI-Ready%20Technical%20Specifications/potential-improvements/blueprint-logistics/README.md) · [Fluid design alternatives](../../AI-Ready%20Technical%20Specifications/potential-improvements/dynamic-environment/README.md)

## Evidence and attribution

DQB1 — Current Functionality remains the handbook’s static investigation of Steam PC build 20265588. The DQB2 chapters pair individual claims with publisher documentation, attributed observations, public format research or calculations. Worker scheduling, live liquid propagation and save/reload behavior for active construction remain open. The release adds no DQB2 runtime measurements. [DQB2 source notes](../../DQB2%20Gameplay%20Evolution/sources.md) · [Research acknowledgments](../../Supporting%20Resources/research-acknowledgments.md) · [DQB1 research method](research-method.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted research and evaluated design alternatives. CC BY 4.0 applies to eligible original material. Third-party sources retain their own terms. [Attribution and reuse](../../ATTRIBUTION.md)

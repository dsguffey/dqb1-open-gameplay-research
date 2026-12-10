# v0.9 — Living Settlements — Construction, Defense and Environmental Simulation

A settlement starts participating in play when a single edit has consequences beyond its appearance. This release follows a fixture from placement to gameplay use, a wave from spawn to broken world geometry, and water from an opening in terrain to a crop's next growth check.

- **Construction and defense.** See how oriented placement, support and collision make a fixture part of the world. Trace how encounters use built geometry, interrupt resident activity and send destruction through the same room-update path as ordinary edits. [Construction placement](construction-placement/README.md) · [Settlement defense](settlement-defense/README.md)
- **Environmental simulation.** Follow two complementary mechanisms. An edit can start a bounded inland fill, and a scheduled crop check can consume the resulting water state. [Inland fluid](dynamic-environment/README.md) · [Crop growth](agriculture/README.md)
- **Implementation verification.** An original headless workshop built from v0.8 matched six published synthetic expectations and exercised route replanning, resident claims, production, report-back, destruction and reload. The case study records the checks and limits. The shared trace carries the same identities across service boundaries. [Implementation case study](../../Supporting%20Resources/workshop-implementation.md) · [Integration event trace](../../Supporting%20Resources/integration-event-trace.md)

The Dragon Quest Builders 1 findings are static observations of the inspected Steam PC build. The executed results come from the original synthetic model. Recovered behavior, inferred rationale and proposed independent policies are marked in their chapters. [Human guide](../README.md) · [AI implementation guide](../../AI-Ready%20Technical%20Specifications/README.md) · [Research method](research-method.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted research and set the verification criteria. [Attribution and reuse](../../ATTRIBUTION.md)

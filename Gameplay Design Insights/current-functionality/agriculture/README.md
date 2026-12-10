# Growing crops as part of the town

Two planted crops can look equally healthy on placement and have different futures. In the traced build, one grows in prepared soil without water at its own cell. Another needs the right growing elevation and water at the plant. This is a local environmental rule applied at a daily checkpoint. The player can shape the growing site by building and editing the same world used for the rest of the settlement.

**Statically verified.** In the traced campaign path, placement of an eligible plant within town can enroll it in a saved growth list. A day change requests a pass over that list. Eligible plants accumulate days and advance a stage. The crop examined here matures by changing state on the same fixture. The same simulator supports another kind of growth in which one part becomes another. Crop age and maturity are gameplay state even when nobody is looking at the plant.

The important integration is deliberately narrow. Town eligibility is used for admission, and the crop looks at world soil and fluid directly. The checked crop fixture types have generic resident interaction entries, but those entries do not prove autonomous planting or harvesting. This supports a garden that responds to construction with little additional simulation. Where a designer wants working farm residents, the room and activity systems can consume explicit crop events as a separate feature.

**Statically verified.** A missed water condition delays progress until a later eligible day. A water-dependent plot inside town can use water at the plant's cell. The growth check queries that cell directly.

**Inferred rationale.** Updating enrolled plants on day changes makes it practical to reason about a field and gives the simulation one bounded active list. A larger settlement may benefit from spreading that pass across frames while keeping the same day boundary. [Technical handoff](../../../AI-Ready%20Technical%20Specifications/current-functionality/agriculture/README.md) · [Independent growth design](../../../AI-Ready%20Technical%20Specifications/potential-improvements/agriculture/README.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

[DQB2 — Gameplay Evolution](../../../DQB2%20Gameplay%20Evolution/agriculture.md)

# Designing bounded environmental propagation

**Proposed improvement.** For shallow pools, store fluid kind in its own cell layer. Give the stage a configurable band of supported elevations and an explicit sea boundary. Start with deterministic four-way spread within a layer and opt-in vertical edges. Decide separately whether disconnected water remains, drains as a component or follows a volume simulation. A starter implementation can leave it in place and provide an explicit drain tool.

## Service contract

- Terrain edits publish openings and closures after commit. Source placement publishes authorized fluid kind and coordinate. A bounded, deduplicated queue stores generation, coordinate and fluid kind. In the event of simultaneous different kinds, choose deterministic priority or define a reaction as a separate world rule.
- Process a configurable number per tick. Reject stale generation, unavailable or already-satisfied work. For temporarily missing logical data, defer to a per-region waiter and resume on readiness. Drop work that is permanently outside the stage.
- Evaluate displacement or medium restrictions using shared world data. Apply changes as one batch with an explicit typed change set. Navigation or room recognition subscribes only if its declared contract depends on the medium. Rendering can lag. Crop clocks query the committed fluid layer.
- Save world fluid and either save the frontier with the same generation or rebuild from durable sources. A replacement retires frontier entries from the old generation. Preserve bounded queue behavior under saturation by marking an affected region for a later bounded rescan rather than permanently losing a candidate.

## Acceptance scenarios

| Original scenario | Expected proposed behavior |
| --- | --- |
| Open a seam next to a fluid cell | Adjacent mapped cells can fill across the seam without a render handle. |
| Close an opening before its pending item runs | The queued request leaves the new solid cell intact. |
| Queue work in a temporarily unavailable region | The region waits and resumes when logically ready. |
| Replace a region with a pending frontier | Old-generation work does not mutate the replacement. |
| Save midway through filling a synthetic basin | Reloading the saved frontier resumes the same end state. |
| Drain a plant's cell before daily growth | Growth checks the committed medium and follows its profile. |

[Reference fill behavior](../../current-functionality/dynamic-environment/README.md) · [World transition restoration](../world-residency/transition-restoration.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

# Voxel room management · Current Functionality

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** This reference describes gameplay responsibilities and the evidence behind them. For implementation guidance, use [Independent room designs](../../potential-improvements/room-management/README.md).

## What the system tracks

| Responsibility | State needed |
| --- | --- |
| Room identity and lookup | A reusable room slot, door and entrance side, footprint location and membership, classification, score and eligibility |
| Recognition in progress | Candidate geometry and resumable search state, separate from the live result |
| World-edit invalidation | A combined region that covers accumulated block and placed-object edits |
| Classification | Object contributions grouped by type and temporary counts for recipe evaluation |

## Functional relationships

- **Discovery and geometry.** Nearby placed doors can seed new rooms on either side. A known room can be rechecked after nearby edits, on proximity-based inspection, or after a failed validation. At the door's height, the horizontal flood uses eight neighbors and treats a column as wall when both sampled levels qualify. Diagonal candidates test the destination column directly. The resulting footprint must pass entrance, size, overlap and placed-part rules.
- **Identity.** Old and candidate rooms can retain the same live slot when they correspond one-to-one through shared cells on the same plane. Splits and merges have competing matches and can retire or insert records. A door supports discovery and movement. The live slot is the room reference used by consumers.
- **Contents and classification.** The manager can recheck geometry after furniture edits and then evaluate nearby objects against the footprint. The classification review normalizes contributions, tracks which quantities a candidate recipe has used, and supports configured substitutions. Higher base scores win, with the incumbent retained on a tie. The final weighted room score is a separate calculation.
- **Publication and reads.** A live result lets consumers query bounds, height and membership while another pass evaluates changes. A town-specific query applies its own eligibility and boundary rules. NPCs use the committed entrance and room classification. The HUD samples the committed state on a separate update path.

## Bounds and behavior

| Reference limit or condition | Engineering effect |
| --- | --- |
| 50 usable live records per active manager | A full pool blocks insertion until a slot is available. Work and backup use separate pools of the same size. |
| 4–100 traversable cells and 1–32 cells on either horizontal axis | Shipped footprint filters. The width setting also bounds candidate insertion to ±32 cells per horizontal axis from the seed. |
| 200 spatial queue entries | Fixed temporary traversal capacity. |
| About 1,000 weighted work units in each of several phases | Costly phases can resume across updates. This is an operation count, so duration and frame cost require measurement. |
| Failed check and zero shipped grace | A failure marks the room first. A later failed check can remove it, while a successful one clears the mark. |

The reference uses a hybrid update strategy. Edits influence the next recurring local pass. Proximity can recheck unchanged rooms, and distant untouched rooms may skip geometry while still costing registry bookkeeping. Discovery depends on nearby loaded world data. Exact edit-to-HUD latency and some multi-cell object contributions are **Unresolved**.

A resident action can store a live room index and expected class. If the room survives an edit, its pending output can survive with it. A retired slot can be reused. [NPC task and navigation reference](../npc-lifecycle/README.md)

## Authorship and evidence

David Guffey directed the AI-assisted research as Technical Design Consultant. [Research method and evidence labels](../../../human/current-functionality/research-method.md) · [License and attribution](../../../ATTRIBUTION.md)

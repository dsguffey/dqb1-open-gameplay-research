# Autonomous agriculture evidence

## DQB1 baseline

The inspected DQB1 growth service admits eligible parts within a campaign town, counts eligible day changes, reads soil and committed fluid state and saves progress with separate placed-part state. That establishes environmental growth. The traced path leaves resident planting and harvesting unresolved. [DQB1 growth contract](../AI-Ready%20Technical%20Specifications/current-functionality/agriculture/README.md)

## DQB2 evidence at the gameplay boundary

| Responsibility | Supported player-visible behavior | Architectural question left open |
| --- | --- | --- |
| Field designation and preparation | A scarecrow over suitable soil directs tilling. The guide separates reclaiming barren ground with the worm helper and tilling with residents who farm in the base. [A01](sources.md#a01) · [A02](sources.md#a02) | How the field footprint is stored, how overlapping designations resolve, which jobs revalidate its boundary. |
| Work eligibility and crop selection | The campaign example starts with player-acquired seeds and manual planting, then opens resident planting. The guide ties resident sowing to the crop selected at the scarecrow, matching chest stock, and suitable terrain or support. [A03](sources.md#a03) | When and how jobs appear, how workers and chests are matched, and whether seed amounts are reserved before travel. |
| Irrigation and crop growth | Residents water. A water spot, exposed rain or a neighboring channel can supply water under the described conditions. Some crops need special terrain or support. Watered plants grow over time at crop-dependent rates. [A04](sources.md#a04) · [A05](sources.md#a05) | Growth scheduling, water sampling, eligibility reevaluation and transitions across residency changes. |
| Harvest and reproduction | The guides tie resident harvest to an Isle of Awakening objective and describe depositing produce in storage. The cabbage example regrows from a retained seed. Manual hammering can remove the seed. [A06](sources.md#a06) · [A07](sources.md#a07) | Live versus recorded progress and whether the crop resets or is replaced internally. Jobs that repair missing plants remain distinct from persistent regrowth. |
| Specialized labor | A guide describes the Killing Machine family taking on farm work and using a broader multi-cell work pattern in its reported examples. [A08](sources.md#a08) | How a larger action handles terrain, contention and seed accounting, and which release builds use the same rules. |
| Kitchen and transportation | The kitchen consumes suitable stock from its room chest. Public reports describe delivering harvest to nearby storage and occasional diversion when a worker is interrupted. [A09](sources.md#a09) · [A10](sources.md#a10) | Exact container-selection order, fallback at capacity, stock ownership while carried, any active chest-to-chest routing, and save persistence. |

A useful diagnosis distinguishes unsuitable terrain, an unready capability, lack of a suitable worker, lack of material, unready crops and lack of a destination for produce. These are analytical distinctions for independent implementation. Their internal representation in DQB2 remains open.

## Engineering lesson

The same growing plant can serve manual play and delegated work. A player can establish field intent and supply resources. An actor can execute tasks against the current conditions and deliver physical items. A kitchen can react to the resulting inventory using ordinary room and production rules. Keep facility readiness, resource balances and permanent progression independently observable. [Gameplay Design Insights](agriculture.md) · [Potential Improvements](../AI-Ready%20Technical%20Specifications/potential-improvements/agriculture/README.md#extend-growth-into-working-farms)

For evidence on cooking, consumption and where the shared-storage chain ends, see [Production and resource logistics evidence](production-evidence.md#handoffs-and-shortages).

[Settlement organization and activity boundaries](settlement-evidence.md)

# An editable workshop from construction to reload

This sequence gives world, room, resident, production, storage and quest services a common set of identities. The event tables record **executed** steps from the original v0.8 handbook experiment and clean audit. The **proposed** receipt policy is labeled separately. Steps and values describe the synthetic simulation.

## Identity and ownership

- **World.** Door `door-1` and fixture `press-2` keep their IDs while the placements exist. Replacement creates `press-9` at the same position.
- **Room service.** `room-4` uses generation 1 and revisions 153 and 154. After its retirement, `room-10` starts at generation 1 and revision 160. The prototype uses the world edit revision at publication and always allocates a fresh ID. A design that recycles IDs needs a new generation on reuse.
- **Residents and navigation.** Aster and Orrin persist. A route, lease and material reservation belong to an active attempt, such as `attempt-5`, and expire on invalidation or reload.
- **Production.** `order-3` completes into `output-6`. After cancellation and restart, `order-7` completes into `output-13`. Outstanding orders and committed output persist. Completion records retain the attempt and output IDs.
- **Storage.** The experiment updates accepted quantity and remaining output in one state object. The separate receipt policy proposes `delivery-6-1` and `delivery-6-2`.
- **Quest.** Reporting `workshop` commits one progression record and grants one reward under `workshop-once`. A usable workshop remains a separate live condition.

## Construction, work and report-back

| Tick, owner and event | State read or changed |
| --- | --- |
| **Before 1 · World.** Build the walls, place the door and place `press-2`. Production queues `order-3`. | The room service has a dirty entrance. The quest has no eligible workshop result yet. |
| **1 · Room and residents.** Publish `room-4/1` at revision 153 with the tile-press capability. Aster claims `press-2` for `attempt-5`. | Orrin cannot claim the same fixture. The lease holds access while Aster approaches. No ingredient has been spent. |
| **2–3 · World, room and navigation.** A block obstructs the first route. Room recognition republishes `room-4/1` at revision 154 because its two-height enclosure and fixture still qualify. | Navigation discards the old route on the world revision change and plans a longer route through the door. Aster keeps the lease and attempt. |
| **10–12 · Resident and production.** At the stand tile, `attempt-5` reserves one clay. At completion the service rechecks room, fixture, lease and order. | Production consumes the clay once, commits `order-3` and creates `output-6` for three units. The resident releases the claim. |
| **12 · Quest.** A live workshop and completed order make report-back eligible. The report commits `workshop` and `workshop-once`. | A repeat report fails. On a separate test branch, a breach before report revoked eligibility, and retirement confirmed the loss. |
| **13 · Storage.** Accept two units of `output-6` within capacity. | Storage increases by two. The pending output retains one. |

## Destruction, save and restoration

| Tick, owner and event | State read or changed |
| --- | --- |
| **14–16 · World and residents.** Aster reserves input for `order-7` under `attempt-8`. Remove `press-2` and breach a wall. | Room service retires `room-4/1`. The resident cancels the attempt and releases the lease and unspent input. `order-7` stays queued. `workshop-once` and `output-6` survive. |
| **After 16–17 · Save, load and storage.** Save with one unit pending, reload and restore storage capacity. | Load keeps world edits, order history, output, storage, quest and durable actor data. It queues runtime room recognition and discards transient claims. Storage accepts the last unit once, reducing pending quantity to zero. |
| **19–24 · World, room and production.** Repair the wall and place `press-9`. Publish `room-10/1` at revision 160. | `attempt-11` begins work. A second save/load discards that claim. `attempt-12` claims the replacement and commits `order-7` into `output-13`. The earned quest reward remains one grant. |

## Proposed separate receipt policy

If storage and production write through separate transactions, first persist an intent `delivery-6-1` for `output-6`. Storage accepts two units under that ID and returns the same accepted amount on retry. Production applies the receipt once to bring pending quantity from three to one. Persist the next intent `delivery-6-2` when capacity returns. Storage accepts one and production settles the remainder. Recover the outstanding intent before creating a new delivery ID. This example extends the executed single-process balance update. Independent storage replay and crashes between those writes were outside the experiment.

An old attempt ID may be retained for audit but cannot authorize a new side effect. A successor quest can use the earned `workshop` fact even while a service that needs a live workshop is unavailable. [Implementation case study](workshop-implementation.md) · [Room contract](../AI-Ready%20Technical%20Specifications/potential-improvements/room-management/README.md) · [Activity contract](../AI-Ready%20Technical%20Specifications/potential-improvements/npc-lifecycle/README.md) · [Production contract](../AI-Ready%20Technical%20Specifications/potential-improvements/autonomous-production/README.md) · [Quest contract](../AI-Ready%20Technical%20Specifications/potential-improvements/construction-objectives/README.md)

**David Guffey · Technical Design Consultant.** David set the research direction and review criteria. [Attribution and reuse](../ATTRIBUTION.md)

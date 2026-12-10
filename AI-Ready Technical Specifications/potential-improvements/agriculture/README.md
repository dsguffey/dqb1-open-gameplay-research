# Designing crops as scheduled world objects

**Proposed improvement.** For a small settlement, keep crop progress with the planted fixture. Store fixture ID, profile, stage, eligible day count, last evaluated day and world generation. Keep an index of active crops and rebuild it from persistent fixtures. Define required support, local medium and harvest policy in the profile. Use a committed world query for each condition.

On the day event, process active crops in stable order. If all relevant data is resident, run one bounded pass. If the list can become large, retain the pending day and a work cursor across frames, using the last applied day to reject repeat work. Count one eligible day only if the fixture ID, profile and support still match. Treat unavailable data as unknown. Choose whether to defer the day or skip it and record that policy. A starter game can skip unavailable days and avoid predicting historical water conditions. Never grant a second advancement for the same crop and day after load.

On harvest, declare either remove and yield, or reset to a defined stage. Commit harvest and inventory together or use an idempotent receipt. Support removal cancels pending growth. Optional residents can claim plants through the normal activity reservation with a stage check when work starts and at completion. A room capability can advertise these jobs while the growth clock remains independent.

| Proposed check | Expected outcome |
| --- | --- |
| Drain a water-dependent planting site before the day event | The eligible-day count stays unchanged. |
| Replay a processed day after save and load | The crop changes at most once for that day. |
| Harvest or destroy a crop with a pending evaluation | The stale evaluation cannot restore the removed fixture. |
| Remove a farm room around otherwise valid crops | New room-owned jobs are withdrawn while valid crops grow. |

## Extend growth into working farms

**Proposed independent architecture.** Add a farm job provider and connect it to existing storage and production services. The crop still owns growth and saved stage. Start with one crop choice per designated field, one staff role, a supply/deposit chest and one defined destination for kitchen ingredients. Jobs are optional consumers of field and crop state. [Comparison and evidence](../../../DQB2%20Gameplay%20Evolution/agriculture-evidence.md) · [Construction reservations and routing](../blueprint-logistics/README.md) · [Production and delivery](../autonomous-production/README.md)

- **Field intent.** Save a field ID, current generation, designation, crop policy and allowed storage IDs. Compile affected cells into a regional index. Terrain edits, designation changes, support changes and water changes invalidate the affected cells. Choose one owner for job eligibility if designations overlap. In the starter implementation, reject a new designation that overlaps an existing active field. Keep valid planted crops growing when the designation is removed.
- **Create work for an observable condition.** Tilling requires eligible soil. Sowing requires an empty, suitable cell, matching seed stock and the planter capability. Watering requires a crop or plot eligible for the configured moisture rule and a reachable source. Harvest requires a ripe crop and permission to harvest at this field. A rain or irrigation update that satisfies moisture can retire a watering claim without transferring inventory. Keep environmental growth independent of resident job timing.
- **Match a resident and reserve stock.** Use existing priorities, worker capabilities, leases and navigation. One field cell can have at most one mutating job at a time. Claim it with the field generation and the current crop or terrain revision. Reserve seed per successful planting unit. Recheck soil, stock, the worker stance and field policy at commit. Debit the seed atomically with placement. A hand-planted crop satisfies the same job predicate and releases the obsolete reservation. Reuse the construction design’s accounting and escrow for pickups and cancellations.
- **Harvest and hand off output.** Each profile says whether harvest resets the existing plant, removes it, or drops a seed alongside produce. A regrowing plant schedules its next growth from the reset state. For a one-time crop, an empty eligible cell can later offer a fresh sowing job. Before harvesting, reserve authorized output capacity or ensure a durable in-transit slot. Commit the plant change and yield together. Delivery transfers the yield to authorized storage once. Use a fallback store or retain payload if a destination disappears. A kitchen pulls from its configured chest, a shared permitted deposit point, or a hauling request raised by low stock. Default to shared authorized storage within reach to avoid a second trip. Track seed and food separately so cooking cannot allocate reserved seeds.
- **Keep work bounded and recoverable.** Prefer dirty-field slices and cropped events over full-field searches whenever a worker idles. Wake blocked work on changes to soil, crop maturity, stock, permissions, navigation or destination capacity. Give inspection and task offers separate budgets. Show blocker causes such as missing stock, unsuitable plot, harvest locked and delivery full. Across area replacement, cancel obsolete field jobs and keep durable crop and cargo state with the correct generation. Restore crop state first, reconcile the field and inventory, then offer new work. Keep a completion receipt for commits that can replay. For batch workers, charge for each accepted cell or declare a deliberate quantity rule in a profile. A partial batch can retry only cells that remain eligible.

### Proposed farm integration checks

| Original scenario | Expected behavior |
| --- | --- |
| A resident claims a plot and collects one seed. The player plants that cell first. | One crop remains. Return the unused seed once and clear the obsolete task. |
| A ripe regrowing crop shares a field with a ripe single-harvest crop. | Deliver each yield once. Reset only the regrowing crop. The empty cell offers sowing only when its own prerequisites are met. |
| Rain satisfies a watering job. The player then removes part of the field. | Recheck and release the watering claim. Retire jobs for the removed designation. A valid planted crop retains its stage. |
| Kitchen storage is full when a harvest is due. The farmer is interrupted after collecting produce. | Defer harvest if no output can be owned safely. Otherwise retain or transfer the committed cargo through an authorized fallback. Replaying unload cannot issue extra produce. |
| Reassign a plot or replace its area while a batch worker approaches. | Reject stale jobs. Restore current state and offer only remaining eligible placements. |

These examples define expected behavior for an original implementation. The release of a permanent capability, a current field’s validity and a kitchen’s stocked state can all change at different times.

[Current Functionality](../../current-functionality/agriculture/README.md) · [Fixture ownership and cancellation](../npc-lifecycle/README.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

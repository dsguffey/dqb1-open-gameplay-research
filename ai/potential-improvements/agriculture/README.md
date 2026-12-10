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

[Current Functionality](../../current-functionality/agriculture/README.md) · [Fixture ownership and cancellation](../npc-lifecycle/README.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

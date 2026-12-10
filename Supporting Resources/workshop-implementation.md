# Building a workshop from the handbook

A builder makes a room, a resident takes a job there, and an order eventually puts something in storage. Which service should still remember its part of that story after the wall comes down? We built a small original simulation to see whether the public handbook gave us enough information to connect those decisions.

This was a headless JavaScript experiment with an invented voxel settlement and recipe. It ran in a separate workspace against a frozen copy of the [public v0.8 handbook](https://github.com/dsguffey/dqb1-open-gameplay-research/tree/v0.8). The public material was the declared architecture input. The research team built the experiment and reviewed the implementation, so the work was isolated by workspace and reference snapshot and was not a blind replication. The source uses the Node standard library, the original modules and the published synthetic inputs. The review found no dependency on private research files.

## Where the handbook was sufficient

The [room-recognition pilot](../AI-Ready%20Technical%20Specifications/potential-improvements/room-management/pilot/README.md) supplied input geometry, profile choices and expected outcomes. The [integration walkthrough](../AI-Ready%20Technical%20Specifications/potential-improvements/integration.md) supplied the order for world edits, room publication, resident decisions, movement, completion and delivery. The resident, navigation, production and quest handoffs supplied ownership and invalidation rules. Together they made a concrete test possible. Put a press in a room, send a resident to it, finish an order, then break the room and see which state survives.

The implementation made its own small-world choices. A rectangular, logically resident map uses cardinal routes and one stand position per fixture. It checks one dirty doorway per tick. Two residents compete in stable order for an exclusive claim. Navigation is synchronous and replans on a global world-revision change. Room IDs increase monotonically, so the model never has to recycle a generation. Ingredients and output commit in one synchronous process. Saves serialize state between ticks, then rebuild rooms and reacquire transient work on reload.

## What ran

**Independently executed verification.** These outcomes belong to the original simulation. The reference-subset fixture expectations are labeled static derivations in the public pilot. The four-neighbor corner and unavailable-data expectations are labeled proposed behavior.

| Exercise | Observed result |
| --- | --- |
| Published synthetic rooms | All six expectations across five fixtures matched. An eight-neighbor search rejected the corner case at a bound, while the four-neighbor profile accepted it. Missing data returned an unavailable result in the independent profile. |
| Room, claim and route | Construction published a nine-column workshop. One resident won the fixture lease. A new obstruction caused a longer route through the door. The room kept its identity through that edit. |
| Completion and delivery | One order consumed one unit of clay and committed three output units. Two fit before the breach. One stayed pending and reached storage after reload and capacity restoration. |
| Two quest outcomes | A breach before report-back revoked eligibility even with the fixture intact. Reporting first earned one durable reward. A later breach and reload preserved the reward and rejected a repeat report. |
| Cancellation and restoration | Fixture and wall removal retired the room, released an in-progress claim and left its reserved input unspent. Rebuilding allocated a new room and fixture. A reload during renewed work discarded transient claims. A new attempt completed the remaining order once. |
| Rerun and assertion sensitivity | A clean run reproduced the committed result. Four deliberately altered copies failed assertions when they changed corner connectivity, suppressed fixture contention reporting, skipped pending-output decrement or allowed repeat quest eligibility. |

## Where the interface needed decisions

The handoffs were clearest when they specified an owner and a commit boundary. The most assembly work involved carrying the same identity from a classified room to a resident attempt, order, output and quest. The geometry pilot also leaves choices such as rotated doorway coverage and whether queue capacity counts pending entries or retained slots. We used a live pending-entry count and supplied the geometry adapter with a single qualifying door. The shared trace now connects these boundaries and shows a separate delivery-receipt design for processes that cannot commit storage and output together. [Shared integration event trace](integration-event-trace.md)

The scenario exercised room recognition and classification, local dirtying, route replanning, partial delivery, report-back and reload. It leaves multi-door split and merge, concurrent path jobs, asynchronous stale callbacks, filesystem crash recovery, external storage replay, exact reference fidelity and performance untested. The research did not measure development savings.

**David Guffey · Technical Design Consultant.** David set the research direction and review criteria. AI-assisted work included implementation, verification and drafting. [Attribution and reuse](../ATTRIBUTION.md)

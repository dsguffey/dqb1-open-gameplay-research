# Settlement defense on an editable world

**Statically verified** unless labeled otherwise. Reference is Steam PC build 20265588. Scope is a campaign defense, shared wave spawn branches and their gameplay consumers. [Evidence labels](../../../human/current-functionality/research-method.md)

| Owner | Inputs and decisions | Outputs and boundaries |
| --- | --- | --- |
| Quest and event services | Authored prerequisites, credited settlement level and wave ID | Request admission after the interaction. The wave validates idle state and a valid definition and phase. |
| Wave manager | Authored phase, spawn strategy, group counts and result configuration | Prepare and suppress ordinary spawn sources, stage residents, start battle, track qualifying kills or timeout, present results and clean up. |
| Spawn placement | Authored strategy, town positions, current room data, collision and sea queries | Room-mode placement samples a recognized town room and cell with clearance checks. Separate paths sample around the wave center, try terrain height and reject unsuitable cells. Strategy selection and retries belong to spawning. |
| Combat and movement | Authored actor behavior and active target, collision and optional terrain-breaking movement | Enemy combat delegates to a behavior-table interpreter. Terrain-breaking movement can be set on wave-spawned actors. It feeds the physics collision processing path. This establishes a physical response to edits, with tactical fortification scoring unresolved. |
| Damage and world editing | Damage profile, target coordinates, base fixture or terrain identity, breakability and accumulated damage | The block path consults protection and material policy, deduplicates multi-cell fixtures within a hit, and resolves successful removal through world-edit paths. Block and fixture removals both notify room invalidation and intersecting editable-area bookkeeping. |
| Resident controller | Wave state, authored job policy, location, nearby eligible hostile actors | Preparation can gather residents or issue escape. Gathering can quit a life interaction and change state. Combat support includes target filtering, distance checks, movement and cancellation. Target behavior varies with combat and town context. |
| Progression | Authored win result and separate flag-level admission | Qualifying win can notify the quest and request flag progression. Population eligibility reads saved flag level. Atomicity across these operations remains unresolved. |

## Update and identity boundaries

Preparation, active battle and result handling have separate update phases. Preparation can disable ordinary scheduled and town spawning and remove pre-existing enemies. The battle path consumes phase kill counts and time-limit state. Victory can advance a campaign result, while timeout follows its own result path. A qualifying spawn uses current placement constraints, and the shared indoor branch must find both a recognized town-room cell and adequate clearance. Authored wave configuration selects the branch.

The wave owns its roster and result progression. Rooms and voxel collision remain separate world services. Spawn lookup consumes a recognized room and spatial geometry at the time of sampling. Successful destruction calls room edit notification with one-cell bounds for terrain and object bounds for fixtures. The notification marks affected recognition work. A direct room type assignment or synchronous room rebuild is absent from these removal callbacks. [Room lifecycle](../room-management/lifecycle.md) · [World collision and edits](../world-residency/README.md)

A damage hit can affect multiple cells of one object, so the persistent target is its logical placement and base coordinate. Temporary block damage history and graphical damage state are distinct from committed terrain removal. Attack permission against a block can depend on collision, material or protected area rules. The traced floor-contact handler separately reads terrain or fixture data and applies actor eligibility, timers and effect policy. A pitfall-removal branch dispatches an ordinary block removal. These are distinct paths for environmental interaction. Their existence does not establish every trap activation, target mask, reset behavior or damage cadence.

Residents can be redirected even when their workplace survives. Where a fixture is removed, room invalidation and fixture validity are a separate reason to abandon an interaction. No claim is made about exact recovery timing, time-of-day reward delivery during a wave, or whether a given resident resumes the same interrupted task. [Resident lifecycle](../npc-lifecycle/README.md) · [Production](../autonomous-production/README.md)

Wave participation is a resident-state decision with job and current-state checks. A resident combat target uses eligibility and distance with wave and town context. The inspected enemy battle update runs an authored behavior interpreter. An enemy configured to break terrain while moving supplies a damage configuration to the physics step. The blocking fixture may therefore break without the enemy selecting the fixture as its combat target.

## Remaining implementation questions

The bounded trace leaves monster-specific target tables, default jumping and replanning policies, authored trap coverage, wave save and recovery, and concurrent room/production timing unresolved. The room-based spawn strategy is verified in shared code. Its selection for the representative early campaign wave was not established in this trace. The independent design below defines defaults without relying on those details. [Proposed defense contract](../../potential-improvements/settlement-defense/README.md) · [Campaign progression](../settlement-progression/README.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

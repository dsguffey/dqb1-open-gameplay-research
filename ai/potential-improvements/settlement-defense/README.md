# Designing a construction-aware defense encounter

**Proposed improvement.** Use the settlement's ordinary physics, room recognition and task services for an original voxel defense encounter. Use original scenario data.

## Services and data

- **Encounter.** One active instance per settlement. Store instance ID, definition ID, phase index, phase timeout, roster IDs, result and durable result receipt. A definition lists actor archetypes, spawn selectors and retry limits, and explicit win and withdrawal conditions.
- **World.** Placement ID and occupied bounds identify a fixture. Cell coordinate and revision identify a terrain target. Use the ordinary mutation transaction for damage-induced removal and emit one committed change set with dirty bounds, placement removals and resulting revision.
- **Movement and spatial queries.** Shared collision is authoritative. Candidate spawn positions require resident collision data and valid support and clearance. An unavailable region returns an explicit pending status. Navigation workers reject stale results when an intersecting edit changes a path revision.
- **Resident activities.** Register explicit emergency roles with work interruption rules. Stop movement, leave the fixture and release the lease before starting the emergency task. Keep production receipts already committed. A pending job is cancelled by default unless its production contract marks it durable.
- **Progression.** Apply the authoritative result once by encounter ID. Presentation and quest consumers read that result. Do not reconstruct victory from a room status or whether a fortification survived.

## Phases and recovery

Run admission, preparation, active phases, result, then cleanup. During preparation, cancel ordinary tasks for participating residents and apply the encounter spawn policy. Default to validated exterior spawn anchors. An authored interior variant chooses a current room and a clear cell with bounded retries. If placement fails, try a prevalidated fallback, then abort with a visible reason. Avoid pretending no enemies means victory. The roster counts only successfully created actors.

Give enemies a primary gameplay target. Let ordinary collision and pathing handle walls and elevation. If an archetype is allowed to damage an obstruction, generate one damage intent for a relevant contact after a blocked interval. Deduplicate targets by placement ID and only repeat after a cooldown or revision change. Keep explicit target eligibility and protection policy. Treat a trap as an original contact fixture with an eligibility mask, per-target cooldown, and normal effect dispatch.

Keep the encounter override distinct from the archetype. A spawned actor can retain its ordinary jump and detour rules while the encounter grants contact damage against breakable construction. Clear that temporary permission on cleanup or when restoring the actor in an ordinary role. Declare a deterministic priority between jump, detour and contact damage for each encounter profile. Define how long a sensed actor remains a valid target, and return to sensing after target loss. Use the shared bounded pathfinder only after local steering reports an obstacle or lack of progress.

Publish durable results before resuming ordinary jobs. At cleanup, release encounter tasks and run ordinary resident selection again against current room and fixture data. For a bounded implementation, persist a pre-encounter checkpoint or support explicit restart after reload. Persisting an active encounter requires roster, timers, spawn progress and actor association to restore together.

## Acceptance scenarios

| Scenario | Expected proposed result |
| --- | --- |
| A wall goes up on a usable route | The next route evaluation sees the new collision or rejects its stale result. |
| A permitted hit spans two cells of one fixture | One target is damaged and removal publishes one placement change with full bounds. |
| A workshop wall breaks during a wave | The collision becomes passable. Dirty room state stops new jobs until recognition catches up. A committed reward remains recorded. |
| A resident leaves a chair for emergency work | Its lease is released. Any queued callback for the obsolete task is rejected. |
| Every candidate spawn is blocked or unavailable | The bounded fallback or visible withdrawal runs. Zero spawned actors cannot yield a win. |
| A win notification is replayed | The same receipt prevents repeated progression. |

[Integrated service contracts](../integration.md) · [Reference behavior](../../current-functionality/settlement-defense/README.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

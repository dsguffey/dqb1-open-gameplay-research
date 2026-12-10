# Construction-gated settlement progression

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** Scope is the first campaign chapter's dressing-room quest, its town-level successor and the linked flag-advancing defense encounter. The inspected path reaches resident eligibility without requiring combat or a roster survey. [Gameplay Design Insights](../../../Gameplay%20Design%20Insights/current-functionality/settlement-progression/README.md) · [Live capability handoff](../room-capabilities/README.md) · [Independent implementation](../../potential-improvements/construction-objectives/README.md)

## State and authority

| State | Owner and ordinary lifetime |
| --- | --- |
| Current classification | Room registry stores a committed room type. The selected quest's typed existence test compares exact room type in the live slots. |
| Current ability to dress | Local room capability and settlement aggregate depend on eligible providers. Each actor still needs a suitable fixture, access and its own eligibility. |
| Historical room discovery | System-save history for the room catalog. It does not satisfy the room quest's live predicate. |
| Quest completion | Gameplay-save phase and the quest manager's phase buckets. A closed quest is durable input to other objectives. |
| Town score and town level | Town save owns both. Eligible room changes can change the score. Ordinary threshold results write a separate town-level field. |
| Defense opportunity and flag level | The authored defense quest uses previous completion and a town-level gate. The wave manager owns encounter admission. A distinct event can advance the saved flag level after victory. |
| Resident eligibility and presence | Authored population requirements read town or flag levels. The resident manager owns spawn checks, slots and saved resident records. A satisfied threshold is an input to creation. |

## Authored gate chain

| Stage of the chain | Offer and completion |
| --- | --- |
| Dressing-room request | Campaign anchor, completed private-room request and town level at least two for automatic availability. On acceptance, completion requires the exact authored dressing-room type. The request gives a separate item reward and has no configured resident grant. |
| Town development objective | Requires three completed quests, including the dressing-room request, and town level at least two for availability. Its completion predicate reads town level at least three. It has no requirement for the original dressing room to remain. |
| Defense encounter | Requires the town development objective's completed phase and town level at least three for availability. The authored request starts a specific encounter after its interaction. The authored encounter enables the flag-level progression path on a successful result. |

The prerequisite reader looks up quest IDs in the Completed bucket. Multiple nonzero requirements use conjunction. For this chain, the advance from Inactive to Available runs the authored activation check. Available does not rerun that check in the inspected ordinary handler update. Active and ready phases reevaluate the objective predicate separately. Treat offer conditions, completion and encounter admission as separate checkpoints. [Generic construction-aware quest states](../construction-objectives/README.md)

## Live evidence through report-back

1. Accepting the first conversation changes the quest into its active phase and immediately evaluates the completion predicate. A recognized room that already exists meets the typed existence condition. The test uses a type comparison in up to 50 committed slots. It has no extra town-eligibility-bit, resident-use, discovery or item requirement at this lookup. Room recognition and registry admission still have their own rules.
2. Room-result handling can notify quests while processing a classified candidate. In a replacement or insertion path that callback can run before the live slot is copied. It is a prompt to reread committed state. The ordinary quest update also evaluates the predicate and can observe the new record. Active can become ready-to-report, and ready can return to active when the last qualifying record is lost on reevaluation. A mere world edit may precede retirement of the old committed record.
3. The conversation system chooses an owner-linked quest and the scene for its stored phase. When the completion scene ends while the handler is ready, it writes Completed and the manager moves the handler into that bucket. The scene-end handler does not rerun the room predicate on that branch. If room loss has already regressed the phase, it cannot take that ready-to-completed branch. Static evidence establishes this scene boundary. The exact edit interleaving and visible behavior during the conversation remain **Unresolved**.
4. An ordinary result event handles the item reward separately. The quest's Completed phase is the authored prerequisite for the successor and no later room edit checks the original predicate on that completed handler. A reconstruction can add the live class and its capability again without producing a second completion. The trace does not establish atomic reward delivery across interruption.

## Score, defense and resident consequences

Room results add or withdraw the difference between eligible old and new room contributions. The campaign threshold table is stage-specific. The ordinary room score result waits for the score presentation's completion condition, tests the next threshold, updates the saved town-level byte and notifies quest logic. In the example, reaching level three is a separate objective and construction anywhere eligible can contribute. The ordinary negative score path writes a reduced score and can lower the score baseline without reducing the stored level. A separate decrement routine exists outside the traced ordinary room-removal path. Do not assume level behavior for every command or reset.

The level objective compares the stored town level. It can already satisfy the condition when accepted if the settlement has reached the target. Its completion is a second report-back commit. The defense request becomes available when that completion and its own offer gate are satisfied. Ordinary interaction queues the authored encounter ID. The event manager hands it to the wave manager after the initiating event. The wave start can reject a busy manager or an unusable definition. That start path does not reread the dressing room.

At the selected encounter's successful end, the authored level-up flag can request a flag-level event while the flag is below its cap. The encounter end handler also sends wave completion notifications. Flag event admission and later execution are separate from those notifications. At the update's mutation step, the town manager advances and stores the separate flag-level byte. Ordinary room demolition does not run that mutation or revoke that result. The reference's handling of interrupted or rejected flag event admission remains unresolved.

The campaign resident creation controller samples town and flag levels, checks stage-specific authored thresholds and excludes residents already present in its records. A candidate can satisfy either configured nonzero level threshold on the inspected selection path. The creation attempt also checks world availability, placement and the relevant actor limits. The selected chapter has residents with flag-level thresholds. Eligibility does not guarantee immediate arrival or a specific first arrival. Once created, the resident has a save record and actor lifecycle separate from the original room. Room-provided activities still use live providers after the resident exists. [Resident lifecycle](../npc-lifecycle/README.md) · [Current facility eligibility](../room-capabilities/README.md)

The sandbox uses a separate recruitment counter, roster capacity and candidate policy based on campaign-clear flags. Live room eligibility and activities still matter after arrival. The campaign score and threshold path does not drive those arrivals. [Sandbox recruitment and settlement state](../sandbox-settlement/README.md)

## Removal, reconstruction and persistence

| Lifecycle point | Inspected result |
| --- | --- |
| Room disappears before readiness is consumed | A committed loss becomes visible on objective reevaluation and can remove readiness. Restore a qualifying classification to become ready again. |
| Room disappears after the room report closes | The saved quest phase still counts. Local dressing opportunities can be lost. Eligible score can be withdrawn while the earned town level stays on the ordinary removal path. |
| Room disappears after defense and flag advancement | The earlier quest completions and advanced flag level persist independently of the original room record in these paths. The resident manager reads levels and roster state. |
| Ordinary successful save and reload | The gameplay save stores quest phases, town score, town and flag levels, live room records and resident records. Quest load reconstructs handler buckets from saved phases. Room load reconstructs current state. Resident restoration and eligibility start from their corresponding saved data. Historical room discovery has a separate system save. |
| Restart between encounter start, victory notification and flag mutation | Persistence of each already written durable record is distinct from persistence of transient queued events and their recovery. The normal trace does not establish a transactional guarantee across these boundaries. |

**Unresolved.** Exact edit/report interleaving, unusual demotion and stage reset paths, recovery if an encounter or flag event is interrupted, and the timing and identity of an eligible actor's arrival in every setup. The trace applies to the selected successful campaign path and the ordinary edit/save mechanisms. [Research method](../../../Gameplay%20Design%20Insights/current-functionality/research-method.md) · [Attribution](../../../ATTRIBUTION.md)

# Independent ambient rewards and resource production

**Proposed improvement.** Choose whether a resident action creates an ambient reward or a gameplay promise backed by resources and persistence. [Reference room-bonus path](../../current-functionality/autonomous-production/README.md)

## Shared contracts

Use a unique action completion ID and, where output is deferred, a durable output ID. An output record can carry source identity, item and total quantity, eligible destination policy, room/settlement context, due clock time, remaining amount and delivery state. Storage is authoritative for capacity and stack writes. Its acceptance result must distinguish delivered quantity, remaining capacity, full, missing, temporarily unavailable and invalid destination. The clock publishes idempotent crossings or day events in simulator time.

## Ambient bonus baseline

Use configurable caps per room and day bucket. On a valid completion receipt, check capability, rule revision, cutoff and empty pending capacity. Reserve the receipt ID to prevent double arming. Roll using the room and activity profile and its explicit no-award weight. Record the promise immediately if the roll succeeds. If promises survive reload, record the processed completion and winning result in the same durable transaction so replay cannot change a losing roll or arm a second reward. Choose the payout destination policy at arming or search eligible nearby storage at delivery. Late binding tolerates moved cabinets. A bounded, discard-on-failure ambient bonus is appropriate only if the loss is intended and communicated. Record the consumed promise with its final result. If it should survive absence, use the durable delivery policy below.

## Resource-backed orders

1. Validate order identity, recipe version, requested quantity, assigned actor/room/fixture, permissions and capacity policy. When the project's reservation policy authorizes execution, atomically reserve ingredient amounts from inventory under an order ID. If early storage reservation is desired, issue a separate expiring capacity claim. A fixture lease is distinct from both.
2. Work only under an eligible, renewable attempt. In the [streamed-world baseline](../world-residency/simulation-contracts.md), the default reserves at execution start after confirming a usable context and a valid fixture lease. A project can reserve earlier under an explicit expiry and cancellation policy. Production owns that reservation and completion. Storage owns accepted insertion and its durable receipt. Cancel or expire an attempt by releasing every unconsumed reservation. Revalidate ownership, recipe and inventory before completion.
3. Complete once against the action/order ID. In one authoritative transaction consume exactly the reserved materials and create a durable output record, or acquire confirmation of immediate atomic insertion with consumption. Rollback leaves inputs and output unchanged. Persist the output record and completion ID before acknowledging deferred completion. Cancellation after the transaction must follow an explicit player-visible policy for the output record, not release already consumed inputs.
4. Deliver pending output under a due-time and capacity budget. Before inserting, choose a valid destination and re-read its capacity. Use an atomic transaction that writes accepted items and decrements the promise together. If storage cannot share the same transaction, persist a delivery receipt keyed by output plus attempt, and make storage insertion idempotent against that key. On recovery, reconcile committed receipts before retrying. A partial delivery keeps the accepted amount and the remainder exactly once.
5. On full, missing or temporarily unavailable storage, keep durable promises and retry on a capacity/location event or under bounded backoff. Terminal invalidation follows a chosen policy such as reroute to a settlement buffer, explicit cancellation with refund rules, or supervised discard. Save promise state, receipts and due clock cursor together. On load, re-enqueue due promises once, then resume delivery. Treat duplicate crossing, sleep and load events as ordinary idempotency cases.

Decide whether promises belong to a room, settlement, order or player. A room-local ambient mark may be canceled with the room. A completed resource-backed order can survive closure if its output now belongs to the settlement buffer. Use a durable destination handle or late-binding rules that keep it separate from a recycled room slot.

## Optional recipe unlocks and recovery

If a game has recipe books or quest-granted recipes, give recipe definitions stable IDs. Decide which player or settlement owns learned state. Keep the grant history, current item possession and learned recipes as distinct facts. A starter recipe can be initialized when a new progression record is created. An authored teaching action can grant several recipes. Choose when that action applies, such as purchase or explicit use, and commit its validated grant set under one durable action ID. Replaying the action preserves the learned set. Persist explicit migrations for changed IDs or starter rules.

Evaluate present craft eligibility separately from learning. Use the same station, capability and ingredient predicates for the menu and for authorizing an order. Distinguish locked, wrong station and missing inputs in the result. Recheck conditions before execution using the order's policy. Resolve tutorial and menu names from the same localization record when they name the same recipe, or show the menu term alongside an intentional synonym. Localized strings can change without altering a saved recipe ID.

Recover a missing key item through an explicit recovery rule. Require a qualifying earned entitlement, verify absence across the authoritative places that can still hold or return the item, and exclude items legitimately consumed under the rule. Incomplete storage information delays the decision. Record the replacement and its receipt together. If no slot is available, keep the recovery pending. Restoring an item changes possession only under this policy. Repair a missing learned flag through a distinct, versioned migration that has evidence of the earned grant. Both paths should tolerate repeated load or retry.

For a synthetic example, a field-kitchen booklet can teach two side dishes on purchase while a separate broth is learned at the start. Replacing the lost booklet leaves the learned set unchanged. Being at a fire with the wrong station capability can still prevent cooking the broth.

## Acceptance scenarios

- Send the same completion and clock event twice. Produce once. Test before, at and after cutoff, including sleep skipping the normal tick sequence.
- Interrupt immediately before and after completion. Before completion no materials are spent. After completion a durable promise exists for each successful consumption.
- Simulate failure between storage acceptance and promise update. Restore from disk and verify receipt reconciliation avoids duplicate items. Check partial acceptance over two destinations.
- Destroy or move a storage target and then the source room. Verify late binding, retry, transfer or cancellation exactly as configured. A newly allocated room must not inherit an unrelated promise.
- Resume after missing world data. Confirm bounded retries, accounting conservation, and observable state for blocked delivery.
- Test two residents and the same order concurrently. Exactly one can consume the reservation or arm the same completion. Compare the intended no-input ambient path with input-accounting mode.
- Change a recipe's display name across builds and preserve its stable ID. Load a save where it is learned. Verify that tutorial and menu terminology stay aligned and that querying another station reports the station gate.
- Replay a two-recipe teaching action and a separate lost-book recovery. Verify that a copy in storage or already due for return blocks replacement, true loss gets one replacement and recovery leaves every recipe flag unchanged.

[Resident activity contract](../npc-lifecycle/README.md) · [Attribution](../../../ATTRIBUTION.md)

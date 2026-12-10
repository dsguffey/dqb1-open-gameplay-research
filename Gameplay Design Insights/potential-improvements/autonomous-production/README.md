# Choosing ambient rewards or reliable crafting orders

**Proposed improvements.** The player's expectations determine how much state a production system needs. [Reference room-bonus case study](../../current-functionality/autonomous-production/README.md) · [AI production design](../../../AI-Ready%20Technical%20Specifications/potential-improvements/autonomous-production/README.md)

An ambient reward can use one pending entry per room and choose a nearby cabinet at payout. That works when the reward is a bonus and the design permits loss if room or storage is unavailable. Decide whether the player should see a missed delivery. Rebinding at payout can tolerate shelves that move during the day.

A work order that spends ingredients makes a different promise. Reserve inputs before work, then consume them and record the resulting output together. If the cabinet fills, keep the remaining items in a durable record or direct them to an overflow inventory. If the action is interrupted before completion, release unspent inputs. If it is interrupted after the transaction, handle the promised output under a separate cancellation or delivery policy.

For example, a resident completes three items and a cabinet has space for two. A reliable order records delivery of two exactly once and keeps one pending. If the game saves after insertion, the next load needs the same accounting, including the amount already delivered. Otherwise it can lose the last item or reinsert the first two. A unique completion and delivery receipt make retry decisions testable.

[![A proposed order spends inputs once, delivers two of three items, persists one pending item, then delivers that item after reload.](../../assets/illustrations/12-durable-production-order.svg)](../../assets/illustrations/12-durable-production-order.svg)

*Proposed material-backed order. A completion identifier protects the input debit, and an idempotent storage receipt protects partial delivery and retry.*

Choose whether a promise belongs to the room, the settlement, the order or the player. This determines what happens when a wall changes the room or its cupboard disappears. [AI acceptance tests for interruption, capacity and save/load](../../../AI-Ready%20Technical%20Specifications/potential-improvements/autonomous-production/README.md)

## Teaching recipes through play

Suppose a workshop teaches a glazing recipe once the player has obtained both colored sand and distilled flux. Either can come from exploration or a workshop. The player can use both before discovering the pattern. If the designer cares specifically about operating a still, record the first successful distillation as a separate teaching condition. That choice gives a purchased bottle of flux a different effect and should be deliberate.

Keep learned recipes and their announcements separate. A busy crafting interface can delay a batch of announcements while the recipes are already available. Save the discoveries with the same progression update as the acquisition that triggered them, or recompute the material-history rules from saved facts on load. Keep one-time book and quest grants separately recoverable through their own receipts. [Recovered recipe discovery case](../../current-functionality/recipe-discovery/README.md) · [AI design and acceptance scenarios](../../../AI-Ready%20Technical%20Specifications/potential-improvements/autonomous-production/README.md) · [Attribution](../../../ATTRIBUTION.md)

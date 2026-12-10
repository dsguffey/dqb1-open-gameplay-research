# Designing resident activities that survive world edits

**Proposed improvements.** Choose how much ownership a resident's task needs. [Reference NPC case study](../../current-functionality/npc-lifecycle/README.md) · [AI resident design](../../../AI-Ready%20Technical%20Specifications/potential-improvements/npc-lifecycle/README.md)

## From a nearby opportunity to a reserved job

A small settlement can run on actors choosing from nearby rooms and furniture rules. Add explicit reservations when two residents can spend meaningful time walking to the same exclusive fixture. A lease lets one resident claim the fixture before moving. If the trip fails, the actor is removed or progress stalls, release or expire the claim and let another resident try. This improves predictability and adds timer and cleanup policy.

[![Two residents request one workbench, one obtains the lease, and an identical-looking replacement invalidates that lease.](../../assets/illustrations/08-fixture-lease-and-replacement.svg)](../../assets/illustrations/08-fixture-lease-and-replacement.svg)

*Proposed fixture leases and generation-checked identity for an independent game.*

A job board can coordinate work with prerequisites, priorities or scarce workloads. For example, when a settlement has one urgent repair order and several idle residents, a shared owner record avoids multiple trips. Ambient chatting and resting still fit local opportunities. Each layer should use the same ownership rules when they compete for a fixture.

## Decide what a change can cancel

Keep the room, the fixture and the action attempt distinct. A harmless edit can keep the room valid. Replacing a bench with an identical bench creates a new fixture identity, so its predecessor's lease cannot continue by accident. Use the action attempt to reject a late arrival callback or animation event. During approach, schedule end can free the resident promptly. During a short interaction, allowing completion can look natural as long as invalidation or urgent safety can still cancel.

Physical actors and coarse settlement simulation can use different time models. Saving a resident's identity and starting it in a safe state on return is a simple baseline. Resuming precise activities means persisting or reacquiring their claims. Advance distant work only when the design can account for its inputs and outputs without loaded collision. Track which time interval was processed so a reload cannot run it twice.

[Routing design choices](../navigation/README.md) · [Production design choices](../autonomous-production/README.md) · [Attribution](../../../ATTRIBUTION.md)

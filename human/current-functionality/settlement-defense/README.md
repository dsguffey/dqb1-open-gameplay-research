# When a settlement becomes the battlefield

A settlement has two jobs during a defense encounter. Its buildings still house the people and activities that made it a town. The same walls, floors and fixtures now change where monsters can appear, how they move and what gets broken. If a hit opens a room, the game must reconcile both jobs. The opening is a physical change and can also take away a live capability.

## The encounter reads the town you built

**Statically verified.** An authored campaign interaction starts a wave with its own phase and result state. Preparation suppresses normal enemy spawning and can gather residents at the flag or put them into escape behavior. One spawn strategy asks room recognition for a town room and samples a cell, then checks clearance. Other strategies sample around the attack center and consult terrain height and collision. A wall can matter even before a monster begins moving. The spawn strategy belongs to the encounter definition, so the existence of an indoor strategy does not mean every wave uses it.

Fighting actors use their own target and action logic. Some wave-spawned actors receive a movement mode that can damage terrain through collision. That is a useful distinction for design. A monster can be trying to move toward an actor and still break a wall on contact. We found no evidence in the traced paths that it grades every fortification or plans an optimal breach.

## Breaking a wall is a normal edit

**Statically verified.** Damage to terrain or fixtures goes through breakability checks. A fixture spanning several cells is identified as one object and can be deduplicated within a hit. A break notifies the same room manager used by construction changes. The room manager can then remove functional membership through its ordinary update process. The encounter can still be underway while the room is pending reevaluation.

Residents have separate state for ordinary jobs and emergency response. Gathering can end a fixture interaction before the resident changes state. Combat-capable actors can seek suitable monsters and react to contact. The wave result is evaluated independently of room recognition. In the campaign example, a successful defense can request a separate flag advance, with population eligibility consuming that later state.

**Inferred rationale.** Reusing collision and world mutation lets a fixture or wall influence multiple systems without a second representation of the battlefield. The tradeoff is timing. A wall can disappear before the room or HUD catches up. An independent game can choose to withdraw permission to start new room work as soon as the room is dirty, while retaining already committed results.

**Unresolved.** Exact enemy target priorities across the roster, wall-height and jump policy per species, direct trap-to-monster behavior for each fixture, and player-visible timing during a breach remain open. [Technical handoff](../../../ai/current-functionality/settlement-defense/README.md) · [Independent defense design](../../../ai/potential-improvements/settlement-defense/README.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

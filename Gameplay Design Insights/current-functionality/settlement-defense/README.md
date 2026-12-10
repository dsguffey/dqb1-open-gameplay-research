# When a settlement becomes the battlefield

A settlement has two jobs during a defense encounter. Its buildings still house the people and activities that made it a town. The same walls, floors and fixtures now change where monsters can appear, how they move and what gets broken. If a hit opens a room, the game must reconcile both jobs. The opening is a physical change and can also take away a live capability.

## The encounter reads the town you built

**Statically verified.** An authored campaign interaction starts a wave with its own phase and result state. Preparation suppresses normal enemy spawning and can gather residents at the flag or put them into escape behavior. One spawn strategy asks room recognition for a town room and samples a cell, then checks clearance. Other strategies sample around the attack center and consult terrain height and collision. A wall can matter even before a monster begins moving. The spawn strategy belongs to the encounter definition, so the existence of an indoor strategy does not mean every wave uses it.

Fighting actors use their own target and action logic. Some wave-spawned actors receive a movement mode that can damage terrain through collision. That is a useful distinction for design. A monster can be trying to move toward an actor and still break a wall on contact. We found no evidence in the traced paths that it grades every fortification or plans an optimal breach.

## Breaking a wall is a normal edit

**Statically verified.** Damage to terrain or fixtures goes through breakability checks. A fixture spanning several cells is identified as one object and can be deduplicated within a hit. A break notifies the same room manager used by construction changes. The room manager can then remove functional membership through its ordinary update process. The encounter can still be underway while the room is pending reevaluation.

Residents have separate state for ordinary jobs and emergency response. Gathering can end a fixture interaction before the resident changes state. Combat-capable actors can seek suitable monsters and react to contact. The wave result is evaluated independently of room recognition. In the campaign example, a successful defense can request a separate flag advance, with population eligibility consuming that later state.

## Why a wall can break even when a monster is looking for a resident

In the campaign example, the opening phase sends individual enemies toward the settlement from terrain positions with suitable clearance. The selected enemy approaches a sensed actor. It can jump or look for a detour under its normal movement rules. The wave gives the same enemy a separate physics permission to break eligible terrain on contact. A monster steered toward a resident can therefore affect the wall between them without deciding that the wall is a better target.

The wall's owner still decides whether the hit can remove it. A break enters the normal construction update, which can retire a room after recognition catches up. A floor fixture uses a different path. Foot contact can apply its environmental effect if the actor is eligible. Once the wave ends, residents can return to ordinary thinking and discover work in the settlement that now exists.

**Inferred rationale.** An encounter override can make an ordinary actor feel different during a siege while preserving the player's existing terrain, room and fixture rules. That gives construction a role without requiring the enemy to infer where the player intended a fortification to be.

**Inferred rationale.** Reusing collision and world mutation lets a fixture or wall influence multiple systems without a second representation of the battlefield. The tradeoff is timing. A wall can disappear before the room or HUD catches up. An independent game can choose to withdraw permission to start new room work as soon as the room is dirty, while retaining already committed results.

**Unresolved.** The trace covers one authored setup and a floor hazard. Exact behavior across the roster, other traps, and player-visible ordering when a monster meets a newly built wall remain open. [Technical handoff](../../../AI-Ready%20Technical%20Specifications/current-functionality/settlement-defense/README.md) · [Independent defense design](../../../AI-Ready%20Technical%20Specifications/potential-improvements/settlement-defense/README.md)

**David Guffey · Technical Design Consultant.** David directed the AI-assisted investigation and reviewed design priorities. [Attribution and reuse](../../../ATTRIBUTION.md)

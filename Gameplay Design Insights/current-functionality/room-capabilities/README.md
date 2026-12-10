# What a dressing room lets residents do

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** David Guffey · Technical Design Consultant. David directed the AI-assisted investigation and evaluated the design conclusions.

Build a dressing room in a settlement and residents can go there on their own to change outfits. The player arranges the space and the furnishings. The residents decide whether to make the visit, reach the room and use a fitting fixture. The engineering challenge is to give construction that kind of consequence while leaving each resident in charge of their own routine.

Now imagine taking the room down. The next resident loses a destination. The resident who already changed keeps their equipment state. The player can still consult the room recipe they discovered. One construction supports all three outcomes through records with different lifetimes.

## From a room to a reason to visit

The room system recognizes a footprint and classifies its contents. The winning room definition explicitly includes a clothes-changing capability. The game recalculates a settlement summary from eligible live rooms after a room result. This is a quick way for a resident to check whether a visit is worth considering. The room also retains its own class, so the resident can check the capability at a particular destination. Several authored room classes offer it.

A resident still needs a compatible room and a usable fixture. Weakness and defense can take priority. The relevant behavior checks the resident's model and state, whether they have already changed, and whether the room's access signs permit them. The destination search gives a suitable dressing room priority over ordinary room preferences. Rooms tied at that priority enter a random draw. The movement and fixture stages then check whether the resident can get in and use the fixture.

The fixture action is authored separately from the room recipe. The wardrobe can qualify as room furniture and offer a compatible action. At completion, the resident checks the room again. A successful action sets a field on the resident's saved record, switches to the authored alternative outfit and updates equipment parameters. That gives the activity a lasting consequence without requesting a clothing order or tool assignment from the player.

*Conceptual illustration of three lifetimes. The resident's action needs a current room and fixture. The resulting outfit lives with the resident. The room recipe stays in a separate discovery catalog.*

```mermaid
flowchart TD
    A[Room result] --> B[Live room offers dressing]
    A --> C[First discovery recorded]
    B --> D[Eligible resident uses fixture]
    D --> E[Resident outfit recorded]
    C --> F[Recipe catalog]
    E --> G[Restore resident outfit on load]
```

## Take it down and build it again

When the last eligible provider is retired or reclassified, the settlement summary loses dressing availability. Residents approaching it can fail the ordinary room or fixture checks. The outfit change itself requires the resident to still qualify in a live provider at the end of the action. The completed outfit remains on the resident record when the room disappears. A replacement room restores the opportunity for residents who still qualify, even when the room recipe was already discovered.

The room catalog tracks that historical discovery separately from the live room title. A normal disk reload can reconstruct the capabilities from saved rooms and select the resident's outfit from the saved resident record. The room catalog reads its own system-save history. A recognized room does not have to stand forever for its catalog entry to remain useful.

**Inferred rationale.** This is a productive division of work for a bounded settlement. The player chooses what to provide. A compact summary lets residents find new opportunities during ordinary decision-making. Local checks preserve the meaning of access and furniture. The visible change to an individual resident gives the player a reason to watch the settlement develop.

The sandbox mode uses separate title and progression gates. The ordinary room title is suppressed there, while the inspected room commit and capability paths still have a route to run for eligible rooms. Discovery writes and catalog reads have their own paths. **Unresolved.** Exact in-play timing and the availability of this fixture and eligible residents in every sandbox setup were outside the static trace.

The same facility also appears in an authored room quest. The resident activity and the campaign milestone follow separate paths. [How a room becomes a campaign milestone](../settlement-progression/README.md)

[AI engineering handoff](../../../AI-Ready%20Technical%20Specifications/current-functionality/room-capabilities/README.md) · [Independent capability design](../../potential-improvements/room-management/README.md) · [Room classification case study](../room-management/README.md) · [Research method](../research-method.md) · [Attribution](../../../ATTRIBUTION.md)

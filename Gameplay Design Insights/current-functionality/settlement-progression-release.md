# v0.6 — Rooms, Residents, and Settlement Progression

Build a dressing room and residents can decide to visit it on their own. Report the room to the quest giver and the campaign can build on that accomplishment. Remodel later and the live activity can disappear while residents keep their completed outfit changes and the quest remains complete. The release follows the separate records behind those outcomes. [Human room-capability case study](room-capabilities/README.md) · [Human campaign progression case study](settlement-progression/README.md)

## Recovered functionality

- **Facilities give residents opportunities.** An eligible room supplies an authored capability. Several room classes can provide the same opportunity. Residents choose a compatible provider, reach a usable fixture and check eligibility again at completion. A successful dressing action changes the resident's saved outfit state. [AI room-capability handoff](../../AI-Ready%20Technical%20Specifications/current-functionality/room-capabilities/README.md)
- **Discovery and presentation have separate lifetimes.** The room catalog keeps historical discovery. Item recipe knowledge uses a separate record, and the ordinary room title reads current rooms. Terra Incognita, the sandbox mode, suppresses that title and skips campaign score progression. The inspected room, capability and discovery paths can still run for eligible rooms. [Room classification](../../AI-Ready%20Technical%20Specifications/current-functionality/room-management/classification.md) · [Capability and mode boundaries](../../AI-Ready%20Technical%20Specifications/current-functionality/room-capabilities/README.md)
- **A live room can become a lasting campaign accomplishment.** A matching room supplies the live quest condition. The closing conversation records completion. Later objectives read completed prerequisites and town level. A successful defense can advance the separate flag level that the population manager uses when checking resident eligibility. Demolition can remove the activity and lower score while earned progression survives on the ordinary edit path. [AI settlement progression handoff](../../AI-Ready%20Technical%20Specifications/current-functionality/settlement-progression/README.md) · [Construction-aware quest predicates](../../AI-Ready%20Technical%20Specifications/current-functionality/construction-objectives/README.md)

**Inferred rationale.** A useful facility changes what residents can do without a staffing interface. A recorded quest outcome lets the player remodel after reaching an authored goal. Giving those outcomes separate lifetimes gives construction a role in both daily life and the campaign. [Illustrated research highlights](research-highlights.md)

## Independent design

The room design combines a settlement summary with local access, fixture and completion checks. The quest design keeps earned outcomes and roster entitlements durable while checking present facility use and spawn readiness separately. Both extend the existing handoffs and include acceptance cases for demolition and reload. [Human facility design](../potential-improvements/room-management/README.md) · [Human progression design](../potential-improvements/construction-objectives/README.md) · [AI capability design](../../AI-Ready%20Technical%20Specifications/potential-improvements/room-management/README.md) · [AI progression design](../../AI-Ready%20Technical%20Specifications/potential-improvements/construction-objectives/README.md)

## Evidence and scope

The reference findings come from static analysis of Dragon Quest Builders 1, Steam PC build 20265588. Exact edit timing near report-back, in-progress action restoration and interrupted flag-event recovery remain unresolved. Actor arrival still depends on authored eligibility and placement. The independent designs propose their own recovery contracts. [Research method](research-method.md)

Directed by **David Guffey, Technical Design Consultant**, with AI-assisted investigation, verification and drafting. [Handbook index](../../README.md) · [Attribution and CC BY 4.0](../../ATTRIBUTION.md) · [v0.5 release notes](construction-objectives-release.md)

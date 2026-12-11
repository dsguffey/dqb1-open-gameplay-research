# How an editable world keeps a settlement working

**Illustrated research highlights · Updated in v1.2**

A room can give a resident something to do. A blueprint can fulfill an authored requirement. Later, a broken wall can change a route and withdraw a room's function while earned quest progress persists. The handbook follows those decisions through an editable world and explains the state each system owns. [Room management](room-management/README.md) · [Residents](npc-lifecycle/README.md) · [Construction-aware quests](construction-objectives/README.md) · [Defense](settlement-defense/README.md)

An original headless workshop exercised the public v0.8 handbook through recognition, an interrupted route, production, a quest and reload. The case study records the executed checks, and the shared event trace connects the identities that pass between services. [Implementation case study](../../Supporting%20Resources/workshop-implementation.md) · [Shared event trace](../../Supporting%20Resources/integration-event-trace.md)

Use **Gameplay Design Insights** to understand what players experience and why the design decisions matter. Use **AI-Ready Technical Specifications** and the prompts to scope a service or review. The architecture map and glossary connect terms across systems, while the unresolved-question register identifies where a new implementation can make its own choices. [Gameplay Design Insights](../README.md) · [AI-Ready Technical Specifications](../../AI-Ready%20Technical%20Specifications/README.md) · [Architecture map](../../Supporting%20Resources/architecture.md) · [Glossary](../../Supporting%20Resources/glossary.md) · [Unresolved questions](../../Supporting%20Resources/unresolved-questions.md)

v1.1 adds **DQB2 — Gameplay Evolution**. Its two comparisons ask how a settlement can take on a blueprint as shared work and how water changes when a build extends across multiple elevations. The comparisons use public claim-level annotations. The original construction specification defines how to assign work, account for stock and respond to player edits. [Gameplay Evolution](../../DQB2%20Gameplay%20Evolution/README.md) · [DQB2 source notes](../../DQB2%20Gameplay%20Evolution/sources.md) · [Construction logistics design](../../AI-Ready%20Technical%20Specifications/potential-improvements/blueprint-logistics/README.md)

v1.2 follows three connected decisions. A player establishes a field that residents can work, supplies a place to turn suitable stock into goods, and chooses which residents live near the facilities they can use. A reported field-to-kitchen deposit illustrates a local handoff. Reported facility use at district borders clarifies why recognizing a room and granting access are separate questions. [Agriculture](../../DQB2%20Gameplay%20Evolution/agriculture.md) · [Production](../../DQB2%20Gameplay%20Evolution/autonomous-production.md) · [Settlement organization](../../DQB2%20Gameplay%20Evolution/settlement-organization.md) · [Delivery evidence](../../DQB2%20Gameplay%20Evolution/sources.md#p06) · [Register](../../DQB2%20Gameplay%20Evolution/sources.md#m01) · [Boundary observations](../../DQB2%20Gameplay%20Evolution/sources.md#m02) · [Release notes](autonomous-communities-release.md)

The room-recognition pilot pairs original pseudocode with versioned inputs and expected outputs. It labels static derivations and proposed behavior separately. The schema and fixture consistency checks ran on original synthetic data. [Pilot and corner illustrations](../../AI-Ready%20Technical%20Specifications/potential-improvements/room-management/pilot/README.md) · [Coding-agent prompts](../../AI-Ready%20Technical%20Specifications/prompt-examples.md)

A player moves a chair. The room may receive a different classification, an NPC may be on its way there, and the HUD may still show the previous result. Walk away from the workshop and the surrounding terrain can disappear from view while collision remains available. Reset the area and the terrain itself changes. Those three events ask different things of the settlement simulation. A finished blueprint adds another question. Which accomplishment should the game remember after the player takes the build apart?

**Statically verified · Dragon Quest Builders 1, Steam PC build 20265588.** The findings below describe inspected paths. The chapter illustrations use conceptual examples. [Research method](research-method.md)

```mermaid
flowchart TD
    A["Placed door and world edits"] --> B["Find or recheck the footprint"]
    B --> C["Review objects and classify the room"]
    C --> D["Commit a room record"]
    D --> E["NPC reads room and entrance"]
    D --> F["HUD samples the committed result"]
    E --> G["Qualifying activity may schedule output"]
    G --> H["Later clock update attempts delivery"]
    classDef decision fill:#173d52,stroke:#70b8d6,color:#ffffff
    classDef committed fill:#38522d,stroke:#a6c18d,color:#ffffff
    class B,C decision
    class D committed
```

*The diagram combines the inspected room-update path with one room-bonus production path. A door seeds the room search. Edits can request rechecks of existing rooms. The HUD and NPCs read committed rooms independently. An eligible NPC activity can schedule a later delivery to storage.*

## How a voxel game recognizes rooms

The inspected manager searches from the door at a fixed height, stores a compact footprint, and breaks room work into bounded phases. A furniture change can trigger both a geometry check and content review. A working room record can change while residents read the previously committed room. A separate HUD refresh can make the on-screen title lag the edit. [Room case study](room-management/README.md)

## When construction advances a quest

The early workshop plan checks sparse block and part requirements at a placed origin and orientation. Edits can mark it dirty for a fresh, fail-fast scan. A match gives the active quest a saved milestone. The first-room objective reads the current committed room registry and can regress when a qualifying room is lost. The report-back conversation closes the quest before its separate reward event. Room classification can also affect score and resident activity through its own rules. [Construction case study and recognition diagram](construction-objectives/README.md) · [Reference engineering handoff](../../AI-Ready%20Technical%20Specifications/current-functionality/construction-objectives/README.md)

**Unresolved.** Static evidence identifies the normal guard against repeated turn-ins. It does not establish what happens if a save is interrupted between quest closure and reward delivery. Blueprint recognition latency and exceptional missing-grid behavior also remain open.

## How settlement NPCs work in editable terrain

Residents choose activities with state and time guards. Their movement controllers can fall back from direct steering to incremental voxel search. A room can remain eligible while a changed fixture or route interrupts the current attempt. [Resident case study](npc-lifecycle/README.md) · [Navigation case study](navigation/README.md)

## How a room gives residents something to do

A committed, eligible dressing room supplies a live capability. Several room classes offer it, and the settlement keeps a summary of what is available. An eligible resident selects a room and usable fixture on their own, then rechecks the live condition before changing outfits. A completed change belongs to the resident record and can survive the removal of the room. [Illustrated dressing-room case study](room-capabilities/README.md) · [AI capability handoff](../../AI-Ready%20Technical%20Specifications/current-functionality/room-capabilities/README.md)

The room catalog records historical discovery. Item recipe knowledge and the live room title use different records and checks. An eligible room can keep providing an opportunity even when the title is hidden. [Classification and consumers](../../AI-Ready%20Technical%20Specifications/current-functionality/room-management/classification.md)

## How a room becomes a campaign milestone

The dressing-room request checks for a current matching room before report-back. The closing conversation records a completed quest that later objectives can use. In the inspected chain, the room quest joins other prerequisites for a town-level objective. Its completion can make a defense encounter available at the required level. A victory can advance the separate flag level used by the resident population checks. Ordinary demolition can withdraw room capability and score while completed quests and earned levels persist. [Illustrated progression case study](settlement-progression/README.md) · [AI progression handoff](../../AI-Ready%20Technical%20Specifications/current-functionality/settlement-progression/README.md)

**Inferred rationale.** The player can shape how the settlement works by building facilities, while residents choose when and how to use them. Recording the authored accomplishment lets the player remodel without repeating a completed objective.

**Unresolved.** Exact edit timing around report-back, restoration of unfinished resident actions and recovery if the flag event is interrupted.

## How an acquired item teaches a recipe

A first craft output and an ordinary first pickup can enter the same discovery path. An authored rule tests historical materials, including ones already used. Several recipes can qualify when one acquisition supplies the missing fact. Learning a recipe leaves the player's output inventory and crafted-recipe record separate. That lets exploration and workshop experiments reveal new possibilities through play. [Recipe discovery case study and diagram](recipe-discovery/README.md) · [AI discovery handoff](../../AI-Ready%20Technical%20Specifications/current-functionality/recipe-discovery/README.md)

The campaign collects up to ten candidates for a live inspiration event and has an eight-entry fallback list. A reload reconciles eligible knowledge from saved history. The sandbox uses separate live discovery and entitlement policies. **Unresolved.** Exact notification timing, interrupted craft bookkeeping and additional teaching routes. [Discovery and recovery lifecycle](../../AI-Ready%20Technical%20Specifications/current-functionality/recipe-discovery/README.md)

## How a sandbox settlement develops

Terra Incognita, the sandbox mode, preserves room classification and resident activities while suppressing ordinary room titles. An outdoor workstation can be usable for player crafting. The traced resident output requires an eligible functional room and a compatible fixture action. A room can remain classified outside town eligibility while losing that local opportunity. [Sandbox settlement case and recruitment diagram](sandbox-settlement/README.md) · [AI construction scenarios](../../AI-Ready%20Technical%20Specifications/current-functionality/sandbox-settlement/README.md)

The clock advances a saved recruitment counter. Returning to the monument or an eligible load can attempt an arrival. Campaign clears expand the roster limit and candidate pool, and favorites protect occupants from replacement. This population system has its own policy while the campaign score contribution and threshold path are disabled. A room inspector can expose an existing class, but a town-level meter needs an active advancement rule. **Unresolved.** Unusual arrival cases and the full range of independent outdoor fixture activities. [AI sandbox policy handoff](../../AI-Ready%20Technical%20Specifications/current-functionality/sandbox-settlement/README.md)

## Why a finished activity can pay out later

One qualifying furniture action can schedule a room reward for later delivery. Its pending output survives an in-memory backup and restoration, while the inspected disk room format omits it. The room consumes the pending mark when it attempts payout. The scan may fill more than one cabinet, and any undelivered remainder has no later retry on that path. [Production case study](autonomous-production/README.md)

## What eviction and replacement change

Ordinary camera-distance eviction releases render state. Mapped blocks, parts and collision remain available. An eligible block edit can update collision inline while mesh work and room reevaluation follow their own schedules. A genuinely unmapped position may return a clear-like collision result, yet still supply no support for an ordinary route or cabinet for a delivery. [World residency case study and schematics](world-residency/README.md)

The representative reset retires selected rooms, relocates eligible live actors, and clears and rebuilds mapped terrain and parts. Ordinary resident decisions and clock advancement pause, and town updates also wait for manager readiness. Some actor bookkeeping can still read the world. Render-grid updates can resume when the manager is ready, before the event releases its simulation pause. [Area replacement trace and readiness gates](../../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/area-replacement.md)

**Inferred rationale.** Keeping compact gameplay backing for a bounded stage makes offscreen queries simpler. A separate render budget keeps presentation work near the camera. In-place replacement reuses the backing and places more responsibility on scheduler order and reader behavior.

**Unresolved.** Exact player-visible latency, physical contacts during reconstruction, the fate of individual interrupted tasks, and the behavior of all distant or unavailable actors remain open.

## What fortifications can change during a wave

The traced campaign phase samples terrain around a battle center for individual enemies. The encounter system also supports indoor spawning, with its own clearance and room checks. After spawning, ordinary movement handles jumping and timed detours. An individual wave spawn can grant separate permission to damage terrain on contact. Collision and protection rules still decide whether the obstacle breaks. Floor traps use local contact and actor eligibility. A broken wall goes through normal world edits and room invalidation. [Defense case study](settlement-defense/README.md) · [Spawning, contact and recovery handoff](../../AI-Ready%20Technical%20Specifications/current-functionality/settlement-defense/README.md)

**Unresolved.** Static evidence establishes the permissions and callbacks. The precise live sequence of a breach, detour, trap and room change, and whether a resident resumes the exact interrupted task, remain open.

## How a shallow flood fits a simulation budget

An eligible edit can queue a flood across mapped grid seams. That work survives saves in pending order. The inland queue holds 511 requests and processes up to 16 starting requests per eligible update. Duplicate requests can use slots, and a full queue rejects new ones. A worker can still check the second height when the first destination fails. Crop growth and filtration read committed water through separate gameplay rules. [Inland flooding and corrected diagram](dynamic-environment/README.md)

Two packed inland planes use about 0.68 MiB across the 700-slot backing. A hypothetical 64-layer overlay of the same type would use 21.88 MiB. The fixed render scans and vertex format would also need attention. Those payload calculations leave actual performance and the developers’ original tradeoff unresolved. [Storage, persistence and rendering analysis](../../AI-Ready%20Technical%20Specifications/current-functionality/dynamic-environment/fluid-architecture.md)

## Independent design options

For a larger settlement or frequent furniture edits, compare a deduplicated work queue and separate geometry and contents invalidation. Fixture leases and generation checks let residents recover from a replaced object. A bounded reset can stage world and seam collision, cancel stale attempts and preserve paid-for output and receipts at a durable cutover. [Room design](../potential-improvements/room-management/README.md) · [Resident design](../potential-improvements/npc-lifecycle/README.md) · [Transition restoration contract](../../AI-Ready%20Technical%20Specifications/potential-improvements/world-residency/transition-restoration.md)

A construction-aware quest can declare whether it accepts a live room or a lasting demonstration. A revision-checked validation queue bounds work after edits. Durable reward entitlements and receipts let an original implementation safely retry delivery. These are independent design options. [Synthetic kiosk design](../potential-improvements/construction-objectives/README.md) · [Construction objective implementation handoff](../../AI-Ready%20Technical%20Specifications/potential-improvements/construction-objectives/README.md)

An original settlement can keep an earned resident outcome or service entitlement while checking current access when it is used. Let a pending resident wait for safe placement, and tie each later activity to a live facility. [Independent capability design](../../AI-Ready%20Technical%20Specifications/potential-improvements/room-management/README.md) · [Independent progression design](../../AI-Ready%20Technical%20Specifications/potential-improvements/construction-objectives/README.md)

**David Guffey, Technical Design Consultant**, directed the AI-assisted research and evaluated design alternatives. [Handbook index](../../README.md) · [License and attribution](../../ATTRIBUTION.md)

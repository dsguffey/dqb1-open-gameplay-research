# How the gameplay systems fit together

A player can add a workbench and close off a room in one build session. A resident may use it later, while a quest reads a committed room result and the interface decides what to show. The same world changes can serve several systems with different update schedules and state ownership. [Gameplay Design Insights](../Gameplay%20Design%20Insights/README.md) · [AI-Ready Technical Specifications](../AI-Ready%20Technical%20Specifications/README.md)

## Recovered relationships

**Statically verified for the inspected paths in Dragon Quest Builders 1, Steam PC build 20265588.** Arrows show selected inputs, reads or notifications. Dashed arrows show conditional relationships and separate save or display paths. The graph gives an overview of dependencies across events and ticks.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 16, "rankSpacing": 28, "padding": 8}}}%%
flowchart TD
    accTitle: Gameplay systems and their dependencies
    accDescr: Construction changes the logical world and collision. Room recognition and blueprint validation consume world data. Committed rooms feed capabilities, residents, production and progression. Item history feeds recipe discovery. Persistence and presentation have their own paths.
    edit["Construction edits"] --> world["World and collision"]
    world --> room["Room recognition and class"]
    world --> plan["Blueprint checks"]
    world --> route["Navigation and fixtures"]
    room --> caps["Room capabilities"]
    caps --> resident["Resident decisions"]
    resident --> route
    route -.-> output["Autonomous production"]
    plan -.-> quest["Quest progression"]
    room -.-> quest
    room -.-> town["Settlement progression"]
    town -.-> quest
    acquired["Item history"] --> recipes["Recipe discovery"]
    town -.-> recipes
    room -.-> presentation["Presentation"]
    recipes -.-> presentation
    quest -.-> save["Persistence"]
    recipes -.-> save
    world -.-> save
```

*The example crosses simulation, event and presentation boundaries. Eligibility and mode policy can gate each arrow. The save links point to selected owners of durable data. Pending room output and in-progress actions have their own restore behavior.*

### Dependency list

- **Construction and logical world.** A block or part edit updates world data, can update local collision, and schedules room or blueprint work. Grid mappings support navigation and placement queries. Rendering can evict a visual independently. Explicit area replacement has separate boundaries for readiness and simulation pause. [World lifecycle](../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/world-lifecycle.md) · [Area replacement](../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/area-replacement.md)
- **Room service.** Door search builds a footprint, furnishing review classifies it and committed records support capability, quest, score and presentation readers. A reader can observe the prior live record while a check is in progress. [Room lifecycle](../AI-Ready%20Technical%20Specifications/current-functionality/room-management/lifecycle.md) · [Classification](../AI-Ready%20Technical%20Specifications/current-functionality/room-management/classification.md)
- **Room capabilities and residents.** Eligible rooms supply opportunities. A resident uses world queries and navigation to reach an accessible provider and fixture. The resident owns its attempt, and the fixture, route or room can change before completion. [Capabilities](../AI-Ready%20Technical%20Specifications/current-functionality/room-capabilities/README.md) · [Resident lifecycle](../AI-Ready%20Technical%20Specifications/current-functionality/npc-lifecycle/README.md) · [Navigation](../AI-Ready%20Technical%20Specifications/current-functionality/navigation/README.md)
- **Activity and production.** A qualifying action can arm pending output. A later clock event can attempt delivery to current compatible storage. Activity completion, pending output and delivery are distinct. The inspected room bonus can lose an undelivered remainder. [Autonomous production](../AI-Ready%20Technical%20Specifications/current-functionality/autonomous-production/README.md)
- **Blueprints, quests and settlement state.** A blueprint match can record a milestone. Quests can use a current room or a historical accomplishment. Campaign room contributions can advance town level, and an authored encounter can advance flag level. Report-back and both level changes have their own lifecycles. Sandbox recruitment uses a separate policy. [Construction objectives](../AI-Ready%20Technical%20Specifications/current-functionality/construction-objectives/README.md) · [Settlement progression](../AI-Ready%20Technical%20Specifications/current-functionality/settlement-progression/README.md) · [Sandbox](../AI-Ready%20Technical%20Specifications/current-functionality/sandbox-settlement/README.md)
- **Item history and recipe knowledge.** First acquisition from a pickup or accepted craft output can invoke a campaign recipe scan. Separate level-up and mode-specific paths can also affect learning. Craft history, current station access and feedback have distinct owners. [Recipe discovery](../AI-Ready%20Technical%20Specifications/current-functionality/recipe-discovery/README.md)
- **Persistence and presentation.** The world, committed rooms, resident records, quests and knowledge histories have their own save and restore contracts. The HUD and menus read results and apply visibility rules. A hidden title can coexist with an actively classified room. [Save and simulation dependencies](../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/gameplay-integration.md) · [Sandbox presentation](../AI-Ready%20Technical%20Specifications/current-functionality/sandbox-settlement/README.md)

### Construction and environmental interactions

- Placement resolves orientation, occupied cells and support before writing the world. Collision, room recognition and blueprint checks consume their relevant changes. [Construction placement](../AI-Ready%20Technical%20Specifications/current-functionality/construction-placement/README.md)
- A defense can read room or terrain geometry during spawning and interrupt ordinary resident activity. Terrain or fixture damage enters the same room invalidation path as a building edit. [Settlement defense](../AI-Ready%20Technical%20Specifications/current-functionality/settlement-defense/README.md)
- A low terrain opening or source can enqueue inland fluid propagation. Crop growth reads committed fluid and its own growth records on the day update. The two services persist different kinds of pending work. [Inland fluid](../AI-Ready%20Technical%20Specifications/current-functionality/dynamic-environment/README.md) · [Crop growth](../AI-Ready%20Technical%20Specifications/current-functionality/agriculture/README.md)

## Recommended independent architecture

**Proposed improvement.** Start with a bounded logical world and a single authoritative simulation tick. Each service owns its working state and publishes explicit results. World edits invalidate dependent checks. Room recognition publishes a committed snapshot with identity and revision. Residents bind live attempts to provider and fixture identities and recheck them before completion. Quest and production services own durable outcomes and retry policy. Presentation subscribes to published state and can remain optional.

If your game streams or replaces areas, add explicit readiness barriers where queries or activity can otherwise read partial world state. Use one integrated acceptance scenario to exercise construction, an interrupted task and reload. [Independent integration and walkthrough](../AI-Ready%20Technical%20Specifications/potential-improvements/integration.md) · [Simulation contracts](../AI-Ready%20Technical%20Specifications/potential-improvements/world-residency/simulation-contracts.md) · [Transition restoration](../AI-Ready%20Technical%20Specifications/potential-improvements/world-residency/transition-restoration.md)

The workshop trace carries a room revision and stable service identities through those transitions. It records the executed single-process scenario and shows where separate delivery receipts would fit. [Workshop event trace](integration-event-trace.md)

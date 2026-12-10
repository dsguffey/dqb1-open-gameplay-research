# How crafting teaches the next recipe

A player smelts their first copper ingots and learns how to make a dressing table. The two actions look unrelated at the furnace. The connection is in what the campaign remembers. If the player has already acquired wood and glass, obtaining copper completes a set of discoveries the dressing-table recipe was authored to recognize. The wood and glass can have been spent days earlier. Making the furniture still requires the full ingredients and a suitable workstation.

**Evidence.** This case study follows the authored data and static execution paths in Dragon Quest Builders 1, Steam PC build 20265588. The owner observed that crafting can teach new recipes. The specific copper-to-furniture sequence is a static reconstruction. [Research method](../research-method.md)

## Let the ingredients introduce the idea

An explicit quest can direct the player to build a particular object. That gives designers a reliable teaching moment. It also places that moment on the quest's schedule. A builder who explores early or tries an unfamiliar workstation needs a way for those discoveries to matter on their own.

DQB1 authors both a full material list and a count of the leading materials that teach the recipe. For the dressing table, the three materials also happen to be its three discovery keys. It takes one historical acquisition of each to learn the recipe, even when crafting calls for several units of the same material. The furnace example uses the same distinction in the other direction. The chapter's copper ingot recipe uses two kinds of input, and only the first is a discovery key.

The craft event delivers the ingots and records the first acquisition of the output item. The same recipe search can follow an ordinary first pickup. The search asks whether all key materials in a recipe have been acquired at some point, whether the recipe is available in the current chapter's discovery pass and whether it has already been learned. A separate record of which recipe the player made serves other consumers, including crafting objectives. The ingredient matcher reads acquisition history.

```mermaid
flowchart TD
    craft["First craft output"]
    pickup["First pickup"]
    history["Record item acquisition"]
    match["Check earlier acquisitions and recipe rules"]
    grant["Inspiration teaches the recipe"]
    use["The station checks materials to craft"]
    craft --> history
    pickup --> history
    history --> match --> grant --> use
```

Making copper can teach several recipes whose keys are already satisfied. Learning a recipe produces no item and therefore contributes no item acquisition to the next recipe in the chain. Using a newly learned recipe can create a later discovery. This is how a sequence of small experiments can behave like a technology tree without asking the player to maintain one.

**Inferred rationale.** Historical keys let the player learn in either order. Someone who picked up glass and then starts smelting can arrive at the same idea as someone who makes glass later. The authored prefix keeps the choice of when to introduce an idea in the designer's hands. A routine ingredient can contribute to the cost without holding up discovery.

## The announcement and the workshop have different jobs

The game stages the grant in an inspiration event. The item search can collect up to ten recipes and hand them to that event. If the event cannot start, it tries a smaller pending list, which event processing can pick up after another event ends. The inspiration event sets learned flags and then presents the recipes. A separate load-time pass can reconstruct eligible learned flags from saved item history. The inspected code establishes these steps, but the visible delay and the notification after load were not measured.

The station then has its own decisions. The first chapter's authored data routes copper smelting to a furnace and the dressing table to a masonry workstation. An inspected station interaction can open crafting from the placed station itself. Room classification is a separate service. Losing the station can close the local opportunity to build the furniture. The learned flag belongs to the save, so placing a suitable station again can restore access without making the player rediscover the ingredients.

Construction can still influence which ideas are taught. Room-driven settlement score can take a town to a new level, and a separate inspiration rule teaches recipes at authored level thresholds. Crafting objectives can consult recorded recipe completions. The room catalog uses its own discovery history, and a special-item event can teach a specified recipe directly. These routes give designers different ways to introduce an idea while keeping knowledge, objectives and world state independently useful. [Room capabilities](../room-capabilities/README.md) · [Settlement progression](../settlement-progression/README.md) · [Construction-aware quests](../construction-objectives/README.md)

## Keep what the player has learned

The campaign and sandbox mode apply different policies. The campaign's first-item inspiration scan exits for the sandbox context. Sandbox can bring system-saved campaign completion unlocks into its local learned set, and its stations can use different definitions for the same output. The load-time history pass still has a shared section. The complete set of sandbox teaching events and their presentation remains unresolved.

The transferable design choice is to let exploration and production build a durable record of what the player has encountered. Let that record teach patterns. Keep the current workshop and ingredient checks close to the act of crafting. The player can rebuild the town without having to learn the same craft a second time.

[AI engineering handoff](../../../AI-Ready%20Technical%20Specifications/current-functionality/recipe-discovery/README.md) · [Independent recipe discovery and recovery options](../../potential-improvements/autonomous-production/README.md)

**David Guffey · Technical Design Consultant.** David set the research direction and evidence requirements and evaluated design alternatives. AI-assisted work covered static investigation, verification, interpretation and drafting. [Attribution](../../../ATTRIBUTION.md)

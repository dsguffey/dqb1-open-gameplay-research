# When residents build the plan

Think of a station roof you want big enough to spot from across the valley. Drawing its shape is a creative decision. Placing the same beam a hundred times is a different kind of work. Delegating that second job can make the settlement feel like it belongs to the people who live in it, while leaving the player in charge of what gets built.

## DQB1 foundation and DQB2 gameplay evolution

### The blueprint gives the settlement a concrete job

In DQB1, a blueprint records spatial requirements and can recognize whether the world satisfies them. A separate quest can use that result to advance the story. That division is important when the world stays editable. Recognition can respond to remodeling while an earned milestone remains committed. [DQB1 static construction-objective findings](../AI-Ready%20Technical%20Specifications/current-functionality/construction-objectives/README.md)

Nintendo describes placing a blueprint and having DQB2 villagers construct it if supplied with adequate materials. The PlayStation Blog illustrates the PS4 workflow with a placed plan, a stocked chest and residents taking materials and putting them in the required places. The workbench also indicates which items the plan calls for. The player can express the desired outcome and prepare the materials without assigning individual placements. [Nintendo UK · C01](sources.md#c01) · [PlayStation Blog staff · C02](sources.md#c02)

### A chest makes supply part of building

Game8’s reusable-blueprint procedure joins three things the player can see and change. Retrieve a blueprint as an item, lay it down in an inhabited base and stock a chest there. Some plans cannot be retrieved as items for this process. The guide also describes removing an incorrectly positioned plan before trying again. Yvonne van Geloven and ChamZen describe this kind of copied build on the home island and an early story construction with a supplied material chest. The distinction matters to designers because the same player-facing delegation can serve a campaign scene with prepared resources or a free build where sourcing the resources is the player’s responsibility. [Game8 · C03](sources.md#c03) · [LadiesGamers · C04](sources.md#c04)

The chest withdrawal documented by PlayStation establishes a visible supply-to-build relationship. It does not tell us when a unit leaves storage, whether a worker can carry several placements’ worth, or how the game chooses among candidate chests. LadiesGamers separately describes farming and kitchen work with stocked ingredients. That evidence does not establish a general chain that crafts missing furniture for any construction project or a shared stock policy between occupations. [PlayStation Blog staff · C02](sources.md#c02) · [LadiesGamers · C08](sources.md#c08)

### The plan is shared with the player

In one Steam discussion, lilisaur reports that the displayed blueprint totals reflect matching player placements and that a cooperating resident may clear a conflicting placement and return recovered material to a nearby chest. This is reported behavior. It cannot settle what happens if two workers or a worker and the player reach for the same cell in the same update. In design terms, the tension is real even without that answer. The more permission residents have to make a plan fit, the more a player needs a clear way to protect intentional edits. [lilisaur, Steam Community · C05](sources.md#c05)

In a Switch Q&A, lilisaur reports that adding available residents can help and that their everyday activities reduce their time on the build. The same answer reports work pausing when leaving, with a specific story stage that can complete on return. Treat this as a report about those play situations. It leaves open whether ordinary work resumes from a serialized task, from the placements already made, or by a different mechanism. [lilisaur, GameFAQs · C06](sources.md#c06) · [Travel report · C07](sources.md#c07)

### Open implementation questions

- Which work roles, zones, schedules, or story overrides are checked at a job offer or at placement time?
- How are candidate chests discovered and ranked? Does an unreachable chest count toward the apparent supply? Are working materials reserved or carried across interruptions?
- How are placements ordered, work divided, and multiple active sites arbitrated? Does an obstructed task stall a site or only that task?
- What counts as complete alongside a player edit? Does completion latch, can it reopen, and when does the quest consume it?
- Which reusable plans remain mounted across travel or reload? What happens to materials in transit? Do policies differ across release builds or between campaign and free build?

A limited demonstration or a same-build recording that steps through one failed placement, two competing sites and one save/reload would substantially narrow these uncertainties. No cross-platform rule follows from the sources used here.

## Engineering lesson

Recognizing a plan creates a useful objective. Delegating a plan adds coordination between spatial matching, a resident’s time, and stock the settlement can actually reach. Those responsibilities come together at one placement, and the player needs to see which one is holding it up. [AI-Ready Technical Specifications](blueprint-evidence.md) · [Potential Improvements](../Gameplay%20Design%20Insights/potential-improvements/construction-objectives/README.md#let-residents-build-the-plan)

For the difference between supplying a blueprint and asking a workshop to manufacture its missing items, see [Autonomous production and resource logistics](autonomous-production.md#the-chest-is-where-the-jobs-meet).

[How one island becomes several settlements](settlement-organization.md)

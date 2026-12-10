# What the game keeps when a voxel landscape leaves the screen

Imagine walking away from a workshop you just built. Its walls disappear from view. A resident may still have work there, and a cabinet can still be waiting for the next delivery. The engineering question is whether those events depend on the same system that draws the landscape.

**Statically verified · Dragon Quest Builders 1 on Steam PC, build 20265588.** [AI engineering handoff](../../../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/README.md) · [Independent design choices](../../potential-improvements/world-residency/README.md)

## Three positions can look alike from the camera

The inspected world keeps stage-backed grid data and gives nearby grids separate render handles. The stage map answers whether a grid exists. The renderer decides whether to maintain a representation for it. The collision data belongs to the logical grid. A resident controller and a pending delivery each have their own lifetimes.

![Three schematic grids compare a mapped position with a render handle, a mapped position without one, and an unmapped position. Only the third lacks logical terrain and collision data.](figures/world-grid-layers.png)

*The drawing compares three possible states at one point in time. A render handle is a resource for presentation. A mapped grid also holds the blocks and parts that gameplay reads, even if the camera is elsewhere.*

The world divides its horizontal map into 32-by-32 grids, each 64 cells tall. A map entry points to a terrain record or marks a hole. To prepare a stage, the game binds its backed records and builds collision from blocks and eligible parts. Later, while the player moves, the ordinary proximity pass allocates or frees **render handles**. It can process visual updates over several calls. The stage map and terrain buffers retain their separate lifetimes. The tracked renderer uses a release margin so a small movement across the allocation boundary does not immediately discard the handle. [Coordinate, initialization and update details](../../../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/world-lifecycle.md)

**Inferred rationale.** For a finite stage, retaining compact gameplay data keeps the questions that rooms and actors ask simple. Rendering can spend its bandwidth near the view. The cost is a cap on the stage's backed data. A world that routinely exceeds that cap needs explicit rules for what happens to gameplay when data is absent.

## Remove a block and watch three clocks

A voxel write can change the coarse collision bit inline. The render grid may still have a dirty mesh to update. A room can also have a recheck pending because its classifier runs in phases. The next collision probe, the next room result and the next visible surface can therefore see the edit at different points.

![Before-and-after voxel cross-sections show a removed wall cell at a mapped grid boundary. The logical block and collision update inline, while room and render processing can catch up later.](figures/wall-edit-residency.png)

The diagram shows the ordinary eligible edit path. Placed parts can span a grid boundary and stamp collision in adjacent mapped records. A stage load clears its used collision records before repopulating them. That ordering matters when one grid owns a fixture whose occupied cells extend into another grid. [Collision representation and seam checks](../../../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/collision-queries.md)

## Missing ground and missing storage are different failures

The simplest collision query returns a Boolean. An unmapped position can look like a clear bit. The ordinary NPC ground search still needs supporting collision below the next step. A completely unmapped candidate column supplies none, so that branch adds no neighbor. The same condition has a different consequence for a room search. An unavailable block can read as a non-wall, and an unavailable door can send a selected recheck down the ordinary failure path.

![Two side views show movement toward a mapped target with a supporting floor and an unmapped target where a clear-like result has no supporting ground.](figures/navigation-seam.png)

A pending room reward can still reach its clock trigger when the resident or render handle is absent. Storage success depends on the logical data at delivery. The inspected bonus consumes its pending record before scanning cabinets. An unmapped cell supplies no cabinet, and an undelivered remainder has no later retry on that path. This is the distinction I would take into a design review. First establish whether work was attempted, then account for the resources it actually delivered. [Room, NPC, routing and production details](../../../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/gameplay-integration.md)

## What has to stop when the player replaces an area?

Imagine confirming an area reset at the settlement monument. A resident may be on the way to a bench, a room may have a bonus pending and the next clock event may be close. The reset has to settle those dependencies before the normal routines run against changed terrain.

The event first sets a simulation pause and waits for the screen to fade. It retires rooms using their saved entrances and can move live residents to the settlement flag before terrain changes. Retiring a room discards its pending bonus. The generator then clears selected mapped cells and rebuilds terrain, parts and collision in ordered passes. The world remains backed through the operation.

```mermaid
flowchart TD
    A["Accept the reset and pause simulation"] --> B["Fade out and show progress"]
    B --> C["Retire affected rooms and relocate eligible residents"]
    C --> D["Clear selected cells and run generation jobs"]
    D --> E["Game manager returns to ready"]
    E --> F["Render grid updates can resume"]
    E --> G["Fade in and wait for the completion message"]
    G --> H["Release the event pause"]
    H --> I["Clock, ordinary room checks and resident decisions resume"]
```

*Conceptual ordering from static evidence. Render work and event completion branch from manager-ready. The arrows give ordering and no measured durations.*

The fade covers terrain work. The update loop controls which systems can act. Ordinary resident decisions and the clock receive zero simulation time. The town update also waits for manager-ready. Actor bookkeeping can still read blocks and parts, and the outer frame still dispatches physics separately. Moving a resident updates its position without clearing every old route or activity. The usual guards have to deal with those references once thinking resumes.

**Inferred rationale.** Reusing mapped world records and targeted cleanup limits the scope of the replacement. The cost is reasoning about each reader independently while the data changes. An original game can instead stage the replacement and publish it together with ready collision and cleared task dependencies. **Unresolved.** Static evidence leaves the exact in-play state of individual physical contacts and interrupted tasks open. [Complete AI transition trace](../../../AI-Ready%20Technical%20Specifications/current-functionality/world-residency/area-replacement.md) · [Independent transition design](../../potential-improvements/world-residency/README.md)

[Research method and evidence labels](../research-method.md) · [Attribution](../../../ATTRIBUTION.md)

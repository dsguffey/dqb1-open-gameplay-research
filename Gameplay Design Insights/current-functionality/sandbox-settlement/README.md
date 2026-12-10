# How a sandbox settlement grows without a town level

Return to the monument after several days of building and a new resident may appear. Put a workbench and the right furnishings into a qualifying room and a resident can eventually leave supplies in storage. The ordinary room title and town-level meter stay hidden. These outcomes come from different parts of the settlement simulation, each with its own rules for the sandbox.

**Evidence.** This case study follows the installed Steam PC build of Dragon Quest Builders 1, build 20265588. The owner observed residents appearing over time. The recruitment and workshop sequences below are reconstructed from static paths and authored data. [Research method](../research-method.md)

## Time makes room for a recruitment attempt

The sandbox keeps a saved counter of elapsed game days since the last successful recruitment. After the first resident, it requires three day transitions before it can add or replace another. The passage of a day increments the counter. The population check runs on a return to the monument or during an eligible load. A builder who spends several days in one place can therefore be ready for recruitment before the game attempts it.

Campaign history changes the sandbox's possibilities. Every distinct cleared chapter adds three places to a one-resident baseline, within a fixed thirteen-slot roster. Chapter clears also make different authored resident templates eligible. Human templates are unique across the current roster. Multiple residents can share a monster template under the diversity rules. The game chooses a candidate and an available resident identity, resolves the flag and local terrain, and creates the actor. The welcome sequence is a separate phase after creation.

At the roster cap, the game can rotate out a resident who has no favorite designation. If every occupied place is protected, it leaves the roster alone. The monument's resident register already reads that saved roster and supports marking favorites. Elapsed time, campaign progress, resident identity and the ability to spawn all have different jobs. The traced sandbox route reads no bed count, completed room, settlement score or town level.

```mermaid
flowchart TD
    days["Game days advance the saved counter"]
    trigger["Monument return or eligible load"]
    permit["Check time, campaign clears and roster"]
    choose["Select a resident and resolve the spawn"]
    arrive["Create actor and begin welcome"]
    days --> permit
    trigger --> permit
    permit --> choose --> arrive
```

**Inferred rationale.** Occasional arrivals make the home area feel as though it develops while the player explores. The return event gives the game a predictable place to introduce someone. The favorite setting lets the player keep residents they care about while leaving some room for variety.

## Give the room and the workbench different jobs

An outdoor workstation can serve the player's crafting interaction. Enclosing it can yield a generic room once the shared door, wall, size and furnishing checks pass. A recognized generic room still lacks the selected workshop's production rule. A classified workshop inside the settlement can supply that rule, and a resident must still find a matching action at the fixture and reach it. The traced room definition and workstation have an authored output entry for the sandbox itself.

The resident completes a furnishing action, which can roll an output into one pending slot belonging to the room. The clock or day transition attempts delivery to suitable storage in the footprint. There are separate opportunities to fail before a resident acts, during the attempt, and during delivery. This room reward has no ingredient debit. The player's active craft command uses its own ingredient and recipe checks. [How room output is scheduled and delivered](../autonomous-production/README.md) · [How players learn recipes](../recipe-discovery/README.md)

Other resident behaviors use different inputs. The dressing opportunity checks both the room capability and a compatible furniture action. Completing it can change the resident's stored outfit. Ordinary wandering can choose a destination from position, town membership and terrain without searching for a recognized room or a workstation. Together these paths let a new resident move around a settlement before the player builds facilities for specialized activities. [Room-gated dressing](../room-capabilities/README.md) · [Resident decisions](../npc-lifecycle/README.md)

## Decide where town work applies

The sandbox uses an initialized town and a map of area labels to determine membership. It samples two padded corners of a room footprint. A room can be recognized and classified while failing that membership test, in which case it cannot supply the traced town activities. The flag helps anchor resident arrivals. Moving it does not redefine the map labels used for room eligibility.

After a wall comes down the last committed result may remain readable until the scheduler processes the edit. Once the room retires, it stops providing the opportunity. Two qualifying facilities remain two independent work locations. Losing one leaves the other available if its access, route and local requirements still hold. [Room update and retirement](../room-management/README.md)

## Show the state that has meaning

The missing camp meter and room title have separate presentation gates. The score behavior is also different. Individual rooms still compute scores during review. The sandbox skips ordinary room contributions to settlement score and has no next-level threshold in the campaign table. Showing the camp meter would expose fields without reconnecting a functioning level system.

There are other details the interface could present directly. The live room registry knows a room's classification and eligibility. The resident register already provides identities and favorites. The clock and roster make a recruitment-readiness estimate possible, though an estimate needs to account for the next eligible event, candidate availability and space for a replacement. A useful readout would distinguish those facts from a promise that someone will arrive.

[AI handoff and construction scenario matrix](../../../AI-Ready%20Technical%20Specifications/current-functionality/sandbox-settlement/README.md) · [Independent room and settlement design choices](../../potential-improvements/room-management/README.md)

**David Guffey · Technical Design Consultant.** David set the research direction and evidence requirements and evaluated design alternatives. AI-assisted work covered static investigation, verification, interpretation and drafting. [Attribution](../../../ATTRIBUTION.md)

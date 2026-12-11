# From a watered plot to a working farm

Imagine returning from an expedition with seeds you had to search for. You can plant them by hand in a sheltered corner. Or you can lay out a field, give the settlement a place to collect water, and leave the work in the hands of the people who live there. The design challenge is to let the player make those meaningful choices while residents handle the repeated trips through the field.

## What DQB1 already accomplished

In the inspected DQB1 campaign path, an eligible placed plant joins a saved growth list and advances on eligible day changes. Soil and local water conditions matter because the plant queries committed world state. The simulator can mature or replace a part even when nobody is looking at it. The inspected route does not establish farming jobs for planting or harvesting. This architecture already makes terrain and cultivation decisions consequential. [DQB1 crop-growth case study](../Gameplay%20Design%20Insights/current-functionality/agriculture/README.md) · [DQB1 growth and settlement eligibility](../AI-Ready%20Technical%20Specifications/current-functionality/agriculture/README.md)

## What DQB2 lets the player delegate

The PS4 preview shows a scarecrow on healthy soil directing tilling, with the player planting and residents watering. The campaign guide distinguishes the worm helper reclaiming barren ground from farmers tilling suitable soil in the base. That division lets the player establish farmland and gives different residents visibly different responsibilities. Nintendo describes villagers tending and harvesting while the player is away adventuring, without specifying whether the player left the island. [PlayStation and Nintendo · A01](sources.md#a01) · [cour89.com and 攻略大百科 · A02](sources.md#a02)

Early Furrowfield quests give the player starter seeds and send them to find seeds for another crop. The guides describe resident sowing becoming available with local progression. To delegate that step, choose the crop at the scarecrow and supply its seeds in a nearby chest. The player still decides what will grow and must prepare a suitable plot. A suitable chest full of the wrong seed can explain an idle planting job. [Seed acquisition, crop choice and sowing · A03](sources.md#a03)

A water source can support resident watering. The farming guide also describes rain watering exposed plots and an adjacent channel keeping individual plots wet. Some crops instead require submerged beds or support stakes. Once the conditions are in place, plants take time to grow. Moving the water or changing the crop can affect the work residents need to perform and the conditions the plant experiences. [Water and field preparation · A04](sources.md#a04) · [Growth and fertilizer · A05](sources.md#a05)

## From harvest to dinner

The guides connect delegated harvesting with the first crop-diversity objective. Prenoca identifies it as growing five distinct crops to maturity on the Isle of Awakening. Residents then harvest mature crops and put the output in storage. The guide’s cabbage example preserves the planted seed so it can produce again. The hammer can instead extract the seed. That distinction gives a resident a way to produce food repeatedly and gives the player a deliberate way to move or replace a crop. [Harvest unlock and deliveries · A06](sources.md#a06) · [Harvest and regrowth · A07](sources.md#a07)

攻略大百科 describes recruited Killing Machine family residents taking on farm work and applying some operations over a 3 × 3 area. Its worked example reports one seed serving multiple plots and notes a version-sensitive case involving plant stakes. Specializing the worker can therefore change the visible scale of a job and its input cost in the reported case. The published example leaves the limits and patch scope open. [Specialized resident example · A08](sources.md#a08)

The kitchen has its own inputs. The Furrowfield guide describes residents cooking meals the player has previously made when the room’s chest contains suitable ingredients. GameFAQs contributors report that placing a kitchen chest near fields can put harvested produce where cooks can use it, and that interrupted carriers may use another chest. Both operations need to succeed for a field to feed a kitchen. A full harvest chest elsewhere can leave the kitchen waiting on ingredients even when the settlement has plenty of food. [Kitchen supply · A09](sources.md#a09) · [Reported delivery behavior · A10](sources.md#a10)

## Engineering lesson

Crop simulation, residents choosing jobs, and food flowing through storage are separate concerns. The player’s structure and resource decisions give the systems something to agree on. A planted plot owns its growing state. A resident needs authority and access to do work there. A kitchen needs actual ingredients. Clear boundaries let the player diagnose a stalled farm by looking at the plot, the worker, and the stock, while avoiding constant work assignments.

The public evidence leaves field reach, eligibility across modes and builds, stock reservation, hauling priorities, interrupted delivery, off-island activity and save behavior open. It describes player-visible features with enough detail to compare designs, while leaving the internal algorithms unresolved. [AI-Ready Technical Specifications](agriculture-evidence.md) · [Potential Improvements](../AI-Ready%20Technical%20Specifications/potential-improvements/agriculture/README.md#extend-growth-into-working-farms)

For cooking, dining, and the cases where field deliveries can stock a kitchen, see [When residents turn supplies into meals and goods](autonomous-production.md).

[How one island becomes several settlements](settlement-organization.md)

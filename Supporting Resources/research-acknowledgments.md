# Research acknowledgments

The DQB1 handbook explains findings from a build-specific static investigation. The following projects enabled that investigation or provided historical context. Technical chapters identify the sources of outside findings where they use them. [Research method and evidence labels](../Gameplay%20Design%20Insights/current-functionality/research-method.md)

## Research tools

- **Perfare** developed **Il2CppDumper**, which supplied metadata, native registrations and layout leads for the initial DQB1 index. [Il2CppDumper](https://github.com/Perfare/Il2CppDumper)
- **Sam Byass (SamboyCoding)** and the **Cpp2IL** contributors supplied an independent route from IL2CPP metadata to instruction-level evidence. [Cpp2IL](https://github.com/SamboyCoding/Cpp2IL)
- The **Ghidra** team at the **National Security Agency** and its contributors supplied the framework used to inspect control flow and cross-references. [Ghidra](https://github.com/NationalSecurityAgency/ghidra)
- The **ICSharpCode ILSpy** contributors supplied the managed assembly inspection used to identify generated placeholders during the feasibility assessment. [ILSpy](https://github.com/icsharpcode/ILSpy)
- **Rudolf Kolbe (K0lb3)** and the **UnityPy** contributors supplied the library used to read shipped configuration and cross-check authored settings against behavior. [UnityPy](https://github.com/K0lb3/UnityPy)

These credits describe contributions to the research method. The handbook's build-specific architecture interpretations and original independent designs are the project's work.

## Documentary sources

- **PlayStation Japan’s editorial team** recorded **Yuji Horii and Noriyoshi Fujimoto’s** discussion of the original game and its release platforms. [Original developer interview](https://blog.ja.playstation.com/2015/09/19/20150919_tgs2015_dqh/)
- **Sal Romano** reported in **Gematsu** on a **Famitsu** developer interview about requests for higher water and the sequel’s hardware goals. The fluid chapter cites this as context for the design tradeoffs. [Gematsu report · F03](../DQB2%20Gameplay%20Evolution/sources.md#f03) · [Fluid architecture](../AI-Ready%20Technical%20Specifications/current-functionality/dynamic-environment/fluid-architecture.md)

## DQB2 gameplay and public save-format research

- **Nintendo UK** and the **PlayStation Blog staff** document delegated construction and the supply process. **Game8’s DQB2 guide team**, **Yvonne van Geloven and ChamZen** and **lilisaur** describe reusable plans, story supply and reported resident behavior in specific contexts. [Nintendo · C01](../DQB2%20Gameplay%20Evolution/sources.md#c01) · [PlayStation Blog · C02](../DQB2%20Gameplay%20Evolution/sources.md#c02) · [Game8 · C03](../DQB2%20Gameplay%20Evolution/sources.md#c03) · [LadiesGamers · C04](../DQB2%20Gameplay%20Evolution/sources.md#c04) · [lilisaur · C05](../DQB2%20Gameplay%20Evolution/sources.md#c05) · [lilisaur · C06](../DQB2%20Gameplay%20Evolution/sources.md#c06)
- **目白黒** at **GAME Watch** reported the waterfall demonstration. **電撃PS編集部** described its movement affordance. **Sal Romano** reported on **Weekly Famitsu**’s developer interview about higher building and water. [GAME Watch · F01](../DQB2%20Gameplay%20Evolution/sources.md#f01) · [PlayStation Blog · F02](../DQB2%20Gameplay%20Evolution/sources.md#f02) · [Gematsu · F03](../DQB2%20Gameplay%20Evolution/sources.md#f03)
- **Ryan Kramer (default-kramer)** and the **Hermit’s Heresy** contributors documented how full saved terrain chunks are encoded. **turtle-insect (亀虫)** supplied corresponding public stage-editor work. **Sapphire645 (MiyT645)** contributed directory and tile-format research through **DQB2ChunkEditorPlus**, building on **Mugafo**’s **DQB2ChunkEditor**. Hermit’s Heresy credits turtle-insect, Aura and Sapphire645 in its own acknowledgments. [Saved structure · F04](../DQB2%20Gameplay%20Evolution/sources.md#f04) · [Tile sources · F05](../DQB2%20Gameplay%20Evolution/sources.md#f05) · [Original Hermit’s Heresy acknowledgments](https://docs.racket-lang.org/hermits-heresy/index.html) · [Mugafo’s DQB2ChunkEditor](https://github.com/Mugafo/DQB2ChunkEditor)

## DQB2 agriculture

- **PlayStation Blog staff** and **Nintendo UK** document how the player shares field preparation and crop work with residents. **攻略大百科** describes the Furrowfield progression and an example of specialized monster labor. [Field work · A01](../DQB2%20Gameplay%20Evolution/sources.md#a01) · [Seeds and planting · A03](../DQB2%20Gameplay%20Evolution/sources.md#a03) · [Specialized labor · A08](../DQB2%20Gameplay%20Evolution/sources.md#a08)
- **cour89.com’s DQB2 guide** explains planting conditions, irrigation, retained seeds and furnished kitchen production. **プレノカ (Prenoca)** cross-checks the harvest objective. **EricDent1** and **lilisaur** describe reported field-to-storage outcomes in a GameFAQs discussion. [Water · A04](../DQB2%20Gameplay%20Evolution/sources.md#a04) · [Harvest progression · A06](../DQB2%20Gameplay%20Evolution/sources.md#a06) · [Regrowth · A07](../DQB2%20Gameplay%20Evolution/sources.md#a07) · [Kitchen work · A09](../DQB2%20Gameplay%20Evolution/sources.md#a09) · [Delivery reports · A10](../DQB2%20Gameplay%20Evolution/sources.md#a10)

## DQB2 autonomous production

- **cour89.com’s DQB2 guide** tracks ingredient-backed kitchens, workshop labor, furnace assistance, alternative room output, equipment distribution and merchant stock. **Yvonne van Geloven and ChamZen** and **GameWith’s Builders 2 guide team** describe supplied cooking. The **dqdic3rd contributors** report an ingot-to-sword example. [Cooking](../DQB2%20Gameplay%20Evolution/sources.md#p01) · [Workshop work](../DQB2%20Gameplay%20Evolution/sources.md#p02) · [Timed assistance](../DQB2%20Gameplay%20Evolution/sources.md#p03) · [Trade](../DQB2%20Gameplay%20Evolution/sources.md#p07)
- **Johnny Hurricane** describes player work and hand-ins in Khrumbul-Dun. **dmetzcher** and **SapherionGillis** report different farm-storage outcomes in their settlements. **プレノカ (Prenoca)** synthesizes kitchen shortage diagnostics. [Campaign work](../DQB2%20Gameplay%20Evolution/sources.md#p09) · [Delivery observations](../DQB2%20Gameplay%20Evolution/sources.md#p06) · [Shortage diagnosis](../DQB2%20Gameplay%20Evolution/sources.md#p10)

## DQB2 settlement organization

- **Dragon Quest Wiki contributors**, **cour89.com’s DQB2 guide** and **GameWith’s Builders 2 guide team** document the Register and settlement scope. **ゲームの玉子様** and **Paula Moore** provide the district and island capacity accounts. **Square Enix Support Center** dates those updates and describes saved Buildertopia slots. [Register](../DQB2%20Gameplay%20Evolution/sources.md#m01) · [Capacity](../DQB2%20Gameplay%20Evolution/sources.md#m04) · [Buildertopia](../DQB2%20Gameplay%20Evolution/sources.md#m05)
- **lilisaur** describes room recognition and facility access at borders. **Lakhesis** and **lilisaur** report home-area behavior and escorted exceptions. **EconomyProcedure9** and **Aura** describe activity or collection at specific travel scopes. [Border observations](../DQB2%20Gameplay%20Evolution/sources.md#m02) · [Movement](../DQB2%20Gameplay%20Evolution/sources.md#m03) · [Travel](../DQB2%20Gameplay%20Evolution/sources.md#m09)
- **Game8’s DQB2 guide team** and **cour89.com’s DQB2 guide** record the Scarlet Sands assignment, island population objectives, the placed Bell and supplied construction in Moonbrooke. **Square Enix Support Center** documents resident deposits. [Gratitude](../DQB2%20Gameplay%20Evolution/sources.md#m06) · [Objectives](../DQB2%20Gameplay%20Evolution/sources.md#m07) · [Supply and deposits](../DQB2%20Gameplay%20Evolution/sources.md#m08)

These contributors supplied the observations, guides and official documentation for the v1.2 comparisons. Their specific findings and limits are recorded in the source notes. [Autonomous Communities release notes](../Gameplay%20Design%20Insights/current-functionality/autonomous-communities-release.md) · [Source notes](../DQB2%20Gameplay%20Evolution/sources.md)

## Reuse

CC BY 4.0 applies to original material within this project's rights. Third-party tools, datasets, code, reporting, and game materials retain their own rights and licenses. Attribution and links do not extend this project's license to those materials. [Full license and attribution policy](../ATTRIBUTION.md)

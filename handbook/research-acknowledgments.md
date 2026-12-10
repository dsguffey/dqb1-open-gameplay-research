# Research acknowledgments

The DQB1 handbook explains findings from a build-specific static investigation. The following projects enabled that investigation or provided historical context. Technical chapters identify the sources of outside findings where they use them. [Research method and evidence labels](../human/current-functionality/research-method.md)

## Research tools

- **Perfare** developed **Il2CppDumper**, which supplied metadata, native registrations and layout leads for the initial DQB1 index. [Il2CppDumper](https://github.com/Perfare/Il2CppDumper)
- **Sam Byass (SamboyCoding)** and the **Cpp2IL** contributors supplied an independent route from IL2CPP metadata to instruction-level evidence. [Cpp2IL](https://github.com/SamboyCoding/Cpp2IL)
- The **Ghidra** team at the **National Security Agency** and its contributors supplied the framework used to inspect control flow and cross-references. [Ghidra](https://github.com/NationalSecurityAgency/ghidra)
- The **ICSharpCode ILSpy** contributors supplied the managed assembly inspection used to identify generated placeholders during the feasibility assessment. [ILSpy](https://github.com/icsharpcode/ILSpy)
- **Rudolf Kolbe (K0lb3)** and the **UnityPy** contributors supplied the library used to read shipped configuration and cross-check authored settings against behavior. [UnityPy](https://github.com/K0lb3/UnityPy)

These credits describe contributions to the research method. The handbook's build-specific architecture interpretations and original independent designs are the project's work.

## Documentary sources

- **PlayStation Japan’s editorial team** recorded **Yuji Horii and Noriyoshi Fujimoto’s** discussion of the original game and its release platforms. [Original developer interview](https://blog.ja.playstation.com/2015/09/19/20150919_tgs2015_dqh/)
- **Sal Romano** reported in **Gematsu** on a **Famitsu** developer interview about requests for higher water and the sequel’s hardware goals. The fluid chapter cites this as context for the design tradeoffs. [Gematsu report · F03](../comparative/sources.md#f03) · [Fluid architecture](../ai/current-functionality/dynamic-environment/fluid-architecture.md)

## DQB2 gameplay and public save-format research

- **Nintendo UK** and the **PlayStation Blog staff** document delegated construction and the supply process. **Game8’s DQB2 guide team**, **Yvonne van Geloven and ChamZen** and **lilisaur** describe reusable plans, story supply and reported resident behavior in specific contexts. [Nintendo · C01](../comparative/sources.md#c01) · [PlayStation Blog · C02](../comparative/sources.md#c02) · [Game8 · C03](../comparative/sources.md#c03) · [LadiesGamers · C04](../comparative/sources.md#c04) · [lilisaur · C05](../comparative/sources.md#c05) · [lilisaur · C06](../comparative/sources.md#c06)
- **目白黒** at **GAME Watch** reported the waterfall demonstration. **電撃PS編集部** described its movement affordance. **Sal Romano** reported on **Weekly Famitsu**’s developer interview about higher building and water. [GAME Watch · F01](../comparative/sources.md#f01) · [PlayStation Blog · F02](../comparative/sources.md#f02) · [Gematsu · F03](../comparative/sources.md#f03)
- **Ryan Kramer (default-kramer)** and the **Hermit’s Heresy** contributors documented how full saved terrain chunks are encoded. **turtle-insect (亀虫)** supplied corresponding public stage-editor work. **Sapphire645 (MiyT645)** contributed directory and tile-format research through **DQB2ChunkEditorPlus**, building on **Mugafo**’s **DQB2ChunkEditor**. Hermit’s Heresy credits turtle-insect, Aura and Sapphire645 in its own acknowledgments. [Saved structure · F04](../comparative/sources.md#f04) · [Tile sources · F05](../comparative/sources.md#f05) · [Original Hermit’s Heresy acknowledgments](https://docs.racket-lang.org/hermits-heresy/index.html) · [Mugafo’s DQB2ChunkEditor](https://github.com/Mugafo/DQB2ChunkEditor)

## Reuse

CC BY 4.0 applies to original material within this project's rights. Third-party tools, datasets, code, reporting, and game materials retain their own rights and licenses. Attribution and links do not extend this project's license to those materials. [Full license and attribution policy](../ATTRIBUTION.md)

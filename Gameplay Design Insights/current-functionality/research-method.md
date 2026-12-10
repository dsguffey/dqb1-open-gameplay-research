# Research method and evidence labels

The handbook uses Dragon Quest Builders 1, Steam PC, App ID 2436570, build 20265588. The reference installation was identified by its Steam build and depot manifest. File hashes verified that the examined installation stayed unchanged. [Steam product listing](https://store.steampowered.com/app/2436570)

We matched managed metadata to native entry points, inspected selected CPU instructions and caller relationships, and cross-checked relevant values against shipped configuration. Method names suggest where to look. A behavior claim depends on the relevant control flow, data layout, or asset rule. Shared engine bodies and inferred state names require caller context. The project keeps a build-specific evidence record. This handbook presents independently authored explanations and conceptual diagrams. The investigation was static and the game remained closed.

**Perfare’s Il2CppDumper** and **Sam Byass’s Cpp2IL** supplied metadata and address mappings. The **Ghidra team at the National Security Agency** supplied the native analysis framework. **ICSharpCode’s ILSpy** helped distinguish generated placeholders from evidence of behavior. **Rudolf Kolbe’s UnityPy** supported the shipped-configuration checks. [Il2CppDumper](https://github.com/Perfare/Il2CppDumper) · [Cpp2IL](https://github.com/SamboyCoding/Cpp2IL) · [Ghidra](https://github.com/NationalSecurityAgency/ghidra) · [ILSpy](https://github.com/icsharpcode/ILSpy) · [UnityPy](https://github.com/K0lb3/UnityPy) · [Research acknowledgments](../../Supporting%20Resources/research-acknowledgments.md)

## Evidence labels

| Label | How to read it |
| --- | --- |
| Statically verified | Supported by the installed native code or shipped configuration. A measured runtime result would still require execution. |
| Runtime verified | Observed during a documented test with the relevant version identified. The case studies make no claims under this label. |
| Externally reported | Reported elsewhere. The source's platform, build and level of support are stated when known. |
| Inferred | An interpretation supported by evidence, with an identified gap. |
| Unresolved | Evidence is insufficient to reach a reliable conclusion. |
| Proposed improvement | An independent design to assess for a different use case. |

## Evidence map for readers

| Area | Cross-check used |
| --- | --- |
| Room bounds and update budgets | Match fixed array allocations and traversal counters to the room manager. Check footprint limits and invalidation grace against the shipped settings. |
| Room identity and classification | Follow discovery and geometry through overlap links, recipe review and commit. Cross-check strict membership, expanded town lookup and title refresh as separate consumers. |
| Resident decisions and navigation | Match shipped interrupt flags to the state dispatcher and follow room/fixture decisions into movement. Check native frontier ordering, collision probes and progress recovery independently of the pathfinder type name. |
| Room-bonus production | Trace a qualifying furniture action through pending output, day-based payout and cabinet insertion. Compare the in-memory backup routine with the disk room schema. |
| World and collision residency | Compare saved world mappings, collision construction and live read defaults with render handle allocation and eviction. Follow missing-grid outcomes through rooms, residents, path expansion and payout. |

## Diagnose an apparent missing unlock

A player can remember a tutorial label that differs from the name in the menu. Start with the same build and a representative case. Follow a stable content ID through four places. Check the authored definition, the path that grants or restores it, the saved facts that path owns, and the conditions under which the interface displays it. For a recipe, these checks can distinguish a renamed entry, an unlearned recipe, a learned recipe viewed at the wrong station and a learned recipe currently missing ingredients.

When comparing versions, join definitions by stable ID or an explicit migration map. Compare display strings, requirements, output and balance values independently. Follow at least one reachable grant path or document an observation before asserting that players can obtain a recipe found in a catalog. Compare representative saves before and after a grant where available. A saved flag can establish the saved state without establishing the event that originally set it.

Apply the same separation to the DQB1 rooms already covered here. A matched room recipe, its discovery record and a title shown when the player crosses the threshold are different observations. An optional matched-fixture comparison across modes can hold geometry, furnishings and approach constant while recording each signal separately. Separate recognition feedback from title visibility when assessing the outcome. [Room classification and presentation](../../AI-Ready%20Technical%20Specifications/current-functionality/room-management/classification.md)

David Guffey, Technical Design Consultant, directed the research, set the evidence requirements and evaluated design alternatives. AI assisted the static investigation, automation, cross-checking, interpretation and drafting. [License and attribution](../../ATTRIBUTION.md)

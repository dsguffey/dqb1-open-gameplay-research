# Research method and evidence labels

The handbook uses Dragon Quest Builders 1, Steam PC, App ID 2436570, build 20265588. The reference installation was identified by its Steam build and depot manifest. File hashes verified that the examined installation stayed unchanged. [Steam product listing](https://store.steampowered.com/app/2436570)

We matched managed metadata to native entry points, inspected selected CPU instructions and caller relationships, and cross-checked relevant values against shipped configuration. Method names suggest where to look. A behavior claim depends on the relevant control flow, data layout, or asset rule. Shared engine bodies and inferred state names require caller context. The project keeps a build-specific evidence record. This handbook presents independently authored explanations and conceptual diagrams. The investigation was static and the game remained closed.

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

David Guffey, Technical Design Consultant, directed the research, set the evidence requirements and evaluated design alternatives. AI assisted the static investigation, automation, cross-checking, interpretation and drafting. [License and attribution](../../ATTRIBUTION.md)

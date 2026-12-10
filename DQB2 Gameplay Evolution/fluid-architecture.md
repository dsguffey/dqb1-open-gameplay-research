# Water at different heights

A flooded garden channel and a waterfall across three terraces both start with the same player action. Open a path for water. The engineering challenge changes when that path extends upward and downward across a buildable world. Committed water, pending propagation work and a surface the player can see or swim through each need an owner.

## DQB1 foundation and DQB2 gameplay evolution

### DQB1 sets a small vertical budget

In the statically inspected Steam build, a backed 32 × 32 × 64 grid stores inland liquid as a separate four-bit overlay at Y=1 and Y=2. That costs 1,024 bytes per backed grid or 716,800 bytes for the 700-slot overlay payload. The sea rule is separate. Up to 16 starting propagation requests run per eligible update out of a FIFO with 511 usable entries, and both committed overlay state and pending requests are serialized. Rendering has its own regeneration path. [DQB1 static findings and calculations](../AI-Ready%20Technical%20Specifications/current-functionality/dynamic-environment/fluid-architecture.md) · [Propagation and saved work](../AI-Ready%20Technical%20Specifications/current-functionality/dynamic-environment/README.md)

### Public sequel evidence separates experience from storage

The GAME Watch report on a TGS demonstration describes unblocking a source, watching water fall down a cliff, then seeing the water spread along the lower terrain. Dengeki PlayStation’s PS4 feature describes swimming upward through a waterfall and diving. Sal Romano’s report on a Weekly Famitsu developer interview mentions requests for water from higher places and for higher building. These sources speak to what players could do and what developers discussed publicly. [目白黒 · F01](sources.md#f01) · [電撃PS編集部 · F02](sources.md#f02) · [Sal Romano and Weekly Famitsu · F03](sources.md#f03)

Ryan Kramer’s **Hermit’s Heresy** describes a full saved terrain chunk as 32 × 32 × 96 entries with two bytes per ordinary voxel. Its stage reader credits **Sapphire645** for directory information, which permits absent horizontal chunk slots. **turtle-insect**’s stage editor uses the same full-chunk dimensions and per-entry width. Those are published format findings. The directory can omit chunks while a full saved chunk still has dense cell storage. [Hermit’s Heresy, Sapphire645 and turtle-insect · F04](sources.md#f04)

The mapping in Hermit’s Heresy distinguishes full, surface and shallow water labels among ordinary saved voxel values. It credits the tile definitions of **Sapphire645**’s **DQB2ChunkEditorPlus**, which builds on **Mugafo**’s editor. These labels show multiple committed forms of liquid in the saved voxel representation. They leave open what makes a live column fall, how source behavior is represented and whether extra storage exists during play. [Hermit’s Heresy and DQB2ChunkEditorPlus · F05](sources.md#f05)

**Independent calculation.** A full chunk’s uncompressed voxel payload is 32 × 32 × 96 × 2 = 196,608 bytes (192 KiB). Replacing an existing terrain word with a liquid word adds zero bytes inside that fixed-size payload. This calculation says nothing about memory use during play, compressed file size, pending updates or the storage of any auxiliary state. The DQB1 overlay size above and this full DQB2 saved chunk measure different things. [Calculation and source dimensions · F06](sources.md#f06)

### What remains open

Public evidence here leaves live storage, source identity, falling versus settled state, work scheduling, landing-pool rules, source removal, swimmer queries, renderer notifications and persistence of pending work unresolved. Saved entries and a visible waterfall constrain the result. Several runtime designs could produce both.

## Engineering lesson

A deliberately shallow fluid field can be a good fit for gardens and irrigation. A traversable waterfall changes the brief. It adds vertical connectivity and a need for movement to query the liquid, while storage, propagation and rendering still have different costs. [AI-Ready Technical Specifications](fluid-evidence.md) · [Potential Improvements](../AI-Ready%20Technical%20Specifications/potential-improvements/dynamic-environment/README.md#choosing-the-storage-and-simulation-model)

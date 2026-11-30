# Room management alternatives

**Proposed improvements · design review**

Choose a room structure around world size, edit locality and the lifetime of NPC references.

| Option | When it helps | Cost to account for |
| --- | --- | --- |
| Dynamic registry with stable IDs and generations | Large worlds, long-lived references, no fixed room-count cap | Save migration and an explicit split/merge identity policy |
| Chunk or spatial dependency index | Large worlds with sparse edits | Coverage maintenance and behavior at streaming boundaries |
| Separate geometry and contents invalidation | Frequent furniture changes | Accurate edit classification and revision consistency |
| Incremental membership and counts | Large or densely furnished rooms | Rotation, multi-cell objects and deletions require exact old/new contribution accounting |
| Deduplicated work queue and adaptive budget | Bursty construction with stable frame-time targets | Scheduling fairness, retries and starvation prevention |
| Background verification | Stream-in or changes that bypass ordinary notifications | Additional bounded work and eventual reconciliation |

For a small capped settlement, a fixed registry, compact masks and a periodic local pass can be simpler to save, debug and bound. Start with the least complex design that meets measured workload and latency goals. [Current functionality](../../current-functionality/room-management/README.md)

## Authorship and methodology

David Guffey directed the AI-assisted research as Technical Design Consultant. [Authorship and attribution](../../../ATTRIBUTION.md)

# HierWalker design brief

Condensed on 2026-12-30 from Mark's design notes. `legacy/` is read-only reference and predates the redesign.

**Status labels:** **DECIDED** — Mark's current design; **PROPOSED** — a suggestion or older intention not confirmed as current design; **OPEN** — unresolved, do not settle without Mark. Later dated entries override earlier ones.

## Role and boundaries

- **DECIDED (2026-12-27):** HierWalker performs predicate-agnostic repartitioning of observations. Dependencies run FrameSieve ← HierWalker ← Arborist.
- **DECIDED (2026-12-25):** HierWalker is agnostic to the origin of the predicate. In prediction, a Tree method evaluates its split predicate over a batch of observations and instructs HierWalker to repartition them; in training, the chosen split supplies the predicate. HierWalker does not choose splits or build trees. This revises the earlier description of HierWalker as having its own prediction-walking role.
- **DECIDED (2026-12-25):** Prediction and validation must not require the Trainer, nor does scoring the honest holdout (or, without honesty, the observation set); HierWalker does almost all of that work.
- **PROPOSED (2026-12-25):** HierWalker accepts a per-observation predicate (a bit vector indexed by observation position, or a node map) plus the batch/subtree state, and performs a stable, possibly multiway and lazy, repartition.
- **DECIDED (2026-12-27):** FrameSieve supplies the immutable Frame, a View and a separate Sampler. Honesty is downstream from the View.

## Replay and integrity

- **DECIDED (2026-12-26):** Each self-contained tree may include or omit its partition map (observation indices per node). Including it is essential for running the Reconciler directly.
- **DECIDED (2026-12-27):** The Forest header caches hashes of View and Sampler (extending the DECIDED Sampler hash of 2026-12-26). HierWalker verifies both before deterministically recovering an omitted partition map, failing fast on mismatch.
- **OPEN:** Hash algorithm and encoding; ownership and lifetimes of data passed across the FrameSieve boundary.

## Repartitioning design from Mark's earlier notes

These come from Mark's lazy-repartitioning notes (filed 2026-09-30) unless otherwise dated. Treat the implementation details as **PROPOSED**; the legacy 2019-era laziness was limited, and fuller lazy repartitioning is intended.

- **PROPOSED:** Compact splitting records hold the (stochastically rounded) outcome, sample weight and special bits such as a tie bit. Observation indices, and separately ranks, are stored apart from splitting records. Records are presorted per predictor at the root; stable partitioning preserves order.
- **PROPOSED:** Laziness is motivated by predictor subsampling: a predictor unused at a node need not be repartitioned there. A node map sends observation indices to densely numbered live successor nodes, with a unique value for terminal nodes.
- **PROPOSED:** Four pressures can trigger a full flush: map, work, population and architectural pressure. After a flush each live frontier node roots its own subtree, which allows re-indexing observations and narrowing index storage.
- **PROPOSED:** A `Subtree` class dispatches among regimes by target count, for example: fewer than about 16 targets, a single-pass stable partition; about 17–256, three passes (count, prefix sum, burst move into a complementary buffer); beyond about 256, force a flush or repartition a single target. These are unmeasured design estimates, not fixed constants. Later notes (2026-09-30) expect SIMD-optimized scattering to push the ceiling higher; still unmeasured.
- **PROPOSED (2026-12-09):** Chunk the partition predicate to fit in L3 cache.
- **PROPOSED (2026-12-25):** Variable-arity nodes with typed predicate records mapping an observation to a child index `0..k-1` (threshold, interval, categorical subset, later oblique/multi-covariate); HierWalker repartitions into k targets. **OPEN:** whether a PRIM box is one multi-covariate node or a chain of interval nodes.
- **DECIDED (2026-12-27):** Categorical predicates use the Frame's defining cardinality `K`; unseen levels map to index `K`, and bit vectors have `K + 1` bits.
- **PROPOSED (2026-09-28):** HierWalker may in principle interpret trees trained by third-party software, given the training frame, the honesty holdout and the weighted sampling scheme.

## Open points

- **OPEN (2026-12-25, essential for Deferred Scaffolding):** Representation of the data tree, the hierarchical partitioning of observations produced by HierWalker.
- **OPEN (2026-12-30):** Whether HierWalker needs only FrameSieve headers or also compiled code, and how it obtains FrameSieve sources.
- **OPEN (2026-12-25):** Home of the shared base utilities (FrameSieve is PROPOSED).
- **OPEN:** Splitting-record width and layout, and the thresholds that choose repartitioning regimes.

## Terminology

- **Reconciler** (capitalized) names only the separate post-training component that stitches terminal nodes together. **Fixup** is the post-training conversion of ranks to split values.
- **Deferred Scaffolding** supersedes the older name "deferred smoothing".
- **Groves** are invisible training-side batching placeholders, not first-class persisted objects.

## Legacy classes mapped to new concepts

All rows are **PROPOSED (2026-12-25 mapping)**.

| Legacy code under `legacy/` | New concept | Notes |
|---|---|---|
| `obs/obs` | Splitting records | Packed outcome, tie bit, category, multiplicity. Move methods taking `RunNux` up to Arborist. |
| `obs/partition` | Double-buffered partition state | `ObsPart`, with separate `indexBase`. |
| `obs/path` | Lazy-repartitioning history | `NodePath`, `IdxPath`. |
| `obs/obsfrontier`, `obs/stagedcell`, `split/splitcoord` | Root staging and cell coordinates | `ObsFrontier` builds records at the root. |
| `frontier/interlevel` | Lazy repartitioning | Remove candidate selection from it. |
| `frontier/frontier` | Partition state of the walk | Remove tree construction and split dispatch. |
| `frontier/indexset`, `frontier/samplemap` | Node ranges and sample partitions | Replace `SplitNux` and `PreTree` dependencies. |
| `frontier/branchsense` | Branch predicate input | True/false branch partitioning of the frontier. |

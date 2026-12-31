# HierWalker legacy reference

These files are verbatim copies from [suiji/Arborist](https://github.com/suiji/Arborist) at tag `legacy-final` (commit `0e1987c`), preserving their original relative paths. The originals remain in Arborist until Mark blesses the refactor; only then may they be deleted there.

This code is badly out of date: it predates the redesign of the whole ecosystem, much of which exists only in Mark's head and his notes. Treat it as read-only reference material, not as the target design. Do not modify these copies. New code goes in `core/`, not `legacy/`.

The assignment of legacy files to repositories was a proposed mapping made on 2026-12-25. The legacy code has upward dependencies. The following include edges (from that analysis) touch the files in this directory. Direction is includer → included; paths are original Arborist paths. "Residual" means the rest of the monolith, now continuing as Arborist. "No use found" was determined by identifier search, not by compiling.

R glue (`deframeR/` and the R packages) was excluded. Shared base utilities and the FrameSieve files referenced by this code are copied into the `legacy/` directory of [suiji/FrameSieve](https://github.com/suiji/FrameSieve).

## Dependencies recorded in the legacy code

### HierWalker → residual (must be removed or inverted)

| Edge | Status |
|---|---|
| frontier/interlevel.h → rf/algparam.h (or sgb/); frontier/frontier.cc → algparam.h; obs/obsfrontier.cc → algparam.h | **Real** in interlevel/frontier: `InterLevel::repartition` returns `CandType` and calls `cand.precandidates`; `Frontier::splitDispatch` builds `CandType` and `SplitFactoryT::factory`. No CandType use found in obsfrontier.cc. |
| frontier/frontier.{cc,h} → split/splitfrontier.h | **Real**: `Frontier` owns `unique_ptr<SplitFrontier> splitFrontier` and drives `splitFrontier->split(cand, branchSense)`. |
| frontier/frontier.{cc,h} → forest/pretree.h, forest/grove.h | **Real**: `Frontier` owns `unique_ptr<PreTree> pretree`; `Frontier::oneTree(frame, Grove*, Sampler*, tIdx)` is the per-tree training driver called from grove.cc. |
| frontier/frontier.h → frontier/nodescorer.h | **Real**: `Frontier` holds `NodeScorer* scorer`, obtained from the Grove. |
| frontier/indexset.{cc,h} → split/splitnux.h | **Real**: `IndexSet::candMax(vector<SplitNux>)`, `isInformative(SplitNux)`. |
| frontier/indexset.h → split/critencoding (via update) | **Real**: `IndexSet::update(const CritEncoding&)`. |
| obs/partition.{cc,h} → split/splitnux.h; obs/obsfrontier.cc → split/splitnux.h | **Real** in partition: accessors `getIdxBuffer/getBuffers/getPredBase/getSampleIndex(const SplitNux&)` use only `nux.getStagedCell()`. No SplitNux use found in obsfrontier.cc. |
| obs/obs.{cc,h} → split/runsig.h | **Real**: `Obs::regInit/regAccum/ctgInit/ctgAccum` take `RunNux&` (run accumulators). |
| frontier/interlevel.cc → split/splitnux.h | **Real**: `interpolateRank(const SplitNux&)`, `getCode(const SplitNux&)` read ranks for split finalization. |
| frontier/samplemap.{cc,h} → forest/pretree.h | **Real**: `SampleMap::scaleSampleScores(..., const PreTree*, ...)`. |
| frontier/branchsense.cc → split/critencoding.h; frontier/indexset.cc, frontier/interlevel.cc → split/splitfrontier.h | No use found. |

### FrameSieve → HierWalker (upward edges into this repository's files)

| Edge | Status |
|---|---|
| obs/samplenux.cc → obs/obs.h | **Real**: `SampleNux::setShifts` calls `Obs::setShifts(ctgBits, multBits)`, so the sampled-response packing configures the splitting-record packing. |
| obs/sampledobs.h → obs/obs.h | No use found. |
| obs/sampledobs.cc → frontier/indexset.h | No use found. |
| forest/sampler.cc → frontier/frontier.h | No use found. |

### Downward edges (allowed by the intended chain)

HierWalker → FrameSieve (11 include edges): `frontier/frontier.cc` → `sampler.h`, `predictorframe.h`, `sampledobs.h`; `frontier/indexset.cc`, `interlevel.cc`, `samplemap.cc`, `obs/obsfrontier.cc` → `sampledobs.h`; `interlevel.cc`, `obsfrontier.cc`, `partition.cc` → `predictorframe.h`; `obs/obs.h` → `samplenux.h` (`Obs::join(const SampleNux&, tie)`).

### Group-level cycles

All three pairs are cyclic in the legacy code: FrameSieve → HierWalker, FrameSieve → residual, HierWalker → FrameSieve, HierWalker → residual, residual → FrameSieve, residual → HierWalker.

Legacy prediction walks trees per observation and does not use repartitioning; the intended batched Tree predicate evaluation does not exist in this code.

## Files

"Lines" counts all lines; "non-blank" matches the counting used in the original mapping.

### HierWalker (20 files, 3984 lines, 2948 non-blank)

| File | Original path | Lines | Non-blank |
|---|---|---:|---:|
| `legacy/obs/obs.cc` | `obs/obs.cc` | 39 | 29 |
| `legacy/obs/obs.h` | `obs/obs.h` | 184 | 137 |
| `legacy/obs/partition.cc` | `obs/partition.cc` | 156 | 128 |
| `legacy/obs/partition.h` | `obs/partition.h` | 227 | 160 |
| `legacy/obs/path.cc` | `obs/path.cc` | 44 | 29 |
| `legacy/obs/path.h` | `obs/path.h` | 344 | 249 |
| `legacy/obs/obsfrontier.cc` | `obs/obsfrontier.cc` | 416 | 362 |
| `legacy/obs/obsfrontier.h` | `obs/obsfrontier.h` | 330 | 235 |
| `legacy/obs/stagedcell.h` | `obs/stagedcell.h` | 194 | 150 |
| `legacy/frontier/interlevel.cc` | `frontier/interlevel.cc` | 298 | 236 |
| `legacy/frontier/interlevel.h` | `frontier/interlevel.h` | 410 | 280 |
| `legacy/frontier/frontier.cc` | `frontier/frontier.cc` | 224 | 169 |
| `legacy/frontier/frontier.h` | `frontier/frontier.h` | 365 | 250 |
| `legacy/frontier/indexset.cc` | `frontier/indexset.cc` | 130 | 104 |
| `legacy/frontier/indexset.h` | `frontier/indexset.h` | 325 | 218 |
| `legacy/frontier/samplemap.cc` | `frontier/samplemap.cc` | 39 | 28 |
| `legacy/frontier/samplemap.h` | `frontier/samplemap.h` | 96 | 68 |
| `legacy/frontier/branchsense.cc` | `frontier/branchsense.cc` | 41 | 29 |
| `legacy/frontier/branchsense.h` | `frontier/branchsense.h` | 65 | 43 |
| `legacy/split/splitcoord.h` | `split/splitcoord.h` | 57 | 44 |

Total: 20 legacy source files, 3984 lines, 2948 non-blank. The set is not self-contained and is not expected to compile on its own.

## Licence

The copied source files are Mozilla Public License 2.0, as stated in their headers. `legacy/obs/LICENSE` is a verbatim copy of the identical `LICENSE` file present in each source directory. The licence of the new repository as a whole remains TBD.

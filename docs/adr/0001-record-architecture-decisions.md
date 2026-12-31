# 0001. Record architecture decisions

- Status: Proposed
- Date: 2026-12-25
- Deciders: Mark Seligman
- Evidence level: INTENDED (process proposal)
- Related: [0000 template](0000-template.md), [index](README.md)
- Scope: shared by all repositories (Arborist, FrameSieve, HierWalker, Packager). Kept once in the SOT and included as 0001 in every repository's `docs/adr/` (Mark, 2026-12-30).

## Context and problem statement

The Arborist rewrite (RankSieve, HierWalker, Trainer; thin language skins; gradual Rust introduction; lazy repartitioning redesign) will involve many design choices whose rationale currently lives in scattered notes and LLM sessions. The scope map (section 0, Sep 2026) says the public GitHub presence in the near term will be "mostly ADRs describing the revision", and the 2026-10-08 note treats public, dated ADRs as prior-art record. We need an agreed way to write, number, store and supersede these records.

## Decision drivers

- Rationale should be findable and dated, including rejected options.
- Low overhead: plain Markdown in git.
- Distinguish what is demonstrated from what is intended or hypothesized.
- Decisions span several future repositories (engine, skins).

## Considered options

1. MADR-style records (context, drivers, options, outcome, pros/cons).
2. Nygard-style records (status, context, decision, consequences).
3. No formal records; rely on commit messages and design notes.

## Decision outcome

Proposed: use MADR-style records based on [0000-template.md](0000-template.md), with these conventions:

- Files named `NNNN-short-title.md`, numbered sequentially per repository; every repository's log starts with this record as 0001; numbers are never reused within a repository.
- Cross-repository references use the form `Repo/NNNN` (e.g. `Packager/0002`).
- Status values: Proposed, Accepted, Rejected, Deprecated, Superseded by NNNN. A superseded record stays in place and links forward.
- Each record carries an evidence level (OBSERVED / DEMONSTRATED / INTENDED / HYPOTHESIS); performance numbers appear only with source and date.
- Only Mark changes a record's status to Accepted.
- Each repository's `docs/adr/README.md` holds its index; candidate records are tracked in the SOT.

Location: each repository keeps its own ADR log in `docs/adr/` (decided by Mark, 2026-12-30). Cross-cutting packaging decisions live in Packager; the repository split lives in Arborist.

### Consequences

- Good: decisions and rejected alternatives are recorded with dates in git history.
- Good: the evidence-level field keeps aspirations separate from results.
- Bad: modest ongoing upkeep; records can drift from code unless revisited.

## Pros and cons of the options

### MADR-style

- Good: explicit options and pros/cons suit decisions with real tradeoffs (ABI, repo layout, dispatch regimes).
- Bad: longer than Nygard for small decisions.

### Nygard-style

- Good: short.
- Bad: alternatives are not recorded systematically.

### No formal records

- Good: no overhead.
- Bad: rationale stays scattered, which is the problem being solved.

## More information

Whether to add OKF-style YAML front matter to ADRs is open (scope map, "Knowledge format for the moat", 2026-10-08, records it as an idea).

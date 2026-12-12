# AGENTS.md — telecomms

Private research repository. Research materials are ingested here for
profiling and eventual comparison against an evolving spec of a
standardized concept. Nothing in this repo is public. Do not disclose
project details outside this repo, in any file, commit message, or
external communication. The README stays almost blank until the owner
directs otherwise.

## Standing

Four distinct states, never conflated:

- **Ingested** — material preserved as received, with provenance.
- **Profiled** — material described in its own terms: claims, methods,
  evidence, limits.
- **Compared** — material assessed against the evolving spec.
- **Adopted** — material, or an idea from it, taken into the spec.

Registration is not adoption. Ingestion is not endorsement. Claims in
ingested material are unverified until profiled against their sources.
Only the owner adopts, decides, or promotes.

## Imported-material protocol

For every new research material, in order:

1. **Log the source row first.** Add a row to
   `research/register/sources.csv` before writing anything else:
   identifier, title, authors, date, locator, how it arrived,
   read status. Honest read status only — `ingested`,
   `abstract_only`, `mapped_from_note`, `read_in_full`. Never claim a
   full read that did not happen.
2. **Preserve as received.** Ingested text goes under
   `research/ingest/` dated, verbatim, with a standing header.
   Do not silently edit preserved material; corrections are dated
   additions.
3. **Read in its own terms.** Profile before comparing: what the
   source actually claims, its methods, its evidence, its limits.
   Speculative synthesis and verified source claims are kept distinct.
4. **Compare against the spec baseline.** State which spec state the
   comparison is against. If no spec text exists yet, say so and
   record the comparison as pending rather than inventing a baseline.
5. **Tag every observation** in `research/register/observations.csv`:
   `confirmed_resonance`, `open_question`, `amusing_only`, or
   `divergence_break`. Amusing-only items get observation rows, not
   work rows, unless a real question is attached.
6. **Extract register rows in the same pass.** Sources, observations,
   and suggested work are recorded when the comparison is written,
   not reconstructed later. Deduplicate suggested work across
   documents: one row per probe, naming every document that proposed
   it.
7. **Suggested work is parked by default.** Lifecycle:
   `parked` → `queued` → `active` → `done` / `set_aside`.
   Promotion out of parked requires an owner decision. Parked is a
   first-class status, not a failure: it records the idea so it is
   not lost, without committing to it.

## Two postures

Imported mathematical, scientific, or philosophical ideas are assessed
under two postures, declared on every observation and work row:

- **Posture A — compare as-is.** The idea is measured against the
  evolving spec and its fundamentals as they stand.
- **Posture B — revisionary candidate.** The spec and its fundamentals
  are themselves open to minor or major adjustment, gradually giving
  shape to a more powerful standardized concept.

Guardrails, so Posture B does not open too widely: an imported idea may
*propose* a design-change candidate; it cannot *dispose*. Disposition
requires an owner decision, a statement of which fundamental is
touched, whether the change is minor or major, which invariants are
preserved or broken, reversibility, and the test or evidence that
would settle it. No analogy is a spec change.

## Layout

- `research/ingest/` — material as received, dated, verbatim.
- `research/register/` — sources, observations, suggested work.
- `research/profiling/` — profiles of ingested material.
- `research/comparisons/` — comparisons against the evolving spec.
- `spec/` — the evolving standardized concept. Nothing adopted until
  the owner says so.

## Rules

- Add rows; do not delete history. Superseded rows are marked, not
  erased.
- Identifiers are stable: `SRC-`, `OBS-`, `WORK-` plus number.
  Cross-reference by bare identifier.
- No public disclosure of project name or details. Repo files say
  only: telecomms, research ingestion, profiling, evolving spec.
- When unsure whether a detail is identifying, leave it out.

# Research register

Tracking tables for ingested research material: what arrived, what was
observed, what work was suggested. Registration is not adoption;
ingested claims are unverified until profiled. Protocol: see
`../../AGENTS.md`.

## Tables

- `sources.csv` — one row per source: synthesis texts, papers,
  articles, notes. Read status is honest: `ingested`,
  `abstract_only`, `mapped_from_note`, `read_in_full`.
- `observations.csv` — one row per observation from profiling or
  comparison, tagged `confirmed_resonance`, `open_question`,
  `amusing_only`, or `divergence_break`, with posture declared.
- `suggested-work.csv` — one row per suggested probe, read, profile,
  or comparison, deduplicated across documents. Status lifecycle:
  `parked` → `queued` → `active` → `done` / `set_aside`.
  Parked is the default; promotion requires an owner decision.

## Schemas

sources.csv:
`id,title,authors,date,locator,arrived_via,read_status,profiling_status,comparison_status,ingest_file,notes`

observations.csv:
`id,source_ids,observation,tag,posture,fundamental_touched,change_scale,evidence,document`

suggested-work.csv:
`id,work,source_ids,observation_ids,status,posture,invariants_at_stake,owner_decision_needed,notes`

## Postures

- `compare_as_is` — Posture A: measured against the evolving spec
  as it stands.
- `revisionary_candidate` — Posture B: proposes adjusting spec or
  fundamentals, minor or major, through the owner gate with
  invariants and reversibility stated.

## Seeding

Seeded 2026-12-12 from the first ingest
(`../ingest/2026-12-12-cosmic-horizon-ledger.md`): one synthesis
source as received, four cited papers with verified citations,
abstracts checked, full reads pending, profiling pending, comparison
pending. Observation rows record only the thematic headings as
received, tagged as open questions — no findings are claimed from
unread papers.

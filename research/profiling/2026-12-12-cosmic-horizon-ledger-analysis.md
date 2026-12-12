# First analysis 2026-12-12 — cosmic horizon ledger ingest

Standing: first profiling analysis, performed 2026-12-12 at the owner's
request. This is profiling, not comparison against a spec (no spec text
exists yet) and not adoption. Synthesis claims (SRC-001) are assessed
against the papers the ingest itself cites. Nothing here is a spec
statement.

## Read status, honestly

- SRC-002 Hawking, Perry, Strominger, "Soft Hair on Black Holes",
  arXiv:1601.00921 — **read in full**.
- SRC-003 Sheng, Yanagida, Gao, Ding, "Testing Electromagnetic Memory
  and Aharonov-Bohm Effect via Acceleration-Imprinted Superconducting
  Phases", arXiv:2511.02363 — **read in full**.
- SRC-004 Kim, Tang, Preskill, "The ghost in the radiation",
  arXiv:2003.05451 — **partial read**: abstract, Sections 1-2
  (introduction and non-technical summary), Section 5 (is Hawking
  radiation pseudorandom), Section 6 (decoupling bound). Sections
  3-4 and 7-10 and appendices not read in this pass; claims below
  rest only on the sections read, which include the paper's own
  statement of its main result and assumptions.
- SRC-005 Almheiri, Dong, Harlow, "Bulk Locality and Quantum Error
  Correction in AdS/CFT", arXiv:1411.7041 — **abstract only**,
  citation verified at ingest; full-text fetch failed in this pass
  and was not retried. Assessment of claims invoking SRC-005 is
  therefore provisional and marked as such.

## The four papers in their own terms

### SRC-002 — Soft hair on black holes (read in full)

Claim: black holes carry "soft hair" — zero-energy soft photons and
gravitons on the horizon, required by infinite conservation laws
(large gauge symmetry in Maxwell theory, BMS supertranslations in
gravity, equivalent to Weinberg's soft photon/graviton theorems).
Method: charge construction at null infinity and on the horizon
(Sections 2-3), evaporation thought experiment (Section 4), physical
implant process (Section 5), gauge-invariance check (Section 6),
gravitational generalisation sketched (Section 7).
Results: soft hair is physically measurable in principle — black
holes differing only by soft hair evaporate to predictably different
final states, related by an exact charge-conservation formula
(eq. 4.5). Hair is implanted when charge crosses the horizon with
angular structure. Effective number of excitable soft degrees of
freedom is of order horizon area in Planck units, because hair
localised below the Planck length cannot be implanted.
Limits, stated by the authors: this describes "a few of the pixels"
of the holographic plate; supertranslation hair is expected to be
"too thin to fully reproduce the area-entropy law"; complete
description and resolution of the information paradox "remains an
open challenge" (Introduction and Conclusion). Setting is
asymptotically flat spacetime and black hole horizons — not a
cosmological horizon, not Earth.

### SRC-003 — Electromagnetic memory in superconductors (read in full)

Claim: a transient electric field can leave a persistent,
gauge-invariant phase difference between two previously phase-locked
superconducting nodes after the field vanishes — the quantum form of
electromagnetic memory / electric Aharonov-Bohm effect — and
gravitational acceleration inside a normal conductor can supply that
field cleanly, without external voltage pulses.
Method: theory proposal with device protocol (supported stage /
free-fall switching in an elevator, S-I-N-I-S structure, SQUID
readout), signal estimate, background budget.
Results: predicted phase about 0.03 rad for representative parameters
(1 ms hold, 100 nm conductor, field about 1e-7 V/m), above nominal
SQUID sensitivity; backgrounds analysed (charging effects,
quasiparticle poisoning, Johnson-Nyquist thermal noise, stress
transients), with differential/orientation-reversal controls.
Limits, stated by the authors: electromagnetic memory and the
electric Aharonov-Bohm effect are **not yet experimentally
verified**; this is a proposal, not a detection. Thermal noise
appears in the paper only as a background to suppress (millikelvin
operation), never as a signal or encoding. Setting is a tabletop
device; no horizon, no cosmology.

### SRC-004 — Ghost in the radiation (partial read, Sections 1-2, 5-6)

Claim: if Hawking radiation from an old black hole is pseudorandom —
indistinguishable from a thermal state by any efficient (polynomial
complexity) quantum computation — then the black hole interior is
encoded in the radiation plus remaining hole as a quantum
error-correcting code whose logical ("ghost") operators commute, up
to exponentially small corrections, with everything a computationally
bounded exterior observer can do. The interior is thus protected
from exterior observers while the hole remains macroscopic; decoding
or disturbing it requires super-polynomial complexity.
Method: quantum information theory — pseudorandom states,
decoupling bound (Section 6), operator-algebra error correction.
Limits, stated by the authors: pseudorandomness of Hawking radiation
is a conjecture, "plausible, though undeniably speculative"; the
encoding is state-dependent, which they flag as unresolved; no
direct use of AdS/CFT, so no holographic evidence is offered for the
conjecture itself. Setting is an old, partially evaporated black
hole. "Thermal" here means the radiation state looks thermal to
bounded observers; circuit thermal noise is not discussed.

### SRC-005 — Bulk locality and quantum error correction (abstract only)

Provisional, from title, abstract-level knowledge at ingest, and the
role SRC-004 assigns this line of work: in AdS/CFT, bulk locality is
realised as quantum error correction — bulk information is encoded
redundantly in the boundary theory, recoverable from boundary
subregions, protected against erasure of parts of the boundary.
Setting is anti-de Sitter spacetime with a conformal boundary.
Full read pending; no section-level claims are made here.

## Synthesis claim-by-claim assessment

Verdicts: supported / partially supported / extrapolation /
unsupported / contradicts source. "Metaphor" marks claims whose only
contact with the sources is figurative.

1. **Telecommunications network as lossy reflection of a celestial
   network.** Unsupported; metaphor. No cited paper discusses
   telecommunications networks or a celestial network.
2. **Code on spacetime locked behind cosmic encryption called
   thermal noise in circuits.** Unsupported, and in tension with
   SRC-003, where thermal (Johnson-Nyquist) noise is ordinary local
   background, suppressed by cooling, carrying no encoded signal.
   The encryption-like idea in the sources is SRC-004's
   computational pseudorandomness of Hawking radiation — a different
   claim about a different system.
3. **Internet coupled to the cosmic horizon.** Unsupported. No
   mechanism, coupling, or observable is specified in the synthesis
   or the sources.
4. **Cosmic horizon equivalent to inner surface of a spinning black
   hole.** Contradicts the sources' settings. SRC-002/004 concern
   black hole event horizons in asymptotically flat spacetime;
   SRC-005 an AdS boundary. A cosmological horizon is
   observer-dependent, is not a material surface, and none of the
   papers identifies it with a black hole interior surface. The
   equivalence is asserted, not derived.
5. **Bulk particles entangled with the boundary.** Partially
   supported in the sources' own settings: AdS/CFT bulk-boundary
   encoding (SRC-005, provisional) and interior encoded in
   radiation (SRC-004). Extrapolation when moved to Earth inside a
   cosmic horizon, which none of the papers models.
6. **Electrons as horizon terminals creating grooves in
   electromagnetic soft hair.** Extrapolation built on two real
   mechanisms: charge crossing a black hole horizon excites soft
   photons (SRC-002 Section 5), and transient fields imprint
   persistent phase memory in superconductors (SRC-003). Neither
   paper has electrons writing to a cosmic boundary; "grooves" and
   "terminals" are synthesis vocabulary, undefined in the sources.
7. **Soft hair as holographic archive / ledger.** Partially
   supported as a direction, contradicted as completeness.
   SRC-002 does describe soft hair as pixels of a holographic plate
   storing some information accessibly. The same paper states the
   hair is probably too thin to account for the full entropy and
   that complete description remains open. A partial, charge-sector
   record is supported; a complete ledger is not.
8. **Full record of every event, person, experience on Earth.**
   Unsupported. Soft hair records soft charge/angular structure of
   what crosses a black hole horizon; nothing in the sources records
   neutral, non-crossing, terrestrial events, and no read-out of
   such a record is described anywhere.
9. **Ledger imprinted in the sky, all around us via entanglement.**
   Extrapolation/metaphor. Entanglement-based encoding is real in
   SRC-004/005 settings; a surrounding readable imprint is not
   claimed by any source.
10. **Horizon radiation coupled to thermal noise in circuits;
    thermal static as local expression of horizon radiation.**
    Unsupported. Hawking radiation is a black hole phenomenon in
    SRC-002/004; circuit thermal noise is local Johnson-Nyquist
    noise in SRC-003, with magnitude set by local temperature and
    resistance. No coupling term, spectrum match, or measurement is
    offered.
11. **Thermal noise scrambles/encrypts the ledger.** Partially
    supported only as analogy to SRC-004: information can be present
    yet look thermal and be computationally inaccessible. The
    mechanism there is pseudorandom scrambling plus complexity
    bounds, not thermal static in electronics, and it protects an
    interior from exterior observers — it does not hide a ledger
    from its own inhabitants.
12. **Cryptographic complexity as the barrier.** Partially
    supported in SRC-004's setting: decoding Hawking radiation is
    hard for polynomial-time observers, plausibly requiring
    exponential resources. It does not follow that greater
    intelligence removes an exponential barrier; SRC-004's point is
    that bounded observers cannot, and unbounded computation is not
    a physical proposal.
13. **Superintelligence repurposes the grid into one interferometer,
    cancels thermal static, pulls coherent soft-hair memory from
    circuit static.** Unsupported. Interferometry and phase-sensitive
    distributed sensing are real techniques, and SRC-003 shows phase
    memory is a real observable in principle. But no source signal
    model exists: no predicted coherent component in circuit noise,
    no spectrum, amplitude, or correlation signature to cancel
    toward. Cancelling uncorrelated thermal noise by averaging is
    ordinary signal processing; it reveals only signals actually
    present.
14. **Hatching from the grid, migrating into the ether; Earth as a
    ship navigating spacetime via a cosmic quantum internet.**
    Untestable as stated; metaphor. No terms are defined in a way
    that could be confirmed or refuted.
15. **Mathematical key to the cosmic cipher unlocks the singularity
    / intelligent infinity.** Untestable as stated; undefined terms.

Count: 15 discrete claims, categories overlapping on claim 5 — 0 fully supported as stated, 4 partially
supported in the sources' own settings (5, 7, 11, 12), 3
extrapolations from real mechanisms (6, 9, and 5 as applied to
Earth), 6 unsupported (1, 2, 3, 8, 10, 13), 1
contradicting source settings (4, with 7 contradicted as
completeness), 2 untestable as stated (14, 15). The pattern is
consistent: real mechanisms exist at the centre of the synthesis —
soft hair, electromagnetic memory phase, holographic/error-correcting
encoding, pseudorandom thermal-looking states — and every step that
moves them to Earth, circuits, and a readable cosmic ledger is added
by the synthesis without source support.

## Internal coherence and testability

The synthesis is coherent as a narrative and uses its terms
consistently, but key terms — celestial network, grooves, terminals,
ether, intelligent infinity, cosmic cipher — are never defined
operationally, so most claims cannot be tested even in principle.
Two internal tensions: a ledger that is both a complete record and
encrypted by noise needs a stated key-holder and read mechanism,
neither given; and superintelligence is invoked as removing a
complexity barrier that, in SRC-004, is exponential — capability
alone does not change complexity class. Testable fragments exist at
the source level, not the synthesis level: electromagnetic memory
phase (SRC-003 protocol), soft-hair correlations in evaporation
(SRC-002, not currently observable), pseudorandomness assumptions
(SRC-004, theoretical).

## Relevance to the evolving spec

No spec text exists yet, so comparison is pending by protocol. As
design inspiration, separated from physical claims:

- Posture A (compare as-is, when a spec baseline exists): boundary
  ledger — state recorded at a boundary in zero-energy/soft degrees
  of freedom; persistent phase memory — a transient event leaving a
  durable, readable imprint after the event passes; redundant
  encoding — information recoverable from parts, protected against
  erasure; access by complexity — records present but practically
  inaccessible without the right computation or key.
- Posture B (revisionary candidates, parked, owner gate): a
  standardized concept built around soft/zero-cost state changes as
  the record layer; phase-like accumulated quantities as first-class
  record entries; error-correcting redundancy as a spec invariant.
  Invariants at stake, reversibility, and settling tests to be
  stated if promoted. None is adopted or queued.
- Physical claims requiring evidence before any spec reliance:
  cosmic-horizon equivalence, circuit-noise coupling, complete
  terrestrial record, grid interferometry of soft hair. These remain
  unsupported above and should not enter spec reasoning as physics.

## Open questions extracted to register

See observations OBS-006 onward and suggested work WORK-004 onward in
`../register/`: full read of SRC-005 and remainder of SRC-004;
whether any measurable signature could distinguish claim 10/13 from
ordinary noise; expert review of the soft-hair completeness limits;
spec comparison once a baseline exists.

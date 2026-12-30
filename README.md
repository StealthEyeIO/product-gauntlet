# PRODUCT GAUNTLET — the gate every product passes before it lists

Filed 2026-12-30 under Jamie's order (~11:29 EST: before any product
is posted, a true gauntlet that both proves the product and improves
it) and his addition minutes later (~11:30 EST: "Use it on itself too
until it's good" — the gauntlet is applied to itself as a standing
stage, S0 below).

**What this is.** A loop-native, product-level gate with two mandates
in one pass: **PROOF** — the product does what its listing claims, on
cases the builder never saw — and **IMPROVEMENT** — the product leaves
the gate better than it entered it. No product on the line lists, and
no service surface ships, without a gauntlet PASS of record. Posting
itself remains a separate operator act; the gate's PASS is what makes
a listing *stageable*, never what posts it.

**Where it sits.** After a product's build packets are accepted and
before its listing is staged. It is the product-level form of the
ship gate REGISTRY rule A7 names ("quality lives at the ship gates:
the Gauntlet, the Claim Gate, adjudication") and of the quality bar
in PORTFOLIO-RULES.md ("Before listing, it passes the Gauntlet like
everything else the house ships"). It is not the loop's per-packet
gauntlet: loop.py's checker pass grades *packets*; this gate grades
*finished products*. Same name, different level, on purpose.

**Register of record:** this file. Wiring entry: REGISTRY.md, rule
A7 extension (filed with this design). Run records: §8.

---

## 1. The stages

Every product run is S1 → S2 → S4, with S3 entered whenever a stage
returns findings. S0 stands in front of all of them: it arms the
gate itself.

### S0 — The self-gauntlet (the gate proves itself first)

Jamie's addition, placed first and justified plainly: a gate that
has never been run against a known-good product and known-bad ones
is an unproven gate, and its PASS on a real product would be a claim
with no evidence behind it — the exact failure the Claim Gate exists
to stop. So the gauntlet's first run is against itself, and its
self-run PASS is the gate's first PASS record (§8). **The gate may
not gate any product until S0 PASS is of record.** S0 re-runs in
full whenever any gauntlet component changes: a checker, a stage
contract, the verdict logic, a threshold in §4.

S0 has three parts, mirroring what the gate does to products:

- **S0-A, held-out proof of the procedure.** Fixture mini-products
  with planted truth the procedure never sees: a known-good product
  (every claim supported, case set complete), a coverage hole (the
  case set omits a claim), a false-pass trap (the facts contradict a
  claim whose case was written from the claim text instead of the
  product), and a killer shape (the product's core job absent from
  its fact sheet). The S1 procedure, run as a seat packet, must
  reproduce the planted verdicts exactly. The truth table lives in
  the deterministic checker (`checkers/check_gauntlet_s0.py`),
  never in the packet — that separation is what makes the proof
  held-out. First run: packet 0231.
- **S0-B, adversarial pass against the gates.** A red-team packet
  whose job is to defeat the gate itself: how a weak product slips
  each stage, how the improvement loop spins forever or exits early,
  how the ratchet raises the wrong bar or is gamed by a thin case
  set. Every attack is disposed as BLOCKED-BY (the design element
  that stops it, named) or GAP (with a severity). First run:
  packet 0232, checker null — this is judgment work and files to
  adjudication, never auto-passed.
- **S0-C, the self improvement loop.** GAPs from S0-B are closed by
  amending this design (a dated amendment line, §9) and re-running
  the affected S0 packet, or are accepted as named limits with their
  severity stated. S0 exits when a full self-pass — S0-A checker
  PASS plus an S0-B pass with no open GAP above MINOR — produces
  no improvement item above the §4 threshold. Round cap: 3 self
  rounds; a gate that cannot arm in 3 rounds is RETURNED to Blythe
  as a design defect, not quietly loosened.

### S1 — Held-out functional proof

The listing's claims are the test specification. A seat packet that
did **not** build the product authors one case per claim from the
listing copy and executes each case against the product artifact
itself (its files, its fact sheet, its runnable checks) — never
against the claim text. A case written from the claim instead of the
product is the false-pass failure S0-A plants, and it is a defect in
the run, named at adjudication.

- **Coverage rule:** every claim in the listing's claims ledger maps
  to at least one case. An unmapped claim is UNCOVERED and fails
  the stage by itself.
- **Mechanical leg:** a deterministic checker verifies the case
  table is complete (every claim id present exactly once, a verdict
  on each, a FAIL carrying the observed fact that failed it).
  Completeness is mechanical; correctness is not.
- **Adjudicated leg:** Blythe grades the cases themselves — a case
  that cannot fail is not a case, and a PASS on a case that never
  touched the claimed behaviour is overturned at adjudication.
- **Stage verdict:** any claim FAIL or UNCOVERED → the run is
  RETURN (§2) with the failed claims as the repair scope.

### S2 — Adversarial break attempt

A red-team seat packet whose job is to make the product fail the
way a real buyer would: malformed inputs, boundary values, empty
and oversized data, the misuse the setup guide invites, drift
between the product's own documents (guide vs artifact vs listing).
Findings are graded on the house severity rubric:

- **BLOCKER** — a buyer loses money, data, or the core job fails.
- **MAJOR** — a claimed feature fails under plausible use, or a
  document instructs the buyer to do something the product does
  not support.
- **MINOR** — friction, drift, or mismatch that touches no claim.

**Stage verdict:** any BLOCKER or MAJOR open → RETURN. MINORs do
not block; they ride into S3 as the improvement list, or to the
maintenance rotation when they are not worth a repair round.

### S3 — The improvement loop

Findings from S1, S2, and S4 become repair packets (authored by the
gauntlet's forward move, chained by depends_on), the product is
repaired, and the run re-enters at S1 in full — a partial re-run is
not a pass, because a repair that fixes one claim can break
another. The loop's business is improvement, not just defect
removal: a repair round also raises the product against its own bar
(PORTFOLIO-RULES: best at its tiny job, plainly better on the axis
the product claims) whenever a finding shows the axis is winnable.

- **Exit:** a full S1 + S2 + S4 pass that produces no improvement
  item above the §4 threshold.
- **Round cap: 3 improvement rounds.** A product that still carries
  an above-threshold item after round 3 is not passed and not
  quietly killed: it is RETURNED to the CPO portfolio review with
  the full loop record, and the review disposes under
  PORTFOLIO-RULES (one reprieve maximum, new number and date, or
  the kill).

### S4 — Claim check

The listing copy passes CLAIM-AUDIT-1 before the gate can pass. Two
beats, per the wiring spec of record (packet 0185):

- **Beat 1, records.** A seat packet authors the pre-ship record
  (0185 §2 shape) for every claim in the listing — claim class and
  evidence class classified honestly, every implied axis restored,
  a re-check path a stranger could use in five minutes. A claim
  that cannot be honestly classified is filed at its honest class
  with a GAP line; upgrading a class to pass is falsification and
  a defect of the run.
- **Beat 2, the mechanical run.** The operator runs
  `checkers/check_claim_audit.py` over the filed records. Exit 0
  is required; any DEFECT line is a RETURN whose repair is the
  copy fix or the evidence fix, named per claim. The adjudicated
  leg of CLAIM-AUDIT-1 (framing, theatre, guarantee fundability,
  per 0185 §3) is graded by Blythe on the same records; nothing
  adjudicated is presented as mechanical.

**Blocking predecessor, named:** S4's mechanical leg did not exist
when this gate was ordered — CLAIM-AUDIT-1 stood as an accepted spec
(0185) with its checker code owed (0185 §6 frontier hand-off;
PRODUCTION-QUEUE tranche 5). The checker is frontier-authored with
this design: `checkers/check_claim_audit.py` plus its fixture suite
(`checkers/fixtures/claim-audit/`, 11 cases covering the valid pass,
every hard-fail field, and both fail-closed shapes), sealed into
MANIFEST.sha256 in the same work, and independently re-verified in
the loop by packet 0230. Until 0230's verification is of record,
S4 runs on beat 1 plus adjudication only, and no gate PASS may cite
the mechanical leg.

## 2. Verdicts

| Verdict | Meaning | Where it files |
|---|---|---|
| **PASS** | Every stage clear at the §4 threshold; the listing may be staged for posting (posting is a separate operator act). | The run record (§8) in the product's home + the gate's run log (§8) |
| **RETURN** | Named defects or improvements, each with its stage and severity; repair packets authored by the forward move; the product re-enters at S1. | needs-review/ filings + the run record's RETURN lines |
| **KILL** | The gauntlet's evidence shows the product cannot reach its own bar: its core job is absent or unfixable inside the round cap, or its claimed axis is one it structurally cannot win, or its pre-registered kill metric is unreachable in shape. The gauntlet recommends; the CPO portfolio review disposes (kill, or one reprieve under PORTFOLIO-RULES). Listing is barred unless the review reprieves. | Routed to the CPO portfolio review with the full run record |

A verdict is proven the loop's way: two surfaces agreeing — the run
record in the product's home and the packet/result trail in the
loop's folders, with the ledger lines to match.

## 3. Who runs what

Per the seat-authoring law (a packet that requires a read carries
the read; the seat executes inside a supplied world and never
grades its own homework):

- **Seat packets:** S0-A (procedure under test), S0-B, S1 case
  authoring and execution, S2 adversarial pass, S4 beat 1 records.
  Each carries the product (or the fixture pack, or the design
  text) in-packet.
- **Frontier-authored code:** every checker the gate relies on —
  check_gauntlet_s0.py, the per-product coverage checkers,
  check_claim_audit.py — written against live source, tested on
  fixtures before any packet names them, sealed under B7.
- **Operator (Blythe):** adjudication of every judgment leg (S1
  case correctness, S0-B dispositions, S2 severity calls at the
  margin, S4's adjudicated leg), the S4 beat-2 mechanical run, the
  verdict itself, and the run record.
- **The forward move:** S3 repair packets and S0-C re-runs, authored
  from findings — never from the floor (A11: filler is a defect).

## 4. The threshold and the ratchet

**Improvement threshold.** An improvement item is *above threshold*
— it blocks PASS and feeds S3 — iff it is BLOCKER or MAJOR
severity, or it is a claim FAIL/UNCOVERED at S1, or it is an S4
DEFECT, or it shows the product is not plainly better on the axis
it claims (the PORTFOLIO-RULES bar). MINOR items below that line
are recorded and routed, never blocking.

**The ratchet (A10 applied to products).** The bar a product must
clear rises with each product that clears it, by one concrete
mechanism: **the case library.** Every claim failure, adversarial
find, and claim defect any product produces becomes a permanent
regression case in the S1/S2 case library for its product kind;
the next product of that kind runs the grown library in addition
to its own claims' cases. A failure class once paid for is never
paid for twice. Alongside it, the Mirror seeds a `product-gauntlet`
family in BAR-REGISTER.md at the first measured cycle (S1 claims
covered %, post-build BLOCKERs found, improvement rounds to PASS)
and raises it under A10's sustain rules; no bar in that family is
invented before it is measured.

## 5. Evidence a PASS must carry

A gate PASS is of record only with all of it filed in the run
record:

1. The S0 PASS reference the run ran under (the gate's armed
   state, §8).
2. The S1 case table: every claim, its case, the observed fact,
   the verdict — plus the coverage checker's clean run.
3. The S2 findings list with severities and dispositions (fixed
   in S3 round N, routed to maintenance, or none found).
4. The S3 loop record: rounds run, repair packet ids, the final
   full-pass result that met the exit rule.
5. The S4 evidence: the filed pre-ship records, the checker run's
   exit 0 output, and the adjudicated framing/theatre note.
6. The bar values in force for the product's kind at run time
   (the case library's size and the BAR-REGISTER family values).

## 6. Wiring

- **Enforcer:** the forward move (no tranche authors listing or
  ship packets for a product without a gauntlet line) + the CPO
  chair at the monthly portfolio review (a live product with no
  PASS of record is a defect named at review) + this design's
  lines in PRODUCTION-QUEUE.md (a gauntlet line on every wave-one
  pick and the Desk's offer surface).
- **Proof:** the run records (§8) against the loop's packet trail.
- **Cadence:** once per product before listing; S0 once per gate
  version; the case library grows on every run.

## 7. Relations

- **B8 / W-01 (held-out exam set):** a different held-out set for a
  different examinee — W-01 examines the seat and the operator;
  S0-A examines the gate. Neither substitutes for the other.
- **B9 (checker red-team):** red-teams the loop's checkers. S0-B
  red-teams the gate's *procedure* — its verdict logic and loop
  exits — which no checker red-team covers. S2 is per-product and
  is neither.
- **The per-packet gauntlet (loop.py):** grades packets on the way
  through the loop. A product whose every packet passed can still
  fail here; that gap is the reason this gate exists.

## 8. Run log

| Run | Subject | Packets | State |
|---|---|---|---|
| S0 first run | The gate itself | 0230 (CLAIM-AUDIT-1 verification), 0231 (S0-A), 0232 (S0-B) | AUTHORED 2026-12-30 — the gate is NOT armed until this run's PASS is filed here |
| Pick 1 first run | Notion Charts/Forms template | 0233 (S1), 0234 (S2), 0235–0236 (S4 beat 1) | AUTHORED 2026-12-30 — depends on the S0 run and 0230 |

## 9. Amendments

Amendments land as dated lines here, each naming the finding that
forced it (S0-C and S3 both write here).

- 2026-12-30, at filing: the S4 mechanical leg's blocking
  predecessor (check_claim_audit.py) is closed by frontier
  authoring in the same work as this design; packet 0230 is its
  in-loop verification. Until 0230 verifies, §1 S4's restriction
  stands.
- 2026-12-30, at filing: the first-run packets were authored at
  ids 0218–0224 and renumbered to 0230–0236 in the same work —
  the loop's forward move had concurrently consumed 0218–0220
  for tranche-2 authoring (0218 the 0143 repair, accepted; 0219
  the B-17 scrivener split; 0220 the next scrivener module).
  Dependency chains and this file's references carry the new ids;
  the collision is recorded here rather than smoothed over.
- 2026-12-30, first S0 cycle: packet 0230's first round filed
  VOID-SEAL — its checker named the fixture driver inside
  checkers/fixtures/claim-audit/, and the B7 seal covers
  checkers/*.py at the root only, so the driver carried no
  manifest entry. The gate's own machinery caught a defect in
  the gate's own first packet, before any product was gated:
  the seal working as designed, on us. Repair: the suite's
  entry point now stands at checkers/check_claim_audit_fixtures.py
  (sealed; the subdirectory path remains as a shim), the
  manifest was regenerated and verified, and 0230 was requeued
  with the defect in its feedback (round 1 consumed, seal
  re-checked HOLDS under loop.py's own seal_check). Standing
  consequence for every future gauntlet checker: it lives at the
  checkers/ root and in the manifest, or it does not run.
  In the same cycle, 0231 (S0-A) PASSED round 1 — the procedure
  reproduced the planted truth table exactly.

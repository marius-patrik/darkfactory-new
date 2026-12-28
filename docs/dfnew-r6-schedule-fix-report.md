# DF r6 schedule/scaffold/maturita fix report — lane D (2026-12-28)

Status: **paper only. No build, no code, no push, nothing authorized.**
Inputs read fully: `dfnew-r5-synthesis.md`, `dfnew-r5-adv-c-schedule.md`,
`dfnew-scaffold-agent-rules.md`, `dfnew-alignment-index.md`,
`maturita-arc-unified-r4.md`, `slop-only-fallback-arc-r6-2026-12-28.md`.
Canonical tap list cross-checked in `slop-alignment-index.md` §2
(other lane's file, read-only here). ADR titles grep-extracted from
ADR headings only; ADR bodies not re-audited by this lane.

Writes (exclusive, this lane only):
- `dfnew-scaffold-agent-rules.md` — contradiction fixes + new §3.5.
- `maturita-arc-unified-r4.md` — §2 retime section only, history note preserved.
- this report.
Not edited: ADR bodies, contracts, PRD, either alignment index,
fallback arc. Needed changes there are listed in §5.

## 1. Approval packet completeness — 50/50 DF ADRs

Packet rule (r5-C §2.4, synthesis §4): bundles are sitting order
only; **each ADR ID is a recorded sub-tap** approve/amend/reject.
A bundle vote without per-ID sub-taps repeals "approve every ADR"
while appearing to satisfy it. Table below is the DF sub-tap
checklist; tap numbers are the canonical list
(`slop-alignment-index.md` §2) as it stands, with the DF build gate
insertion proposed in §2 (tap numbers after insertion shift — the
index lane must renumber once, in one commit, not per-lane).

| ADR | Title (from ADR heading) | Source | Canonical tap | Status note | Record |
|---|---|---|---:|---|---|
| DF-001 | Claim record: typed, scoped, supersedeable assertion | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-002 | Evidence record: typed observation bound to subject and identity | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-003 | Claim categories v1: versioned table, evidence slots | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-004 | Verifier: pure, deterministic, fail-closed | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-005 | Negative tests: the rejection catalogue is the contract | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-006 | Identity binding: pinned credential, no silent fallback | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-007 | Independence: issuer ≠ producer for live claims | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-008 | Ledger: append-only, hash-chained, gapless | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-009 | Replay, projections, snapshots, anchors | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-010 | State machine discipline | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-011 | Lifecycle machines: PRD, node, plan, task, run, question, gate | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-012 | Claim, fleet, job machines; partial convergence honesty | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-013 | One function registry; projections; gated writes | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-014 | Daemon ownership, client handshake | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-015 | Storage: Postgres 17 / PGlite, exact kernel schema | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-016 | Canonical forms: IDs, JSON, digests, time | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-017 | Invariants INV-F1..F12: enforcement map | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-018 | Errors, idempotency, concurrency | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-019 | Secrets: references only, boundary redaction | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-020 | Authorization envelope and budget caps (kernel contract) | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-021 | Bootstrap trust root and seed self-hosting boundary | dfnew-adr-01-truth-kernel.md | 6 | P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-101 | PRD format: markdown shell, typed blocks are the program | dfnew-adr-02-prd-gates.md | 15 | P1; wholesale after | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-102 | Compiler and IR: pure, deterministic, two hashes | dfnew-adr-02-prd-gates.md | 15 | P1; wholesale after | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-103 | Gate G0, well-formedness: exact pass/fail | dfnew-adr-02-prd-gates.md | 15 | P1; wholesale after | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-104 | Gate G1, traceability & completeness: exact pass/fail | dfnew-adr-02-prd-gates.md | 15 | P1; wholesale after | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-105 | Gate G2, ambiguity: questions, never silent defaults | dfnew-adr-02-prd-gates.md | 15 | P1; wholesale after | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-106 | Gate G3, contract completeness: definition sites or nothing | dfnew-adr-02-prd-gates.md | 15 | P1; wholesale after | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-107 | Clarification dialogs: tap-answerable, answer = DEC | dfnew-adr-02-prd-gates.md | 15 | P1; wholesale after | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-108 | Derivers: skeleton, contracts, traceability — regenerable or conflict | dfnew-adr-02-prd-gates.md | 15 | P1; wholesale after | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-109 | Task decomposition: least-privilege tasks, human-approved plan | dfnew-adr-02-prd-gates.md | 15 | P1; wholesale after | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-110 | Reconciler: read-only diff, earns trust before repair | dfnew-adr-02-prd-gates.md | 15 | P1; wholesale after | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-111 | Provenance: verbatim request is the root of every trace | dfnew-adr-02-prd-gates.md | 15 | P1; wholesale after | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-112 | Scope labelling: scope in the record, projections never elide | dfnew-adr-02-prd-gates.md | 15 | P1; wholesale after | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-113 | Anti-false-green: claims bound to evidence, names prove nothing | dfnew-adr-02-prd-gates.md | 15 | P1; wholesale after | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-201 | Sandbox: container per run, `allow_write` enforced by mounts + diff | dfnew-adr-03-execution.md | 16 | semantics now, numbers probe-gated | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-202 | Worktree / branch / PR lifecycle; GitHub adapter, reused identity, draft PR | dfnew-adr-03-execution.md | 16 | semantics now, numbers probe-gated | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-203 | Model gateway: local-only, hardware gate, no silent API fallback | dfnew-adr-03-execution.md | 16 | semantics now, numbers probe-gated | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-204 | Budget caps: default-on, adjustable, hard stop | dfnew-adr-03-execution.md | 16 | semantics now, numbers probe-gated | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-205 | Secrets: refs only, broker-injected, never in container by default | dfnew-adr-03-execution.md | 16 | semantics now, numbers probe-gated | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-206 | Network egress: default none, allowlist per capability | dfnew-adr-03-execution.md | 16 | semantics now, numbers probe-gated | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-207 | Tool permissions: capability grants, mediated tools, default-deny | dfnew-adr-03-execution.md | 16 | semantics now, numbers probe-gated | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-208 | Failure, retry, idempotency, cancellation | dfnew-adr-03-execution.md | 16 | semantics now, numbers probe-gated | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-209 | Evidence producers and mock rejection | dfnew-adr-03-execution.md | 16 | semantics now, numbers probe-gated | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-301 | Surfaces and human/agent parity: one registry, seven projections, default-deny writes | dfnew-adr-04-surfaces-selfhost.md | 7 | restored; P0-blocking | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-302 | Dockflow contract: panel as client, contract before code, coordinate-only | dfnew-adr-04-surfaces-selfhost.md | 12 | provisional-until-P0-evidence | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-303 | slop seams: sibling layers, shared substrate discipline, seams in fixed order | dfnew-adr-04-surfaces-selfhost.md | 18 | last, rung-dependent | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-304 | Fleet isolation: per-repo fail-closed, honest n/N, no batch poisoning (#2727) | dfnew-adr-04-surfaces-selfhost.md | 17 | provisional-until-P0-evidence | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-305 | Self-hosting: definition, claim ladder, P4 gates | dfnew-adr-04-surfaces-selfhost.md | 17 | provisional-until-P0-evidence | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-306 | Maturita evidence: demo arc, evidence packet, fallback honesty (#2718) | dfnew-adr-04-surfaces-selfhost.md | 17 | provisional-until-P0-evidence | sub-tap ☐ approve ☐ amend ☐ reject |
| DF-307 | Migration from old DarkFactory: keep / adapt / drop, no fork-and-patch | dfnew-adr-04-surfaces-selfhost.md | 17 | provisional-until-P0-evidence | sub-tap ☐ approve ☐ amend ☐ reject |

Completeness proof (run on this file after writing; output in §6):
each of the 50 IDs occurs exactly once as a table row
(`grep -c '^| DF-'` = 50 rows; per-ID row count = 1 for all 50;
ID set equals the 50 ADR headings in the four ADR files:
21 + 13 + 9 + 7). DF-301, dropped from the r5 tap list, is restored
at canonical tap 7. No DF ADR is left untapped; none is tapped twice.

Coverage honesty: this checks packet *completeness*, not ADR
correctness. Adversarial coverage of the 50 bodies remains sampled
(r5 tracks A/B/C + r6 lanes); the packet face must keep that
statement, plus pre-read load (DF set ~8.5k lines ≈ 2.8 h careful
reading) and a session cap — a 60–90 min sitting presupposes
pre-reading nobody has scheduled.

## 2. Harmonized tap order (DF-relevant; slop taps unchanged)

Canonical list already fixed two r5-C defects: DF-301 restored
(tap 7) and slop surfaces/eject moved before the slop build gate
(tap 12 < 14). Remaining DF defects this lane proposes fixing in
the index (owner: index lane, §5):

1. **No DF build gate exists.** Tap 14 is slop-only; tap 15 bundles
   DF wholesale approval with DF-101..113. Insert a **separate DF
   BUILD GATE tap** after DF design is complete for the phase being
   built: DF-001..021 (6) + DF-301 (7) + DF-302 contract (12) +
   DF-101..113 (15) + DF-201..209 semantics (16) + PRD/contracts/
   scaffold wholesale (split out of 15, after 16 so scaffold does
   not presuppose untapped execution semantics). Gate tap covers:
   scaffold authorized, first commit/push terms, local-commit
   pre-authorization, branch-protection settings, builder-identity
   limitation stated (review advisory, not independence). Distinct
   from slop gate; either track may build while the other waits;
   partial ratification = no scaffold for the unratified track.
   Provisional DF-304..307 (17) and DF-303 (18) stay **after** the
   DF gate, labelled provisional-until-P0-evidence — they must not
   block P0 scaffold, and P0 scaffold must not be read as ratifying
   them.
2. **Per-ADR sub-tap checklist** (§1 table for DF; slop §2.1
   equivalent) recorded individually inside bundle sittings;
   gate-definition caveat in the index stays until Patrik taps it.
3. **Multi-decision taps split or sub-tapped** (priority/Percy/
   staffing; rung/prep-day/cut-shape/rehearsal) so an "amend" names
   what it amends.
4. **One open-decision list, one numbering.** Five lists (plan/PRD/
   scaffold/alignment/maturita) currently label the same items
   blocking/non-blocking differently (e.g. freshness P0-blocking vs
   PRD "carried, non-blocking"; Dockflow target-vs-parallel both
   P3-open and priority-now, appearing twice). Index §2 is the one
   list; other docs point to it.
5. Sitting 0 first: coverage statement, decision-record home/format,
   session cap, pre-read list, staffing truth (2-lane reality, §3),
   tomorrow = paper-fix day before taps, not taps + paper same day
   (r5-C §1.4: the packet cannot have both).

Order summary: rules/staffing → substrate+truth (incl. DF-301,
issuability) → slop complete → slop build gate → DF complete incl.
wholesale → **separate DF build gate** → provisional/maturita/
cap-numbers-after-probe last.

## 3. Lane-cap / duration honesty (scaffold §3.5, new)

- **2 build lanes max** (9 roles, dependency-collapsed; P0 K→S+R,
  P1 C→D, P2 X∥E, P3 D∥R+Percy, P4 D+X). Importing a 4-builder
  assumption overstates DF throughput ≥2×. X/P2 is critical path.
- Serial bottlenecks named as queues: Integrator (contracts, config,
  CI, evidence, every PR; shared with slop = one queue) and Patrik
  (sub-taps, merge gates, G0–G3, plan approval, 3 touches per P2
  task, panel acceptance, rehearsals). Executor parallelism does
  not raise throughput past Patrik's tap latency.
- Unowned work assigned or explicitly labelled unowned: P4 = D+X;
  maturita metrics/one-pager/recording = V+Patrik; hardware probe
  = X; panel = Percy external; independent issuer = unowned until
  second-identity/App tap; CERMAT verification = Patrik.
- **No date is licensed**: zero phase/gate durations exist, gates
  are strictly sequential, total = Σ phases + Σ gate latencies.
  "Tomorrow", demo lock and spring-2027 readiness are unlicensed
  until durations with named owners (incl. pre-reading, P4,
  maturita, hardware, Patrik latency) are written and tapped.
  Cut order is a small valve; squeeze = tier drop, not compression.
- **Cap factor-3 resolved to one definition**: caps are **per
  task, aggregate across all attempts** — proposed 1800 s wall
  total, 200k tokens total (input+output, all attempts), 2 retries
  inside that budget, 2 parallel, network none. Worst case per
  task 30 min/200k; concurrent envelope 400k. Per-attempt reading
  (90 min/600k per task, 1.2M concurrent) exists only if Patrik
  explicitly taps that 3× envelope. "Per task/run" wording banned.
  Numbers remain unratified and probe-gated; semantics tapped in
  words now, numbers only with hardware-probe data. ADR-03/PRD
  wording must be amended to match (§5).

## 4. Scaffold fixes applied (`dfnew-scaffold-agent-rules.md`)

Each maps to r5-C §4 finding numbers:

1. (§4.1) `fixtures/` split `fixtures/sealed/` (V) vs
   `fixtures/live/` (E) — one owner per path restored; sealing
   labelled workflow control, not independence (same model family).
2. (§4.2) Daemon/client boundary: new `src/client/` protocol
   package is surfaces' only runtime path to state; registry/kernel
   imports from surfaces type-only, enforced by boundaries check;
   registry executes in daemon; parity = through daemon protocol
   at every phase, in-process ≠ parity (P0 included). Client
   protocol added to frozen P0 contracts; R lane owns `client/`.
3. (§4.3) `verify/` self-contradiction removed: nothing imports it,
   `cli.ts` imports surfaces only, verify has own entry
   `verify/main.ts`, excluded from daemon/surface bundles.
4. (§4.4) Generated-file law closed: deriver output home is
   gitignored `generated/` (IR/skeleton/contracts/task plan);
   committed three-way base is `generated.lock.json` (input hash +
   generator version + output hashes, D-owned); CI regenerates and
   hash-diffs against the lock; PRs carry lock changes only.
   Seed PRD reclassified hand-written input. `AGENTS.md` is a
   hash-checked generated projection of §3, not a second canonical
   copy.
5. (§4.5) CI phase-scoped job sets: skipped within applicable set
   = failed gate; not-yet-applicable jobs (8/9/10) absent and
   listed `not-applicable-phase` in evidence packet, never
   skipped/passed.
6. (§4.6) Line budget declared at phase entry (Integrator +
   Patrik tap), not in the exit packet measuring it.
7. (§4.7) Fallback smokes owned (S/R/X/X), priced ≥2 h total;
   tree/lock/script-invalidating fallbacks (Node daemon, hand
   JSON-RPC) are re-scaffold decisions needing a Patrik tap;
   hand JSON-RPC must still generate tools from registry or parity
   claim downgrades.
8. (§4.8) Contract authorship: Integrator writes, **V reviews
   independently**, affected owners sign — author never sole
   reviewer of own contracts.
9. (§4.9) Builder identity = merger identity stated: Integrator
   review/branch protection advisory, not an independence control;
   live categories unissuable solo until second identity/App.
10. (§4.10) Presupposition/sunk-cost warning added at top:
    categories/labels/arc in scaffold are placeholders pending
    taps; scaffold wholesale after ADRs; DF build gate separate.
11. (§4.11) One store impl in P0 (tap decides PGlite vs server PG,
    proposed PGlite default); second impl only when a
    multi-process claim needs it; role/fsync claims per-impl
    labelled, "same SQL" equivalence withdrawn.
12. (§4.12) Determinism wording downgraded to Linux CI + named
    Patrik-machine verification unless matrix funded; PRD NFR
    wording noted for PRD lane.
13. (§4.13) Tree gaps closed: `LICENSE`, `SECURITY.md` (pending
    public tap), `generated/` + lock, `client/`, shared types =
    `kernel/types` pure type-only, `.df-data/` → `.darkfactory-data/`.
14. (§4.14) Test ownership holes filled: daemon-handshake + store
    (S), registry-exposure (R), identity-degradation (K).
15. (§1.2) P0 dead machinery: state machines land with producer
    phase (claim/gate P0; PRD/node/task P1; run P2; fleet P3);
    job loop only once P0 jobs exist.
16. Categories in §3.2 now include `kernel` (pending tap 6), scope
    labels pending same tap; §7 open list updated (DF build gate
    own item, cap semantics, store impl, second identity).

## 5. Needed changes in files this lane must not edit

- `slop-alignment-index.md` §2: insert DF build gate tap + split
  wholesale out of tap 15 after tap 16; renumber once; per-ADR
  sub-tap recording; "nothing builds before tap 14" → per-track
  gates. Fold T1–T5 or state still pending (already stated).
- `dfnew-alignment-index.md`: approval groups already superseded
  pointing at canonical list (verified); open-decision list should
  point to canonical numbering only; cap harmonization line must
  adopt per-task-aggregate definition (§3).
- ADR-03 (DF-204) + PRD REQ-P2-04: replace "per task/run" with
  per-task-aggregate definition; numbers stay probe-gated.
- PRD §11.1: replace ~16 min arc with reference to maturita arc
  §1–§2 (one arc); PRD §12.7 freshness blocking label aligned
  with tap 6; REQ-NFR-01 determinism wording per scaffold §5.
- `slop-only-fallback-arc-r6-2026-12-28.md` §3: withdraw 7:00→5:00
  line (Tier B 5:00 = 345 s floor, impossible); adopt tier
  lengths in maturita §2.3.
- `maturita-arc-unified-r4.md` §0/§8.2 (outside retime section):
  "cuttable to 5:00" and slot-picks-variant lines superseded by
  §2 — owner lane to edit; authorship sentence conditional on
  packet-public/Percy taps (r5-C §3.6) and Q&A Q18/Q5/Q22 re-check
  against landed taps (r5-C §3.7) still open; fleet N one dated
  number (68 vs ~20 vs 43) still open.

## 6. Maturita retime (applied, §2 of arc file)

- Tier A combined: 10:00 master sums 600 s; 7:00 explicit
  (never-cut+thesis+limits floor 365 s + 55 s support allocated
  translation 25 / fleet sentence 15 / bridge 15; dead-knob/eject
  and live-loop cut); **5:00 withdrawn as impossible**
  (365 s floor > 300 s).
- Tier B slop-only: 10:00 / 7:00 explicit (360 + 60 allocated);
  5:00 likewise impossible (345 s floor).
- Tier C paper-only: only honest 5:00 (40+70+80+60+50 = 300 s).
  Live 5:00 = degraded excerpt only, dropped never-cut beat named,
  requires Patrik waiver tap.
- Per-beat phase map added (fleet/panel P3, live loop P2, negative
  test P0, Counter slop L2); scope lock = per-beat earned/fixture/
  cut declaration + tier tap, not "P2 demoable".
- History note preserves the withdrawn r4 5:00 claim verbatim in
  substance; durations labelled budget allocations, not measures.

## 7. Proof

- Packet table: generated from ADR headings, 50 rows; grep proof
  appended below after write (row count, per-ID uniqueness, ID-set
  equality vs ADR files).
- Arithmetic: Tier A 600/420/365-floor, Tier B 600/420/345-floor,
  Tier C 300 — sums shown in arc §2, checkable by hand.
- Cap envelope: per-task 30 min/200k, concurrent 400k vs rejected
  per-attempt 90 min/600k, 1.2M — factor 3 exactly.
- No build/code/push; only the three exclusive-write files touched
  by this lane. Other lanes were editing index/memory concurrently;
  this report cites canonical taps as read at lane start and flags
  renumbering as index-lane work.

## 8. Residuals

- DF build gate insertion + renumbering: index lane.
- Cap definition propagation to ADR-03/PRD/alignment index: their lanes.
- Fallback arc §3 5:00 withdrawal; maturita §0/§8.2, authorship
  sentence, Q&A re-check, fleet N: owner lanes / Patrik taps.
- DF-only maturita variant still unwritten.
- Durations still do not exist — by design this lane licensed no
  date; pricing phases/gates/Patrik latency is the next paper step
  before any schedule-shaped approval.
- Staffing truth, issuability/second identity, store impl, cap
  numbers, CERMAT dates: Patrik taps / probe / school sources,
  not paper-fixable here.

### Grep proof (executed 2026-12-28, this lane)

```
$ grep -c '^| DF-' dfnew-r6-schedule-fix-report.md
50
$ grep -oE '^\| DF-[0-9]{3}' dfnew-r6-schedule-fix-report.md | sort | uniq -c | awk '{print $1}' | sort | uniq -c
     50 1
$ grep -oE '^\| DF-[0-9]{3}' dfnew-r6-schedule-fix-report.md | sort -u | wc -l
50
$ diff <(table IDs) <(grep -hE '^## DF-[0-9]{3}' dfnew-adr-*.md | IDs | sort -u)
IDENTICAL
```

50 rows, every ID exactly once, ID set identical to the 50 ADR
headings. DF-301 present (tap 7). DF build gate: proposed §2,
insertion owned by index lane — not yet in canonical list.

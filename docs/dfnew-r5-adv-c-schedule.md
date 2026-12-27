# DF adversarial track C — schedule / maturita / scaffold (r5)

Status: **paper audit only. No build, no push, nothing authorized.**
Sources read (only these six, per assignment):
`dfnew-alignment-index.md` (58), `dfnew-scaffold-agent-rules.md` (468),
`dfnew-prd.md` (757), `maturita-arc-unified-r4.md` (426),
`darkfactory-new-plan-2026-12-27.md` (336),
`slop-approval-packet-r5-2026-12-27-2346.md` (262). Total 2,307 lines.
Coverage limit: ADR bodies, contracts, slop index/ADRs, r2/r3/r4 sources
were **not** re-read; claims about them are as reported by the six above,
chiefly r5. Where r5 already found a defect, this track only adds
arithmetic or a contradiction r5 missed — marked (new).

Headline: the design documents are internally honest about evidence and
dishonest-by-omission about time. **No DF document contains a single
duration.** Phases are strictly gated P0→P4, parallelism caps at two
build lanes, one integrator and Patrik are serial bottlenecks in every
phase, P4 and maturita work have no owner lane, the approval packet's
tap list silently drops DF-301 and the DF build gate, and the maturita
5:00 variant is arithmetically impossible without cutting never-cut
beats. None of this is fatal; all of it must be priced before Patrik is
asked to approve a schedule-shaped promise.

---

## 1. Staffing / schedule arithmetic

### 1.1 Lane count vs actual parallelism (scaffold §3.1)

Nine roles exist (K, S, R, C, D, X, E, V, Integrator), but dependency
order collapses them:

| Phase | Sequence as written | Peak concurrent | Serial head |
|---|---|---:|---|
| P0 | K first (contracts+negative tests), *then* S+R, V throughout | S+R+V+Integrator = 4 roles, **2 build lanes** | K alone |
| P1 | C, *then* D (needs IR contract), V parallel | 3 roles, **1 build lane** at a time | C, then D |
| P2 | X ∥ E after task-plan contract locked | 4 roles, 2 build lanes | contract lock (Integrator) |
| P3 | D (fleet) ∥ R (panel contract); panel itself Percy-side | 4 roles + external Percy | Percy, unstaffed here |
| P4 | **no lane assigned anywhere** | — | unowned |

Consequences:

- "Max parallel" is structurally **2 build lanes**, never 4 builders.
  Any schedule importing slop's 4-builder assumption (r5 §2.4) into DF
  overstates throughput ≥2× before integration cost.
- Lane load is wildly unbalanced in P2: X owns executor + models +
  github + sandbox tests (3 packages, the security surface); E owns 4
  evidence producers + live fixtures. X is the critical path wearing a
  parallel costume.
- **Integrator is a single point of serialization**: writes cli.ts,
  package.json, tsconfig, .github/, .gitleaks.toml, scripts/, AGENTS.md,
  evidence/; authors all frozen contracts (§2.1); reviews every PR;
  enforces path scope. Every lane's output passes through one agent.
  If the same integrator also serves slop (r5 §2.4: same
  integrator/checkpoints), DF and slop are not parallel tracks at all —
  they are one queue with two labels.
- **Patrik is the other serial bottleneck, unpriced everywhere**:
  80 approval decisions (§2), per-phase merge gates, G0–G3 question
  answers, plan approval (REQ-P1-09), per-issue two human gates + merge
  in P2 (REQ-P2-05/06 = **3 Patrik touches per factory task**), panel
  live acceptance (REQ-P3-08), rehearsals. Cap "2 parallel" executor
  runs is meaningless if both runs queue on the same human gate; factory
  throughput = Patrik's tap latency, which no document estimates.
- **Unowned work** (no lane, no phase): P4 self-hosting loop; maturita
  metrics mining (§3.1 of arc: GitHub/Actions history), one-pager
  generator, recording, rehearsal; s002 hardware diagnosis/repair;
  CERMAT/school verification; independent issuer for live claims
  (INV-F5 — E produces, nobody is named to issue); Dockflow panel
  implementation (Percy, coordinate-only). Unowned ≠ free; it defaults
  to Patrik or the integrator, i.e. to the two bottlenecks.

### 1.2 Phase-gate arithmetic: no durations ⇒ no date is licensed

- Gates are strictly sequential (plan §10, PRD §8.2, scaffold §6):
  P1 cannot start on P0 prose, etc. Total time = sum of five phase
  durations + five gate/merge latencies. **Zero of those ten numbers
  exists in any of the six documents.** Therefore every date-shaped
  statement downstream (demo lock, "tomorrow", spring-2027 readiness)
  is unlicensed arithmetic — not pessimistic, not optimistic, absent.
- Cut order (PRD §8.3) is the only squeeze valve and it is small:
  5 cuttable items, of which 2 are P3 polish; the never-cut list
  (verifier, category table, negative tests, ledger+replay, scope
  labelling, identity, sandbox, caps) is essentially all of P0 plus
  P2's core. If the schedule squeezes, there is almost nothing legal
  to cut — the plan's real answer to squeeze is "dates dead", which
  collides with the one date that is not dead: the defense (§3).
- P0 is not minimal, which inflates the first gate: daemon + kernel +
  ledger + **two** store implementations (PGlite and PG) + registry +
  CLI/API/MCP projections + verify harness + 8 applicable CI jobs +
  state machines for all 7 object types (PRD/node/task/run/claim/gate/
  fleet — four of which have no producer until P1–P3) + SKIP LOCKED
  job loop with no jobs until P2. "Kernel small enough to trust"
  (plan §0) vs this inventory: P0 as scaffolded is a platform, and its
  duration will price like one. Dead-until-P2 machinery in P0 also
  contradicts scaffold's own "folder created in its phase, not stubbed
  early" rule (§4.2 below).

### 1.3 Cap arithmetic ambiguity (factor-3 envelope)

Harmonized caps (alignment index): 1800s, 200k total tokens, 2 retries,
2 parallel. PRD REQ-P2-04 says caps are "per task/run" — the slash is
a 3× ambiguity (new):

- If per **run**: one task = initial + 2 retries = 3 × 1800s =
  **90 min wall**, 3 × 200k = 600k tokens; 2 parallel tasks ⇒ 1.2M-token
  concurrent envelope.
- If per **task**: 30 min, 200k, retries cannibalize the same budget —
  a task that fails twice at minute 14 has 2 minutes for attempt three,
  making "2 retries" decorative.
- r5 §2.7 already shows 1800s × 20 tok/s = 36k output max, so the 200k
  cap cannot bind on output; whether it binds on input re-sends is
  undefined. Until hardware throughput is measured (s002 no-POST,
  desktop/Mac unqualified), P2 task duration is bounded only by the cap
  itself: worst case every task costs 90 minutes and a depends_on chain
  of n tasks costs 1.5n hours. No task-count estimate exists either
  (deriver output size unknown until P1), so P2 duration is a product
  of two unknowns. Approving cap numbers before the hardware probe
  (r5 tap 15 correctly defers numbers) must also defer any P2 date.

### 1.4 Tomorrow arithmetic (2026-12-28) does not close (new)

r5 §3 lists 8 paper items that "must still improve before
can't-do-better", including applying substrate annex C1–C8 across four
contract sections, computing fixture digests, drafting four amendment
sets, writing a fallback arc, and an independent adversarial pass on
the merged packet. r5 §4 then proposes tomorrow = taps on bundles 0–3
(60–90 min) + annex application + spikes + fixtures + maturita paper
rehearsal. But taps **are** the presentation §3 says is not ready.
Either §3's eight items happen tonight (unpriced, after a 23:46 packet,
by the same lanes whose fatigue r5 §2.4 flags), or tomorrow is §3 day
and taps move a day later. The packet cannot have both. Honest
tomorrow = §3 items 1–7 + this adversarial pass (item 8, partially —
track C covers schedule/maturita/scaffold only), taps the day after.
That is still maturita-supporting work; it is not approval.

Reading load, also unbudgeted: DF alignment set is 8,464 lines
(index arithmetic verified: 757+1052+2216+1318+1234+989+468+430).
Careful reading at ~50 lines/min ≈ 2.8 hours for DF alone, before slop,
before discussion. A 60–90 min tap sitting presupposes pre-reading that
nobody has scheduled — for an ADHD operator, at midnight, the pre-read
is the schedule.

---

## 2. Approval packet readiness

r5's verdict (not ready) is correct and, if anything, generous. New
findings beyond r5 §2–§3:

1. **DF-301 is missing from the tap list** (new). r5 §5 taps cover
   DF-001..021 (tap 6), DF-302 (13), DF-101..113 (14), DF-201..209
   (15), DF-304..307 (16), DF-303 (17) = 49 of 50. DF-301 (core/
   daemon/storage, per r5 §1 table) appears in no tap. Tap 7 approves
   *slop* ADR-00/03.5; a reader could mistake it for DF-301. Patrik
   would finish the sitting having never approved the DF state-ownership
   ADR — the one scaffold §1 calls "decided before P0 code".
2. **There is no DF build gate** (new). Tap 12 authorizes slop scaffold.
   No tap authorizes DF scaffold, first commit, local-commit
   pre-authorization, or branch-protection settings — all Patrik gates
   per scaffold §3.3/§7.2. Alignment index approval step 6 ("PRD +
   contracts + scaffold wholesale after ADRs") also has no tap: r5 tap
   11 freezes *slop* contract amendments only. DF build authorization
   would be inferred from tap 6 by whoever is eager — exactly the
   inherited-approval failure the gate exists to prevent.
3. **Build gate precedes a dependency** (new). Tap 12 (slop build)
   comes before tap 13, which includes ADR-04.2 **GUI floor** — and
   GUI is one of the three committed L2 surfaces. Scaffold authorized
   before the GUI floor is approved means either scaffold waits anyway
   (gate is theatre) or GUI rework is baked in. r5 §5 claims the gate
   sits "after everything it depends on"; tap 13 falsifies that.
   Likewise maturita (tap 19) and Dockflow target (tap 20) postdate
   the build they scope.
4. **Bundling vs "approve every ADR"** (new framing). Alignment index
   impasse: "Patrik approving ADRs one by one". r5 tap 6 bundles 21
   ADRs into one approve/amend/reject; tap 14 bundles 13; tap 15
   bundles 9 with numbers explicitly removed. A bundle tap with one
   amendable sub-decision forces reject-all or swallow-it. Bundles are
   a fine *sitting order*; as single votes they repeal the every-ADR
   gate while appearing to satisfy it. Fix in §5: sub-tap checklist
   per ADR ID inside each bundle, recorded individually.
5. **Multi-decision taps hide reject granularity**: tap 1 = priority +
   Percy + builder count; tap 3 = rung + prep day + cut shape +
   midpoint + rehearsal booking. An "amend" on tap 1 does not say which
   third was amended. Split or sub-tap.
6. **Blocking classification contradicts itself across docs** (new):
   freshness windows are alignment open-decision #1, P0-blocking;
   PRD §12.7 lists freshness as "carried, non-blocking". Both cannot
   be presented. Similarly Dockflow target-vs-parallel is "P3, already
   open" (alignment) but priority-now (maturita §8.6, r5 tap 1/20 —
   appearing twice in one list, another symptom). Scaffold §7.2 build
   go/branch protection appears in no other doc's open list. Five open-
   decision lists (plan 6, PRD 7, scaffold 7, alignment 8, maturita 6)
   with overlapping items under different numbers and different
   blocking labels is itself a presentation defect: Patrik cannot tell
   what blocks what. One list, one numbering (§5).
7. **Coverage honesty**: r5 read 5 docs, not the 78 ADR bodies; this
   track read 6, overlapping partially. Combined adversarial coverage
   of the 80 decisions is still sampled, not complete. r5 §3.8
   (independent pass on merged packet) remains only partially
   discharged by tracks like this one. Presenting "can't do better"
   requires stating this coverage on the packet's face, per standing
   memory-coverage rule — r5 does; any successor packet must keep it.
8. **Tap sitting estimate is incomplete**: 60–90 min for bundles 0–3,
   no total for 20 taps, no pre-read budget (§1.4), no fatigue/ADHD
   session cap, no decision-record format or home (which index records
   DF taps? slop taps? supersession mechanics per track?). A sitting
   that runs 4 hours by drift will produce approvals whose quality
   nobody would defend.

What r5 got right and this track endorses: not-ready verdict; §3
bounded paper list; tomorrow = decision/annex/spike day, not build;
parallel slop+DF build falsifies both; caps unnumbered until hardware
probe; P3/P4 ADRs provisional until P0 evidence.

---

## 3. Maturita honesty

The arc's honesty machinery (claim ladder, limitations-first, failure
rule, recorded-reality fallback) is genuinely strong. The arithmetic
and phase-mapping underneath it are not.

1. **5:00 variant is impossible as written** (new). Never-cut beats:
   lie 0:50–2:10 (80s) + negative test 2:10–3:40 (90s) + Counter
   4:20–6:00 (100s) = 270s. Limits floor 45s ⇒ 315s > 300s, **before**
   thesis/authorship/rung declaration (0:00–0:50) and before any
   translation/fleet/eject screenshot narration. §2.3's 5:00 cut order
   cannot be executed without cutting a never-cut beat or the limits —
   the two things the document forbids. Either re-time beats (measure
   in rehearsal, then re-cut) or withdraw the 5:00 claim. The 7:00
   variant barely closes: 50+80+90+100+45 = 365s, leaving 55s for
   everything else — feasible only if rehearsal timings hold exactly.
2. **Two canonical arcs with different lengths** (new). PRD §11.1 arc
   sums to 1+2+1+3+2+5+2 = **16 min** (labelled ~15); maturita r4
   master is 10:00. r4 claims to supersede DF-306/slop arcs; PRD was
   not updated. An examiner-facing script and the product PRD
   disagreeing by 60% on demo length is a rehearsal-time ambush.
   One arc, PRD §11 replaced by reference.
3. **Arc requires P3, lock decision framed as P2** (new). Beats:
   negative test = P0; fleet n/N = **P3** (REQ-P3-01/02); live loop =
   P2; Dockflow panel = P3. But plan §9.6 / scaffold §7.7 / maturita
   §8.3 all frame the lock as "when P2 must be demoable". At P2 the
   fleet beat has no honest source — script shows an n/N report with
   no fixture label (only the panel beat has fixture labelling).
   Related slip: cut note "fleet ✂first if dfnew <P1" should read <P3;
   at P1/P2 fleet is equally absent. Fix: lock decision names phase
   per beat; fleet beat gets fixture-labelling variant or moves to
   recorded-only until P3 gate evidence exists.
4. **Never-cut beats require both systems** (extends r5 §2.8). Counter
   parity (never-cut) needs slop L2; negative test (never-cut) needs
   DF P0. If only one system exists at defense, a never-cut beat is
   missing and the script has no pre-written single-system variant —
   PRD §11 is an accidental DF-only arc but at 16 min, unreconciled
   (finding 2). Pre-write DF-only and slop-only arcs at 10/7 min with
   their own never-cut sets; choosing between them at scope lock is
   then a tap, not a rewrite under deadline.
5. **Script lines assert unbuilt facts without variants.** Say-lines
   state "jeden daemon, jeden ledger", refusal codes, eject results
   as fact. Claim-ladder rule says wording changes same commit when
   rung slips, but no alternate lines exist per rung/phase (except
   panel fixture). Rehearsing assertive lines for months trains
   overclaim; variants must be written before rehearsal, not after
   slippage.
6. **Authorship sentence may be false as drafted** (new). „…historie
   commitů a důkazů je veřejná" — but evidence-packet public/private
   split is undecided (arc §8.5), recording hosting defaults private
   (§5.1), slop repo does not exist yet, and Dockflow is Percy's work,
   unmentioned in the sentence. If the panel is shown, Percy must be
   named; if the packet is private, "veřejná" must go. Sentence is
   approved at rehearsal per arc §0 — good — but the draft should not
   be rehearsed verbatim until those taps land.
7. **Q&A answers overclaim vs design** (new). Q18 (prompt injection)
   answers with "credential separation" — but identity is *reused*
   (full existing token scope, r5 §2.6/B3) and MCP stored-injection is
   unaddressed. Q5/Q22 answers assume panel-last-by-design while
   priority reality (Dockflow-first ratified) may invert it. Q&A bank
   must be re-checked against whichever taps land; an answer describing
   a control that doesn't exist re-commits #2718 verbally.
8. **Metrics work is unowned and unpriced** (§1.1): §3.1 mining,
   §3.3 targets (1,000 parity cases/3,000 executions, 10k trap corpus,
   100 coercion attacks — collection runtime unknown), generated
   one-pager (generator doesn't exist; V lane owns docs, not tooling),
   2× clean rehearsals + network-disabled run + 10:00 and 7:00
   recordings = ≥4 full arc executions plus failure retakes. Also
   fleet N is inconsistent across docs: 68 repos (arc §3.1 scale line)
   vs ~20-repo fleet (plan P3 gate, PRD REQ-NFR-06) vs 43 total repos
   post-consolidation. Which N is on screen must be one dated number.
9. **Fallback recording spec assumes success exists to record.**
   §5.1 requires full-arc recordings at lock; if the live loop never
   succeeds, no honest full-arc recording can exist (plan §6: recorded
   real run + failure record). Chapter-markers mitigate, but spec
   should state the partial-recording variant explicitly so lock day
   doesn't pressure anyone into staging.
10. **Unknowns remain unknowns**: defense date/format/slot, subjects,
    submission deadline, supervisor appendix — all unverified, all
    gating script length and paper edits. Arc §8.2 correctly routes
    this to school sources; until then every timing above is
    conditional. Quality-first/dates-dead does not apply to CERMAT.

---

## 4. Scaffold contradictions

Beyond r5 §2.3/§2.6 (substrate, first-push, injection):

1. **Exclusive write scopes overlap**: `fixtures/` is written by E
   (live-category fixtures) and V (sealed fixtures) — two owners, one
   path, violating §3.1's own "one owner per path, no exceptions".
   Sealed-fixture independence also fails structurally: V, E, K and
   Integrator are same-model-family agents under one operator; sealing
   is a workflow label, not independence (r5 §2.5, applies here too).
2. **Daemon/client boundary contradicts import DAG**: surfaces import
   registry + kernel types directly (§2.1 table) while §1/plan §3 say
   surfaces are daemon clients and no surface opens the DB. If registry
   functions execute in-process in the surface, single-writer daemon
   ownership is bypassed; if they execute in the daemon, surfaces
   should import a client protocol package that doesn't exist in the
   tree. P0 parity trace can then pass via in-process calls — which
   scaffold §6 explicitly says is "not done" for P3. Same test, two
   standards.
3. **`verify/` import rule self-contradicts**: "nothing imports
   verify/" (§2.1 diagram) vs cli.ts "Dispatch… surfaces, verify"
   (table). Also verify ships inside `src/` — negative-test harness in
   the production tree, imported by the CLI.
4. **Generated-file law vs CI**: generated output "not committed
   except evidence/, lockfile, seed PRD", yet CI job 8 "regenerates
   and diffs" and INV-F10 three-way conflict needs a committed base.
   Diff against what? Derived skeleton/contracts/task-plan have no
   home in the tree at all (only `prd/factory.prd.*` input exists).
5. **CI skipped-job rule vs phase jobs**: "skipped job = failed gate"
   (§5) vs jobs 8/9/10 labelled P1+/P2+/P3+. At P0 those jobs are
   absent or skipped — either the rule is violated from day one or
   P0 CI is permanently red. Needs phase-scoped job sets stated as
   such, with the applicable set printed in the evidence packet.
6. **Line budget declared ex post**: "declared in its gate packet;
   over = scope leak" — a budget announced in the report that measures
   it constrains nothing. Declare at phase entry (Integrator + Patrik
   tap) or drop the pretence.
7. **Fallbacks unpriced and partly self-defeating**: four ≤30-min
   smokes = ≥2h at phase entries, owner unnamed. Node-daemon fallback
   invalidates bun.lock/`bun test`/scripts assumptions across the
   tree; hand-JSON-RPC MCP fallback contradicts registry-generated
   tools and parity-by-construction. Fallback = re-scaffold decision,
   not a smoke verdict; price it as such.
8. **Contract authorship vs lane ownership**: Integrator writes frozen
   contracts; K/C/X lanes then implement inside them; change protocol
   needs Integrator + affected owners. The contract author reviewing
   conformance to own contracts is self-approval in a trench coat —
   §3.2 forbids builder approving own gate, but no independent
   contract reviewer exists in the lane table.
9. **Builder identity = merger identity**: builder agents act under
   Patrik's reused GitHub identity (locked decision); PR author,
   reviewer-of-record and merger collapse to one identity, mirroring
   the governed-e2e independence failure (alignment harmonization 3)
   inside the build process itself. Integrator review is then
   advisory, not a control. State it; don't let branch-protection
   settings imply otherwise.
10. **Scaffold presupposes tap outcomes**: README carries claim
    categories, MATURITA.md carries demo arc, negative tests encode
    the 4-category binary scope — all before taps 6/19 decide
    categories/scope-labels/arc. If Patrik picks five labels + kernel
    (alignment open #1/#2), scaffold/PRD/fixtures/CI job 5 rewrite.
    Alignment order says scaffold wholesale *after* ADRs; the scaffold
    document already existing in this detail creates sunk-cost pressure
    to ratify what it assumes. Name that pressure in the packet.
11. **Store sameness claim**: "same SQL, same schema" PGlite/PG vs
    PRD REQ-P0-09 app-role UPDATE/DELETE revocation and REQ-NFR-02
    fsync durability — role separation doesn't exist in embedded
    single-user PGlite. Two impls day one also doubles P0 store work
    while alignment still lists "PGlite vs server Postgres day one"
    as open. Pick one for P0 (tap), add the second when multi-process
    claims are made.
12. **Determinism requirement vs optional matrix**: REQ-NFR-01 (M)
    byte-identical on any OS vs scaffold §5 Windows/macOS job "if
    available". An M-requirement with an optional test is a claim
    waiting for its #2718. Either fund the matrix or downgrade NFR-01
    wording to Linux-CI + Patrik-machine verification, stated.
13. **Tree gaps**: no LICENSE, no SECURITY.md (r5 §2.6), no derived-
    output home (finding 4), no client-protocol package (finding 2),
    no shared-types home ("store imports nothing except shared types"
    — shared types live where? `utils/` is banned; kernel types would
    create store→kernel import the table forbids). `.df-data/` in
    .gitignore while .df config is voided — daemon data dir naming
    will confuse exactly the examiners MATURITA.md addresses.
    AGENTS.md duplicating §3 "verbatim-short" is a second canonical
    copy that will drift from scaffold rules.
14. **Test ownership holes**: 8 test files listed; no owned test for
    daemon handshake, store impls, registry exposure defaults, or
    identity degradation as a unit (K negative tests may cover some —
    unstated). Smoke/evidence/boundaries scripts all Integrator-owned,
    adding to §1.1 bottleneck.

---

## 5. Harmonized tap order (proposed)

Principles: one list; bundles are sitting order, **each ADR ID is a
sub-tap** recorded approve/amend/reject individually; stop at first
reject invalidating downstream; separate build gate per track, after
everything that track's scaffold presupposes; provisional items labelled
provisional; total sitting time + pre-read stated up front; decision
record home named before tap 1.

**Sitting 0 — rules of the sitting (15 min)**
0. Coverage statement (sampled, not complete) + decision-record home/
   format + session cap + pre-read list. Priority this week as three
   separate sub-taps: (a) Dockflow vs slop vs DF P0 order, (b) Percy
   stays Dockflow or reassigned (pause recorded), (c) museic ASAP
   stands. Staffing truth: named builders or Annie+subagents 2-lane
   reality (§1.1) with schedule re-priced accordingly. Tomorrow-vs-
   quality: §3 paper day first, taps after (§1.4).

**Sitting 1 — shared substrate + truth (blocks both scaffolds)**
1. Substrate annex C1–C8 as `substrate/1` (hash, IR law, registry,
   envelope/exit, ledger genesis/digest/append, evidence seam,
   identity, daemon), fixture digests attached.
2. DF truth kernel DF-001..021 sub-taps, incl. five-labels-vs-binary,
   categories incl. `kernel`, freshness (resolve blocking-label
   contradiction §2.6 here), subject union.
3. **DF-301** state ownership + P0 storage mode (one store impl day
   one, §4.11) — restored to the list.
4. Slop ADR-00 daemon + ADR-03.5 storage as amended by annex.
5. Verification/evidence both tracks + claim-wording lock +
   rung-change-is-a-tap rule + MCP injection rule.

**Sitting 2 — slop design complete, then its gate**
6. Slop kernel/DSL/IR (01.1, 01.3+grammar, 01.2); exposure/registry
   (04.6/04.1/04.7); presets/adapters/seams (02.1/02.2/02.6/02.7/02.8)
   + contracts amendments freeze.
7. Surfaces **before** build: GUI floor 04.2, 04.3, 04.5, TUI-out 04.4,
   eject 04.8. (Fixes r5 tap 12/13 inversion.)
8. Naming/public/license/security/first-push kit for **both** repos.
9. **SLOP BUILD GATE**: rung, prep day, hard stop, publish terms.
   Nothing slop builds before this tap; nothing after it may amend
   taps 1–8 without re-opening it.

**Sitting 3 — DF design complete, then its gate**
10. DF PRD/gates DF-101..113 sub-taps; seed PRD scope P0–P1 + STAGE.
11. DF-302 Dockflow panel contract (fixture labelling law).
12. PRD + contracts + scaffold wholesale (alignment step 6), incl.
    scaffold fixes §4.1–4.14 as amendments or explicit waivers.
13. **DF BUILD GATE**: scaffold authorized, first commit/push terms,
    local-commit pre-authorization, branch protection, builder-identity
    limitation (§4.9) stated. Distinct from slop gate; either track
    may build while the other waits.

**Sitting 4 — provisional / evidence-gated (labelled as such)**
14. Maturita: one arc (PRD §11 superseded), DF-only + slop-only
    variants, 5:00 withdrawn or re-timed, Czech narration, authorship
    sentence conditional on packet/Percy taps, per-beat phase map,
    lock date once CERMAT known.
15. DF execution DF-201..209 **minus numbers**: hardware probe
    authorized as evidence task; cap numbers tap only with probe data;
    per-task-vs-per-run cap semantics (§1.3) decided in words now.
16. Fleet/self-host/migration DF-304..307 provisional until P0 gate
    evidence; seams DF-303 last, rung-dependent.
17. Scope-only deferrals one tap (slop 02.3/02.4/02.5/03.3/03.4, DF
    P5, framework/harness/model later-not-dead).
18. Dockflow target-vs-parallel final; GitHub App timing (blocks P3
    governed-e2e issuance, not P0).

Partial ratification = no scaffold for the unratified track. Amend
inside a bundle re-opens only dependent sub-taps, recorded as
supersession in the named decision record.

---

## Verdict

Not ready to present as can't-do-better — r5's verdict stands, with
four additional blockers from this track: DF-301 and the DF build gate
missing from the tap list, build gate preceding the GUI-floor tap,
5:00 maturita variant arithmetically impossible, and tomorrow's plan
requiring tonight's unpriced §3 work. Schedule honesty requires either
durations with named owners (incl. P4, maturita, hardware, Patrik's
gate latency) or explicit "no date is claimed" on every downstream
statement. The §5 order above is presentation-ready once r5 §3 items
1–7 land and its coverage limit is printed on its face.

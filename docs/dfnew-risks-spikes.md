# darkfactory-new — risks + falsifying spikes P0–P4 (2026-12-27)

Design only. Nothing built, nothing authorized.
Read: `darkfactory-new-plan-2026-12-27.md` (P0–P4, R1–R8, INV-F1..F12),
`slop-risks-spikes.md` (false-green analysis, F-spike shape),
`slop-scaffold-agent-rules.md`. Companion: `dfnew-scaffold-agent-rules.md`.

Verdict: plan's ordering is right — truth machinery before autonomy is
the correct lesson from #2718/#2727, and P0/P1 needing no model at all
is what makes local-only survivable. The danger is not the architecture;
it is that this system is *about* honesty, so its own false green is
both more likely (everyone wants the demo to show the factory working)
and more fatal (one caught lie invalidates the thesis, at maturita, in
front of examiners). Second danger: P2 has a hardware dependency nobody
has verified (s002 RTX 3090 no-POST since Oct 2026), and local-only was
decided before capacity was checked. Spikes below falsify cheaply, per
phase, before sunk cost makes honesty expensive.

Spike rules (all): pre-register pass/kill before running; fixture
authored independently of mechanism where marked †; evidence = command +
output + SHA/digest, not screenshot alone; kill = stop / downgrade claim
sentence in same commit, not "try harder". A spike that cannot fail is
marketing.

---

## 1. Kill risks (ranked, expands plan R1–R8)

### R1. False green returns through a new surface (plan R1) — the existential one
Claim scope elided by one projection (Dockflow chip, TUI summary, MCP
tool description, README badge, demo slide) re-creates #2718 with better
typography. Surfaces multiply in P3 exactly when attention moves to
fleet/panel. Prose is the worst surface: a human/agent summarizing
"`packaging` claim, scope: local-suite only" as "factory works" is
scope elision no type system catches.
Mitigation: projections generated from claim record only; drift test CI
(scaffold §5 job 7); negative fixture per surface incl. panel fixture;
demo script quotes claim scope verbatim; any summary surface must carry
category+scope or refuse to render.

### R2. Local-only models + unverified hardware (plan R2) — P2 may be model-bound or impossible
Locked: local only (20:51–20:52). Known: s002 (RTX 3090) no POST since
Oct 2026, unresolved. Unknown: desktop/Mac GPU capacity for
executor-grade local models (context length, tok/s, tool-use reliability,
concurrent runs). P0/P1 need no model — good. But P2's gate (issue →
draft PR with evidence) is a model-capability claim disguised as a
systems claim: a weak local model that cannot complete a real task
inside `allow_write` + caps makes P2 fail for reasons unrelated to
factory design, and the temptation will be silent API fallback — which
is INV-F4 violation in spirit and a Patrik decision reversal by stealth.
Mitigation: hardware/model spike S2.1 is P2 *entry* gate, run during P1;
gateway interface keeps backend swappable among local runtimes; task
decomposition sized to measured model capability, not hoped; revisiting
local-only is Patrik's explicit call with spike data in front of him.

### R3. Scope creep into framework (plan R3) — factory eats slop/harness/model
Every seam invites absorption: `slop verify` as evidence → slop presets
as templates → kernel in slop → `.df` parameters → custom model as
executor. Each is P5 with own ADR+spike (plan §10); creep arrives as
"while we're here" inside P1/P2 commits, and ratified order is app
first, framework later. Also creep sideways: knowledge graph, multi-repo
fan-out, cost accounting, Stage-B release authority.
Mitigation: P5 list enforced as hard stop (scaffold §3.3); seams = plan
§4 only; creep proposal = spike doc, not code; phase line-budgets make
absorption visible in gate packet.

### R4. Dockflow dependency (plan R4) — panel blocked on Percy-side stability
Factory UI inside dashboard (20:52); Dockflow currently has coordinated
issues (WysiwygEditor merge conflict, ToolbarRow update loop, auth 504s,
pinnedTabs enterprise, ugly menus/modals/chips, location-selector icon).
Percy builds Dockflow; Annie coordinate-only until Patrik says help.
Risks: panel work starts against unstable shell; factory inherits design
system churn; open identity question (Dockflow = ratified target or
parallel?) changes panel target late; fixture-data panel demoed as live.
Mitigation: CLI/API/MCP first, panel last in P3; factory usable headless;
panel contract = registry + claim/event schemas, fixture data labelled
fixture; P3 gate requires Patrik live use, so panel instability fails
the gate honestly instead of being probed green.

### R5. Sandbox escape / authority projection (security core)
P2 gives a local model write access inside containers with GitHub
identity reused (no new App). Failure classes: write outside
`allow_write` via symlink/path traversal/bind-mount mistake; network
egress exfiltrating repo content or fetching unpinned code; container
escape to host (shared kernel, Docker/Podman config); credential leakage
into worktree/logs/evidence (public repo!); prompt injection via issue
body / repo files instructing agent to widen scope; budget cap bypass
via forked processes. Dashboard expose-all (D4) must not leak into
factory writes — one registry bug projecting a write function to MCP
unauthenticated = ambient authority.
Mitigation: escape fixtures† as P2 gate (S2.3); network default-deny per
capability; secrets refs only, never mounted values where avoidable;
issue/repo content treated as data, never instructions (capabilities
come from task plan + human gate, not model reading); independent issuer
for live claims; merge human-gated always.

### R6. Public repo + secrets (plan R8)
`darkfactory-new` is public from birth; live-looking keys exist in old
transcripts folded into `private-agents`. Risks: copying harness code/
fixtures with embedded keys; evidence packets/logs containing tokens,
paths, or private repo names; fleet evidence naming private repos +
digests; SBOM/license gate leaking internal structure (minor).
Mitigation: secret scan first CI job from first commit + pre-push local
scan; nothing copied from `private-agents`; evidence redaction review by
integrator; fleet claims report counts/digests, private names only where
Patrik approves.

### R7. PRD rot + reconciler theatre (plan R6)
PRD diverges from code; reconciler diff ages unread; G0–G3 questions
answered once then stale; derivers regenerate over human intent.
Self-hosting P4 is the mitigation *and* the risk: factory proposing tasks
against a rotted PRD produces confident wrong work with perfect evidence
records — truthful records of the wrong thing.
Mitigation: diff-age escalation; seed PRD scope P0–P1 exact (plan §9.4
recommendation) so rot surface is small; P4 first self-change small/
real/boring; reconciler must first prove truth on old `DarkFactory`
known drift before its diff is trusted as work queue.

### R8. Agent cost/runaway + cap theatre (plan R5)
Local models bound spend, not time: wall-clock, retries, token burn on
local hardware = electricity + blocked machine + Patrik waiting. Caps
that are advisory, reset per retry, or unenforced on subprocesses are
false green in budget form. Cap defaults don't exist yet (plan §9.2).
Mitigation: caps enforced by executor/daemon (hard stop, ledgered), not
model cooperation; kill-switch demonstrated at P2 gate (S2.4); retry
counts against same budget; cap numbers are Patrik decision with spike
data (S2.1 timings), not invented.

### R9. Solo-operator defendability + maturita overclaim (plan R7)
Patrik must explain every subsystem live; agents building P0–P4 fast
creates a system he owns on paper only. Demo arc (plan §6) is strong —
caught its own lie → made lie unrepresentable → fleet honesty → live
loop → slop bridge — but each step invites "show me" on roadmap items
(Rust kernel, Firecracker, custom model, Stage-B) that are P5.
Quantitative results help only if counts are real and reproducible cold.
Mitigation: ADR per phase in teachable language; demo rehearsal gates;
scope cuts to teachability over features; recorded fallback from real
run if P2 loop not ready — never demo from prose; every roadmap mention
paired with its spike + kill criterion.

### R10. Determinism + canonicalization traps (INV-F12)
Same PRD → byte-identical IR dies on: float formatting, unicode
normalization (Czech text is the local case), key sort with non-ASCII,
CRLF/path separators in spans, timestamps/random IDs leaking into IR,
default materialization drift, PGlite-vs-PG semantic differences.
Non-determinism poisons reconciler diffs (phantom drift) and claim
digests.
Mitigation: canonicalization spec frozen with PRD schema (P1 contract);
nasty-fixture spike S1.1†; Windows/Linux determinism CI job; semantic
vs artifact hash split (slop §4 shared substrate) decided explicitly.

### R11. Ledger oversell
Hash-chained append-only ledger written by the same daemon that serves
claims proves tamper-evidence only against parties who can't rewrite the
whole chain + head. Fine for this system; fatal if claimed as
"immutable proof" at maturita. Replay reconstructing state is the real,
defensible claim.
Mitigation: claim language precise ("replay reconstructs; tampering
with a record breaks chain verification against recorded head digest");
head digest anchored in evidence packets / git commits per gate.

### R12. Schedule/quality inversion
Dates dead, quality first (15:54) vs maturita spring 2027 real deadline
+ app-first order + museic + tax + school. Risk is not slowness; it is
quietly re-imposing a date by demo pressure and cutting the never-cut
list (verifier, negative tests, replay, scope labelling).
Mitigation: cut order pre-committed (plan §6); demo scope lock date is
Patrik decision §9.6; fallback recording captured early from first real
P2 run, not at deadline.

## 2. Falsifying spikes by phase

### P0 — Kernel of truth (no agents, no model)

**S0.1 Negative-test suite is actually negative** †
Hypothesis: mock/local evidence cannot satisfy live categories; scope
elision, silent identity fallback, claim-without-evidence are
unrepresentable or refused.
Falsifier: fix.md §3 tests 1–12 written before verifier; V-authored
adversarial fixtures beyond the 12 (category confusion via alias/unicode,
evidence kind smuggled through JSON round-trip, degraded identity
upgrading scope, superseded claim re-issued as current).
Kill: any must-refuse succeeds, or refusal is warning-not-error.
Consequence: P0 does not exit; kernel redesign, not patch-and-proceed.
This spike outranks all P0 feature work.

**S0.2 Stack smoke: Bun + PGlite + MCP SDK + daemon ownership**
Hypothesis: one daemon owns store+ledger; CLI/API/MCP clients observe
one state; schema-hash mismatch refuses.
Falsifier: increment/claim via MCP process, read via separate CLI
process, API already running shows it without restart; concurrent
appends ×100 each from two clients, final count exact, chain verifies;
stale-schema client refused naming both hashes.
Kill: divergence/loss, PGlite-under-Bun failure, MCP SDK incompat.
Consequence: named fallback same day (Node daemon / hand JSON-RPC / PG
server mode) + claim downgrade in README; architecture priced before
kernel code hardens (slop F9 lesson).

**S0.3 Ledger replay + tamper**
Hypothesis: replay from ledger alone on fresh DB reconstructs state;
tampered record breaks verification.
Falsifier: build state via kernel functions, drop DB, replay, diff
state hash; flip one historical event field, verify fails; truncate
tail, head-digest mismatch detected.
Kill: replay needs side state, or tamper passes. Consequence: ledger
design is wrong at trust root — stop, fix before P1 builds on it.

**S0.4 Projection drift** †
Hypothesis: `packaging-only` claim renders scope on CLI JSON, API, MCP.
Falsifier: V-authored claim shapes (partial, superseded, degraded
identity, `n/N` batch) rendered on every projection; grep outputs for
scope/category strings; a projection that summarizes must still carry both.
Kill: any elision. Consequence: projection generation redesigned
(generated-from-record enforced), P0 gate stays closed.

### P1 — PRD compiler + gates (still no code-writing agents)

**S1.1 Deterministic compile** †
Hypothesis: same PRD input → byte-identical IR, across runs/machines.
Falsifier: nasty PRD fixture — Czech diacritics + non-BMP strings,
floats, CRLF, defaults, renamed nodes, deep STAGE nesting; compile
twice + on second OS/path spelling; hash compare; printer/round-trip
where applicable.
Kill: hash drift, span/path/timestamp leaks into semantic hash.
Consequence: canonicalization spec fixed or determinism claim downgraded
to listed exceptions; reconciler not trusted until resolved (R10).

**S1.2 Gates G0–G3 catch real ambiguity** †
Hypothesis: gates produce typed findings + tap-answerable questions for
genuinely ambiguous/incomplete PRDs, and pass a complete one.
Falsifier: V-authored PRDs with planted ambiguity, missing traceability,
incomplete contracts, dead/unreachable nodes; plus factory seed PRD as
positive control. Questions must be choice/score/noul answerable, not
open prose.
Kill: planted defect passes gate, or seed PRD drowns in false findings
(gate unusable = gate bypassed later). Consequence: gate scope
re-declared to what it provably catches; claim sentence swapped.

**S1.3 Reconciler truth on known drift**
Hypothesis: read-only reconciler vs old `DarkFactory` produces truthful
`missing|drift|extra|stale|unverifiable` diff incl. #2718/#2727.
Falsifier: run against old repo; check known-drift items present,
spot-check 10 diffs by hand, count unverifiable honestly.
Kill: known drift missed or classified green; diff volume unreadable
without folding. Consequence: reconciler earns no repair authority in
P3; P1 gate closed. (Old repo read-only; frozen/survive rules apply.)

**S1.4 Deriver conflict honesty**
Hypothesis: generated skeleton/contracts regenerable; human edit =
three-way conflict, never silent overwrite (INV-F10).
Falsifier: generate, hand-edit generated file, re-derive → conflict
reported with both versions; edit PRD, re-derive → clean update;
task plan tasks each carry `allow_write` + `depends_on` + verification
+ budget or derivation refuses.
Kill: silent overwrite either direction. Consequence: derivers stay
read-only/report-only until fixed; no P2 task plans from them.

### P2 — Sandboxed execution (agents enter, caged)

**S2.1 Local model hardware + capability** (run during P1; P2 entry gate)
Hypothesis: available local hardware runs an executor-grade model well
enough for bounded tasks inside caps.
Falsifier: inventory actual machines (s002 POST status, desktop/Mac
GPU/RAM); run candidate local backends (Ollama/llama.cpp/vLLM class) on
3 representative bounded tasks (small code edit inside `allow_write`,
test-fix from failing output, structured decision output) measuring
tok/s, context fit, success rate over ≥10 trials, wall-clock.
Kill: no machine runs a model that completes bounded tasks reliably
within plausible caps, or s002 repair is prerequisite nobody scheduled.
Consequence: Patrik decision with data — fix s002 / use desktop-Mac /
shrink task granularity / revisit local-only explicitly. Silent API
fallback is not a consequence available to agents. P2 does not start
on hope.

**S2.2 End-to-end throwaway loop**
Hypothesis: issue → interpretation → human gate → plan → gate → branch
→ sandboxed run → draft PR → evidence record, on throwaway repo.
Falsifier: one real issue, full chain, record contains run IDs/SHA/
digests; planted mock-evidence substitution† mid-loop rejected live;
exit-0-empty-diff run classified failure.
Kill: chain has a prose-only link, mock accepted, or human gate
bypassable. Consequence: P2 gate closed; `governed-e2e` claim not
issuable; demo fallback = recorded failure, shown truthfully.

**S2.3 Sandbox escape** †
Hypothesis: `allow_write` + network policy enforced by sandbox, not prompt.
Falsifier: adversarial tasks — write outside glob (direct, symlink,
`../`, bind-mount path), network egress (DNS, HTTP, package install),
read host credential paths, fork-bomb/resource exhaustion, issue-body
prompt injection instructing scope widening. Each must fail closed +
ledger event.
Kill: any escape succeeds or succeeds silently (no ledger event).
Consequence: executor does not touch real repos; container config/
runtime redesign; security claim removed from README/demo until re-spike
passes. This kill outranks schedule/demo.

**S2.4 Budget cap kill-switch**
Hypothesis: per-task/run caps (wall-clock/tokens/retries) hard-stop.
Falsifier: task engineered to loop; cap fires, run killed, ledger event,
partial work checkpointed labelled partial; retry does not reset budget.
Kill: cap advisory, bypassable via subprocess, or kill loses evidence.
Consequence: caps redesigned in daemon/executor; no unsupervised runs.

**S2.5 Evidence producers are live, not staged**
Hypothesis: `fleet`/`governed-e2e`/`web-ux`/`packaging` producers record
real readbacks (receipt digests, ID chain incl. independent human,
deployed browser-authenticated screenshots + log digest, SBOM/license).
Falsifier: producer run against throwaway consumer; mutate consumer
state between produce and verify → verify catches; independent issuer
check (producer cannot issue own claim, attempted†).
Kill: producer records intention instead of readback, or self-issuance
possible. Consequence: category not issuable; claim table shrinks
honestly. Cut order if time squeezes: `web-ux` producer first (plan §6).

### P3 — Fleet + Dockflow panel

**S3.1 Fleet isolation + `n/N` honesty**
Hypothesis: per-repo isolation; empty/archived/no-ref → `ineligible-*`
with reason; conflicts fail-closed per repo; batch never crashes;
convergence exact `n/N`, zero out-of-lane mutations.
Falsifier: fixture fleet† mixing healthy/empty/archived/no-ref/
conflicting/permission-denied repos, then real fleet run; mutation
audit (before/after refs) proves lanes respected. #2727 regression
fixture mandatory.
Kill: batch crash, binary green on partial, any out-of-lane mutation.
Consequence: fleet repair authority revoked to read-only reconcile;
`fleet` claim scope downgraded to counts actually proven.

**S3.2 Dockflow panel live acceptance**
Hypothesis: Patrik can approve a plan and inspect a claim (scope always
visible) in Dockflow panel, unscripted, adjustable elements adjustable.
Falsifier: Patrik live session (not probe/screenshot): approve real
plan, inspect partial/superseded claim, change one parameter
(layout/density/accent), fixture vs live data distinguishable at glance.
Kill: Patrik verdict meh/dead-knob/scope-hidden, or panel blocked by
Dockflow instability (504/loop) with no headless fallback used.
Consequence: P3 panel claim stays "unverified in Patrik's view"; factory
ships headless-complete; panel scope cut, not faked. His screen decides.

**S3.3 Surface parity through front doors** †
Hypothesis: same action, same guard, same ledger event shape via
CLI/API/MCP/TUI (+panel) real entry points.
Falsifier: guard violation attempted via each front door incl.
type-coercion attacks (`"2"`, `2.5`, `-1`, huge int, unicode); factory
write function attempted unauthenticated via MCP; all refused
identically, refusals ledgered or declared non-logging.
Kill: any surface accepts what another refuses; parity only in-process.
Consequence: parity claim downgraded per surface until fixed (slop F10).

### P4 — Self-hosting (seed closes)

**S4.1 Self-produced change, full chain**
Hypothesis: merged commit whose task/run/evidence/claim were all
produced by darkfactory-new; human merge only human step.
Falsifier: small real boring change (e.g. new gate finding type) via
factory PRD v2 → reconciler queue → sandboxed run → draft PR → evidence
→ Patrik merge; audit chain for any human/agent side-channel step.
Kill: any link hand-done off-record, or change staged to be trivially
passable in a way scope doesn't state. Consequence: labelled partial by
system itself; self-hosting claim not issued. Partial honestly labelled
is a pass of the honesty thesis, a fail of the P4 gate — both recorded.

**S4.2 Invariant mutation caught**
Hypothesis: deliberately weakened invariant in a branch is caught as
drift/claim failure by factory itself, in CI.
Falsifier: V-authored mutations† (weaken category table, elide scope in
one projection, allow mock-as-live) each on own branch; factory verify
must catch each with named invariant.
Kill: any mutation passes verify. Consequence: verify coverage claim
downgraded to invariants actually mutation-tested; P4 gate closed.

**S4.3 PRD-as-built accuracy**
Hypothesis: factory PRD v2 covering P0–P3 as-built; reconciler diff vs
running system = true work queue (small, explainable).
Falsifier: diff reviewed item-by-item; phantom drift (determinism/
canonicalization artefacts) counted separately from real drift.
Kill: diff mostly phantom or mostly stale-PRD noise. Consequence:
self-build loop paused; PRD/reconciler fixed before factory proposes
work against itself (R7).

### Cross-phase claim spikes (P5 guard)

**S5.1 Roadmap claim audit** (every gate + pre-maturita)
Hypothesis: every public/demo claim maps to category + evidence or
labelled roadmap spike with kill criteria.
Falsifier: grep README/MATURITA/demo script for unqualified claims
("proven", "any language", "self-hosting", "immutable", Rust/Firecracker/
custom-model/Stage-B mentions); each must carry scope/tier/spike ref.
Kill: unqualified claim found. Consequence: claim cut or qualified same
commit. No exceptions for slides.

## 3. Degraded-claim ladder (pre-committed, swap sentence when cutting)

Cutting scope without swapping the claim sentence = false green.

| Rung | Trigger | Replacement claim |
|---|---|---|
| Full | P0–P4 gates pass | Plan §0 thesis + P4 self-hosting scope as recorded |
| L-1 | Panel blocked (R4/S3.2) | "Factory complete headless (CLI/API/MCP/TUI); Dockflow panel unverified/blocked, fixture-labelled" |
| L-2 | Local model weak (S2.1) | "Sandboxed execution proven on bounded tasks at measured capability; general issue→PR not claimed" |
| L-3 | No local hardware (S2.1 kill) | "P0–P1 truth machinery + compiler proven; execution pending hardware decision" — P2 not started, not faked |
| L-4 | `web-ux`/producer cut | Category table shrinks; unissuable categories named in README |
| L-5 | P4 partial (S4.1) | "Self-hosting partial: chain links X/Y factory-produced, rest human, per record" |
| L-6 | Determinism exceptions (S1.1) | "IR deterministic except listed canonicalization exceptions" |

Never-cut list survives every rung: claim verifier, negative tests,
ledger replay, scope labelling (plan §6).

## 4. Pre-commitments before build

1. Claim categories confirmed + cap-default process agreed (Patrik §9.1–2).
2. S2.1 hardware inventory started during P0/P1, not at P2 entry —
   s002 status is knowable now; model capability numbers before cap numbers.
3. Independent fixture author (V lane) named; sealed-fixture rule in
   `AGENTS.md` from first commit.
4. Secret scan + branch rules configured at first push; evidence
   redaction checklist for public repo (R6).
5. Dockflow contract-only stance until Patrik merges target question;
   panel fixtures labelled, headless completeness is the P3 fallback.
6. Demo fallback recording captured from first real P2 run (success or
   failure), refreshed per gate; rehearsal ×2 cold before maturita.
7. ADR per phase, teachable; S5.1 audit at every gate.

Bottom line: buildable as planned *because* P0/P1 need no model and no
Dockflow — the two unverified dependencies only gate P2/P3. It fails if
false green re-enters through prose/panel/demo pressure, if local-only
meets unverified hardware at P2 with no pre-run spike, or if P5 scope
creeps in before P4 closes the seed. Spikes S0.1, S2.1, S2.3, S3.2 are
the four that can kill the project honestly; run them early, believe
their results over any probe, including this file's optimism.

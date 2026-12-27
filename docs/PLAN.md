# darkfactory-new — build plan, highest priority → self-hosting

Status: design/plan only, 2026-12-27. No build started. Repo:
`marius-patrik/darkfactory-new` (public, created 2026-12-27 evening).
Old `DarkFactory` survives untouched (archived set); this is a clean
successor absorbing its lessons, not a fork-and-patch. Paper
(`DarkFactory-paper`) stays pinned as maturita evidence.

Sources: `darkfactory-factory-design-2026-12-27.md` (exact schema,
INV-F1..F12), `darkfactory-fix.md` (#2718/#2727 truthful-state),
`decision-log-2026-12-27.md` (factory decisions), slop alignment
(`slop-alignment-index.md`, ADRs pending Patrik approval),
target-v2 ratified (app/dashboard first, quality first, dates dead).

## 0. Thesis, one paragraph

PRD is a program. A typed PRD compiles to IR; IR derives skeleton,
contracts, task plan, reconciliation diff. Agents fill bodies inside
declared structure, in container sandboxes, under `allow_write`.
Completion only from evidence (exit codes, SHAs, digests, readbacks,
invariant results), never prose. A claim is a typed record bound to
evidence, never a name. Fail-closed per unit, partial convergence
reported honestly. Seed: **the factory builds itself** — its own PRD
is the first project it proves itself on, after a hand-built kernel
small enough to trust.

## 1. Decisions already locked (Patrik, 2026-12-27)

| Decision | Value | Source |
|---|---|---|
| Sandbox | Docker/Podman containers per run | 20:42 |
| Executor models | **Local only** (API-now tap corrected) | 20:51–20:52 |
| GitHub identity | Reuse existing identity (no new App yet) | 20:52 |
| Factory UI | Inside dashboard (Dockflow panel, not separate app) | 20:52 |
| Surfaces | GUI + CLI + TUI + MCP + API + DB server + workers/webhooks, one registry, human/agent parity | 20:54 |
| Budget caps | Default caps, adjustable (not no-caps) | 20:55 |
| Seed project | Factory builds itself | 20:55 |
| Order | App/dashboard first; framework/harness/model later, not dead. Factory is app-layer, slop is framework-layer | 15:46–16:45 |
| Quality | Dates dead, quality first; done = Patrik's screen, real data | 15:54 |
| Exposure | Dashboard functions expose-all (D4); **factory writes still gated** — D4 does not transfer to authority projection (same reasoning as slop §3.4) | design §7 |

Still open (need Patrik, §9): initial claim categories, cap defaults
numbers, local model runtime/hardware (s002 RTX 3090 no-POST since
Oct 2026 — local-only has a hardware dependency, see Risk R2),
Dockflow-vs-standalone sequencing, maturita demo scope.

## 2. Priority order — what gets built first and why

Ordering principle: **truth machinery before autonomy.** Every phase
must be useful alone if the next never happens, and no phase may
claim a scope its evidence doesn't cover. Autonomy (agents writing
code unsupervised) is deliberately late; evidence binding is first,
because #2718 proved the failure mode is false green, not slow agents.

### P0 — Kernel of truth (no agents yet)

The smallest thing that makes lies unrepresentable. Hand-built,
boring, fully tested. This is the trust root everything else stands on.

1. **Claim/evidence types + category table + verifier** (fix.md §2).
   Categories v1: `packaging`, `fleet`, `governed-e2e`, `web-ux`
   (proposed; Patrik confirms). Mock/local evidence kind
   `local-suite` type-cannot satisfy live categories. Negative tests
   1–12 from fix.md §3 are the acceptance suite, written first.
2. **Append-only hash-chained event ledger** + replay verifier
   (INV-F6). Postgres 17 canonical, PGlite embedded for local dev —
   same SQL, same schema as factory design §3.
3. **Identity binding, no silent fallback** (INV-F4). Every event and
   evidence record carries actor/app/permissions; degraded identity
   ⇒ degraded scope or failure, never same claim.
4. **State machines**: PRD, node, task, run, claim, gate, fleet repo
   (factory design §5). Illegal transitions unrepresentable, not
   warned.
5. **Function registry** (one registry → CLI/API/MCP projections).
   Kernel functions only: `claim.issue/verify`, `evidence.record`,
   `ledger.replay`, `capability.grant`. Human/agent parity from day
   one; exposure declared per function, factory writes default-deny.

Gate P0→P1: negative-test suite green; replay reconstructs state
from ledger alone on a fresh DB; a `packaging-only` claim renders
with scope on every projection (CLI JSON, API, MCP) — drift test in CI.

### P1 — PRD compiler + gates (still no code-writing agents)

6. **PRD schema + deterministic compiler** → IR in Postgres
   (`prd_documents/nodes/edges`). Node kinds GOAL/ACT/PERM/REQ/SCR/
   CMP/FN/API/DATA/EVT/FLOW/PLG/CFG/INV/NFR/STAGE/DEC/RISK.
   Same input → byte-identical IR (INV-F12).
7. **Gates G0–G3** (well-formedness, traceability, ambiguity,
   contract completeness) producing typed findings + clarification
   questions (choice/score/noul, tap-answerable — Patrik's dialog
   preference is the UX spec here).
8. **Derivers**: skeleton, contracts at definition sites, task plan
   (`allow_write` globs, `depends_on`, verification block, budget).
   Generated files regenerable; human edit = three-way conflict
   (INV-F10), never silent overwrite.
9. **Reconciler (read-only)**: IR vs actual repo state →
   `missing|drift|extra|stale|unverifiable` diffs. Read-only first:
   it must earn trust before it may repair.

Gate P1→P2: factory's own PRD (hand-written seed, §5) compiles,
passes G0–G3 with questions answered, derives a task plan a human
reviews and approves; reconciler run against old DarkFactory repo
produces a truthful diff (including #2718/#2727 as known drift).

### P2 — Sandboxed execution (agents enter, caged)

10. **Executor**: git worktree + container per run, network policy
    per capability, `allow_write` enforced by sandbox (write outside
    = run failure + ledger event, INV-F7). Exit-0-empty-diff =
    failure (kept from old DarkFactory). Checkpoints per run.
11. **Local model gateway**: provider-agnostic interface, local-only
    backends (Ollama/llama.cpp/vLLM class), typed Jev-style decisions
    for triage, prose never parsed for state. Budget caps enforced
    per task/run (time, tokens, wall-clock), hard stop, adjustable.
12. **GitHub adapter**: issue → interpretation → human gate → plan →
    gate → branch → run → **draft PR** → evidence. Reuse existing
    identity; no silent token fallback; PR merge stays human-gated
    (hard gate: merge/publish/spend/send need explicit go).
13. **Live evidence producers**, one per category, throwaway consumer
    first: `fleet` (install candidate into consumer repo, read back
    receipt digests), `governed-e2e` (full ID chain incl. independent
    human), `web-ux` (deployed, browser-authenticated, screenshots +
    log digest). Packaging claim includes SBOM/license gate.

Gate P2→P3: one real issue on a throwaway repo goes end-to-end to
draft PR with evidence record (run IDs, SHA, digests); a planted
mock-evidence substitution is rejected live; budget cap kill-switch
demonstrated; sandbox escape attempt (write outside allow_write,
network egress) fails closed and is ledgered.

### P3 — Fleet + dashboard surface

14. **Fleet reconcile with per-repo isolation** (#2727 fix): empty/
    archived/no-ref repos classified `ineligible-*` with reason,
    never crash batch; conflicts fail-closed per repo; convergence
    reported as `n/N`, never binary green. Fleet scripts live in
    engine with invariant tests, not standalone JS.
15. **Dockflow panel**: factory inside dashboard per decision —
    PRD view, gate reports, question dialogs (tap options),
    task/run board, claim/evidence inspector with scope always
    visible, ledger timeline. Every UI element adjustable
    (settings/drag/context-menu/persistence), OLED grayscale,
    one responsive tree, no page titles. Patrik's live view is
    acceptance; probes don't close UI items.
16. **TUI + webhooks + workers**: remaining surfaces from the same
    registry; DB server surface = read projections over Postgres,
    never raw write access.

Gate P3→P4: fleet run over current 20-repo fleet reports exact
counts with zero mutations outside lanes; Dockflow panel used by
Patrik live to approve a plan and inspect a claim; TUI/CLI/MCP/API
parity trace (same action, same guard, same ledger event shape).

### P4 — Self-hosting (the seed closes)

17. **Factory PRD v2** written in its own PRD format, covering P0–P3
    as-built. Reconciler diff vs running system = the work queue.
18. **Self-build loop**: factory proposes tasks against its own PRD,
    executes in sandboxes, draft PRs with evidence; Patrik merges.
    First self-hosted change must be small, real, and boring
    (e.g. a new gate finding type) — proof of loop, not theatre.
19. **Invariant mutation testing**: deliberately weaken an invariant
    in a branch; factory must catch it as drift/claim failure.
    The system catching its own lie, on purpose, in CI.

Gate P4 (self-hosting claim): a merged commit to darkfactory-new
whose task, run, evidence, and claim were all produced by
darkfactory-new itself, with human merge as the only human step,
and the claim scope stating exactly that. Anything less is
labelled partial, in the record, by the system itself.

### P5 — Later, explicitly not now

Knowledge graph over PRD/code; multi-repo fan-out planning;
cost accounting beyond caps; harness context-frame integration;
custom model as executor; `.df` parameters and TSX/Rune codegen
(framework phase, via slop); Stage-B-style release authority
(independent human + branch-protection evidence bound — only when
a real consumer exists).

## 3. Stack

| Layer | Choice | Why / rejected |
|---|---|---|
| Language | TypeScript on Bun | Speed of build now; kernel port to Rust is framework phase (slop ADR-01.1 same call) |
| DB | Postgres 17; PGlite embedded local, real PG server when multi-process | Decided; SQLite rejected (concurrency/JSONB), JSON ledger = degraded label only |
| Queue | Postgres `SKIP LOCKED` jobs table | No Redis/Temporal infra yet |
| Validation | Zod from one registry → TS + JSON Schema + DB checks | Hand-duplicated types drift |
| Sandbox | Worktree + Docker/Podman container, capability network policy | Bare host exec unsafe; Firecracker ops cost later |
| Models | Local only, gateway interface | Patrik decision; hardware risk R2 |
| GitHub | Adapter, existing identity, no silent fallback | `gh` subprocess mutation was an old defect |
| MCP | Official SDK, tools generated from registry | Hand-written tools drift |
| UI | Dockflow panel (React, Dockview) | Inside-dashboard decision; no separate app |
| Wiki/knowledge | Markdown files (private-agents) | DB blobs lose diff/review |

State ownership (slop ADR-00 lesson, applies here identically): one
daemon owns Postgres/PGlite + ledger single-writer; GUI/CLI/TUI/MCP
are clients. No surface opens the DB directly. Schema-hash handshake
on connect; mismatch = refusal naming both hashes.

## 4. slop integration

darkfactory-new and slop are sibling layers, not competitors:

- **slop = framework/language layer** (declare once → IR → surfaces;
  presets; lift/lower any language; loss reports). **DarkFactory =
  factory layer** (PRD → plan → sandboxed agents → evidence/claims).
- Shared substrate, designed once: canonical IR discipline
  (semantic vs artifact hash), one-registry surfaces, ledger,
  claim/evidence vs verification tiers (slop V0–V4 maps onto factory
  evidence kinds: V2 differential traces are an evidence producer),
  refusal-over-silent-loss, dead-parameter/dead-surface detectors.
- Concrete seams, in order: (1) factory task verification may call
  `slop verify` and record its tier report as evidence; (2) factory
  derivers emit slop definitions for generated apps once slop L2
  exists; (3) slop presets become factory skeleton templates;
  (4) eventually factory kernel re-expressed in slop and ejected —
  that is a P5+ spike with kill criteria, not a plan dependency.
- Sequencing guard: slop build is gated on Patrik approving its 28
  ADRs; darkfactory-new P0 does not depend on slop existing. If slop
  stalls, factory proceeds; if factory stalls, slop slice still
  proves its thesis. No mutual blocking.
- Naming: `df` CLI prefix reserved for factory; `slop` CLI separate.
  No `.df` config in app phase (voided 2026-12-27); parameters are
  registry data until framework phase decides `.df` syntax.

## 5. Dockflow integration

- Percy builds Dockflow (coordinate-only for Annie until Patrik says
  help with work). Factory panel is a Dockflow panel type, consuming
  factory API/MCP — no fork of Dockflow, no factory-owned shell.
- Contract first: factory function registry + event/claim schemas
  are the panel's API. Panel work can start against P0 registry
  with fixture data labelled as fixture (never mocked-live).
- Known Dockflow issues coordinated 2026-12-27 (WysiwygEditor merge
  conflict, ToolbarRow update loop, auth 504s, pinnedTabs enterprise,
  ugly menus/modals/chips, location-selector icon) are Percy-side;
  factory panel inherits whatever design system emerges — adjustable
  everything, OLED, production polish.
- Open identity question (unanswered): is Dockflow the ratified
  ultimate-app target or parallel? Factory plan works either way;
  panel target changes only if Patrik merges them.

## 6. Maturita

Old DarkFactory paper is finished; darkfactory-new strengthens the
defense, it does not replace the paper.

- Demo arc (fix.md §4): system caught its own lie (#2718) → made
  the lie unrepresentable (claim/evidence binding, negative test
  live) → fleet honesty (#2727, `n/N` convergence) → live loop
  issue→draft PR with evidence → bridge to slop/big system.
- Quantitative results the paper lacked: negative-test count,
  claim categories with evidence shapes, fleet convergence counts,
  trace/evidence digests on screen. Every green shown with its
  evidence ref and scope.
- If P2 live loop isn't ready by defense: recorded fallback from a
  real run + failure record shown truthfully — on-thesis either way.
  Never demo from prose.
- Dates/subjects still unverified (CERMAT PDF unread); plan assumes
  spring 2027, quality first, no date-driven scope cuts that falsify
  claims. Cut order if time squeezes: P3 TUI/webhooks → P2 web-ux
  producer → P1 deriver breadth. Never cut: claim verifier, negative
  tests, ledger replay, scope labelling.

## 7. Invariants (INV-F1..F12, binding from P0)

Truthful status only from evidence · mock evidence cannot satisfy
live category (type-level) · scope in claim, projections never
elide · identity binding, no silent fallback · independent issuer
for live claims · append-only hash-chained ledger, replay
reconstructs · allow_write sandbox-enforced · per-unit fail-closed,
batch partial honesty · IDs immutable, supersede don't overwrite ·
generated files regenerable, human edit = conflict · secrets are
refs only · deterministic compile/derive.

## 8. Risks

- **R1 False green returns** via a new surface/projection eliding
  scope. Mitigation: projections generated from claim record, drift
  test in CI, negative tests per surface.
- **R2 Local-only models + hardware**: s002 (RTX 3090) no POST since
  Oct 2026; desktop/Mac GPU capacity unverified for executor-grade
  local models. P2 quality may be model-bound. Mitigation: gateway
  interface keeps backend swappable; P0/P1 need no model at all;
  hardware check is a P2 entry gate, Patrik decision if local
  capacity is insufficient (decision was local-only — revisiting
  needs his explicit call, not silent API fallback; that would be
  INV-F4 violation in spirit).
- **R3 Scope creep into framework**: factory absorbing slop/harness/
  model work. Mitigation: P5 list is explicit; seams in §4 only.
- **R4 Dockflow dependency**: panel blocked on Percy-side stability
  (current build/504/loop issues). Mitigation: CLI/API/MCP first,
  panel last in P3; factory usable headless.
- **R5 Agent cost/runaway**: caps default adjustable, hard stop,
  ledgered; local models bound spend but not time — wall-clock caps
  mandatory.
- **R6 PRD rot**: PRD diverges from code, reconciler diff ages.
  Mitigation: diff age escalation; self-hosting P4 makes rot
  visible as its own work queue.
- **R7 Solo-operator bus factor / defendability**: Patrik must be
  able to explain every subsystem at maturita. Mitigation: ADRs per
  phase, demo rehearsal gates, scope cuts to teachability over
  feature count (same rule as slop F11).
- **R8 Public repo + secrets**: darkfactory-new is public; live-
  looking keys exist in old transcripts folded into private-agents.
  Mitigation: secret-pattern scan in CI from first commit, secrets
  refs only (INV-F11), nothing copied from private-agents harnesses.

## 9. Decisions needed from Patrik (in order)

1. Claim categories v1 = packaging/fleet/governed-e2e/web-ux? (P0)
2. Cap defaults: per-run wall-clock / tokens / retries numbers. (P2)
3. Local model hardware: fix s002, use desktop/Mac, or revisit
   local-only with eyes open? (P2 entry)
4. Seed PRD scope: factory PRD covering P0–P1 only, or P0–P3
   aspirational with stages? (P1; recommendation: P0–P1 exact,
   later stages as STAGE nodes)
5. Dockflow = target or parallel (already open; affects P3 panel).
6. Maturita demo scope lock date — when P2 must be demoable or
   fallback recording is captured.

## 10. Acceptance summary (phase gates, evidence not prose)

| Phase | Done means (evidence) |
|---|---|
| P0 | Negative tests green; ledger replay on fresh DB; scope renders on all projections, drift test CI |
| P1 | Own PRD compiles + G0–G3 + approved plan; reconciler truthful diff on old DarkFactory |
| P2 | Throwaway issue → draft PR + evidence record; mock substitution rejected live; cap + sandbox-escape fail-closed demos |
| P3 | Fleet `n/N` exact, zero out-of-lane mutation; Patrik approves plan + inspects claim in Dockflow live; surface parity trace |
| P4 | Merged self-produced commit with full task/run/evidence/claim chain, scope stated by system |
| P5 | Each item own ADR + spike kill criteria before build |

No phase is done because an agent says so. Each gate produces a
claim record; the record's scope is the status.

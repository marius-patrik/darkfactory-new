# darkfactory-new — scaffold + agent rules (pre-build plan, 2026-12-27)

**Plan only. No build code, no scaffold created, nothing authorized by
this file.** Repo `marius-patrik/darkfactory-new` exists (public, created
2026-12-27 evening, per plan); old `DarkFactory` survives untouched,
`DarkFactory-paper` stays pinned maturita evidence. First commit / push /
branch-protection change = Patrik gate.

Sources: `darkfactory-new-plan-2026-12-27.md` (P0–P4, locked decisions,
INV-F1..F12 — wins on scope/order), `slop-scaffold-agent-rules.md`
(scaffold/agent-rule shape, adapted not copied),
`slop-risks-spikes.md` (false-green discipline). Companion:
`dfnew-risks-spikes.md` (spikes/kill criteria per phase).

Thesis every rule protects (plan §0): PRD is a program; typed PRD → IR →
skeleton/contracts/task plan/reconciliation; agents fill bodies inside
declared structure, in container sandboxes, under `allow_write`;
completion only from evidence (exit codes, SHAs, digests, readbacks,
invariant results), never prose; a claim is a typed record bound to
evidence, never a name; fail-closed per unit, partial convergence
reported honestly; seed = factory builds itself, after a hand-built
kernel small enough to trust.

Ordering law: **truth machinery before autonomy.** P0 kernel of truth
(no agents) → P1 PRD compiler + gates G0–G3 (no code-writing agents) →
P2 sandboxed execution (agents enter, caged) → P3 fleet + Dockflow panel
→ P4 self-hosting. P5 is explicitly not now. No phase claims a scope its
evidence doesn't cover.

---

## 1. Stack decision: Bun/TypeScript now, Rust later — justified, falsifiable

| Layer | Choice | Why / rejected |
|---|---|---|
| Language | **TypeScript on Bun** | See justification below |
| DB | Postgres 17 canonical; PGlite embedded local dev, real PG server multi-process | Decided (plan §3). SQLite rejected (concurrency/JSONB). JSON ledger = degraded label only, never canonical |
| Queue | Postgres `SKIP LOCKED` jobs table | No Redis/Temporal infra yet |
| Validation | Zod from one registry → TS types + JSON Schema + DB checks | Hand-duplicated types drift; drift = false-green surface |
| Sandbox | Git worktree + Docker/Podman container per run, capability network policy | Bare host exec unsafe; Firecracker ops cost later (P5 spike, not dependency) |
| Models | **Local only**, provider-agnostic gateway (Ollama/llama.cpp/vLLM class) | Patrik 20:51–20:52; API fallback is not a fallback, it is a decision reversal needing his explicit call |
| GitHub | Adapter over existing identity, no silent token fallback | `gh` subprocess mutation was an old defect; no new App yet (20:52) |
| MCP | Official SDK, tools generated from registry | Hand-written tools drift from guards |
| UI | Dockflow panel (React/Dockview), panel type only | Inside-dashboard decision 20:52; no separate app, no Dockflow fork |
| Wiki/knowledge | Markdown files (`private-agents`) | DB blobs lose diff/review |

### Bun/TS vs Rust — why TS wins *for P0–P4*, and when it stops winning

For TS/Bun now:

1. **Speed to truth machinery.** P0's value is the claim/evidence type
   system + negative tests, not throughput. TS discriminated unions make
   "mock evidence cannot satisfy live category" (INV-F2) a type error;
   Zod gives one registry → runtime + JSON Schema + DB checks for free.
   Rust would spend the same calendar on ownership/async plumbing before
   the first negative test exists.
2. **Same substrate as slop + Dockflow.** One registry → CLI/API/MCP/GUI
   projections (plan §3/§4) is a TS-native pattern; Dockflow panel is
   React. A Rust kernel now means two languages across the panel seam
   before the seam contract is even frozen.
3. **PGlite/Postgres, MCP SDK, GitHub adapter ecosystems are TS-first.**
   Each is a block-0 smoke with a named fallback (§5); in Rust each is a
   research project.
4. **Defendability.** Patrik must explain every subsystem at maturita
   (plan R7). TS he can read/modify live; a Rust kernel he didn't write
   is a defense liability until the framework phase makes it the subject.

Against TS/Bun, honestly (these are real, priced in, not waved away):

1. **Sandbox/daemon is exactly where Rust is better:** single static
   binary, no runtime in container images, stronger process/signal
   control, memory safety around untrusted agent output parsing.
   Mitigation now: executor is a thin, isolated package (§2) behind a
   typed interface, so the Rust port replaces one package, not the system.
2. **Bun maturity:** PGlite-under-Bun, MCP-SDK-under-Bun, container
   tooling compat are unverified (spike S0.2, risks file). Fallback is
   Node for the daemon (same TS, same types) — decided by smoke, not taste.
3. **Type-level guarantees are weaker than Rust's** (no linear types for
   claim issuance, `any` escape hatch). Mitigation: strict tsconfig
   (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`), `@ts-ignore`
   ban in CI, runtime verifier as second line — types prevent, verifier
   proves; neither alone is the claim.

Rust trigger (not a date): framework phase reopens (slop ADR-01.1 same
call), OR executor/daemon becomes the bottleneck/security surface in
measured evidence, OR P4 self-hosting re-expresses kernel in slop and
ejects it (plan §4 seam 4 — P5+ spike with kill criteria). Until a
trigger fires, "port to Rust" proposals are scope creep (§3.3).

State ownership (plan §3, slop ADR-00 lesson): **one daemon owns
Postgres/PGlite + ledger single-writer; GUI/CLI/TUI/MCP/API are clients.**
No surface opens the DB directly. Schema-hash handshake on connect;
mismatch = refusal naming both hashes. This is decided before P0 code,
not discovered at P3 (slop R1/F9 is the cautionary tale).

## 2. Repo scaffold tree (create exactly this, on Patrik's go)

Single package, Bun + TS, no workspaces day one. Folders are package
boundaries (§2.1); extraction later is a move, not a redesign, because
import rules already enforce it. Tree is phase-annotated: a folder is
created in its phase, not stubbed early — empty future folders are
scope-creep bait and false-green scenery.

```
darkfactory-new/
  package.json            # scripts only: dev/test/verify/typecheck/ci
  bun.lock                # committed; pins are evidence
  tsconfig.json           # strict, noUncheckedIndexedAccess, exactOptionalPropertyTypes
  .gitignore              # node_modules, .df-data/, *.db, .env*, worktrees/
  .editorconfig
  AGENTS.md               # §3 rules verbatim-short; every agent reads first
  README.md               # thesis, phase map, honest scope, claim categories
  MATURITA.md             # demo arc (plan §6), defense Q&A, limitations first-class
  .github/workflows/ci.yml  # §5; inert until Patrik pushes
  .gitleaks.toml          # §5 secret scan config, from first commit
  src/
    cli.ts                # `df` multicall dispatch ONLY, no business logic
    daemon/               # P0: sole DB/ledger owner, schema-hash handshake,
                          #     SKIP LOCKED job loop, client protocol
    kernel/               # P0: claim/evidence types+verifier, category table,
                          #     state machines (PRD/node/task/run/claim/gate/fleet),
                          #     identity binding, capability grants
    ledger/               # P0: append-only hash-chained events, replay verifier
    store/                # P0: Store interface, PGlite impl, PG impl, DDL/migrate
    registry/             # P0: function registry (one registry -> projections),
                          #     exposure declarations, default-deny factory writes
    prd/                  # P1: schema, deterministic compiler -> IR, node kinds
                          #     GOAL/ACT/PERM/REQ/SCR/CMP/FN/API/DATA/EVT/FLOW/
                          #     PLG/CFG/INV/NFR/STAGE/DEC/RISK
    gates/                # P1: G0-G3 findings + clarification questions
                          #     (choice/score/noul, tap-answerable)
    derive/               # P1: skeleton, contracts, task plan (allow_write globs,
                          #     depends_on, verification block, budget)
    reconcile/            # P1 read-only diff; P3 fleet repair lanes
    executor/             # P2: worktree+container per run, allow_write enforce,
                          #     network policy, checkpoints, budget hard-stop
    models/               # P2: local-only gateway interface + backends,
                          #     typed Jev-style decisions, prose never parsed
    github/               # P2: adapter, existing identity, draft-PR flow
    evidence-producers/   # P2: fleet / governed-e2e / web-ux / packaging+SBOM,
                          #     throwaway consumer first, one per category
    fleet/                # P3: per-repo isolation, ineligible-* classification,
                          #     n/N convergence, invariant tests in-engine
    surfaces/             # P0 CLI/API/MCP projections; P3 TUI/webhooks/workers;
                          #     Dockflow panel lives in Dockflow, consumes API/MCP
    verify/               # all phases: negative-test harness, drift tests,
                          #     invariant mutation checks (P4), report types
  prd/
    factory.prd.*         # P1: factory's own seed PRD (hand-written; scope = plan §9.4)
  fixtures/               # must-refuse / must-catch, independently authored (§3.2)
    refuse-mock-as-live.*  refuse-scope-elision.*  refuse-silent-fallback.*
    refuse-write-outside-allow.*  planted-drift.*  ineligible-repo-*/
  tests/
    kernel-negative.test.ts   # fix.md §3 negative tests 1-12, written FIRST (P0)
    ledger-replay.test.ts     claim-projections.test.ts
    prd-compile.test.ts       gates.test.ts        reconcile.test.ts
    executor-sandbox.test.ts  fleet-isolation.test.ts  parity.test.ts
  scripts/
    smoke.ts              # phase-entry stack smoke, prints fallback verdicts
    evidence.ts           # collects gate evidence packet (§3.4), fail-closed
    boundaries.ts         # import-DAG check (§2.1), run in CI
  docs/
    architecture.md  claims.md  adr/   # ADR per phase (plan R7 defendability)
  evidence/               # gate packets, append-only, committed per gate
    .gitkeep
```

Scaffold rules:

- **No `utils/` junk drawer.** Shared code goes in the lowest folder
  that owns the concept, or it doesn't exist yet.
- **Generated files regenerable, never hand-edited** (INV-F10): skeleton/
  contract output hash-detected; human edit = three-way conflict, never
  silent overwrite. Generated output not committed except `evidence/`
  packets, lockfile, and the seed PRD.
- **Secrets are refs only** (INV-F11): no secret values in repo, PRD, IR,
  ledger, logs, or evidence packets — ever. Public repo (plan R8):
  nothing copied from `private-agents` harnesses/transcripts, where
  live-looking keys exist. Secret scan from first commit (§5), not added
  after first leak.
- **No `.df` config in app phase** (voided 2026-12-27); parameters are
  registry data until framework phase decides `.df` syntax. `df` CLI
  prefix reserved for factory; `slop` CLI separate.
- Line budget per phase declared in its gate packet; over = scope leak
  named in report, not silently absorbed. (No invented global number:
  P0 kernel should be small enough to trust — if it isn't, that's the
  finding.)

### 2.1 Package boundaries (folder = package, enforced by imports)

Imports flow down only, never sideways-up, no cycles. CI checks this
(§5); a cycle is a build failure, not a style note.

```
cli.ts ──▶ surfaces ──▶ registry ──▶ kernel ──▶ ledger ──▶ store(interface)
  │           │            ▲            ▲                      ▲
  │           ▼            │            │                      │
  └────▶ daemon ───────────┴── prd/gates/derive/reconcile ────┘
              executor ──▶ models, github, kernel (capabilities only)
              fleet ──▶ reconcile, github, kernel
              evidence-producers ──▶ kernel (record only), executor/fleet outputs
              verify ──▶ everything (read/execute only); nothing imports verify/
```

| Boundary | Owns | May import | Must never import |
|---|---|---|---|
| `kernel/` | Claim/evidence types, category table, verifier, state machines, identity, capabilities. **The contract.** | `ledger/` types, `store/interface` | surfaces, executor, models, github, any renderer |
| `ledger/` | Hash-chained append, replay | `store/interface` | kernel logic (events are data), surfaces |
| `store/` | Store interface, PGlite + PG impls, DDL/migrate | nothing in `src/` except shared types | kernel, surfaces, executor |
| `registry/` | Function registry, exposure, projection generation | `kernel/` | store impls, surfaces (surfaces consume registry) |
| `daemon/` | Single-writer ownership, job loop, handshake | kernel, ledger, store, registry | surfaces' rendering, Dockflow anything |
| `prd/` `gates/` `derive/` `reconcile/` | Compiler→IR, G0–G3, derivers, diff | kernel, store/interface | executor, models (P1 has no agents — enforce structurally) |
| `executor/` | Worktree/container, `allow_write`, caps, checkpoints | kernel (capability/claim types), models, github | store impls, ledger writes except via daemon API |
| `models/` | Local gateway, typed decisions | kernel types | github, store, surfaces; **any network egress to non-local endpoints** |
| `github/` | Adapter, identity binding | kernel types | store, models; raw token handling outside identity binding |
| `evidence-producers/` | Live evidence per category | kernel (record), executor/fleet outputs | claim issuance for own evidence (INV-F5 independent issuer) |
| `fleet/` | Per-repo lanes, `n/N` | reconcile, github, kernel | executor internals |
| `surfaces/` | CLI/API/MCP/TUI/webhook projections | registry, kernel types | store impls (daemon mediates), executor internals |
| `verify/` | Negative/drift/mutation harness, report types | all (read/execute) | — but nothing imports `verify/` |
| `cli.ts` | Dispatch + exit codes | surfaces, verify | business logic of any kind |

Structural phase enforcement: P1 packages *cannot* import `executor/` or
`models/` because those folders don't exist yet; P0 cannot import `prd/`.
Phase order is a compile error if violated, not a convention.

Frozen contracts (phase entry, integrator writes, then locked):
P0 — claim/evidence/category types, ledger event shape, store interface,
registry shape, identity/capability shape. P1 — PRD schema + IR shape,
gate finding/question types, task-plan shape. P2 — executor run record,
model-gateway decision types, evidence-producer record shapes. Change
after lock = contract-change protocol (§3.3).

Invariants as boundary law (INV-F1..F12, plan §7): truthful status only
from evidence · mock evidence cannot satisfy live category (type-level) ·
scope in claim, projections never elide · identity binding, no silent
fallback · independent issuer for live claims · append-only hash-chained
ledger, replay reconstructs · `allow_write` sandbox-enforced · per-unit
fail-closed, batch partial honesty · IDs immutable, supersede don't
overwrite · generated files regenerable, human edit = conflict · secrets
are refs only · deterministic compile/derive.

Exposure law: dashboard expose-all (D4) does **not** transfer to factory
authority (plan §1). Factory writes default-deny per function in the
registry; every projection inherits the same guard (human/agent parity).

## 3. Agent rules

### 3.1 Exclusive write scopes (one owner per path, no exceptions)

Lanes are phase-scoped; a lane exists only in its phase. Integrator is
one named agent throughout.

| Lane | Phase | Writes only | Reads |
|---|---|---|---|
| **K — Kernel/ledger** | P0 | `src/kernel/`, `src/ledger/`, `tests/kernel-negative.test.ts`, `tests/ledger-replay.test.ts` | plan, fix.md §2–3 |
| **S — Store/daemon** | P0 | `src/store/`, `src/daemon/` | kernel types (locked) |
| **R — Registry/surfaces** | P0, P3 | `src/registry/`, `src/surfaces/`, `tests/claim-projections.test.ts`, `tests/parity.test.ts` | kernel + registry contracts |
| **C — PRD compiler/gates** | P1 | `src/prd/`, `src/gates/`, `tests/prd-compile.test.ts`, `tests/gates.test.ts`, `prd/factory.prd.*` (draft; Patrik approves scope) | kernel types |
| **D — Derive/reconcile** | P1, P3 | `src/derive/`, `src/reconcile/`, `src/fleet/`, `tests/reconcile.test.ts`, `tests/fleet-isolation.test.ts` | IR contract |
| **X — Executor/models/github** | P2 | `src/executor/`, `src/models/`, `src/github/`, `tests/executor-sandbox.test.ts` | kernel capability types, task-plan contract |
| **E — Evidence producers** | P2 | `src/evidence-producers/`, `fixtures/` (live-category fixtures) | category table (locked) |
| **V — Verify/docs** | all | `src/verify/`, `README.md`, `MATURITA.md`, `docs/`, sealed fixtures (§3.2) | everything |
| **Integrator** | all | `src/cli.ts`, `package.json`, `tsconfig.json`, `.github/`, `.gitleaks.toml`, `scripts/`, `AGENTS.md`, `evidence/` | everything |

- Nobody edits another lane's files. Need a change there → request to
  owner lane with exact diff intent; owner applies or refuses with reason.
- Shared test files don't exist; each lane owns its tests. Cross-lane
  behavior tested by V (fixtures/drift) and R (parity), never by reaching
  into another lane's test file.
- One lane = one agent at a time. Handoff = evidence packet (§3.4) +
  open-items list; incoming agent re-runs lane tests before touching code.
- Parallelism within dependency order, max parallel, cheap lanes first:
  P0: K first (contracts + negative tests), then S+R in parallel, V
  throughout. P1: C then D (D needs IR contract), V sealed fixtures in
  parallel. P2: X and E in parallel once task-plan contract locked; E's
  throwaway consumer before any real repo. P3: D (fleet) ∥ R (panel
  contract/fixtures); panel itself is Percy/Dockflow-side — R writes the
  factory API contract + labelled fixtures, never Dockflow code.
  Idle lane picks up fixtures/docs in its own scope, never poaches.
- **Factory agents (P2+, the product itself) obey the same rules via
  `allow_write`:** a task's write scope is its lane, enforced by sandbox
  (INV-F7), not by prompt. What we demand of builder agents now is what
  the factory must enforce mechanically later — dogfood the rule shape.
- Coordinate-only boundaries: Dockflow/Percy scope, frozen repos (26),
  old `DarkFactory`, `private-agents` content — read for evidence where
  already authorized, never write, never copy secrets/transcript material
  into this public repo.

### 3.2 Evidence, no false green

- **Done = evidence attached.** Every gate claim cites: command run,
  exit code, counts (tests run/skipped, repos `n/N`, traces), commit SHA,
  digests where applicable. "Works", "should work", screenshots alone =
  not done. A claim record's scope *is* the status (plan §10).
- **Category-stamp every claim.** v1 categories (proposed, Patrik
  confirms — plan §9.1): `packaging`, `fleet`, `governed-e2e`, `web-ux`.
  `local-suite` evidence kind type-cannot satisfy live categories.
  Never bare ✓, never "done" without scope. `unverified` / `partial` /
  `ineligible-*` are visible, allowed states — hiding them isn't.
- **Mock/stub/fixture stamped, never live.** Fixture data for Dockflow
  panel, stub model backend, PGlite-vs-PG differences, throwaway-consumer
  evidence: labelled in UI/CLI/report exactly as what they are. A stub
  passing a gate marked "live" = false green = gate void, redo.
- **Skips enumerated, skip ≠ pass. 0 tests executed = fail.** Negative
  tests are tests: a must-refuse input that succeeds (mock-as-live,
  scope elision, silent identity fallback, write outside `allow_write`,
  network egress) is a failure, same weight as a crash.
- **Independent fixtures.** Must-refuse/planted-drift fixtures authored
  by V (or an agent who didn't write the mechanism), sealed until verify
  runs. A planted failure the mechanism author planted proves the harness
  catches that plant, nothing more (slop R4).
- **Independent issuer** (INV-F5): evidence producer never issues its own
  live claim; builder agent never approves its own gate. No self-approval,
  human or agent.
- **UI acceptance = Patrik's screen.** Headless snapshot/parity test is
  evidence, not acceptance. Dockflow panel gate stays "unverified in
  Patrik's view" until he approves a plan + inspects a claim live (P3 gate).
- **No silent fallback anywhere:** identity, token, model backend, store,
  network policy — degraded ⇒ degraded scope or failure, ledgered, never
  same claim (INV-F4). Local-model unavailable ≠ API call; it is a
  blocked gate + Patrik decision.
- Report format per lane/gate, minimal: result first, evidence lines,
  skipped/unverified named, blocker/decision last. No recaps.

### 3.3 Gates and hard stops

- **Patrik gates (explicit go required, never inherited):** first
  commit/push to `darkfactory-new`, merge to main, delete anything,
  spend, send/publish externally, touch frozen repos / Dockflow / Percy
  scope, revisit local-only models, change claim categories, set cap
  defaults. Local commits on a work branch per gate are pre-authorized
  only if Patrik's build go says so — ask once at scaffold time.
- **Phase gates are plan §10 verbatim** (§6 below). Next phase starts
  only when exit evidence exists or a cut/downgrade decision is recorded
  with the downgraded claim sentence. Behind → cut in plan §6 order:
  P3 TUI/webhooks → P2 `web-ux` producer → P1 deriver breadth.
  **Never cut:** claim verifier, negative tests, ledger replay, scope
  labelling.
- **Contract-change protocol:** frozen contracts (§2.1) change only with
  integrator + affected lane owners agreeing in writing in `evidence/`,
  all lanes re-running tests, fixtures regenerated in same commit.
  No drive-by contract edits inside a feature commit.
- **Fallback triggers timeboxed, not debated:** PGlite-under-Bun, MCP SDK,
  Docker/Podman availability, local-model runtime — each ≤30 min smoke at
  phase entry; fail → named fallback (Node daemon / hand JSON-RPC /
  other container runtime / blocked-on-hardware), decision in `evidence/`
  + README honest-scope. Fallback taken ≠ failure; hiding it = failure;
  claim downgraded in same commit.
- **Scope-creep hard stop:** slop/framework/harness/model work, `.df`,
  TSX/Rune codegen, knowledge graph, multi-repo fan-out planning = P5,
  each needs own ADR + spike kill criteria before build (plan §10).
  Seams allowed are plan §4 only (e.g. task verification may call
  `slop verify` and record its tier report as evidence). An agent wanting
  P5 scope writes a spike proposal, not code.
- Secrets never read/copied/printed; existence only. No credential
  folders, no circumventing.

### 3.4 Evidence packet (per gate, `evidence/gate-<phase>-<slug>.md`)

```
gate / commit SHA / lane(s) / date-time
claims: each category-stamped with scope, counts real (n/N where batch)
commands: exact, exit codes
skipped + unverified + ineligible: enumerated, or "none"
fallbacks/stubs/fixtures active: named, labelled
identity + model backend + store mode: named (no silent anything)
cut/downgrade decisions: what, why, who decided, replacement claim sentence
next phase unblocked: yes/no + dependency state
```

Append-only; corrections supersede with new packet referencing old,
never edit history (ledger rule applied to ourselves). From P2, packets
are themselves claim/evidence records in the system where possible —
the factory's own gates are its first consumer.

## 4. Branch / PR rules

- `main` is protected once Patrik enables it (proposed settings, his
  approval at first push): required CI jobs §5 green, integrator review,
  force-push off, no direct pushes. **Green CI ≠ done; merge = Patrik
  gate regardless of green** (standing rule). Until protection is on,
  agents behave as if it is.
- One branch per lane-task: `p<phase>/<lane>-<slug>` (e.g.
  `p0/k-claim-verifier`). One lane's branch touches only its write scope
  (§3.1) + its tests; CI boundary job enforces imports, integrator
  enforces path scope at review.
- PR = draft by default. PR body = evidence packet summary: claims with
  scope/category, commands + exit codes, skipped/unverified, fallbacks
  active. PR without evidence section = not reviewable, sent back.
- Factory-produced PRs (P2+): always draft, always with task/run/
  evidence/claim chain linked; merge stays human-gated forever in this
  plan (hard gate: merge/publish/spend/send need explicit go). Exit-0-
  empty-diff run = failure, no PR (kept from old DarkFactory).
- No force-push to shared branches; supersede with new commits (IDs
  immutable, INV-F9, applies to our history too). Rebase own unshared
  branch only.
- Commit per gate, message = gate + scoped claims. Contract changes in
  own commit, never folded into feature commits (§3.3).
- Generated-file diffs in PR must be reproducible: CI regenerates and
  diffs (INV-F10/F12); hand-edited generated file = PR blocked.

## 5. CI gates (`.github/workflows/ci.yml`, planned — inert until push)

Local equivalent `bun run verify:ci`, same steps same order — CI must
never be the first place a gate runs. Fail-closed: any step red = merge
blocked, no override without Patrik; skipped job = failed gate, named.

| # | Job | Gate |
|---|---|---|
| 1 | `secret-scan` | gitleaks (or equiv.) over full history + diff, `.gitleaks.toml` tuned for key patterns; any hit = fail + rotate-first incident note. Runs **first**, from first commit (public repo, plan R8) |
| 2 | `typecheck` | `tsc --noEmit` strict; zero errors, zero `@ts-ignore`/`any`-escape without linked issue + expiry |
| 3 | `boundaries` | Import-DAG check §2.1 (`scripts/boundaries.ts`); cycle/forbidden/phase-early import = fail |
| 4 | `unit` | `bun test` all lanes; executed count > 0 asserted; skips enumerated, skip ≠ pass |
| 5 | `negative` | fix.md negative tests 1–12 + every `fixtures/refuse-*` refused with reason; success-on-refusal = fail. Grows per phase, never shrinks |
| 6 | `ledger-replay` | Replay reconstructs state from ledger alone on fresh DB (PGlite in CI; PG service job when multi-process claims made); hash-chain verifies; tampered-event fixture caught |
| 7 | `projection-drift` | Claim scope renders identically on CLI JSON / API / MCP (P3: +TUI/panel fixture); any elision = fail (plan R1) |
| 8 | `determinism` | Same PRD input → byte-identical IR; derivers regenerate clean diff (INV-F12/F10). P1+ |
| 9 | `sandbox` | Executor escape fixtures: write outside `allow_write`, network egress, cap overrun → fail-closed + ledger event. P2+; needs container runtime in CI or labelled local-only evidence (never silently skipped) |
| 10 | `fleet-isolation` | Empty/archived/no-ref/conflicting repos classified `ineligible-*`/fail-closed per repo, batch never crashes, counts exact `n/N`. P3+ |
| 11 | `hygiene` | Lockfile committed + frozen install; no TODO/FIXME without owner+date; line-count vs phase budget reported; SBOM/license check on packaging claim path |

- Matrix: Linux CI primary. Windows/macOS determinism job for
  hash/canonical bytes if available (CRLF/path-separator leaks are a
  known determinism trap, slop R14); Patrik's machines verified live,
  not by CI claim.
- Artifacts per run: verify report, drift/escape counterexample if any,
  evidence packet. In-repo packets are durable record; CI artifacts are
  convenience.
- Performance smoke (non-blocking, reported): daemon cold start, claim
  verify latency, ledger replay time at N events, executor run overhead.
  Numbers in evidence; no thresholds invented before first measurement.
- CI itself is an evidence producer with a category ceiling: CI green
  supports `packaging`/`local-suite` claims only. It can never, by
  construction, satisfy `fleet`/`governed-e2e`/`web-ux` — that type
  boundary is tested by job 5, not asserted in prose.

## 6. Definition of done (per phase = plan §10, evidence not prose)

| Phase | Done means (evidence) | Explicitly not done if |
|---|---|---|
| P0 | Negative tests 1–12 green; ledger replay on fresh DB; `packaging-only` claim scope renders on CLI/API/MCP, drift test in CI | Any surface elides scope; replay needs side state; mock satisfies live category in any fixture |
| P1 | Factory's own seed PRD compiles deterministically, passes G0–G3 with questions answered, derives human-approved task plan; reconciler truthful diff on old `DarkFactory` incl. #2718/#2727 as known drift | IR non-deterministic; reconciler misses known drift; plan approved without `allow_write`/verification/budget per task |
| P2 | Throwaway-repo issue → draft PR + evidence record (run IDs, SHA, digests); planted mock-evidence substitution rejected live; budget cap kill-switch demonstrated; sandbox escape (write/egress) fails closed + ledgered | Real repo used before throwaway; model backend not local/named; cap is advisory; PR not draft |
| P3 | Fleet run over current fleet reports exact `n/N`, zero out-of-lane mutations; Patrik approves plan + inspects claim in Dockflow live; CLI/API/MCP/TUI parity trace (same action/guard/ledger shape) | Binary green for partial convergence; panel accepted from probes/screenshots; parity via in-process calls only |
| P4 | Merged commit to `darkfactory-new` whose task/run/evidence/claim were all produced by darkfactory-new, human merge only human step, scope stated by system; invariant-weakening branch caught as drift/claim failure | Self-hosting claimed from a staged/trivial change without full chain; partial labelled as full |
| P5 | Each item own ADR + spike kill criteria before build | Anything P5 built on enthusiasm |

Global done rules, every phase: evidence packet committed (§3.4);
skipped/unverified enumerated; fallbacks labelled with downgraded claim;
ADR written (defendability); README honest-scope updated in same commit;
Patrik live-view check requested where UI/claim surface changed (last
message). No phase is done because an agent says so.

## 7. Open decisions blocking scaffold (Patrik, plan §9 order)

1. Claim categories v1 = `packaging`/`fleet`/`governed-e2e`/`web-ux`? (P0)
2. Build go itself + local-commit pre-authorization + branch-protection
   settings at first push. (scaffold)
3. Cap defaults: per-run wall-clock / tokens / retries numbers. (P2)
4. Local model hardware: fix s002, use desktop/Mac, or revisit
   local-only with eyes open? (P2 entry — see risks file)
5. Seed PRD scope: P0–P1 exact (recommended) vs P0–P3 aspirational
   with STAGE nodes. (P1)
6. Dockflow = ratified target or parallel? (P3 panel; plan works either way)
7. Maturita demo scope lock date — P2 demoable or fallback recording. (§6 plan)

Until 1–2 land: this file + risks file are the whole deliverable.
Nothing scaffolded.

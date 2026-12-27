# darkfactory-new ADR set 01 — P0 truth kernel

Status: **proposed, pending Patrik approval**, 2026-12-27. Design only; no
build code authorized by this file. Repo: `marius-patrik/darkfactory-new`
(public), plan in `docs/PLAN.md` at commit `84a6338` as reported to this
track. Sources read for this set:
`darkfactory-new-plan-2026-12-27.md` and
`darkfactory-factory-design-2026-12-27.md` in this directory.

Scope: P0 only — claim/evidence types and categories, verifier and its
negative tests, hash-chained ledger and replay, identity binding with no
silent fallback, state machines, one function registry, Postgres/PGlite
storage, invariants. P1 PRD compiler, P2 sandbox executor, P3 fleet/Dockflow
panel, and P4 self-hosting appear only as consumers of kernel contracts;
their internal designs are later ADR sets.

## Locked inputs (not re-decided here)

| Input | Consequence for the kernel |
|---|---|
| Containers per run (Docker/Podman) | Run evidence must bind image digest + sandbox policy digest (DF-002, DF-020) |
| Executor models local only | Model identity is a local runtime + model digest; API-model evidence cannot satisfy executor claims (DF-006, DF-020) |
| Reuse existing GitHub identity, no new App yet | Identity records observed GitHub actor/scopes; unknown scope = degraded, never assumed (DF-006) |
| Factory UI inside dashboard (Dockflow panel) | Kernel exposes registry/API/MCP; panel is a client, never a second store (DF-013, DF-014) |
| All surfaces, one registry, human/agent parity | GUI/CLI/TUI/MCP/API/DB-read/workers/webhooks are projections of one registry (DF-013) |
| Budget caps default-on, adjustable | Cap policy is a versioned, ledgered kernel record; enforcement lands P2 (DF-020) |
| Seed: factory builds itself | Bootstrap trust root is hand-built and cannot self-certify (DF-021) |
| Factory writes gated | Dashboard expose-all does not transfer; exposure ≠ invocability ≠ authority (DF-013) |
| App first; framework/harness/model later, not dead | TypeScript/Bun kernel now; no `.df`, no slop dependency in P0 |
| Dates dead, quality first; done = Patrik's screen, real data | P0 gate is evidence, and UI claims need Patrik-view evidence, not probes (DF-003) |

## How to read these ADRs

Every ADR has: context, decision, alternatives rejected, consequences,
acceptance test, open Patrik decision (or `none`). `MUST`/`MUST NOT` are
normative. Schemas are exact: field names, types, and constraints in this
file are the contract later code is tested against; changing one is a new
ADR superseding the old, never an in-place edit after approval. Proposed
defaults are marked `(default)` so Patrik can approve the set wholesale and
only override exceptions. Consolidated open decisions: §22.

## Decision index

| ADR | Title | One-line decision |
|---|---|---|
| DF-001 | Claim record | A claim is a typed, scoped, supersedeable assertion; never a name or status string |
| DF-002 | Evidence record | Evidence is a typed observation bound to subject, identity, and digest |
| DF-003 | Claim categories v1 | Versioned category table; evidence slots, not prose, decide what satisfies a claim |
| DF-004 | Verifier | Pure, deterministic, fail-closed; typed findings, no partial credit |
| DF-005 | Negative tests | The rejection catalogue is the P0 acceptance contract, written first |
| DF-006 | Identity binding | Explicit pinned credential, observed scopes, no silent fallback, degraded = narrower |
| DF-007 | Independence | Live claims need an issuer independent of producer by actor, credential, and run |
| DF-008 | Ledger | Append-only, hash-chained, gapless-seq event log; single writer |
| DF-009 | Replay | State is a projection; replay from genesis or anchored snapshot must reproduce it |
| DF-010 | State machine discipline | Illegal transitions unrepresentable; every transition is a guarded ledger event |
| DF-011 | Lifecycle machines | PRD/node/plan/task/run/question/gate machines frozen now, tables land per phase |
| DF-012 | Claim/gate/fleet machines | Scope never upgrades in place; fleet convergence is `n/N`, never binary |
| DF-013 | One registry | Every surface is a generated projection; factory writes default-deny |
| DF-014 | Daemon ownership | One daemon owns DB + ledger; clients handshake schema hash or are refused |
| DF-015 | Storage | Postgres 17 canonical, PGlite embedded local, identical migrations |
| DF-016 | Canonical forms | UUIDv7 IDs, RFC 8785 canonical JSON, SHA-256 digests, explicit time semantics |
| DF-017 | Invariants | INV-F1..F12 each mapped to an enforcement layer and a mutation test |
| DF-018 | Errors/idempotency/concurrency | Typed error codes; idempotency keys; optimistic entity versions |
| DF-019 | Secrets | References only, redaction at the boundary, public-repo safe |
| DF-020 | Authorization envelope + caps | Every gated action/run carries capability + cap policy snapshot; hard stop |
| DF-021 | Bootstrap trust root | Hand-built kernel, seed PRD, first claims issued by a human, no self-certification |

---

## DF-001 — Claim record: typed, scoped, supersedeable assertion

### Context

#2718: a name (`verifiedJobs`-style) was read as proof of a live property
the underlying evidence never established. Any design where status is a
string a human or agent can set will reproduce this. The claim must carry
its own scope so no projection can widen it (INV-F1, INV-F3, INV-F9).

### Decision

A claim is an immutable record created only by `claim.issue` after the
verifier (DF-004) passes. There is no API to set a claim's status, scope,
or category after issuance; correction is a new claim that supersedes, or
a revocation event. Exact schema (TypeScript view; SQL in DF-015):

```ts
type Claim = {
  id: Uuid;                        // UUIDv7, daemon-generated (DF-016)
  category: CategoryId;            // e.g. "packaging" (DF-003)
  category_version: number;        // integer >= 1, pinned at issuance
  scope: ClaimScope;               // structured, below
  subject: ClaimSubject;           // discriminated union, below
  statement: string;               // human sentence; display only, never parsed
  status: "issued" | "superseded" | "revoked";
  issuer: ActorRef;                // who issued (DF-006)
  producer_refs: ProducerRef[];    // runs/sessions that produced the evidence
  evidence_ids: Uuid[];            // >= 1; join table claim_evidence
  verifier_report_digest: Digest;  // sha256 of the passing report (DF-004)
  policy_version: number;          // trust policy the verifier ran under
  supersedes: Uuid | null;
  issued_at: Timestamp;            // daemon clock, UTC
  valid_until: Timestamp | null;   // derived from category freshness; null = no expiry
  schema_version: 1;
};

type ClaimScope = {
  label: ScopeLabel;               // coarse label, derived from category, stored
  environment: "local" | "ci" | "consumer" | "production" | "fleet";
  coverage: string;                // exact extent, e.g. "20 repos, 17 converged"
  exclusions: string[];            // what this claim does NOT cover; may be []
  // label is redundant with category by design: projections render the
  // label without joining the category table, so scope cannot be lost
  // by a lazy projection (INV-F3).
};

type ScopeLabel =
  | "packaging-only" | "local-verified" | "fleet-live"
  | "governed-live" | "web-live";

type ClaimSubject =
  | { kind: "repo_commit"; repo: string; commit_sha: GitSha; tree_sha: GitSha }
  | { kind: "artifact";    name: string; version: string; digest: Digest }
  | { kind: "deployment";  url: string; commit_sha: GitSha; deployed_digest: Digest }
  | { kind: "fleet";       fleet_id: string; repo_count: number;
      converged_count: number; ineligible_count: number; conflict_count: number;
      manifest_digest: Digest }
      // converged+ineligible+conflict+pending = repo_count; coverage string
      // "n/N converged" is rendered from these fields, never parsed back
  | { kind: "prd";         prd_id: Uuid; prd_version: number; ir_digest: Digest }
  | { kind: "run";         run_id: Uuid; head_sha: GitSha }
  | { kind: "system";      name: string; commit_sha: GitSha; config_digest: Digest };
```

Rules:

1. `statement` is display-only. No code path may branch on it. A claim
   whose statement says "live" but whose category is `packaging` is a
   packaging claim everywhere, and the verifier rejects statement/scope
   mismatch only via the label rule in DF-004 (finding `SCOPE_LABEL_MISMATCH`
   applies to structured fields, not prose parsing).
2. `scope.label` MUST equal the label the pinned category version declares
   (DF-003). It is stored, not computed at read time, so a later category
   edit cannot relabel history.
3. Expiry is derived, not a status: an issued claim past `valid_until`
   verifies as `stale` (DF-004) but remains `issued` in the ledger.
   Nothing silently deletes or downgrades it.
4. Supersession: new claim sets `supersedes`; old claim transitions
   `issued -> superseded` in the same transaction (DF-012). Chains are
   linear: a claim may be superseded at most once (DB unique constraint).
5. Revocation requires capability `claim.revoke` and a reason code
   (`evidence_invalidated | identity_compromised | issued_in_error |
   subject_changed`); revocation never deletes evidence.

### Alternatives rejected

- **Status string on the entity** (`verified: true`): the #2718 defect
  itself. Rejected unconditionally.
- **Free-text scope**: unrenderable consistently, elidable by projections.
- **Mutable claim with edit history**: two sources of truth (row vs
  history); supersede-only keeps one.
- **Coarse `packaging-only | live` scope** (factory-design §3 draft):
  `live` hides which live property was proven; replaced by structured
  scope + five labels. This supersedes that draft check constraint.

### Consequences

- Every surface renders `scope.label` + `coverage` + `exclusions` from the
  record itself; drift test (DF-013) compares projections byte-for-byte on
  these fields.
- Claim count grows monotonically; queries default to `status = issued`
  and not-stale, with explicit opt-in to history.
- Issuing a claim is a gated write (DF-013); reading is not.

### Acceptance test

- AT-001.1: Attempt to UPDATE any claim field via app role → DB permission
  error; via registry → no such function exists (registry snapshot diff).
- AT-001.2: Issue packaging claim; render via CLI JSON, API, MCP tool
  result; `scope.label = "packaging-only"` and exclusions identical in all
  three (drift test in CI).
- AT-001.3: Supersede twice concurrently → exactly one succeeds, other
  gets `CLAIM_ALREADY_SUPERSEDED` (DF-018).

### Open Patrik decision

- Scope label set: five labels above `(default)`, or keep binary
  `packaging-only | live`? Recommendation: five; binary caused #2718.

---

## DF-002 — Evidence record: typed observation bound to subject and identity

### Context

Evidence is the only thing that can move state (INV-F1). If evidence is a
log blob or a boolean, the verifier cannot distinguish a mock run from a
live readback (INV-F2), nor bind proof to the exact commit/artifact it
claims to cover. Identity must be inside the record, not ambient (INV-F4).

### Decision

Evidence is an immutable, append-only record of one observation by one
producer under one identity. Exact schema:

```ts
type EvidenceKind =
  | "local-suite"          // tests run on a dev machine / in sandbox
  | "invariant-run"        // invariant suite incl. negative tests
  | "ledger-replay"        // replay verifier output over a ledger range
  | "actions-run"          // GitHub Actions run readback
  | "consumer-readback"    // installed into a real consumer, read back
  | "registry-install"     // installed from a real registry
  | "browser-session"      // deployed UI exercised in a real browser
  | "human-review"         // named human inspected and attested
  | "sbom"                 // SBOM + license scan artifact
  | "github-readback";     // PR/branch/protection state read back via API

type Evidence = {
  id: Uuid;
  kind: EvidenceKind;
  verdict: "pass" | "fail" | "inconclusive";
  subject: ClaimSubject;           // same union as DF-001; must match claim
  producer: ProducerRef;           // { actor, run_id?, session_id?, tool }
  identity: IdentitySnapshot;      // DF-006; never null, never "ambient"
  environment: "local" | "ci" | "consumer" | "production" | "fleet";
  observed_at: Timestamp;          // when the observation happened
  recorded_at: Timestamp;          // when the daemon accepted it
  detail: EvidenceDetail;          // kind-specific, versioned, below
  log_digest: Digest | null;       // sha256 of full log, stored outside DB
  artifact_digest: Digest | null;
  readback_digest: Digest | null;  // required for *-readback kinds
  schema_version: 1;
};

type EvidenceDetail =
  | { kind: "local-suite"; command: string; exit_code: number;
      tests_passed: number; tests_failed: number; tests_skipped: number;
      sandbox_image_digest: Digest | null; allow_write_digest: Digest | null }
  | { kind: "invariant-run"; suite_version: string; invariant_ids: string[];
      negative_tests_passed: number; negative_tests_failed: number }
  | { kind: "ledger-replay"; from_seq: number; to_seq: number;
      head_digest: Digest; projection_digest: Digest; events_replayed: number }
  | { kind: "actions-run"; repo: string; run_id: number; workflow: string;
      event: string; head_sha: GitSha; conclusion: string }
  | { kind: "consumer-readback"; consumer_repo: string; installed_version: string;
      receipt_digest: Digest;
      fleet_counts?: { converged: number; ineligible: number;
                       conflict: number; pending: number; total: number } }
      // fleet_counts required iff subject.kind = "fleet"
  | { kind: "registry-install"; registry: string; package: string;
      version: string; integrity: string }
  | { kind: "browser-session"; url: string; authenticated_as: string;
      screenshot_digests: Digest[]; console_error_count: number }
  | { kind: "human-review"; reviewer: ActorRef; checklist_digest: Digest;
      notes_digest: Digest | null }
  | { kind: "sbom"; format: "spdx-json" | "cyclonedx-json";
      component_count: number; license_violations: string[] }
  | { kind: "github-readback"; repo: string; object: string;
      observed_state_digest: Digest };
```

Rules:

1. **Kind is type-level.** `local-suite` and `invariant-run` are
   *local kinds*; `consumer-readback`, `registry-install`,
   `browser-session`, `github-readback` are *live kinds*;
   `actions-run` is live only if `event` is not a synthetic dispatch by
   the producer itself (verifier checks `identity` vs producer, DF-007).
   Category slots (DF-003) name kinds explicitly; no kind substitutes
   for another, ever. This is INV-F2 as a type, not a convention.
2. `verdict = "inconclusive"` exists so producers can record honest
   non-results; it satisfies no slot. `fail` satisfies no slot but is
   recorded and visible (failure is evidence too).
3. Subject binding: evidence satisfies a claim only if subjects match on
   kind and all identifying fields (commit SHA, digest, repo). "Same repo,
   newer commit" is a mismatch, finding `SUBJECT_MISMATCH`.
4. Digests, not blobs: full logs/screenshots live in content-addressed
   file storage; DB holds digests. A digest that cannot be resolved to
   bytes at audit time downgrades the evidence to `unverifiable` in
   `claim.verify` output (it does not rewrite history).
5. `observed_at` may precede `recorded_at` (imported evidence) but
   freshness (DF-003) is computed from `observed_at`, and
   `recorded_at - observed_at > 24h` requires capability
   `evidence.import` and sets `detail` flag via identity snapshot
   (`imported: true`). Clock skew beyond ±5 min into the future is
   rejected at record time: `EVIDENCE_FROM_FUTURE`.
6. Evidence is never edited or deleted. Wrong evidence is countered by a
   revocation of claims using it (DF-001) plus new evidence.

### Alternatives rejected

- **Boolean `passed` + log URL**: URLs rot, booleans lie, kind invisible.
- **One generic JSONB detail**: verifier would parse prose-shaped data;
  discriminated union makes missing fields unrepresentable.
- **Evidence as ledger events only, no table**: queries (by subject, kind,
  freshness) need indexes; table is a projection of `evidence.recorded`
  events and rebuildable by replay (DF-009), so no second truth.

### Consequences

- Producers must know their kind and subject exactly; sloppy producers
  fail at record time, not at claim time.
- Storage cost is digests + indexes; log retention policy is separate
  (open decision below).
- `human-review` is evidence with a named human, not a comment thread.

### Acceptance test

- AT-002.1: Record `consumer-readback` without `readback_digest` → DB
  check constraint + Zod rejection (both layers tested).
- AT-002.2: Record evidence with `observed_at` 1h in future → rejected
  `EVIDENCE_FROM_FUTURE`, no row, no event.
- AT-002.3: Evidence for commit A attached to claim for commit B →
  verifier `SUBJECT_MISMATCH` (also NT-07, DF-005).

### Open Patrik decision

- Log/screenshot retention: keep forever content-addressed `(default)`,
  or prune after N days with digest-only remainder? Affects audit depth,
  not P0 build.

---

## DF-003 — Claim categories v1: versioned table, evidence slots

### Context

Plan §9 open decision 1: initial categories. Factory design proposed
`packaging / fleet / governed-e2e / web-ux`. But P0's own gate (negative
tests green, replay reconstructs) is none of those: calling it
`packaging` would be the first lie the kernel tells. Categories must also
evolve without relabeling issued claims.

### Decision

Categories are **versioned data**, not code enums. A category version is
immutable once any claim references it; changing requirements creates
version+1. Claims pin `(category, category_version)` (DF-001). Exact
schema:

```ts
type ClaimCategory = {
  category: string;                // "packaging"
  version: number;                 // >= 1
  scope_label: ScopeLabel;         // DF-001
  description: string;            // what this category does and does not prove
  slots: EvidenceSlot[];           // ALL slots must be satisfied
  min_independent_issuers: number; // DF-007; 0 = self-issue allowed
  freshness: Duration | null;      // max evidence age at issuance; null = none
  subject_kinds: SubjectKind[];    // allowed ClaimSubject kinds
  created_by: ActorRef;
  created_at: Timestamp;
  schema_version: 1;
};

type EvidenceSlot = {
  slot: string;                    // "live-consumer"
  kinds: EvidenceKind[];           // any ONE of these kinds satisfies
  min_count: number;               // distinct evidence records required
  environments: Environment[];     // allowed evidence environments
  distinct_producers: boolean;     // records must come from distinct producers
  identity_requirements: string[]; // e.g. ["github:authenticated","human:named"]
};
```

V1 category table `(default, pending Patrik)`:

| Category | Label | Slots (kind alternatives ×count, environment) | Indep. | Freshness | Subjects |
|---|---|---|---|---|---|
| `kernel` | `local-verified` | `invariant-run`×1 (local) + `ledger-replay`×1 (local) + `local-suite`×1 (local) | 0 | 7d | `repo_commit`, `system` |
| `packaging` | `packaging-only` | `local-suite`×1 (local\|ci) + `sbom`×1 (local\|ci) | 0 | 30d | `artifact`, `repo_commit` |
| `fleet` | `fleet-live` | `consumer-readback`×1 (fleet) + `github-readback`×1 (fleet) | 1 | 24h | `fleet` |
| `governed-e2e` | `governed-live` | `consumer-readback`×1 (consumer) + `github-readback`×1 (consumer) + `human-review`×1 (consumer) | 1 | 24h | `repo_commit`, `deployment` |
| `web-ux` | `web-live` | `browser-session`×1 (production) + `human-review`×1 (production) | 1 | 24h | `deployment` |

Binding rules:

1. `kernel` is the addition to the proposed four; it exists so P0/P1
   gates are claimed truthfully as `local-verified`, never dressed as
   packaging or live. Its description MUST state it proves nothing about
   any consumer, deployment, or fleet.
2. `packaging` description MUST state: proves the artifact builds, tests
   pass locally/CI, SBOM/license clean. Proves nothing about installation
   or use anywhere. This sentence is rendered wherever the claim is.
3. `web-ux` requires `human-review` in addition to `browser-session`:
   Patrik's screen is acceptance for UI; an agent-driven browser session
   alone cannot close a UI claim (locked input, quality rule). The human
   reviewer for `web-ux` MUST be Patrik or a human he designates in the
   trust policy; agent `human-review` records are type-rejected
   (`identity_requirements: ["human:named"]`).
4. `fleet` coverage string MUST be `n/N converged` with N = fleet size at
   observation; a fleet claim with coverage `N/N` requires zero
   `ineligible-*` and zero `conflict` repos in the manifest digest
   (DF-012). Partial convergence is a valid claim; binary green is not
   representable.
5. No category may have a slot satisfiable by `local-suite` alone if its
   label is any `*-live`. Enforced when a category version is created:
   validation rejects such a definition (`CATEGORY_DEFINITION_INVALID`).
   This makes INV-F2 structural for future categories too.
6. Category creation/modification is a gated write
   (`capability: category.define`, human-only in v1). Agents may propose
   via PRD DEC nodes; they cannot define what counts as proof.

### Alternatives rejected

- **Categories as code enum**: every new category is a deploy; worse,
  requirement changes silently apply to old claims. Versioned data pins
  history.
- **Single `required_evidence: string[]`** (factory-design draft): cannot
  express alternatives, counts, environments, distinct producers, or
  identity requirements; slots can.
- **Four categories only, P0 gate claimed as `packaging`**: first false
  green, in the truth kernel itself. Rejected.
- **Score/threshold categories** ("80% evidence = pass"): partial credit
  is how scope leaks. All slots or no claim (DF-004).

### Consequences

- Adding a category is data + human approval, no code change; verifier is
  generic over the table.
- Old claims remain verifiable forever against their pinned version.
- Category table itself is ledgered (`category.defined` events) and
  replayable.

### Acceptance test

- AT-003.1: Define category with label `web-live` and only `local-suite`
  slot → rejected `CATEGORY_DEFINITION_INVALID`.
- AT-003.2: Issue `packaging` claim under v1; publish v2 with extra slot;
  `claim.verify` on the v1 claim still passes against v1; new issuance
  defaults to v2.
- AT-003.3: `web-ux` claim with browser-session + agent-authored
  human-review → verifier `IDENTITY_REQUIREMENT_UNMET`.

### Open Patrik decision

- Category set v1 = the five above incl. `kernel` `(default)`, or the
  original four? Freshness windows (7d/30d/24h) acceptable `(default)`?

---

## DF-004 — Verifier: pure, deterministic, fail-closed

### Context

The verifier is the single point where "is this claim earned?" is decided.
If it reads clocks, networks, models, or mutable config, its verdicts are
not reproducible and replay (DF-009) cannot re-derive them. If it returns
a score, callers will threshold it into green.

### Decision

`verify` is a pure function. All inputs explicit, including `now`.

```ts
type VerifyInput = {
  claim_draft: Omit<Claim, "id" | "status" | "issued_at" | "verifier_report_digest">;
  evidence: Evidence[];            // full records, not IDs
  category: ClaimCategory;         // pinned version
  trust_policy: TrustPolicy;       // DF-007; versioned
  now: Timestamp;                  // injected; verifier never reads a clock
};

type VerifyReport = {
  verdict: "pass" | "fail";
  findings: Finding[];             // empty iff pass
  slot_results: SlotResult[];      // per-slot satisfied_by evidence IDs
  input_digest: Digest;            // sha256 canonical(VerifyInput)
  verifier_version: string;        // semver of verifier code
  policy_version: number;
  verified_at: Timestamp;          // = input.now
};

type Finding = {
  code: FindingCode;
  slot: string | null;
  evidence_id: Uuid | null;
  message: string;                 // human explanation; code is the contract
};

type FindingCode =
  | "SLOT_UNSATISFIED" | "EVIDENCE_KIND_NOT_ALLOWED"
  | "EVIDENCE_VERDICT_NOT_PASS" | "EVIDENCE_STALE"
  | "SUBJECT_MISMATCH" | "ENVIRONMENT_MISMATCH"
  | "SCOPE_LABEL_MISMATCH" | "CATEGORY_VERSION_UNKNOWN"
  | "IDENTITY_REQUIREMENT_UNMET" | "IDENTITY_DEGRADED"
  | "ISSUER_NOT_INDEPENDENT" | "PRODUCERS_NOT_DISTINCT"
  | "DUPLICATE_EVIDENCE" | "EVIDENCE_FROM_FUTURE"
  | "READBACK_DIGEST_MISSING" | "COVERAGE_MISMATCH"
  | "SUBJECT_KIND_NOT_ALLOWED" | "EVIDENCE_COUNT_INSUFFICIENT";
```

Algorithm (normative order; findings accumulate, never short-circuit, so a
rejection explains everything wrong at once):

1. Category exists at pinned version, subject kind allowed, scope label
   equals category label. Else findings, continue where possible.
2. Deduplicate evidence by ID (`DUPLICATE_EVIDENCE` if repeated — padding
   a slot with the same record twice is an attack, not a typo).
3. For each slot: candidate evidence = kind ∈ slot.kinds ∧ verdict=pass ∧
   environment ∈ slot.environments ∧ subject matches claim subject ∧
   identity requirements met ∧ not stale at `now` (observed_at within
   category freshness) ∧ readback digest present where kind requires.
   Satisfied iff distinct candidates ≥ `min_count` and, if
   `distinct_producers`, distinct producer actors ≥ `min_count`.
4. Independence: if `min_independent_issuers > 0`, issuer must be
   independent of every producer per DF-007, else
   `ISSUER_NOT_INDEPENDENT`.
5. Coverage: for `fleet`, compare subject counts
   (`converged/ineligible/conflict/repo_count`, DF-001) against the
   manifest identified by `manifest_digest` as reported in the
   `consumer-readback` evidence detail; mismatch → `COVERAGE_MISMATCH`.
   The display string `n/N converged` is rendered from structured counts;
   the verifier never parses it.
6. Verdict pass iff findings empty. No warnings tier. Anything
   questionable is a finding; anything not a finding is fine.

`claim.issue` runs the verifier and, on pass, stores
`verifier_report_digest` and the full report as a ledger event payload
(`claim.issued`). `claim.verify` re-runs the verifier over stored inputs
with a caller-supplied `now` and reports `pass | fail | stale`
(`stale` = would pass except freshness). Re-verification with the
original `now` MUST reproduce the original report digest bit-for-bit;
that is the determinism test.

The verifier MUST NOT: read DB/network/filesystem/clock, call a model,
consult environment variables, or depend on iteration order of unordered
collections (evidence sorted by ID before processing).

### Alternatives rejected

- **Verifier as DB queries + service logic**: unreproducible, untestable
  in isolation, replay-hostile.
- **Score/percentage verdict**: threshold gaming; scope leak.
- **Short-circuit on first finding**: forces fix-one-retry loops and hides
  compound fraud; accumulate-all is cheap at P0 scale.
- **Model-judged verification** ("does this evidence look sufficient?"):
  prose judging prose; the exact failure the kernel exists to prevent.
  Models may propose claims; only the verifier disposes.

### Consequences

- Verifier is unit-testable with fixtures; negative tests (DF-005) are
  pure-function tests, fast enough for every commit.
- Verifier version bumps are visible in every report; a stricter verifier
  can re-audit old claims and report which would now fail, without
  rewriting them.
- Freshness makes `claim.verify` time-dependent by design; `now` is
  always explicit in output so results are citable.

### Acceptance test

- AT-004.1: Same input verified 100× in shuffled evidence order →
  identical report digest every time.
- AT-004.2: Claim issued, then re-verified with original `now` after DB
  wipe + ledger replay → identical report digest.
- AT-004.3: Draft failing three slots → report contains findings for all
  three, verdict fail, no claim row created.

### Open Patrik decision

- None. (Freshness numbers are DF-003's decision.)

---

## DF-005 — Negative tests: the rejection catalogue is the contract

### Context

Plan P0: "Negative tests 1–12 from fix.md §3 are the acceptance suite,
written first." A truth kernel is defined by what it refuses. Positive
tests prove the happy path; only negative tests prove #2718 cannot recur.
This ADR fixes the catalogue; implementation writes these tests before
the verifier.

### Decision

The suite below is normative. Each test: mutate one thing from a passing
fixture, assert rejection with the exact finding/error code, assert no
claim row and no `claim.issued` event. Tests are data-driven fixtures
(`fixtures/negative/NT-xx.json`: input + expected codes) so the catalogue
is reviewable without reading test code. Adding a finding code (DF-004)
without a negative test fails CI (coverage check over the code enum).

Claim/evidence substitution attacks:

| ID | Mutation | Expected |
|---|---|---|
| NT-01 | `packaging` evidence (`local-suite`+`sbom`) presented for `fleet` claim | `SLOT_UNSATISFIED` |
| NT-02 | `local-suite` relabeled kind `consumer-readback`, no readback digest | `READBACK_DIGEST_MISSING` |
| NT-03 | `consumer-readback` with readback digest of a different repo | `SUBJECT_MISMATCH` |
| NT-04 | Evidence verdict `fail`, all else valid | `EVIDENCE_VERDICT_NOT_PASS` |
| NT-05 | Evidence verdict `inconclusive` | `EVIDENCE_VERDICT_NOT_PASS` |
| NT-06 | Same evidence record listed twice to fill `min_count: 2` | `DUPLICATE_EVIDENCE` |
| NT-07 | Evidence for previous commit, claim for current commit | `SUBJECT_MISMATCH` |
| NT-08 | Evidence environment `local`, slot requires `production` | `ENVIRONMENT_MISMATCH` |
| NT-09 | Stale evidence (observed 25h ago, freshness 24h) | `EVIDENCE_STALE` |
| NT-10 | Evidence observed in the future beyond skew | `EVIDENCE_FROM_FUTURE` |
| NT-11 | Scope label `web-live` on `packaging` category | `SCOPE_LABEL_MISMATCH` |
| NT-12 | Unknown category version pinned | `CATEGORY_VERSION_UNKNOWN` |
| NT-13 | Subject kind `artifact` for `web-ux` category | `SUBJECT_KIND_NOT_ALLOWED` |
| NT-14 | Fleet coverage claims `20/20`, manifest has 3 ineligible | `COVERAGE_MISMATCH` |
| NT-15 | Slot `min_count: 2`, one valid record | `EVIDENCE_COUNT_INSUFFICIENT` |
| NT-16 | `distinct_producers` slot, two records same producer | `PRODUCERS_NOT_DISTINCT` |

Identity/independence attacks (DF-006, DF-007):

| ID | Mutation | Expected |
|---|---|---|
| NT-17 | Issuer = producer actor on `governed-e2e` | `ISSUER_NOT_INDEPENDENT` |
| NT-18 | Issuer ≠ producer but same credential | `ISSUER_NOT_INDEPENDENT` |
| NT-19 | Issuer is agent session spawned by producer run | `ISSUER_NOT_INDEPENDENT` |
| NT-20 | `human-review` authored by agent actor | `IDENTITY_REQUIREMENT_UNMET` |
| NT-21 | Identity snapshot scopes unknown (`observed_scopes: null`) on live claim | `IDENTITY_DEGRADED` |
| NT-22 | Credential fallback: primary token 401, secondary silently used | run/attempt fails `IDENTITY_FALLBACK_FORBIDDEN`; no evidence recorded |
| NT-23 | Evidence identity app differs from claim producer app, undeclared | `IDENTITY_REQUIREMENT_UNMET` |
| NT-24 | Expired capability grant used to issue claim | `CAPABILITY_EXPIRED` |
| NT-25 | Grant scope `repo:a` used for claim on `repo:b` | `CAPABILITY_SCOPE_MISMATCH` |

Ledger/replay attacks (DF-008, DF-009):

| ID | Mutation | Expected |
|---|---|---|
| NT-26 | Flip one byte in a stored event payload | replay fails `LEDGER_DIGEST_MISMATCH` at that seq |
| NT-27 | Delete a middle event | replay fails `LEDGER_SEQ_GAP` |
| NT-28 | Reorder two events | replay fails `LEDGER_CHAIN_BROKEN` |
| NT-29 | Truncate tail, present shorter head as current | head digest ≠ anchored head → `LEDGER_HEAD_MISMATCH` |
| NT-30 | Unknown event kind in ledger | replay fails `LEDGER_UNKNOWN_EVENT`, never skips |
| NT-31 | Replay into DB with different schema hash | refused `SCHEMA_HASH_MISMATCH` naming both hashes |
| NT-32 | UPDATE/DELETE on `events` as app role | DB permission error |
| NT-33 | Duplicate idempotency key, different payload | `IDEMPOTENCY_CONFLICT` |
| NT-34 | Snapshot projection digest ≠ replayed projection digest | `SNAPSHOT_DIGEST_MISMATCH` |

State machine / registry attacks (DF-010..DF-013):

| ID | Mutation | Expected |
|---|---|---|
| NT-35 | Task `queued -> done` skipping run/evidence | `ILLEGAL_TRANSITION` |
| NT-36 | Claim scope upgrade in place (`packaging` → `fleet`) | no such function; supersede-only |
| NT-37 | Run exit 0, empty diff | run `failed`, reason `EMPTY_DIFF` |
| NT-38 | Write outside `allow_write` in sandbox (P2, spec frozen now) | run `failed` + `run.allow_write_violation` event |
| NT-39 | MCP projection omits `scope.exclusions` | projection drift test fails CI |
| NT-40 | Agent invokes `claim.issue` without grant (default-deny) | `CAPABILITY_DENIED`, attempt ledgered |
| NT-41 | Dashboard expose-all token used for factory write | `CAPABILITY_DENIED` (exposure ≠ authority) |
| NT-42 | CLI/API/MCP same action, divergent guard outcome | parity trace test fails CI |

Storage/secret attacks (DF-015, DF-019):

| ID | Mutation | Expected |
|---|---|---|
| NT-43 | Secret-shaped value in evidence detail / event payload | rejected `SECRET_VALUE_FORBIDDEN` at boundary |
| NT-44 | PGlite and Postgres migration sets diverge | schema-hash parity test fails CI |
| NT-45 | JSONB payload without `schema_version` | DB check + Zod rejection |
| NT-46 | Claim issued against category version created by agent | `CAPABILITY_DENIED` at `category.define` |
| NT-47 | Cap exceeded mid-run (P2, spec frozen now) | hard stop, `run.cap_exceeded` event, no claim from partial run |
| NT-48 | API-model evidence presented for executor claim (P2) | `IDENTITY_REQUIREMENT_UNMET` (local-only) |

### Alternatives rejected

- **Positive tests + code review**: #2718 passed exactly that.
- **Fuzzing instead of catalogue**: fuzzing complements, but named
  attacks are the maturita-defensible artifact; each maps to a lesson.
- **Tests written after verifier**: then they test what was built, not
  what must be refused.

### Consequences

- P0 is done when NT-01..NT-36, NT-39..NT-46 pass (NT-37/38/47/48 are
  P2-enforced, spec-frozen here so P2 cannot redefine them weaker).
- Fixture files are reviewable by Patrik without reading code.
- Every future finding/error code ships with its NT entry or CI fails.

### Acceptance test

- AT-005.1: Suite runs in CI on every commit; a deliberately weakened
  verifier (slot check removed in a branch) turns NT-01 red — mutation
  proof the tests bite.
- AT-005.2: Coverage check: every `FindingCode` and kernel error code
  appears in ≥1 NT fixture.

### Open Patrik decision

- None. Catalogue additions welcome; removals need his explicit go.

---

## DF-006 — Identity binding: pinned credential, no silent fallback

### Context

INV-F4. Old DarkFactory defect: silent token fallback — when one identity
failed, another was used and the claim kept its scope. Locked: reuse
existing GitHub identity (no new App yet); executor models local only.
Identity is therefore heterogeneous (human, GitHub user, agent session,
local model, system) and must be recorded, not assumed.

### Decision

Every gated action, evidence record, and ledger event carries an
`IdentitySnapshot`. Ambient identity ("whatever token was in env") is
unrepresentable: the daemon refuses actions without an explicit snapshot.

```ts
type ActorRef = {
  actor_id: Uuid;
  kind: "human" | "agent" | "app" | "system" | "model";
  display_name: string;            // e.g. "Patrik", "df-executor"
  external_ref: string | null;     // "github:user:12345", null for system
};

type IdentitySnapshot = {
  actor: ActorRef;
  credential_ref: string;          // vault ref, e.g. "vault:github/patrik-main"
                                   // NEVER the secret value (DF-019)
  credential_kind: "github-oauth" | "github-pat" | "gh-cli" | "session"
                 | "local-model" | "system" | "none";
  observed_scopes: string[] | null; // read back from provider; null = unknown
  scopes_observed_at: Timestamp | null;
  delegation: DelegationStep[];    // [] = acting directly
  degraded: boolean;               // computed; see rules
  degradation_reasons: string[];   // e.g. ["scopes_unknown"]
  schema_version: 1;
};

type DelegationStep = {
  from: ActorRef; to: ActorRef;
  capability: string;              // capability delegated
  granted_at: Timestamp; expires_at: Timestamp | null;
  grant_id: Uuid;                  // FK to actor_capabilities
};
```

Rules:

1. **Pinned credential.** Each actor+purpose has exactly one configured
   `credential_ref`. An action names the ref it will use before executing.
   If that credential fails (401, expired, insufficient scope), the
   attempt fails with `IDENTITY_FALLBACK_FORBIDDEN` semantics: no other
   credential is tried, no evidence is recorded under a substitute
   identity, and the failure is ledgered (`identity.degraded` or
   `action.rejected`). Retrying with a different credential is a new,
   explicit, ledgered decision by a human or by policy — never a code
   path inside an adapter.
2. **Observed scopes.** For GitHub actions, scopes/permissions are read
   back from the API (token scopes header / installation permissions /
   repo permission endpoint) and stored in the snapshot. If readback is
   unavailable, `observed_scopes = null`, `degraded = true`,
   reason `scopes_unknown`.
3. **Degraded means narrower, never same.** Degraded identity may record
   local evidence and issue `kernel`/`packaging` claims; it MUST NOT
   satisfy live-category slots (`IDENTITY_DEGRADED`, NT-21) and MUST NOT
   perform gated writes beyond read projections. Degradation is computed
   by the daemon from snapshot fields, not asserted by the caller:
   degraded iff `observed_scopes = null` for a credentialed kind, or
   scopes observed >1h before action, or delegation chain has an expired
   step, or credential kind is `none` for a non-system actor.
4. **GitHub reuse specifics.** Until a GitHub App exists, the GitHub
   actor is Patrik's existing user identity; snapshots record
   `external_ref = github:user:<id>`, login at observation time, and
   observed scopes. Consequence stated plainly: factory actions on
   GitHub are indistinguishable from Patrik's own in GitHub's audit log;
   the kernel ledger is the distinguishing record. Creating an App later
   is a new actor + new credential ref; history is not rewritten.
5. **Local model identity.** Model actors record runtime
   (`ollama|llama.cpp|vllm|...`), model name, model digest (weights hash
   or registry digest), quantization, and sampling params digest in the
   producer ref. An API-hosted model identity cannot be constructed for
   executor purposes in v1: the gateway has no such credential kind
   (NT-48). Revisiting local-only is Patrik's explicit decision, recorded
   as a superseding ADR — the code must not contain a dormant API path.
6. **Capability grants** are rows, not config:
   `actor_capabilities(actor_id, capability, scope, granted_by, granted_at,
   expires_at, revoked_at)`. Scope is structured
   (`{repos?: string[], categories?: string[], max_cap_policy?: string}`).
   Expired/revoked/out-of-scope grants fail closed (NT-24, NT-25).
   Grant/revoke are ledger events; revocation takes effect on next action
   (no cached authority beyond a single action).

### Alternatives rejected

- **Token chain / fallback list**: the original defect; also destroys
  auditability of who acted.
- **Assume scopes from configuration**: config is intent; observed scopes
  are evidence. Only the latter is recorded.
- **New GitHub App now**: locked decision says reuse; App is P2+ revisit.
- **Identity as free-text `actor: string`**: cannot express degradation,
  delegation, or independence (DF-007).

### Consequences

- Adapters get simpler: one credential, fail loud. Operations get a new
  failure mode (hard stop on expired token) that is visible and ledgered
  instead of silent and wrong.
- Every evidence record answers "who, with what credential, with what
  observed permissions" without external lookup.
- Human review evidence is bound to a named human actor; shared accounts
  would break DF-007 and are therefore visible as a policy problem, not
  hidden.

### Acceptance test

- AT-006.1: Revoke/expire pinned GitHub credential in a test env; run
  adapter action → failure, `action.rejected` event, zero API calls made
  with any other credential (asserted via mock transport log).
- AT-006.2: Action with `observed_scopes = null` attempts live claim →
  `IDENTITY_DEGRADED`; same identity issues `packaging` claim → pass.
- AT-006.3: Grant expires mid-session; next gated action →
  `CAPABILITY_EXPIRED`, no partial write.

### Open Patrik decision

- Which existing GitHub credential is the pinned one (gh-cli session vs
  PAT vs OAuth), and its scope set? Needed before P2 GitHub adapter;
  kernel only needs the ref name `(default: vault:github/patrik-main)`.

---

## DF-007 — Independence: issuer ≠ producer for live claims

### Context

INV-F5. A system grading its own homework is #2718 with better types.
Live categories (`fleet`, `governed-e2e`, `web-ux`) require an issuer
independent of whoever produced the evidence. "Independent" must be
defined mechanically or it will be argued away case by case.

### Decision

Trust policy is versioned data, pinned into every claim
(`policy_version`, DF-001):

```ts
type TrustPolicy = {
  version: number;
  independence: {
    distinct_actor: boolean;       // issuer.actor_id != producer.actor_id
    distinct_credential: boolean;  // credential_ref differs
    distinct_run: boolean;         // issuer not in producer run/session tree
    human_issuer_for: CategoryId[]; // categories requiring human issuer
  };
  designated_humans: Uuid[];       // actor_ids whose human-review counts
  schema_version: 1;
};
```

V1 policy `(default)`: all three distinctness checks `true`;
`human_issuer_for: ["governed-e2e", "web-ux"]`; `designated_humans:
[Patrik]`.

Rules:

1. Independence is checked against **every** producer of **every**
   evidence record in the claim. One shared producer anywhere fails the
   claim (`ISSUER_NOT_INDEPENDENT`).
2. Session tree: an agent session spawned by a run, a subagent of that
   session, or a retry of that run is the same producer for independence
   purposes. Producer refs carry `root_run_id`; distinctness compares
   roots (NT-19).
3. Same human, different hat: Patrik issuing a claim over evidence Patrik
   produced as `human-review` fails distinct-actor for live categories.
   The remedy is a second designated human or a lower category — stated
   in the finding message, not worked around.
4. `kernel` and `packaging` have `min_independent_issuers: 0`:
   self-issuance allowed, because their labels claim nothing live. The
   label is the honesty mechanism.
5. Policy changes are human-gated, ledgered (`policy.updated`), and apply
   only to claims issued after the change. Re-verification of old claims
   uses their pinned policy version; an audit may additionally report
   "would fail under current policy" as separate output, never as a
   rewritten verdict.

### Alternatives rejected

- **Distinct actor only**: same credential behind two actor rows is
  theatre (NT-18).
- **Organizational independence** (different team/company): unmeasurable
  here, solo operator; mechanical distinctness is the honest v1.
- **Issuer reputation scores**: un-auditable, gameable, prose in a trench
  coat.

### Consequences

- Solo-operator reality: `governed-e2e`/`web-ux` claims need Patrik as
  issuer over agent-produced evidence, or agent issuer over Patrik's
  human-review + live readbacks where policy allows. The workflow is
  designed around that, not despite it.
- Stage-B-style release authority (independent human + branch protection)
  remains P5; this ADR is its substrate, not its substitute.

### Acceptance test

- AT-007.1: NT-17/18/19 fixtures reject with `ISSUER_NOT_INDEPENDENT`.
- AT-007.2: Agent-produced evidence + Patrik issuer on `web-ux` → pass;
  same with agent issuer → reject (human_issuer_for).
- AT-007.3: Policy v2 tightens; v1 claim re-verifies pass under v1,
  audit-under-v2 reported separately.

### Open Patrik decision

- Designated humans beyond Patrik (for `web-ux`/`governed-e2e` issuance
  when he is the evidence producer)? Default: none; those claims wait.

---

## DF-008 — Ledger: append-only, hash-chained, gapless

### Context

INV-F6, INV-F9. Every transition, grant, evidence record, and claim must
be reconstructable and tamper-evident. The ledger is the trust root's
memory; if it can be edited quietly, every other ADR is decoration.

### Decision

One append-only `events` table (SQL in DF-015). Exact envelope:

```ts
type LedgerEvent = {
  seq: number;                     // gapless, daemon-allocated, from 1
  id: Uuid;                        // UUIDv7
  kind: EventKind;                 // registry below
  schema_version: number;          // payload schema version
  actor: ActorRef;
  identity: IdentitySnapshot;      // DF-006; system events use system actor
  entity: string;                  // "claim" | "evidence" | "task" | ...
  entity_id: Uuid | null;
  payload: object;                 // kind-specific, versioned, canonicalized
  idempotency_key: string | null;  // DF-018
  occurred_at: Timestamp;          // when the thing happened (producer)
  recorded_at: Timestamp;          // daemon clock at append
  prev_digest: Digest;             // digest of seq-1; genesis = 32 zero bytes
  digest: Digest;                  // formula below
};
```

Digest formula (normative):

```
digest = sha256(
  "df-ledger-v1" || 0x00 ||
  uint64_be(seq) ||
  prev_digest_bytes ||
  utf8(kind) || 0x00 ||
  uint32_be(schema_version) ||
  canonical_json({actor_id, entity, entity_id, occurred_at,
                  recorded_at, idempotency_key, payload})
)
```

Canonical JSON is RFC 8785 (JCS) with the restrictions in DF-016.
Domain-separation prefix prevents cross-protocol digest reuse.

Rules:

1. **Single writer.** Only the daemon appends (DF-014). Append is one
   transaction: lock `ledger_head` row `FOR UPDATE`, allocate
   `seq = head.seq + 1`, compute digest, insert event, apply projection
   updates, update head. Gapless seq is guaranteed by allocation under
   lock, not by a sequence object (which gaps on rollback).
2. **Append-only enforced in DB**: app roles have `INSERT, SELECT` only
   on `events`; a trigger raises on `UPDATE`/`DELETE` regardless of role
   short of superuser. Superuser tampering is detectable via chain +
   anchors (DF-009), not preventable — stated honestly.
3. **Event kinds v1** (closed registry; unknown kind = replay error,
   NT-30): `ledger.genesis`, `category.defined`, `policy.updated`,
   `capability.granted`, `capability.revoked`, `identity.degraded`,
   `action.rejected`, `evidence.recorded`, `claim.issued`,
   `claim.superseded`, `claim.revoked`, `prd.compiled`, `prd.approved`,
   `prd.superseded`, `gate.passed`, `gate.failed`, `gate.blocked`,
   `question.asked`, `question.answered`, `question.deferred`,
   `plan.proposed`, `plan.approved`, `task.queued`, `task.ready`,
   `task.blocked`, `task.done`, `task.failed`, `run.started`,
   `run.checkpoint`, `run.succeeded`, `run.failed`, `run.cancelled`,
   `run.cap_exceeded`, `run.allow_write_violation`, `receipt.verified`,
   `receipt.conflict`, `diff.opened`, `diff.repaired`, `diff.accepted`,
   `fleet.checked`, `fleet.converged`, `fleet.conflict`,
   `registry.snapshot`, `cap_policy.updated`, `ledger.anchored`.
   P0 implements the subset its functions emit; the registry is frozen
   now so P1–P3 cannot invent unversioned kinds.
4. **Payloads are versioned and immutable.** Schema evolution via pure
   upcasters at replay (DF-009); stored bytes never change, digest always
   verifies over stored form.
5. **Rejected gated actions are ledgered** (`action.rejected` with actor,
   function, error code). Pure validation failures (malformed input) are
   not: they carry no authority question and would flood the ledger.
   Boundary: if capability/identity/state was evaluated, ledger it.
6. **No secrets in payloads** (DF-019); boundary scan rejects
   secret-shaped values before append (NT-43).

### Alternatives rejected

- **Hash chain without seq** (linked list only): truncation and fork
  ambiguity; gapless seq makes gaps a finding (NT-27).
- **Merkle tree / transparency log (Trillian-style)**: stronger inclusion
  proofs, real ops cost; linear chain + external anchors (DF-009) is the
  right v1 for a solo system. Revisit if third parties must verify.
- **Event sourcing framework**: the kernel is small enough to own; a
  framework's defaults (snapshots, upcasting, concurrency) would still
  need these decisions made explicitly.
- **JSON file ledger**: degraded label only per plan; rejected as
  canonical. Export format, never source of truth.

### Consequences

- Write throughput is serialized through one row lock: fine for factory
  scale (human/agent actions, not telemetry). Run logs are digests, not
  events; `run.checkpoint` is coarse.
- Every state change has a citable `seq` + digest: "claim issued at
  seq 412, digest …" is the unit of audit.
- Ledger growth is monotonic; archival = snapshot + anchor (DF-009),
  never deletion of the chain's verifiability.

### Acceptance test

- AT-008.1: 1,000 concurrent append attempts via daemon API → seqs
  1..1000 gapless, chain verifies, no duplicate idempotency keys.
- AT-008.2: NT-26/27/28 mutations each detected at the exact seq.
- AT-008.3: UPDATE as writer role → permission error; as owner →
  trigger error.

### Open Patrik decision

- None for P0. Anchor destination is DF-009's decision.

---

## DF-009 — Replay, projections, snapshots, anchors

### Context

A ledger nobody replays is a write-only log. Replay must prove the
projections (claims, evidence, tasks…) are exactly what the events say,
on a fresh DB, or the kernel's state is opinion (plan P0 gate).

### Decision

1. **Projections are derived.** Every table except `events` and
   `ledger_head` is a projection rebuildable by replay. Projection code
   is pure per event kind: `(state, event) -> state`, no clock/network/
   model. Same event stream → byte-identical projection digest
   (canonical dump of projection tables, DF-016).
2. **Replay verifier** (`ledger.replay` registry function): streams
   events in seq order, verifies seq gapless, prev-digest chain, and each
   digest; upcasts payloads to current schema via pure upcasters;
   applies projections into a scratch schema; compares projection digest
   with live. Output is `ledger-replay` evidence (DF-002) — replay
   proves itself by producing evidence the `kernel` category consumes.
3. **Unknown kind or unknown schema_version without upcaster = hard
   failure** (`LEDGER_UNKNOWN_EVENT`, NT-30). Skipping is how state
   silently diverges.
4. **Snapshots**: a snapshot is `(seq, head_digest, projection_digest,
   schema_hash, created_at)` plus a DB dump. Replay may start from a
   snapshot only after verifying its head_digest against the chain at
   that seq and its projection_digest against a from-genesis replay in
   CI (not necessarily in prod). Snapshot whose digests mismatch →
   `SNAPSHOT_DIGEST_MISMATCH` (NT-34), never "close enough".
5. **Anchors**: periodically (default: every claim issuance of a live
   category, and daily) the daemon emits `ledger.anchored` and exports
   `(seq, head_digest)` outside the DB. Truncation of the tail is then
   detectable (NT-29): a DB alone cannot prove its own completeness —
   this limitation is stated in every replay report
   (`anchored_through_seq`).
6. **Restore drill is part of the gate**: backup → fresh Postgres/PGlite
   → replay → projection digest equals pre-backup digest. A backup that
   has never been replayed is a hope, not a backup.

### Alternatives rejected

- **Trust projections, replay only on suspicion**: divergence would be
  discovered exactly when it matters most.
- **Snapshot-only recovery**: snapshot without chain verification imports
  tampering wholesale.
- **CRDT/multi-writer ledger**: no requirement; single writer (DF-014)
  keeps ordering total and reasoning simple.

### Consequences

- Projection bugs are fixable by fixing code + replaying; data is never
  hand-patched (hand-patch = new event or nothing).
- CI runs from-genesis replay on fixture ledgers incl. NT-26..34
  mutations on every commit.
- Anchor export needs a home outside the DB (decision below); until
  chosen, anchors export to a file in the private-agents repo `(default)`.

### Acceptance test

- AT-009.1: Fresh DB + ledger export → replay → projection digest equals
  live digest; `ledger-replay` evidence issued; `kernel` claim issuable.
- AT-009.2: Truncate last 10 events in a copy → replay reports head
  mismatch vs anchor, refuses to certify.
- AT-009.3: Introduce projection bug in a branch → replay digest
  diverges → CI red (mutation proof).

### Open Patrik decision

- Anchor home: private-agents file `(default)`, commit into
  darkfactory-new (public — digest only, safe), or both? Recommendation:
  both; public anchor is free tamper-evidence.

---

## DF-010 — State machine discipline

### Context

Factory design §5 lists machines; plan P0 requires illegal transitions
unrepresentable, not warned. Without a single discipline, each phase
invents its own status handling and some path will set `done` from prose.

### Decision

Every lifecycle entity has a machine defined as data in the registry
codebase:

```ts
type Machine<S extends string> = {
  entity: string;
  states: S[];
  initial: S;
  terminal: S[];
  transitions: Transition<S>[];
};
type Transition<S> = {
  from: S; to: S;
  event: EventKind;                // ledger event emitted (DF-008)
  capability: string;              // required grant (DF-006)
  guard: string;                   // named pure guard fn; see below
  requires_evidence_kinds?: EvidenceKind[];
};
```

Rules:

1. **One transition function.** All state changes go through
   `transition(entity, id, to, actor, evidence_refs)` in the daemon. It
   checks: transition exists in machine, capability grant valid, guard
   passes, required evidence present and passing. Then, in one
   transaction: append event + update projection row + bump entity
   `version` (optimistic concurrency, DF-018). No other code writes
   status columns; DB triggers reject status updates not accompanied by
   a matching event insert in the same transaction (enforced via a
   transaction-local setting the daemon sets and direct SQL cannot forge
   without owner role).
2. **Guards are pure and named**, e.g. `deps_done`, `verification_passed`,
   `human_approved`, `evidence_covers_subject`. Guard inputs are
   projection state + evidence refs; guard output is boolean + reason.
   A guard MUST NOT call a model or network. Model opinion enters only
   as a proposal that a human/gate approves (transition by approver).
3. **Terminal means terminal.** Reopening is a new entity that references
   the old (`supersedes` / `retry_of`), preserving history (INV-F9).
   `done -> running` does not exist in any machine.
4. **Illegal transition attempts** by a gated caller are ledgered
   (`action.rejected`, code `ILLEGAL_TRANSITION`, NT-35). The entity is
   unchanged; there is no partial transition.
5. **Machine definitions are versioned** (`machine_version` on entity
   rows). Changing a machine is an ADR + migration; in-flight entities
   finish under their version or are explicitly migrated by event.

### Alternatives rejected

- **Status column + application checks scattered per surface**: surfaces
  diverge; one will forget a check. Single transition function + DB
  trigger is defense in depth.
- **Workflow engine (Temporal etc.)**: heavy infra for machines this
  size; Postgres + ledger already provide durability and audit.
- **Free-form status with audit log**: audit of illegal states is not
  prevention.

### Consequences

- Adding a state/transition is a deliberate, reviewed act with a negative
  test (attempt the illegal neighbours).
- Every entity's history is its event subsequence: `events where entity
  and entity_id order by seq` is the full story, no archaeology.

### Acceptance test

- AT-010.1: For each machine, generated test attempts every
  (from,to) pair not in the transition table → all reject
  `ILLEGAL_TRANSITION`, state unchanged.
- AT-010.2: Direct SQL status update as writer role without daemon
  transaction marker → trigger error.
- AT-010.3: Concurrent transitions on same entity version → one wins,
  other `VERSION_CONFLICT` (DF-018).

### Open Patrik decision

- None.

---

## DF-011 — Lifecycle machines: PRD, node, plan, task, run, question, gate

### Context

P0 freezes these machines even though PRD compiler (P1) and executor (P2)
land later; otherwise P1/P2 would define truth-adjacent states ad hoc.
Tables for PRD/plan/task/run land with their phases; the transition
contract is fixed now.

### Decision

Transition tables (guard in brackets; capability = `factory.write` unless
noted; all transitions emit the named DF-008 event):

**PRD document**: `draft -> approved` [`human_approved`, capability
`prd.approve`, human only] · `approved -> superseded` [new version
approved] · `draft -> superseded` [abandoned, reason required].
No edit after approval: changes are a new version (INV-F9/F10).

**PRD node**: `draft -> approved` [parent PRD approved] ·
`approved -> implemented` [evidence: run succeeded touching node's
`allow_write`, subject commit = run head] · `implemented -> verified`
[evidence: claim issued covering node, category per node acceptance] ·
`draft|approved -> dropped` [reason required, human only].
Node IDs (`REQ-001`) immutable, never reused; dropped nodes tombstoned.

**Plan**: `proposed -> approved` [`human_approved`, `plan.approve`] ·
`proposed|approved -> superseded` [new plan version]. Tasks exist only
under a plan; only approved plans spawn runs.

**Task**: `queued -> ready` [`deps_done`: all `depends_on` tasks done] ·
`ready -> running` [run created] · `running -> done`
[`verification_passed`: task verification block evidence kinds present,
passing, subject = run head commit] · `running -> failed` [run failed /
cap exceeded / allow_write violation] · `queued|ready|running -> blocked`
[open question or gate fail linked] · `blocked -> queued` [question
answered / gate passed]. `done`, `failed` terminal; retry = new task
with `retry_of`. `done` without verification evidence is unrepresentable
(guard, NT-35).

**Run**: `queued -> running` [sandbox created: container image digest +
worktree base SHA recorded] · `running -> succeeded` [exit 0 ∧ diff
non-empty ∧ diff ⊆ `allow_write`] · `running -> failed` [exit ≠ 0 ∨
empty diff (`EMPTY_DIFF`, NT-37) ∨ allow_write violation ∨ sandbox
escape attempt] · `running -> cancelled` [human or cap policy] ·
`running -> timed_out` [wall-clock cap]. Terminal states record
`exit_code`, `head_sha`, `log_digest`, cap consumption (DF-020).
Checkpoints are events, not states.

**Question**: `open -> answered` [answer matches kind:
choice/score/noul, answered_by human] · `open -> deferred`
[revisit_trigger required]. Deferred questions block dependent tasks via
task `blocked` guard, visibly — deferral is not disappearance.

**Gate run**: not a lifecycle; each gate execution is an immutable record
with verdict `pass|fail|blocked` + findings. Re-running a gate creates a
new record. Approval is a separate human transition on PRD/plan, never
implied by gate pass. (Gate definitions G0–G3 are P1; record shape frozen
here: `{id, prd_id, gate, verdict, findings[], questions[], actor,
created_at, schema_version}`.)

### Alternatives rejected

- **Task done on agent say-so with verification optional**: #2718 shape.
- **Run succeeded on exit 0 alone**: empty-diff success was an old
  DarkFactory lesson; kept as failure.
- **Gate pass = approval**: conflates machine check with human decision;
  Patrik approves plans, gates inform.

### Consequences

- P1/P2 implement against frozen contracts; their ADR sets may add
  states only by superseding this ADR.
- `blocked` is a first-class visible state with a linked reason, so
  stalls surface instead of silently aging.

### Acceptance test

- AT-011.1: Generated illegal-transition matrix per machine (AT-010.1)
  includes `task queued->done`, `run running->succeeded` with empty
  diff fixture, `node approved->verified` without claim.
- AT-011.2: Task done transition with verification evidence for wrong
  commit → guard fails `SUBJECT_MISMATCH`.

### Open Patrik decision

- Seed PRD scope (plan §9.4): P0–P1 exact with later STAGE nodes
  `(default)`, or P0–P3 aspirational? Affects P1, not kernel build.

---

## DF-012 — Claim, fleet, job machines; partial convergence honesty

### Context

Claim lifecycle and fleet convergence are where scope-widening pressure
concentrates (#2718, #2727). Jobs (Postgres queue) need a machine too, or
workers invent retry semantics.

### Decision

**Claim**: `issued -> superseded` [new claim with `supersedes` issued,
same transaction] · `issued -> revoked` [capability `claim.revoke`,
reason code required, DF-001]. No other transitions. In particular no
scope/category/subject mutation exists (NT-36); widening scope = new
claim with new evidence, old claim superseded, both visible.

**Fleet repo**: `eligible -> pending-current` [candidate identified] ·
`pending-current -> converged` [consumer-readback receipt digest matches
candidate] · `pending-current -> conflict` [receipt mismatch / ownership
mismatch; fail-closed per repo] · any -> `ineligible-empty |
ineligible-archived | ineligible-no-ref` [classification with reason;
never crashes batch] · `conflict|ineligible-* -> eligible` [human
reclassification with reason]. Fleet-level status is **derived, never
stored as boolean**: `{converged: n, total: N, ineligible: [...],
conflict: [...]}` rendered `n/N` everywhere (INV-F8). A fleet claim's
coverage must equal the derived counts at observation (DF-003 rule 4,
NT-14).

**Job** (queue): `queued -> running` [`SELECT ... FOR UPDATE SKIP
LOCKED`, `locked_by` + lease expiry recorded] · `running -> done` ·
`running -> failed` [attempts < max → back to `queued` with `run_after`
backoff, attempts incremented; attempts exhausted → terminal `failed`
with reason] · `running -> queued` [lease expired: worker presumed dead;
event ledgered]. Job payloads reference entities by ID; jobs carry no
authority — the worker acts under its own identity + grants (DF-006).

**Capability grant**: `active -> revoked` · `active -> expired` (derived
from `expires_at` at check time, not a stored transition; revocation is
stored + ledgered).

### Alternatives rejected

- **Fleet `healthy: boolean`**: #2727. Counts or nothing.
- **Claim `expired` status written by a cron**: derived staleness
  (DF-001) cannot be forgotten by a dead cron.
- **Job retry inside worker memory**: invisible; ledgered queue state is
  inspectable and replayable.

### Consequences

- Dashboards/panels render counts and lists; there is no green dot to
  misread.
- Batch operations report per-unit outcomes; one conflicted repo cannot
  poison or falsely pass the batch.

### Acceptance test

- AT-012.1: Fleet fixture 20 repos: 17 converged, 2 ineligible, 1
  conflict → derived status `17/20`, claim coverage `20/20` rejected
  (NT-14), claim coverage `17/20` with exclusions listed passes.
- AT-012.2: Worker killed mid-job; lease expiry returns job to `queued`
  with event; second worker completes; exactly one `done`.

### Open Patrik decision

- None.

---

## DF-013 — One function registry; projections; gated writes

### Context

Locked: GUI + CLI + TUI + MCP + API + DB server + workers/webhooks, one
registry, human/agent parity; factory inside Dockflow; factory writes
gated despite dashboard expose-all. Hand-written per-surface handlers
drift — that drift is a scope-elision vector (R1).

### Decision

Every factory capability is a registry function definition; surfaces are
generated projections. Exact definition schema:

```ts
type FunctionDef = {
  name: string;                    // "claim.issue"
  kind: "query" | "action" | "pure";
  description: string;
  input: ZodSchema;                // -> TS type + JSON Schema (one source)
  output: ZodSchema;
  exposure: {
    gui: boolean; cli: boolean; tui: boolean; mcp: boolean;
    api: boolean; webhook: boolean; worker: boolean;
  };
  capability: string | null;       // null only for pure/query read of public data
  human_only: boolean;
  idempotent: boolean;             // DF-018
  ledger_event: EventKind | null;  // actions: required; queries: null
  since_version: string;           // registry semver introduced
};
```

Kernel functions v1 (exposure default: all surfaces for queries; actions
exposed but gated — see rules):

| Function | Kind | Capability | Human-only |
|---|---|---|---|
| `claim.issue` | action | `claim.issue` | no (policy may require, DF-007) |
| `claim.verify` | pure | — | no |
| `claim.get` / `claim.list` | query | `factory.read` | no |
| `evidence.record` | action | `evidence.record` | no |
| `evidence.get` / `evidence.list` | query | `factory.read` | no |
| `category.define` | action | `category.define` | yes |
| `category.list` | query | `factory.read` | no |
| `capability.grant` / `capability.revoke` | action | `capability.admin` | yes |
| `ledger.replay` | action | `ledger.replay` | no |
| `ledger.head` | query | `factory.read` | no |
| `policy.update` | action | `policy.admin` | yes |
| `cap_policy.update` | action | `cap_policy.admin` | yes |
| `registry.describe` | query | — | no |

Later phases add functions (`prd.compile`, `run.start`, `fleet.check`, …)
to the same registry; they do not add surfaces.

Rules:

1. **Three separate axes**: exposure (function exists on surface),
   invocability (caller may call it), authority (capability grant valid
   for this scope). Dashboard expose-all sets exposure only. Factory
   writes default-deny: no grant → `CAPABILITY_DENIED`, attempt ledgered
   (NT-40, NT-41).
2. **Human/agent parity**: same function, same guard, same event shape
   regardless of surface or caller kind. Parity trace test (NT-42) runs
   one action via CLI/API/MCP/TUI and diffs guard outcomes + event
   payloads modulo actor/seq/digest.
3. **Projection completeness**: generated projections MUST serialize the
   full output schema; dropping fields (esp. `scope.*`, `exclusions`,
   findings) fails the drift test (NT-39). Presentation may collapse,
   data may not. GUI/panel rendering must show scope label + coverage
   without interaction (not tooltip-only).
4. **DB surface is read-only projections**: views over claims/evidence/
   ledger head; no raw table write access for any client role (DF-015).
5. **Webhooks** are inbound adapters that translate to registry actions
   under a dedicated actor with narrow grants (e.g. `evidence.record`
   for `actions-run` only); webhook payloads are never trusted as state,
   only as triggers to read back.
6. **Registry snapshot**: registry content hash ledgered at daemon start
   (`registry.snapshot`); clients fetch `registry.describe` and compare
   hash (DF-014 handshake). Adding a function is a registry version bump
   with changelog; removing/renaming is breaking and needs an ADR.

### Alternatives rejected

- **Hand-written MCP tools / CLI commands**: drift by construction.
- **Expose-all implies callable**: dashboard decision misapplied to
  authority; explicitly rejected in plan §1.
- **Separate admin API**: second registry, second truth.

### Consequences

- Dockflow panel (P3) consumes generated API/MCP; panel work can start
  against P0 registry with fixture data labelled fixture.
- Every surface inherits new functions and their guards simultaneously.

### Acceptance test

- AT-013.1: Drift test: claim fixture rendered via CLI/API/MCP/TUI JSON;
  scope fields byte-identical (NT-39).
- AT-013.2: Agent without grant calls `claim.issue` via each surface →
  `CAPABILITY_DENIED` ×4, four `action.rejected` events.
- AT-013.3: Registry snapshot hash changes when a function is added in a
  branch; stale client refused (DF-014).

### Open Patrik decision

- Dockflow = ratified target or parallel (plan §9.5)? Kernel unaffected;
  panel target only. Default: proceed headless-first either way.

---

## DF-014 — Daemon ownership, client handshake

### Context

Slop ADR-00 lesson adopted by plan §3: one daemon owns Postgres/PGlite +
ledger single-writer; surfaces are clients. Multiple processes opening
PGlite or writing projections directly would break gapless seq (DF-008)
and replay (DF-009).

### Decision

1. **One daemon process** owns: DB connection(s), ledger append,
   transition function, verifier invocation, capability checks. It is the
   only holder of the writer DB role.
2. **Clients** (GUI panel backend, CLI, TUI, MCP server, API server,
   workers) connect to the daemon over local socket/HTTP and present:
   `{client_name, client_version, registry_hash, schema_hash}`. Daemon
   refuses mismatch with `SCHEMA_HASH_MISMATCH` / `REGISTRY_HASH_MISMATCH`
   naming both hashes (NT-31). No silent downgrade, no "best effort".
3. **Workers** (sandbox executors, P2) are clients with narrow grants;
   they never hold DB credentials. Sandbox containers get no daemon
   socket except a capability-scoped evidence-submission channel.
4. **Daemon identity** is a `system` actor; it records, it does not
   originate claims. Actions are attributed to the calling actor in the
   identity snapshot; daemon is `recorded_by`, not author.
5. **Crash semantics**: append transaction atomicity (DF-008) means a
   crash leaves either the whole event+projection or nothing. On start,
   daemon verifies chain tail (last 100 events + head digest vs anchor)
   before accepting writes; full replay is a scheduled/CI act, tail
   check is the boot gate. Failure → read-only mode + loud status, never
   silent repair.
6. **PGlite mode**: daemon embeds PGlite (single process, local dev /
   single-operator). **Server mode**: daemon connects to Postgres 17.
   Same migrations, same code path; mode is configuration, recorded in
   `ledger.genesis`/daemon status, not a fork.

### Alternatives rejected

- **Library embedded in each surface**: multiple writers, version skew,
  PGlite corruption risk.
- **Direct DB access for "trusted" CLI**: trusted today, drift tomorrow;
  parity (DF-013) requires one path.
- **Auto-migrate on client connect**: schema changes are deliberate,
  ledgered operations by the daemon owner.

### Consequences

- CLI/TUI/MCP are thin; all logic testable at daemon API.
- Daemon is a single point of failure for writes; reads of projections
  can be served from DB views if daemon is down, labelled with
  `ledger_head_seq` so staleness is visible.

### Acceptance test

- AT-014.1: Client with stale schema hash → refused, both hashes named,
  no action executed.
- AT-014.2: Kill daemon mid-append (fault injection) → restart → chain
  verifies, no partial event, seq gapless.
- AT-014.3: Corrupt tail event in copy → daemon boots read-only, status
  names the seq, writes refused.

### Open Patrik decision

- Daemon hosting: same VM as dashboard `(default)`, desktop, or Mac?
  Affects P3 panel latency, not kernel design.

---

## DF-015 — Storage: Postgres 17 / PGlite, exact kernel schema

### Context

Locked stack: Postgres 17 canonical, PGlite embedded local, same SQL.
SQLite rejected (concurrency/JSONB), JSON ledger degraded-only. Kernel
tables land in P0; PRD/task/run/fleet tables land with P1–P3 under
DF-011/012 contracts, in the same migration discipline.

### Decision

Conventions: `id uuid PK` (UUIDv7, app-generated, DF-016);
`timestamptz` UTC; digests `bytea` with `check (octet_length(digest)=32)`;
enums as `text + CHECK` (migratable without enum-type surgery); JSONB
only for versioned shapes with sibling `schema_version int NOT NULL`
(NT-45); no soft deletes (tombstone/supersede); FKs `ON DELETE RESTRICT`
everywhere in kernel.

```sql
create table actors (
  id uuid primary key,
  kind text not null check (kind in ('human','agent','app','system','model')),
  display_name text not null,
  external_ref text,
  created_at timestamptz not null,
  unique (kind, external_ref)
);

create table capabilities (
  name text primary key,               -- 'claim.issue'
  description text not null,
  human_only boolean not null default false
);

create table actor_capabilities (
  id uuid primary key,
  actor_id uuid not null references actors(id),
  capability text not null references capabilities(name),
  scope jsonb not null default '{}',   -- {repos:[],categories:[]}
  schema_version int not null,
  granted_by uuid not null references actors(id),
  granted_at timestamptz not null,
  expires_at timestamptz,
  revoked_at timestamptz,
  revoked_by uuid references actors(id),
  check (revoked_at is null or revoked_by is not null),
  check (expires_at is null or expires_at > granted_at)
);
create index on actor_capabilities (actor_id, capability)
  where revoked_at is null;

create table claim_categories (
  category text not null,
  version int not null check (version >= 1),
  scope_label text not null check (scope_label in
    ('packaging-only','local-verified','fleet-live','governed-live','web-live')),
  description text not null,
  slots jsonb not null,                -- EvidenceSlot[] (DF-003)
  min_independent_issuers int not null default 0 check (min_independent_issuers >= 0),
  freshness_seconds bigint check (freshness_seconds is null or freshness_seconds > 0),
  subject_kinds text[] not null,
  created_by uuid not null references actors(id),
  created_at timestamptz not null,
  schema_version int not null,
  primary key (category, version)
);

create table trust_policies (
  version int primary key check (version >= 1),
  policy jsonb not null,               -- TrustPolicy (DF-007)
  schema_version int not null,
  created_by uuid not null references actors(id),
  created_at timestamptz not null
);

create table evidence (
  id uuid primary key,
  kind text not null check (kind in
    ('local-suite','invariant-run','ledger-replay','actions-run',
     'consumer-readback','registry-install','browser-session',
     'human-review','sbom','github-readback')),
  verdict text not null check (verdict in ('pass','fail','inconclusive')),
  subject jsonb not null,
  subject_kind text not null,          -- generated from subject->>'kind'
  environment text not null check (environment in
    ('local','ci','consumer','production','fleet')),
  producer jsonb not null,             -- ProducerRef
  producer_actor_id uuid not null references actors(id),
  identity jsonb not null,             -- IdentitySnapshot (DF-006)
  detail jsonb not null,               -- EvidenceDetail (DF-002)
  observed_at timestamptz not null,
  recorded_at timestamptz not null,
  log_digest bytea check (log_digest is null or octet_length(log_digest) = 32),
  artifact_digest bytea check (artifact_digest is null or octet_length(artifact_digest) = 32),
  readback_digest bytea check (readback_digest is null or octet_length(readback_digest) = 32),
  schema_version int not null,
  check (kind not in ('consumer-readback','github-readback')
         or readback_digest is not null),
  check (subject ? 'kind' and detail ? 'kind')
);
create index on evidence (kind, verdict, observed_at desc);
create index on evidence (producer_actor_id, observed_at desc);
create index on evidence using gin (subject);

create table claims (
  id uuid primary key,
  category text not null,
  category_version int not null,
  scope jsonb not null,                -- ClaimScope (DF-001)
  scope_label text not null,           -- = scope->>'label', checked in app + trigger
  subject jsonb not null,
  statement text not null,
  status text not null check (status in ('issued','superseded','revoked')),
  issuer_id uuid not null references actors(id),
  verifier_report_digest bytea not null
    check (octet_length(verifier_report_digest) = 32),
  policy_version int not null references trust_policies(version),
  supersedes uuid unique references claims(id),
  issued_at timestamptz not null,
  valid_until timestamptz,
  version int not null default 1,      -- optimistic concurrency (DF-018)
  schema_version int not null,
  foreign key (category, category_version)
    references claim_categories(category, version)
);
create index on claims (category, status, issued_at desc);
create index on claims (scope_label, status);

create table claim_evidence (
  claim_id uuid not null references claims(id),
  evidence_id uuid not null references evidence(id),
  slot text not null,                  -- slot this evidence satisfied
  primary key (claim_id, evidence_id)
);

create table ledger_head (
  id int primary key check (id = 1),   -- singleton
  seq bigint not null,
  digest bytea not null check (octet_length(digest) = 32),
  schema_hash bytea not null check (octet_length(schema_hash) = 32)
);

create table events (
  seq bigint primary key,              -- gapless, daemon-allocated (DF-008)
  id uuid not null unique,
  kind text not null,
  schema_version int not null,
  actor_id uuid not null references actors(id),
  identity jsonb not null,
  entity text not null,
  entity_id uuid,
  payload jsonb not null,
  idempotency_key text unique,
  occurred_at timestamptz not null,
  recorded_at timestamptz not null,
  prev_digest bytea not null check (octet_length(prev_digest) = 32),
  digest bytea not null unique check (octet_length(digest) = 32)
);
create index on events (entity, entity_id, seq);
create index on events (kind, seq);

create table cap_policies (
  version int primary key check (version >= 1),
  policy jsonb not null,               -- CapPolicy (DF-020)
  schema_version int not null,
  created_by uuid not null references actors(id),
  created_at timestamptz not null
);

create table snapshots (
  id uuid primary key,
  seq bigint not null,
  head_digest bytea not null check (octet_length(head_digest) = 32),
  projection_digest bytea not null check (octet_length(projection_digest) = 32),
  schema_hash bytea not null check (octet_length(schema_hash) = 32),
  created_at timestamptz not null
);
```

Roles and permissions:

| Role | Holder | Rights |
|---|---|---|
| `df_owner` | migrations only | DDL; no runtime use |
| `df_writer` | daemon | INSERT/SELECT/UPDATE on projections; INSERT/SELECT on `events`, `evidence`, `claims` (no UPDATE/DELETE except claim status via transition, trigger-guarded DF-010) |
| `df_reader` | DB-surface clients | SELECT on read views only |
| `df_auditor` | replay/backup tooling | SELECT all |

Append-only triggers on `events`, `evidence`, `claim_categories`,
`trust_policies`, `cap_policies`: raise on UPDATE/DELETE for every role
except `df_owner` during a declared migration. Claim rows: only
`status`/`version` may change, only via DF-010 transition.

Migrations: numbered SQL files in repo (`migrations/0001_*.sql`…),
applied by daemon owner command, never auto-applied by clients
(DF-014). `schema_hash = sha256(canonical list of (filename, file
digest))`. Identical migration set MUST apply cleanly to Postgres 17 and
PGlite; CI runs both (NT-44). No extensions beyond core in P0
(`gen_random_uuid` is core; UUIDv7 is app-generated anyway). PGlite
limits accepted: single process (daemon), no concurrent external
connections, file-based backup via snapshot+copy while daemon quiesced
or via logical dump.

JSONB discipline: every JSONB column's shape is a Zod schema in the
registry codebase; DB checks enforce presence of discriminator fields;
app validates full shape before write; replay validates on read.
Generated columns (`subject_kind`, `scope_label`) exist only as index/
check aids and are verified equal to JSONB content by trigger.

### Alternatives rejected

- **SQLite**: locked out; JSONB/GIN, `SKIP LOCKED`, role model all
  Postgres-shaped.
- **ORM-managed schema**: migrations as SQL are the auditable artifact;
  query builder allowed, schema ownership stays in SQL files.
- **Enum types**: adding a value is DDL with transaction restrictions;
  text+CHECK migrates cleanly in both engines.
- **Storing logs/screenshots as bytea**: DB bloat, backup pain; digests +
  content-addressed files (DF-002).

### Consequences

- PGlite local dev and Postgres prod cannot silently diverge: same
  migrations, schema-hash handshake, dual CI.
- Kernel DB is small; the expensive data (logs) lives outside with
  digests inside.

### Acceptance test

- AT-015.1: Fresh PGlite + fresh Postgres 17, apply migrations, schema
  hashes equal, kernel test suite green on both.
- AT-015.2: NT-32/45 mutations rejected at DB layer even bypassing app.
- AT-015.3: `df_reader` cannot SELECT base `events` payloads beyond read
  views; cannot INSERT anywhere.

### Open Patrik decision

- PGlite-until-when: switch to server Postgres at P3 fleet `(default)`,
  or server from day one on the dashboard VM?

---

## DF-016 — Canonical forms: IDs, JSON, digests, time

### Context

Digests are only meaningful if serialization is canonical. Two honest
implementations hashing "the same" payload differently would break chain
verification, replay digests, and claim report digests simultaneously.

### Decision

1. **IDs**: UUIDv7 (time-ordered), generated by the daemon, lowercase
   hyphenated text form. Ordering authority is ledger `seq`, never ID
   time. Client-supplied IDs are rejected for kernel entities.
2. **Canonical JSON**: RFC 8785 (JCS) with kernel restrictions:
   strings NFC-normalized (reject non-NFC at boundary), numbers must be
   safe integers or finite decimals with JCS serialization (NaN/Infinity
   unrepresentable), no duplicate keys (parser rejects), digests encoded
   as `"sha256:<64 lowercase hex>"` strings inside JSON, timestamps as
   RFC 3339 UTC with millisecond precision (`2026-12-27T23:28:20.000Z`).
   `bytea` columns hold raw 32 bytes; APIs render the string form.
3. **Digests**: SHA-256 everywhere in v1, domain-separated per use:
   `df-ledger-v1` (DF-008), `df-verify-report-v1`, `df-projection-v1`,
   `df-schema-v1`, `df-anchor-v1`. Algorithm agility: digest strings
   carry the algorithm prefix so a future `sha3-256:` migration is
   representable without ambiguity.
4. **Time**: all stored timestamps UTC `timestamptz`; daemon clock is
   the only `recorded_at` source; producer `observed_at`/`occurred_at`
   are claims by the producer, sanity-checked (±5 min future bound,
   DF-002) and never trusted for ordering. Durations in policy are
   integer seconds. No local-time storage anywhere; display converts to
   Europe/Prague at the surface.
5. **Git SHAs**: full 40-hex (SHA-1 repos) stored verbatim lowercase;
   abbreviated SHAs rejected at boundary. Tree SHA recorded alongside
   commit SHA wherever subject is a commit.

### Alternatives rejected

- **Ad-hoc `JSON.stringify` hashing**: key order and number formatting
  are implementation details; JCS exists precisely for this.
- **ULID/KSUID**: fine formats, but UUIDv7 is standard, DB-native type,
  and sortable enough.
- **Float timestamps / epoch ints in payloads**: precision and timezone
  ambiguity; RFC 3339 strings are human-auditable in the ledger.

### Consequences

- Cross-language reimplementation (Rust kernel, framework phase) can
  verify digests bit-for-bit from this spec + test vectors.
- Test vectors for canonicalization + each digest domain ship with P0
  and are part of the `kernel` claim evidence.

### Acceptance test

- AT-016.1: JCS test vectors (RFC 8785 appendix + kernel restrictions)
  pass; non-NFC string, duplicate key, NaN, abbreviated SHA each rejected
  at boundary with typed errors.
- AT-016.2: Same payload hashed by daemon and by independent fixture
  implementation → identical digest.

### Open Patrik decision

- None.

---

## DF-017 — Invariants INV-F1..F12: enforcement map

### Context

Invariants in prose decay. Each invariant needs a named enforcement layer
(type, DB, verifier, sandbox, projection, process) and a mutation test
proving the enforcement bites (plan P4 invariant mutation testing starts
as a P0 habit).

### Decision

| Inv | Statement | Enforced by | Mutation test |
|---|---|---|---|
| F1 | Status only from evidence | Transition guards (DF-010/011); no status-setting API | Remove guard → AT-010.1 red |
| F2 | Mock/local ≠ live category | Evidence kinds + slots (DF-002/003); category-definition validation | NT-01/02; define live category with local slot → rejected |
| F3 | Scope in claim, never elided | Stored label+coverage+exclusions (DF-001); projection drift test | NT-39 fixture drops exclusions → CI red |
| F4 | Identity binding, no fallback | Pinned credential, observed scopes, degraded=narrower (DF-006) | NT-21/22 |
| F5 | Independent issuer for live | Trust policy + verifier (DF-007) | NT-17/18/19 |
| F6 | Append-only hash-chained ledger, replay | DB roles/triggers, chain, replay verifier (DF-008/009/015) | NT-26..34 |
| F7 | `allow_write` sandbox-enforced | Container mount policy + diff check (P2; spec DF-011/020) | NT-38 (P2) |
| F8 | Per-unit fail-closed, partial honesty | Fleet derived counts (DF-012); batch per-unit outcomes | NT-14, AT-012.1 |
| F9 | IDs immutable, supersede don't overwrite | Append-only tables, supersede chains (DF-001/010) | NT-36; UPDATE attempts AT-001.1 |
| F10 | Generated files regenerable; human edit = conflict | Deriver three-way check (P1; kernel reserves `diff` kinds) | P1 ADR; kernel: diff event kinds frozen DF-008 |
| F11 | Secrets are refs only | Boundary scan, credential_ref (DF-006/019) | NT-43 |
| F12 | Deterministic compile/derive | Pure compiler/derivers (P1); kernel: pure verifier + canonical forms (DF-004/016) | AT-004.1 shuffle test |

Rules:

1. An invariant without a failing-when-weakened test is documentation,
   not an invariant; CI lists invariants lacking mutation coverage.
2. Weakening an invariant requires superseding ADR + Patrik approval;
   code changes that weaken enforcement without ADR are drift, caught by
   the mutation tests turning green-when-they-should-be-red in review.
3. New invariants get `INV-F13+` via ADR; numbers never reused.

### Alternatives rejected

- **Invariant list in README only**: unenforced prose, decays silently.
- **Runtime invariant checker as sole enforcement**: checks after the
  fact; type/DB/guard enforcement prevents the state existing.

### Consequences

- Maturita-defensible: each invariant demonstrable live by breaking it in
  a branch and watching the system refuse (plan §6 demo arc).
- P1/P2 inherit F7/F10/F12 obligations with tests already named.

### Acceptance test

- AT-017.1: For F1–F6, F8, F9, F11: weakening branch per invariant →
  named test red. Recorded as `invariant-run` evidence for `kernel`
  claim.

### Open Patrik decision

- None.

---

## DF-018 — Errors, idempotency, concurrency

### Context

Agents retry. Networks drop responses. Two surfaces act concurrently.
Without typed errors and idempotency, retries double-issue claims and
concurrency corrupts transitions — quietly, which is the unforgivable
part.

### Decision

1. **Typed errors**: every kernel failure is
   `{code, message, retryable: boolean, detail?}`. Codes are a closed
   registry (finding codes DF-004 plus): `CAPABILITY_DENIED`,
   `CAPABILITY_EXPIRED`, `CAPABILITY_SCOPE_MISMATCH`,
   `IDENTITY_FALLBACK_FORBIDDEN`, `ILLEGAL_TRANSITION`,
   `VERSION_CONFLICT`, `IDEMPOTENCY_CONFLICT`,
   `CLAIM_ALREADY_SUPERSEDED`, `SCHEMA_HASH_MISMATCH`,
   `REGISTRY_HASH_MISMATCH`, `LEDGER_DIGEST_MISMATCH`, `LEDGER_SEQ_GAP`,
   `LEDGER_CHAIN_BROKEN`, `LEDGER_HEAD_MISMATCH`,
   `LEDGER_UNKNOWN_EVENT`, `SNAPSHOT_DIGEST_MISMATCH`,
   `SECRET_VALUE_FORBIDDEN`, `CATEGORY_DEFINITION_INVALID`,
   `VALIDATION_FAILED`, `NOT_FOUND`, `DAEMON_READ_ONLY`.
   Codes are contract; messages are explanation. Callers branch on code.
2. **Idempotency**: every action function accepts `idempotency_key`
   (client-generated UUID). Daemon stores key + request digest + result
   reference in the event row. Same key + same request → original result
   returned, no new event. Same key + different request →
   `IDEMPOTENCY_CONFLICT` (NT-33). Keys retained for ledger lifetime
   (they are in the ledger).
3. **Optimistic concurrency**: mutable projection rows carry `version`;
   transitions require `expected_version`; mismatch →
   `VERSION_CONFLICT`, caller re-reads. No long-held locks across client
   calls; the only lock is the append transaction (DF-008).
4. **Retryability**: `VERSION_CONFLICT`, `DAEMON_READ_ONLY` (after
   recovery), transport failures are retryable with same idempotency
   key. Capability/identity/validation failures are not retryable
   unchanged — retrying them is how fallback bugs are born (DF-006).

### Alternatives rejected

- **HTTP status as error contract**: surfaces include MCP/CLI/TUI;
  codes must be surface-independent.
- **Exactly-once via client discipline**: agents will retry; the kernel
  absorbs it.
- **Pessimistic entity locks**: deadlock and abandoned-lock surface for
  no benefit at this scale.

### Consequences

- Agent loops can retry safely; double-issuance is structurally
  prevented, not prompt-prevented.
- Error code registry joins finding codes under NT coverage (DF-005).

### Acceptance test

- AT-018.1: Same `claim.issue` + key sent 5× concurrently → one claim,
  one event, five identical results.
- AT-018.2: Same key, mutated payload → `IDEMPOTENCY_CONFLICT`, no event.
- AT-018.3: Stale `expected_version` transition → `VERSION_CONFLICT`,
  state unchanged.

### Open Patrik decision

- None.

---

## DF-019 — Secrets: references only, boundary redaction

### Context

INV-F11; risk R8: darkfactory-new is public, and live-looking keys exist
in old transcripts folded into private-agents. The kernel must be safe
to publish, ledger-export, and demo without a redaction pass.

### Decision

1. **Refs only**: credentials are referenced as `vault:<path>` strings
   (DF-006). Secret values exist only in the vault/OS keychain and in
   daemon memory during an action; never in DB, ledger, evidence detail,
   logs, fixtures, or repo.
2. **Boundary scan**: daemon scans every inbound payload (evidence
   detail, event payload, statement, coverage, exclusions) for
   secret-shaped values before append: known prefixes (`ghp_`, `gho_`,
   `github_pat_`, `sk-`, `AKIA`, PEM headers, JWT shape), high-entropy
   strings ≥32 chars in fields not declared digest/SHA, and
   `key=value` patterns for `token|secret|password|api_key`. Match →
   `SECRET_VALUE_FORBIDDEN` (NT-43), payload not stored, attempt
   ledgered without the offending value (field name + pattern id only).
3. **Digest/SHA fields are allowlisted by schema**, so the scanner needs
   no entropy exceptions that attackers could hide in.
4. **Log digests, not logs, in kernel** (DF-002); log storage outside DB
   inherits the same scan on ingest, and sandbox containers (P2) receive
   only the credentials their capability scope names, via short-lived
   injection, never vault access.
5. **CI secret scan** on the public repo from first commit (plan R8),
   including fixtures; NT-43 fixtures use synthetic secret-shaped strings
   that are themselves allowlisted by exact digest in scanner config.

### Alternatives rejected

- **Encrypt secrets into DB**: key management becomes the kernel's
  problem; refs delegate to a vault built for it.
- **Scan only in CI**: ledger is append-only; a secret appended is a
  secret kept. Boundary rejection is the only safe point.
- **Redact-and-accept**: silently altered payloads break digest honesty;
  reject loudly instead.

### Consequences

- Ledger exports, anchors, and claim reports are publishable as-is.
- False positives are possible; remedy is restructuring the payload
  (digest instead of value), never a scanner bypass flag.

### Acceptance test

- AT-019.1: NT-43 payloads (each pattern class) rejected; ledger contains
  rejection events with no secret bytes (asserted by scanning export).
- AT-019.2: Full ledger export + repo tree pass secret scan in CI.

### Open Patrik decision

- Vault choice: OS keychain on daemon host `(default)`, 1Password CLI,
  or env-file outside repo? Kernel only stores refs; affects P2.

---

## DF-020 — Authorization envelope and budget caps (kernel contract)

### Context

Locked: caps default-on, adjustable; containers; local-only models;
factory writes gated. Enforcement is P2 (executor), but the policy shape
and recording contract are kernel: if P2 invents its own cap semantics,
cap evidence will not be comparable across runs and claims.

### Decision

Cap policy is versioned, human-gated, ledgered data:

```ts
type CapPolicy = {
  version: number;
  defaults: CapSet;
  per_category_overrides?: Record<string, Partial<CapSet>>;
  schema_version: 1;
};
type CapSet = {
  wall_clock_seconds: number;      // hard stop
  max_tokens: number;              // local model tokens, in+out
  max_retries: number;             // run retries per task
  max_parallel_runs: number;
  network: "none" | "allowlist";   // allowlist entries are capability-scoped
  max_cost_czk: number;            // 0 while local-only; field exists so
                                   // revisiting local-only is policy, not schema
};
```

Rules:

1. **Envelope snapshot**: every run (P2) records at start: cap policy
   version, effective CapSet, capability grants used, sandbox image
   digest, `allow_write` digest, model identity (DF-006). The run's
   evidence inherits this envelope; a claim over the run implicitly
   claims "produced within this envelope", inspectable from the record.
2. **Hard stop, not warning**: exceeding wall-clock/tokens kills the run
   (`run.cap_exceeded`, NT-47); partial output is recorded as failed-run
   evidence, never claimable as success. Cap increases mid-run do not
   exist; a bigger cap is a new run under a new policy version, visible
   as such.
3. **Adjustable means versioned**: `cap_policy.update` (human-only,
   DF-013) creates version+1; old runs keep their pinned version.
   Defaults `(default, pending Patrik numbers)`: wall-clock 1800s,
   tokens 200k, retries 2, parallel 2, network `none`, cost 0.
4. **Network default none**: sandbox egress only via capability-scoped
   allowlist (e.g. package registry for a named task); egress attempts
   outside allowlist fail the run and ledger
   (`run.allow_write_violation` sibling: network violation recorded in
   run failure reason; dedicated event kind added by P2 ADR if needed).
5. Kernel P0 implements: `cap_policies` table, `cap_policy.update`,
   envelope schema validation. Enforcement points are P2 and must
   implement NT-38/47/48 as frozen in DF-005.

### Alternatives rejected

- **No caps / advisory caps**: locked decision against; runaway local
  models burn wall-clock and electricity, not just money (R5).
- **Caps in env/config files**: unversioned, unledgered, invisible to
  claims.
- **Cost-only caps**: meaningless under local-only; time/token caps are
  the real bound.

### Consequences

- Every future run is auditable for "what was it allowed to spend/do".
- Cap tuning is a policy edit with history, not a code deploy.

### Acceptance test

- AT-020.1: `cap_policy.update` by agent → `CAPABILITY_DENIED`; by
  Patrik → version+1 + `cap_policy.updated` event; prior version intact.
- AT-020.2: Envelope schema rejects run record missing image digest or
  model identity (fixture-level in P0, live in P2).

### Open Patrik decision

- Cap default numbers (plan §9.2) before P2; P0 needs only the shape.
  Defaults above stand until he overrides.

---

## DF-021 — Bootstrap trust root and seed self-hosting boundary

### Context

Locked: seed project is the factory building itself; P4 gate is a merged
commit whose task/run/evidence/claim were all produced by the factory,
human merge the only human step. The bootstrap paradox: the kernel
cannot certify its own correctness with its own verifier and call that
proof. This ADR states what is trusted, by whom, and how trust transfers.

### Decision

1. **Hand-built kernel, human-issued first claims.** P0 kernel code is
   written and reviewed outside the factory (by Patrik/Annie/Percy-side
   process, not by factory runs). First `kernel` claim is issued by
   Patrik as human issuer over evidence produced by CI/local suites.
   The claim's scope states exactly that.
2. **Trust root inventory** (explicit, finite): (a) kernel source at a
   named commit, reviewed by a human; (b) verifier + negative-test
   fixtures at that commit; (c) Postgres/PGlite integrity; (d) daemon
   host OS + vault; (e) Patrik's GitHub identity; (f) ledger anchor
   location (DF-009). Everything else is evidence-checked. Adding a
   trust-root element requires an ADR.
3. **No self-certification**: a claim whose evidence was produced by the
   same system version it certifies is labelled in coverage
   (`self-produced evidence`) and, for live categories, still requires
   independent issuer (DF-007). Self-hosting (P4) is claimed as
   `governed-e2e` with coverage naming the loop, never as proof the
   kernel is correct — correctness evidence remains negative tests +
   replay + human review.
4. **Seed PRD**: factory's own PRD (P1) covers P0–P1 exact, later phases
   as STAGE nodes `(default, DF-011 decision)`. Reconciler diff between
   PRD and running kernel is the P4 work queue; drift found there is
   the system working, not failing.
5. **Kernel changes after self-hosting** go through the factory like any
   task, but verifier/ledger/identity changes additionally require
   human review evidence (`human-review` slot via a `kernel` category
   v2 when P4 approaches) — the trust root does not get edited by the
   thing it roots without a human in the loop.

### Alternatives rejected

- **Factory builds kernel from scratch (no hand-built root)**: nothing
  to trust the first verifier with; infinite regress dressed as purity.
- **Permanent hand-built kernel, never self-hosted**: abandons the seed
  decision and the maturita demo arc.
- **Self-issued live claims once "mature"**: maturity is not a type;
  independence (DF-007) has no expiry.

### Consequences

- P0–P3 claims are honestly scoped as human-issued over machine
  evidence; P4 claim scope names the closed loop precisely.
- Review burden concentrates on the small kernel; factory-generated code
  outside it is evidence-checked, not line-reviewed by default.

### Acceptance test

- AT-021.1: First `kernel` claim record shows human issuer, evidence
  kinds `invariant-run`+`ledger-replay`+`local-suite`, coverage naming
  commit + NT range passed. Rendered on CLI/API/MCP with label
  `local-verified`.
- AT-021.2: Attempt agent-issued `governed-e2e` claim over
  self-produced evidence without independent human → rejected per
  DF-007 (NT-17/19 shape).

### Open Patrik decision

- None beyond DF-011 seed-PRD scope. Trust-root inventory approval is
  part of approving this set.

---

## 22. Consolidated open decisions for Patrik (in blocking order)

Defaults are chosen so approval can be wholesale; override by exception.

| # | Decision | Default in this set | Blocks |
|---|---|---|---|
| 1 | Category set v1 incl. `kernel` (5) vs original 4; freshness 7d/30d/24h | 5 categories, windows as DF-003 | P0 build |
| 2 | Scope labels: five structured vs binary packaging/live | Five (DF-001) | P0 build |
| 3 | Designated humans beyond Patrik for live issuance | None; claims wait (DF-007) | First live claim |
| 4 | Anchor home for ledger head digest | private-agents + public repo (DF-009) | P0 gate |
| 5 | PGlite until P3 vs server Postgres day one; daemon host | PGlite local, daemon on dashboard VM (DF-014/015) | P0 build |
| 6 | Pinned GitHub credential ref + scopes | `vault:github/patrik-main`, scopes TBD (DF-006) | P2 |
| 7 | Vault choice for secret refs | OS keychain on daemon host (DF-019) | P2 |
| 8 | Cap default numbers | 1800s / 200k tok / 2 retries / 2 parallel / net none (DF-020) | P2 |
| 9 | Seed PRD scope P0–P1 exact vs P0–P3 aspirational | P0–P1 exact + STAGE nodes (DF-011) | P1 |
| 10 | Log/screenshot retention | Keep forever, content-addressed (DF-002) | Storage cost |
| 11 | Dockflow = target or parallel | Headless-first either way (DF-013) | P3 panel |
| 12 | Local model hardware (s002 no-POST) | Unresolved; P0/P1 need no model (plan R2) | P2 entry |

## 23. P0 gate restated as kernel claim

P0 is done when a `kernel` category claim can be issued with:

- `invariant-run` evidence: NT-01..NT-36, NT-39..NT-46 green (DF-005),
  mutation checks AT-005.1/AT-009.3/AT-017.1 demonstrated;
- `ledger-replay` evidence: fresh-DB replay reproduces projection digest,
  anchored head matches (AT-009.1);
- `local-suite` evidence: full suite on Postgres 17 and PGlite, schema
  hashes equal (AT-015.1);
- scope label `local-verified`, coverage naming commit + NT range,
  exclusions stating no consumer/deployment/fleet property is claimed;
- issuer Patrik (DF-021), rendered identically on CLI/API/MCP (AT-001.2).

Anything less is labelled partial in the record, by the system itself.
No phase is done because an agent says so.

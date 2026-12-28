# darkfactory-new ADR set 01 — P0 truth kernel

Status: **proposed, pending Patrik approval**, r6 truth harmonization
2026-12-28 (r5 adversarial A §3/§6 applied; contracts amended to this
file, †imports from contracts applied here). Design only; no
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
defaults are marked `(default)` as proposals only. Approval is
DF-001..021 **as amended by r6**, each ADR a recorded sub-tap — never
wholesale-default approval of pre-r6 text (A §6). Consolidated open
decisions, incl. the load-bearing live-issuability tap (P0-4): §22.
This file is canonical for the truth kernel; `dfnew-contracts.md` is
its schema projection. On any remaining conflict this file wins for
truth semantics and the conflict is a defect to report, not a choice
for the builder.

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
  producer_refs: ProducerRef[];    // DERIVED from evidence at issuance (r6 P0-2);
                                   // caller-supplied value is checked, never trusted
  evidence_ids: Uuid[];            // >= 1; join table claim_evidence
  verifier_report_digest: Digest;  // sha256 of the passing report (DF-004)
  policy_version: number;          // trust policy the verifier ran under
  supersedes: Uuid | null;
  issued_at: Timestamp;            // daemon clock, UTC
  valid_until: Timestamp | null;   // min(slot evidence observed_at)+freshness (r6 P0-10);
                                   // null only if category freshness is null
  schema_version: 1;
};

type ClaimScope = {
  label: ScopeLabel;               // coarse label, derived from category, stored
  environment: "local" | "ci" | "consumer" | "production" | "fleet";
  coverage: string;                // exact extent, e.g. "20 repos, 17 converged"
  exclusions: string[];            // category-mandated exclusions always merged in (r6 P0-11);
                                   // [] only if category mandates none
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

1. `statement` is display-only for state decisions; no code path may
   branch on it to widen scope. It is **not** consequence-free (r6
   P0-11): the verifier lints it — banned scope words
   (`live|production|deployed|verified`, case-insensitive, whole word)
   on a claim whose label is not the matching `*-live` label →
   `STATEMENT_SCOPE_LINT` (NT-60). A lying statement beside a correct
   label is a false-green vector for the reader and is rejected, not
   rendered. Structured label mismatch remains `SCOPE_LABEL_MISMATCH`.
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
6. **Scope is generated, not caller-supplied (r6 P0-11).**
   `scope.environment` is derived from the pinned category
   (`scope_environment`, DF-003); a draft naming another environment →
   `SCOPE_ENVIRONMENT_MISMATCH` (NT-58). `scope.coverage` is generated
   from subject fields per category (fleet: `n/N converged` from counts;
   artifact: `name@version digest…`; deployment: URL + deployed digest;
   repo_commit/system/run/prd likewise from identifying fields) — a
   draft coverage string that differs from the generated string →
   `COVERAGE_MISMATCH`. Category-mandated exclusions (DF-003) are
   merged into every claim of that category at issuance and cannot be
   omitted or emptied (NT-59); caller exclusions may only add.
7. **Subject matching per variant (r6 §3.2).** `repo_commit`: repo +
   commit_sha + tree_sha all equal. `artifact`: digest decides;
   name/version are display and must still match the evidence subject
   verbatim. `deployment`: normalized URL (scheme+host lowercased,
   default port removed, no trailing slash except root, no query/
   fragment) + commit_sha + deployed_digest. `fleet`: fleet_id +
   manifest_digest + all four counts. `prd`: prd_id + prd_version +
   ir_digest. `run`: run_id + head_sha. `system`: name + commit_sha +
   config_digest. Any difference → `SUBJECT_MISMATCH`.
8. `producer_refs` is derived by the verifier from the evidence
   records (sorted by actor_id, then root_run_id); a draft whose
   `producer_refs` differs → `PRODUCER_REFS_MISMATCH` (NT-51), and
   `evidence_ids` must equal the evidence array's IDs as a set →
   else `EVIDENCE_IDS_MISMATCH` (NT-52). `gaps` on the claim is the
   sorted union of evidence `gaps` (derived, †contracts H26), rendered
   beside the claim on every surface.
9. Supersession requires same category (version may rise) and same
   subject kind + identifying subject fields (r6 P1-2); superseding a
   `fleet` claim with a `packaging` claim → `SUPERSESSION_MISMATCH`
   (NT-81). A revoked claim may be superseded only by a new claim that
   cites the revocation reason in coverage/exclusions; otherwise the
   correction is an orphan claim and must say so in exclusions.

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

- **Patrik tap (A §6 tap 2):** five labels above are the r6 harmonized
  model (binary deleted from contracts); ratification is his, with the
  DF-003 category table. Not silently canonical before the tap.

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
  | "github-readback"      // PR/branch/protection state read back via API
  | "fleet-reconcile"      // fleet counts vs manifest (r6 H9, §3.5)
  | "slop-verify";         // RESERVED: satisfies NO slot until seam gate (r6 H9)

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
  log_digest: Digest | null;       // REQUIRED except human-review (r6 H11); sha256 of full log
  artifact_digest: Digest | null;
  readback_digest: Digest | null;  // REQUIRED for consumer/github/registry readback (r6 H12)
  gaps: string[];                  // sorted; unresolved items (†contracts H11)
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
      observed_state_digest: Digest }
  | { kind: "fleet-reconcile"; manifest_digest: Digest;
      counts: { converged: number; ineligible: number;
                conflict: number; pending: number; total: number } }
  | { kind: "slop-verify"; producer_block_digest: Digest };
      // reserved detail; full producer block shape is contracts §5.1,
      // carried by digest until the seam gate opens the slot
```

Rules:

1. **Kind classification is a table, not prose (r6 P0-12).**

   | Class | Kinds |
   |---|---|
   | local | `local-suite`, `invariant-run`, `ledger-replay`, `sbom` |
   | live | `consumer-readback`, `registry-install`, `browser-session`, `github-readback`, `fleet-reconcile` |
   | conditional-live | `actions-run` — live only if `detail.event` ∈ slot `allowed_events` (†contracts H4) and the run was not a synthetic dispatch by the producer (event `workflow_dispatch` by the producer identity never satisfies a live slot; `pull_request` never satisfies a `*-live` slot, NT-63) |
   | attestation | `human-review` — proves a named human looked; never by itself a live observation |
   | reserved | `slop-verify` — satisfies no slot until a governed category change + NTs (seam gate) |

   Category slots (DF-003) name kinds explicitly; no kind substitutes
   for another, ever. This is INV-F2 as a type, not a convention.
   Readback-required kinds (one list, generated into DB check,
   verifier, and this rule — r6 H12): `consumer-readback`,
   `github-readback`, `registry-install`.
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
5. **Freshness age (r6 P0-10, single definition).** Age at `now` =
   `now - effective_observed_at`, where `effective_observed_at` is:
   the provider timestamp inside the readback (when the detail carries
   one and it is bound by `readback_digest`), else `observed_at` —
   **except** for live kinds without a provider timestamp, where age
   is computed from `recorded_at` (producer-asserted `observed_at`
   cannot mint freshness for live evidence). A provider timestamp
   older than the freshness window → stale even if `observed_at = now`
   (NT-67). `recorded_at - observed_at > 24h` requires capability
   `evidence.import` and sets `imported: true` on the identity
   snapshot. Clock skew beyond ±5 min into the future is rejected at
   record time: `EVIDENCE_FROM_FUTURE`. `claim.verify` `stale` means
   exactly: would pass except age > category freshness at `now`, or
   `now > valid_until` — one definition, both checks named in output
   (NT-68).
6. Evidence is never edited or deleted. Wrong evidence is countered by a
   revocation of claims using it (DF-001) plus new evidence.
7. **The verifier recomputes; it never trusts `verdict` (r6 P0-5).**
   `verdict: "pass"` with contradicting detail →
   `EVIDENCE_DETAIL_INCONSISTENT` (NT-55, one fixture per kind):

   | Kind | `pass` requires (all recomputed from detail) |
   |---|---|
   | `local-suite` | `exit_code = 0` ∧ `tests_failed = 0` ∧ `tests_passed > 0` |
   | `invariant-run` | `negative_tests_failed = 0` ∧ `negative_tests_passed > 0` |
   | `ledger-replay` | `projection_digest` equals the digest the verifier is given to compare (claim subject / replay input); `events_replayed = to_seq - from_seq + 1`; head digest present |
   | `actions-run` | `conclusion = "success"` (†contracts H10) ∧ event ∈ slot `allowed_events` |
   | `consumer-readback` | readback digest present; fleet subject ⇒ `fleet_counts` present and sums to total |
   | `registry-install` | readback digest present; integrity non-empty |
   | `browser-session` | `console_error_count = 0`; ≥1 screenshot digest |
   | `human-review` | reviewer = identity actor = producer actor (rule 8) |
   | `sbom` | `license_violations = []` ∧ `gaps = []` (†`requires_sbom_clean`, H4) |
   | `github-readback` | readback digest present; observed_state_digest present |
   | `fleet-reconcile` | counts sum to total; manifest_digest = subject manifest_digest |
   | `slop-verify` | never passes a slot (reserved) |

   Non-empty `gaps` on any slot evidence blocks the slot unless the
   category explicitly allows gaps for that slot (none in v1).
8. **`human-review` identity equality (r6 P0-14).**
   `detail.reviewer.actor_id = identity.actor.actor_id =
   producer.actor.actor_id`, else `IDENTITY_REQUIREMENT_UNMET`
   (NT-64). The agent who *recorded* a review is never encoded as
   producer to manufacture independence (see DF-007 tap).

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
  category: string;                // "packaging" — `kernel` is canonical, never `kernel-internal`
  version: number;                 // >= 1
  scope_label: ScopeLabel;         // DF-001, five labels only
  scope_environment: Environment;  // derived into every claim scope (DF-001 rule 6)
  mandated_exclusions: string[];   // merged into every claim, cannot be emptied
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
  identity_requirements: IdentityRequirement[]; // closed vocabulary, DF-006 r6
  allowed_events?: string[];       // actions-run only (†contracts H4)
  requires_sbom_clean?: boolean;   // sbom slot only (†contracts H4)
};
```

V1 category table `(default, pending Patrik)`:

| Category | Label | Slots (kind alternatives ×count, environment) | Indep. | Freshness | Subjects |
|---|---|---|---|---|---|
| `kernel` | `local-verified` | `invariant-run`×1 (local) + `ledger-replay`×1 (local) + `local-suite`×1 (local) | 0 | 7d | `repo_commit`, `system` |
| `packaging` | `packaging-only` | `local-suite`×1 (local\|ci) + `sbom`×1 (local\|ci) | 0 | 30d | `artifact`, `repo_commit` |
| `fleet` | `fleet-live` | `consumer-readback`×1 (fleet) + `github-readback`×1 (fleet) + `fleet-reconcile`×1 (fleet) | 1 | 24h | `fleet` |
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
5. **Category-definition property rule (r6 P0-12).** For any `*-live`
   label: every slot must require ≥1 live-class kind (DF-002 table),
   and no slot may list a local/attestation kind as an alternative to
   a live kind (a slot `kinds: [local-suite, consumer-readback]` is
   invalid — local-suite alone would satisfy it, NT-61). A live
   category of only `sbom` + `human-review` is likewise invalid
   (NT-62). `actions-run` counts as live only with slot
   `allowed_events` excluding `pull_request` and producer synthetic
   dispatch (NT-63). Enforced at `category.define`:
   `CATEGORY_DEFINITION_INVALID`. This makes INV-F2 structural.
6. Category creation/modification is a gated write
   (`capability: category.define`, human-only in v1). Agents may propose
   via PRD DEC nodes; they cannot define what counts as proof.
7. **Per-slot identity requirements are listed in the table data, not
   implied (r6 P0-14).** V1: `web-ux` human-review slot
   `["human:designated"]`; `governed-e2e` human-review slot
   `["human:designated"]`; all live readback slots
   `["github:authenticated", "identity:not-degraded"]`; `kernel` /
   `packaging` slots `[]` (degraded identity may issue, DF-006).
   Vocabulary + evaluation: DF-006.
8. **`packaging` strength is a Patrik tap, not a silent redefinition
   (r6 H5).** V1 above is the ADR proof (local-suite + sbom-clean,
   issuable pre-CI, description states no install/use proven). The
   contracts proof (actions-run + sbom + registry/consumer readback)
   is stronger and different: if Patrik wants it, it is `packaging`
   v2 or a sixth category `installable` (label still
   `packaging-only`), decided at the tap — both meanings never coexist
   under one name.
9. Freshness v1: live 24h, `kernel` 7d, `packaging` 30d (§3.3).
   Contracts' 7d-live / 30d-kernel are deleted. `kernel` 7d vs 30d is
   part of the same tap; either is honest if stated, 7d is the r6
   text until he taps otherwise. `valid_until = min(observed_at over
   slot evidence) + freshness` (DF-001), never `issued_at + freshness`
   (NT-66).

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

- **Patrik tap:** category table above incl. `packaging` strength
  (rule 8) and freshness numbers (rule 9), with DF-007 issuability.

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
  category: ClaimCategory;         // pinned version, fetched by claim.issue (below)
  category_digest: Digest;         // content digest of category object as supplied
  trust_policy: TrustPolicy;       // DF-007; versioned, fetched by claim.issue
  policy_digest: Digest;           // content digest of policy object as supplied
  issuer_identity: IdentitySnapshot; // r6 P0-1: makes NT-18 runnable in-verifier
  issuer_run_ref: ProducerRef | null; // r6 P0-1: root_run_id makes NT-19 runnable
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
  | "SUBJECT_KIND_NOT_ALLOWED" | "EVIDENCE_COUNT_INSUFFICIENT"
  | "CATEGORY_VERSION_MISMATCH" | "POLICY_VERSION_MISMATCH"
  | "PRODUCER_REFS_MISMATCH" | "EVIDENCE_IDS_MISMATCH"
  | "EVIDENCE_DETAIL_INCONSISTENT" | "SCOPE_ENVIRONMENT_MISMATCH"
  | "STATEMENT_SCOPE_LINT" | "SUPERSESSION_MISMATCH";
```

Algorithm (normative order; findings accumulate, never short-circuit, so a
rejection explains everything wrong at once):

1. **Pinning (r6 P0-3).** `category.category = claim.category` ∧
   `category.version = claim.category_version`, else
   `CATEGORY_VERSION_MISMATCH` (NT-49; unknown pinned version remains
   `CATEGORY_VERSION_UNKNOWN`, NT-12). `trust_policy.version =
   claim.policy_version`, else `POLICY_VERSION_MISMATCH` (NT-50).
   Subject kind allowed, scope label = category label, scope
   environment/coverage/exclusions = generated values (DF-001 rule 6),
   statement lint (DF-001 rule 1). `claim.issue` MUST fetch the pinned
   category/policy rows from ledger-projected tables — caller-supplied
   category/policy objects are never accepted — and the report records
   `category_digest` + `policy_digest` so replay binds exactly what was
   judged. "Category exists" is thereby checkable: the fetched row's
   digest is in the report, and a weaker same-label object cannot be
   substituted.
2. Deduplicate evidence by ID (`DUPLICATE_EVIDENCE`). Check
   `evidence_ids` = evidence array IDs (`EVIDENCE_IDS_MISMATCH`,
   NT-52) and derived `producer_refs` (DF-001 rule 8, NT-51).
   **All listed evidence must be `verdict = pass`, subject-matching,
   and detail-consistent (†contracts P1-1)** — extra failing/stale
   evidence beside passing evidence fails the claim
   (`EVIDENCE_VERDICT_NOT_PASS`, NT-56); cherry-picking is not
   representable.
3. For each slot: candidate = kind ∈ slot.kinds ∧ verdict=pass ∧
   **detail-consistent per DF-002 rule 7 (verifier recomputes, never
   trusts verdict)** ∧ environment ∈ slot.environments ∧ subject
   matches (DF-001 rule 7) ∧ identity requirements met (DF-006
   vocabulary) ∧ not stale at `now` (DF-002 rule 5 age) ∧ readback
   digest present where kind requires ∧ `allowed_events` /
   `requires_sbom_clean` slot checks pass. Satisfied iff distinct
   candidates ≥ `min_count` and, if `distinct_producers`, distinct
   producer actors ≥ `min_count`. **One record fills one slot** unless
   the category explicitly allows sharing (none in v1); slot
   assignment is a matching (NT-57).
4. Independence: if `min_independent_issuers > 0`, issuer (actor,
   `issuer_identity.credential_ref`, `issuer_run_ref.root_run_id`)
   must be distinct from every producer derived from evidence, per
   DF-007, else `ISSUER_NOT_INDEPENDENT` (NT-17/18/19/53/54 — all
   three distinctness checks are inside the pure verifier and bound
   by the report digest).
5. Coverage: for `fleet`, compare subject counts against the
   `fleet-reconcile` evidence detail counts + manifest_digest (r6
   §3.5) — not against `consumer-readback` detail alone, whose
   producer would be grading its own counts. Mismatch →
   `COVERAGE_MISMATCH`. Display `n/N converged` is rendered from
   structured counts; the verifier never parses it.
6. Verdict pass iff findings empty. No warnings tier.

`input_digest` preimage (DF-016 table): canonical VerifyInput with
evidence sorted by ID, excluding nothing else — shuffled evidence
order yields identical input/report digests (AT-004.1; r6 §3.1(d)).
`claim.issue` fetches pinned category/policy (step 1), runs the
verifier, and on pass stores `verifier_report_digest` and the full
report as a ledger event payload (`claim.issued`). `claim.verify` re-runs the verifier over stored inputs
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

Verifier/input binding (r6, A §5):

| ID | Mutation | Expected |
|---|---|---|
| NT-49 | Category object version ≠ pinned `category_version` (weaker slots, same label) | `CATEGORY_VERSION_MISMATCH` |
| NT-50 | Policy object version ≠ pinned `policy_version` | `POLICY_VERSION_MISMATCH` |
| NT-51 | `producer_refs` omits an evidence producer | `PRODUCER_REFS_MISMATCH` |
| NT-52 | `evidence_ids` ≠ evidence array IDs | `EVIDENCE_IDS_MISMATCH` |
| NT-53 | Issuer same credential, different actor row, issuer identity supplied | `ISSUER_NOT_INDEPENDENT` (NT-18 runnable) |
| NT-54 | Issuer in producer session tree via `root_run_id` | `ISSUER_NOT_INDEPENDENT` (NT-19 runnable) |
| NT-55 | Detail-inconsistent `pass`, one fixture per kind: `tests_failed>0`, `negative_tests_failed>0`, `conclusion=failure`, `license_violations` non-empty, replay `projection_digest` mismatch, `console_error_count>0` | `EVIDENCE_DETAIL_INCONSISTENT` |
| NT-56 | Extra failing evidence listed beside passing | `EVIDENCE_VERDICT_NOT_PASS` |
| NT-57 | One evidence record filling two slots | slot matching fails, `SLOT_UNSATISFIED` |
| NT-58 | Scope environment `production` on `packaging` category | `SCOPE_ENVIRONMENT_MISMATCH` |
| NT-59 | `exclusions: []` on `packaging` (mandated exclusions omitted) | `COVERAGE_MISMATCH` |
| NT-60 | Statement contains "live" on `packaging-only` claim | `STATEMENT_SCOPE_LINT` |
| NT-61 | Live category slot kinds `[local-suite, consumer-readback]` | `CATEGORY_DEFINITION_INVALID` |
| NT-62 | Live category with only `sbom` + `human-review` slots | `CATEGORY_DEFINITION_INVALID` |
| NT-63 | `actions-run` event `pull_request` / synthetic dispatch by producer for live slot | `EVIDENCE_DETAIL_INCONSISTENT` |
| NT-64 | `human-review` reviewer ≠ identity actor (or ≠ producer) | `IDENTITY_REQUIREMENT_UNMET` |
| NT-65 | `web-ux` review by non-designated human | `IDENTITY_REQUIREMENT_UNMET` |

Freshness/time (r6):

| ID | Mutation | Expected |
|---|---|---|
| NT-66 | Evidence observed 23h ago, recorded now, live claim | `valid_until = observed+24h` (1h left), not issued+24h |
| NT-67 | `observed_at = now`, readback provider timestamp old | stale/rejected per DF-002 rule 5 |
| NT-68 | `claim.verify` after `valid_until` | `stale`, status still `issued`, default list excludes it |

Ledger/replay/anchor (r6):

| ID | Mutation | Expected |
|---|---|---|
| NT-69 | Flip `identity` scopes/degraded in stored event | `LEDGER_DIGEST_MISMATCH` at that seq |
| NT-70 | Swap event `id`s between two events | `LEDGER_DIGEST_MISMATCH` |
| NT-71 | Duplicate JSON keys / non-NFC / float in hashed payload | boundary rejection, no event |
| NT-72 | Snapshot head matches, projection forged, prod restore (no CI) | `SNAPSHOT_DIGEST_MISMATCH` |
| NT-73 | Truncate tail + rewrite anchor file | detected via signed anchor, or claim labelled unanchored |
| NT-74 | Fork: second DB copy diverges after seq N, both chains valid | anchor/head comparison names fork, neither certifies |
| NT-75 | Replay payload `schema_version` without upcaster | hard fail naming seq |
| NT-76 | Genesis payload/trust-root mismatch (schema hash, actor set) | replay refusal |

Identity/capability (r6):

| ID | Mutation | Expected |
|---|---|---|
| NT-77 | Self-grant (`granted_by = actor_id`) | `CAPABILITY_SELF_GRANT` (wire `DF-CAP-002`) |
| NT-78 | Grant beyond grantor's scope | `CAPABILITY_SCOPE_MISMATCH` (wire `DF-CAP-002`) |
| NT-79 | Degraded truth table: each `credential_kind` × scopes null/stale/missing-timestamp on live slot | per DF-006 table, `IDENTITY_DEGRADED` where stated |
| NT-80 | Agent-session credential presented as human issuer/reviewer | `IDENTITY_REQUIREMENT_UNMET` (DF-006 rule 8; true credential theft is trust-root residual, stated) |

Machines/registry (r6):

| ID | Mutation | Expected |
|---|---|---|
| NT-81 | Supersede `fleet` claim with `packaging` claim | `SUPERSESSION_MISMATCH` |
| NT-82 | Deferred question answered after trigger; blocked task unblocks | allowed (dead-end regression) |
| NT-83 | Exposure `true` for surface with no adapter at phase | registry load error |
| NT-84 | `registry.describe` from MCP client | omits unexposed write functions (exposed-set hash) |
| NT-85 | Idempotency key reused by different actor/function | no collision |
| NT-86 | Rejected action retried, same key, fixed payload | succeeds, exactly one success event |

### Alternatives rejected

- **Positive tests + code review**: #2718 passed exactly that.
- **Fuzzing instead of catalogue**: fuzzing complements, but named
  attacks are the maturita-defensible artifact; each maps to a lesson.
- **Tests written after verifier**: then they test what was built, not
  what must be refused.

### Consequences

- P0 is done when NT-01..NT-36, NT-39..NT-46, NT-49..NT-86 pass
  except phase-frozen entries named in their rows (NT-37/38/47/48
  P2-enforced, spec-frozen here so P2 cannot redefine them weaker;
  NT-80's credential-theft residual is trust-root, DF-006 rule 8).
  Contracts carries a pointer to this catalogue, not a second list.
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
   expires_at, revoked_at)`. Expired/revoked/out-of-scope grants fail
   closed (NT-24, NT-25). Grant/revoke are ledger events carrying the
   scope digest; revocation takes effect on next action (no cached
   authority beyond a single action).
7. **Self-grant closure (†contracts `DF-CAP-002`, r6 P0-15).**
   Self-grant is refused (`CAPABILITY_SELF_GRANT`, NT-77, DB check
   `granted_by <> actor_id`); granting beyond the grantor's own scope
   is refused (NT-78). Per-capability scope schema registry (closed;
   unknown scope keys rejected): `claim.issue`/`claim.revoke`
   `{categories?: CategoryId[], repos?: string[]}`;
   `evidence.record` `{kinds?: EvidenceKind[], repos?: string[]}`;
   `category.define`/`policy.update`/`cap_policy.update`/
   `capability.admin` `{}` (no scope narrowing — human-only is the
   control); `ledger.replay` `{}`; `factory.read` `{}`;
   `evidence.import` `{kinds?: EvidenceKind[]}`. A scope key not in
   the registry for that capability is a validation error, so NT-25
   (`repo:a` grant used for `repo:b`) is testable per capability.
   **`human_only` has one source: `FunctionDef.human_only` (DF-013).**
   The duplicate `capabilities.human_only` column is deleted (DF-015);
   no precedence rule is needed because there is one truth.
8. **Identity-requirement vocabulary (closed, r6 P0-14).**
   `IdentityRequirement = "human:named" | "human:designated" |
   "github:authenticated" | "identity:not-degraded" |
   "local-model:only" | "app:declared"`. Evaluation (pure, in
   verifier): `human:named` ⇔ identity actor kind `human` ∧
   credential is a designated human-interactive credential in policy
   ∧ delegation empty; `human:designated` ⇔ `human:named` ∧ actor ∈
   `designated_humans` (NT-65); `github:authenticated` ⇔
   `external_ref` is `github:user:<id>`/`github:app:<id>` ∧
   `observed_scopes` non-null; `identity:not-degraded` ⇔
   `degraded = false` recomputed per rule 9; `local-model:only` ⇔
   actor kind `model` ∧ credential_kind `local-model` (NT-48);
   `app:declared` ⇔ identity app equals producer app or the
   difference is declared in the draft (NT-23). An agent-session
   credential presented as human fails `human:*` (NT-80). Residual,
   stated plainly: an agent holding Patrik's actual interactive
   credential is indistinguishable to the kernel — that is a
   trust-root/credential-custody failure (DF-021), not a check the
   verifier can perform; claims issued under it are labelled with the
   credential_ref so the custody question is at least visible.
9. **Degraded truth table (r6 P1-4).** Degraded is recomputed, never
   asserted. `credential_kind ∈ {github-oauth, github-pat, gh-cli}`:
   degraded iff `observed_scopes = null` ∨ `scopes_observed_at =
   null` ∨ scopes observed >1h before action. `session`: degraded
   iff delegation chain has an expired step or a step whose grant
   does not exist / does not cover the capability. `local-model`:
   degraded iff model digest absent from producer ref. `system`:
   degraded iff actor kind ≠ `system`. `none`: degraded iff actor
   kind ≠ `system`. Delegation steps are checked for grant existence
   + scope + expiry at verification time, not expiry alone (NT-79).
   Claim-issuer degradation and evidence-identity degradation are
   separate checks: degraded issuer may issue `kernel`/`packaging`
   only; degraded evidence identity cannot satisfy a live slot even
   under a non-degraded issuer.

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

> **⚠️ Patrik tap — live issuability (r6 P0-4, A §6 tap 1). As written
> above, `web-ux` and `governed-e2e` are unissuable solo by
> construction:** Patrik must produce `human-review` (DF-003) and be
> the human issuer, and rule 1+3 then rejects him as not independent
> of himself. A GitHub App does not fix this. r6 does **not** silently
> scope this down. Options: (a) human-review producer exempt from
> independence, issuer still designated human, review predates
> issuance — weaker guarantee stated plainly; (b) second designated
> human; (c) drop `human_issuer_for` where the human-review slot
> already forces a human, issuer = independent agent. Recommendation
> (A): (c) for `web-ux`, (a)-stated for `governed-e2e`. Until Patrik
> taps, those two categories are **specified but unissuable**, and any
> gate/demo depending on `governed-e2e` inherits that. `fleet` (no
> human-review slot) is issuable. `claim.issue` human-gating lives
> here in trust policy only — not also in the registry (r6 H21).

Rules:

1. Independence is checked against **every** producer of **every**
   evidence record in the claim. One shared producer anywhere fails the
   claim (`ISSUER_NOT_INDEPENDENT`).
2. Session tree: an agent session spawned by a run, a subagent of that
   session, or a retry of that run is the same producer for independence
   purposes. Producer refs carry `root_run_id`; distinctness compares
   roots (NT-19).
3. Same human, different hat: Patrik issuing a claim over evidence Patrik
   produced as `human-review` fails distinct-actor for live categories
   under current text. The remedy is the P0-4 tap above (options
   a/b/c) — stated in the finding message, not worked around by
   encoding the recording agent as producer.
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

- Solo-operator reality: as written, `governed-e2e`/`web-ux` cannot be
  issued at all (P0-4 tap box above). That is the honest consequence
  until Patrik chooses (a)/(b)/(c); the workflow is designed after
  the tap, not assumed around it.
- Stage-B-style release authority (independent human + branch protection)
  remains P5; this ADR is its substrate, not its substitute.

### Acceptance test

- AT-007.1: NT-17/18/19 fixtures reject with `ISSUER_NOT_INDEPENDENT`.
- AT-007.2: **Conditional on P0-4 tap.** Pre-tap: `web-ux` fixture with
  Patrik human-review + Patrik issuer → `ISSUER_NOT_INDEPENDENT`
  (proves unissuability is detected, not hidden). Post-tap fixture is
  written to the chosen option and replaces this line by amendment.
- AT-007.3: Policy v2 tightens; v1 claim re-verifies pass under v1,
  audit-under-v2 reported separately.

### Open Patrik decision

- **P0-4 tap (blocking, §22 #1):** option (a)/(b)/(c) above, incl.
  designated humans beyond Patrik — now load-bearing, not "claims
  wait".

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
  idempotency: { actor_id: Uuid; function: string; key: string } | null; // DF-018, scoped
  function: string | null;         // registry function that caused the event
  occurred_at: Timestamp;          // when the thing happened (producer)
  recorded_at: Timestamp;          // daemon clock at append
  prev_digest: Digest;             // digest of seq-1; genesis = 32 zero bytes
  digest: Digest;                  // formula below
};
```

Digest formula (normative, r6 P0-6/§3.4 — full event, identity and
event `id` inside; the pre-r6 subset formula is deleted):

```
digest = sha256("df-ledger-v1" || 0x00 || canonical_json(event − digest))
```

Every other field is in the preimage: `seq, id, kind, schema_version,
actor, identity (full snapshot incl. scopes/degraded/credential_ref/
delegation), entity, entity_id, payload, idempotency, function,
occurred_at, recorded_at, prev_digest`. Genesis `prev_digest` = 32
zero bytes, never null; `seq` from 1, gapless. Flipping identity or
swapping event ids breaks the chain (NT-69/70). Canonical bytes of
`event − digest` are stored (`event_canonical bytea`, DF-015); digest
and replay operate on stored bytes, never on JSONB re-serialization
(r6 P0-7).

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
   `registry.snapshot`, `cap_policy.updated`, `ledger.anchored`,
   `ledger.snapshot`, `actor.created`, `plan.superseded`,
   `run.timed_out`, `run.escape_blocked`, `function.called`.
   One registry (r6 H18): contracts' `claim.rejected` is deleted —
   rejected gated attempts are `action.rejected` with
   `function: "claim.issue"`; `run.cap_hit` is deleted in favour of
   `run.cap_exceeded`; `function.called` appends **only** for actions
   with no domain kind, never every call, never beside a domain event
   (queries never append). P0 implements the subset its functions
   emit; the registry is frozen now so P1–P3 cannot invent
   unversioned kinds.
4. **Payloads are versioned and immutable.** Schema evolution via pure
   upcasters at replay (DF-009); stored bytes never change, digest always
   verifies over stored form.
5. **Rejected gated actions are ledgered** (`action.rejected` with actor,
   function, error code). Pure validation failures (malformed input) are
   not: they carry no authority question and would flood the ledger.
   Boundary: if capability/identity/state was evaluated, ledger it.
6. **No secrets in payloads** (DF-019); boundary scan rejects
   secret-shaped values before append (NT-43).
7. **Payload schema per kind is closed + versioned (r6 P0-8).** Every
   kind's payload is a named schema in the registry codebase;
   `additionalProperties: false`. Payloads carry the full record they
   project: `actor.created` → Actor; `category.defined` → full
   ClaimCategory; `policy.updated`/`cap_policy.updated` → full policy;
   `capability.granted` → grant incl. scope + scope_digest;
   `evidence.recorded` → full Evidence; `claim.issued` → full Claim +
   verifier report + slot assignment (`claim_evidence.slot` per
   evidence id); `claim.superseded`/`claim.revoked` → claim id +
   superseding id / reason code; `ledger.genesis` → schema_hash,
   initial actor set, category/policy v1 digests, trust-root
   inventory digest; `ledger.anchored` → anchor record (DF-009);
   `ledger.snapshot` → snapshot record (DF-009);
   `action.rejected` → function, error code, idempotency key if any
   (rejections do not consume the key, DF-018). Remaining kinds carry
   entity id + transition fields named in their machine (DF-011/012).
   Unknown kind or `schema_version` without upcaster = replay hard
   fail naming seq (NT-30/75). No projection row may contain data
   that is not derivable from payloads.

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
  1..1000 gapless, chain verifies, no duplicate (actor, function, key).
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
   model. Same event stream → byte-identical projection digest.
   **Projection-digest spec (r6 P0-8):** digest over canonical dump of
   exactly these tables, in this order: `actors, claim_categories,
   trust_policies, cap_policies, actor_capabilities, evidence,
   claims, claim_evidence` (P1+ tables append in migration order,
   named in the schema hash). Rows sorted by primary key; each row is
   its canonical JSON with digests as `sha256:<hex>`, timestamps RFC
   3339 ms UTC, bytea canonical columns excluded (they are the input,
   not the projection); `ledger_head`, `snapshots`, and entity
   `version` counters are excluded and named as exclusions. Preimage
   row in DF-016 table. Test vectors ship with P0 (DF-016).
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
   schema_hash, created_at)` plus a DB dump. Its digest is ledgered
   (`ledger.snapshot`) **before** any use. Replay/restore may start
   from a snapshot only after verifying head_digest against the chain
   at that seq **and** projection_digest against replay — in prod
   too, not CI only (r6 P0-9; NT-72). Mismatch →
   `SNAPSHOT_DIGEST_MISMATCH` (NT-34), never "close enough".
5. **Anchors (integrity mechanism, not just location — r6 P0-9).**
   Anchor record = `{seq, head_digest, projection_digest,
   anchored_at, signer}` signed by a key held outside the DB
   (key holder/home is the §22 anchor tap; until tapped, anchor
   export to private-agents + public repo is **unsigned and labelled
   as such**, and NT-73's expected outcome is "claim labelled
   unanchored", not detection). `ledger.anchored` payload is the
   anchor record. Live-category claim issuance anchors **including**
   the claim event; the claim record cites `anchored_through_seq ≥
   its seq` or coverage states `unanchored`. Daily anchoring with a
   down daemon leaves an unbounded unanchored tail — replay reports
   state `anchored_through_seq` and the tail length, never imply
   otherwise. Forks (NT-74): two valid chains diverging after seq N
   are named a fork by anchor/head comparison; neither certifies.
   Truncation honesty, in every replay report and README: *chain
   proves modification/reorder; anchor bounds truncation; neither
   proves producer honesty.*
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

- **Patrik tap:** anchor signing key holder + home (private-agents,
  public repo with branch protection stated as trust root, or both).
  Location without mechanism is not tamper-evidence (P0-9).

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
answered / gate passed; readiness re-evaluated, never direct to
`ready`] · `queued|ready|blocked -> dropped` [human only, reason
required; `running` cannot drop — cancel the run first]. `done`,
`failed`, `dropped` terminal; retry = new task with `retry_of`. `done`
without verification evidence is unrepresentable (guard, NT-35).
(One machine table: contracts §10 mirrors this exactly, r6 H25.)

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
[revisit_trigger required] · `deferred -> answered` [trigger fired or
human answers early] · `deferred -> deferred` [new revisit_trigger
required] · `deferred -> open` [trigger fired, unanswered]. Deferred
is never terminal (r6 P1-6, NT-82); deferred questions block dependent
tasks via task `blocked` guard, visibly — deferral is not
disappearance. Node `implemented` cannot be dropped (supersede via new
PRD version); node status under a superseded PRD is frozen as-is and
rendered with its PRD version.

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
Claim supersession constraints are DF-001 rule 9 (same category/subject,
NT-81). Fleet counts trusted by the verifier come from
`fleet-reconcile` evidence (DF-004 step 5), reconciled against
consumer/github readbacks — no single producer supplies both
observation and counts.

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
  exposure: {                      // one surface list (r6 H20): panel = gui
    gui: boolean; cli: boolean; tui: boolean; mcp: boolean; // projection;
    api: boolean; webhook: boolean;                        // worker is a
  };                                                       // client, not a surface
  capability: string | null;       // singular (r6 H22); null only for pure/query
                                   // read of public data; scope checked per DF-006
  human_only: boolean;             // THE human_only source (DF-006 rule 7)
  destructive: boolean;
  mcp_write_opt_in?: boolean;      // required true for action exposed on mcp (†)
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
| `category.list` / `category.get` | query | `factory.read` | no |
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
   only as triggers to read back. The readback is performed by the
   daemon adapter under its pinned credential and the evidence identity
   is that adapter's snapshot; a forged webhook can at most trigger a
   readback that contradicts it (r6 P1-10; NT fixture lands with the
   P2 adapter, rule frozen now).
6. **Registry snapshot**: registry content hash ledgered at daemon start
   (`registry.snapshot`); clients fetch `registry.describe` and compare
   hash (DF-014 handshake). Adding a function is a registry version bump
   with changelog; removing/renaming is breaking and needs an ADR.
7. **Dead exposure is a load error (†contracts, r6 P1-9).** Exposure
   `true` for a surface with no adapter at the current phase refuses
   registry load (NT-83) — no dead knobs. `registry.describe` returns
   the **exposed set for the caller's surface** and its
   `exposed_schema_hash` (DF-016 table); unexposed write functions are
   not leaked to MCP/any client (NT-84). Full-registry hash is the
   daemon handshake value only, never a tool-list cache key. MCP write
   projection requires `mcp_write_opt_in: true` per function on top of
   `exposure.mcp`.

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

Conventions: `id uuid PK` (UUIDv7, daemon-generated, DF-016; client
IDs rejected); `timestamptz` UTC; digests `bytea` with
`check (octet_length(digest)=32)`; enums as `text + CHECK`;
**canonical bytes are stored, JSONB is derived (r6 P0-7):** every
JSONB column that feeds a digest has a sibling `<col>_canonical bytea`
holding the exact canonical byte string that was hashed; digest and
replay operate on bytes; JSONB is an index/query aid verified equal
to `parse(canonical bytes)` by trigger. JSONB alone never feeds a
digest (Postgres reorders keys, drops duplicates, normalizes numbers
— a re-serialization is not the hashed bytes). Duplicate keys /
non-NFC / floats in hashed kernel documents are rejected at the
boundary before storage (NT-71), never normalized silently. JSONB
only for versioned shapes with sibling `schema_version int NOT NULL`
(NT-45); no soft deletes; FKs `ON DELETE RESTRICT` everywhere.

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
  description text not null
  -- human_only lives ONLY on FunctionDef (DF-013/006 r6); no column here
);

create table actor_capabilities (
  id uuid primary key,
  actor_id uuid not null references actors(id),
  capability text not null references capabilities(name),
  scope jsonb not null default '{}',   -- per-capability schema registry (DF-006)
  scope_canonical bytea not null,
  scope_digest bytea not null check (octet_length(scope_digest) = 32),
  schema_version int not null,
  granted_by uuid not null references actors(id),
  granted_at timestamptz not null,
  expires_at timestamptz,
  revoked_at timestamptz,
  revoked_by uuid references actors(id),
  check (revoked_at is null or revoked_by is not null),
  check (expires_at is null or expires_at > granted_at),
  check (granted_by <> actor_id)       -- self-grant refused (NT-77)
);
create index on actor_capabilities (actor_id, capability)
  where revoked_at is null;

create table claim_categories (
  category text not null,
  version int not null check (version >= 1),
  scope_label text not null check (scope_label in
    ('packaging-only','local-verified','fleet-live','governed-live','web-live')),
  description text not null,
  scope_environment text not null check (scope_environment in
    ('local','ci','consumer','production','fleet')),
  mandated_exclusions text[] not null default '{}',
  slots jsonb not null,                -- EvidenceSlot[] (DF-003)
  slots_canonical bytea not null,
  content_digest bytea not null check (octet_length(content_digest) = 32),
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
  policy_canonical bytea not null,
  content_digest bytea not null check (octet_length(content_digest) = 32),
  schema_version int not null,
  created_by uuid not null references actors(id),
  created_at timestamptz not null
);

create table evidence (
  id uuid primary key,
  kind text not null check (kind in
    ('local-suite','invariant-run','ledger-replay','actions-run',
     'consumer-readback','registry-install','browser-session',
     'human-review','sbom','github-readback','fleet-reconcile',
     'slop-verify')),
  verdict text not null check (verdict in ('pass','fail','inconclusive')),
  subject jsonb not null,
  subject_canonical bytea not null,
  subject_kind text generated always as (subject->>'kind') stored,
  environment text not null check (environment in
    ('local','ci','consumer','production','fleet')),
  producer jsonb not null,             -- ProducerRef incl. root_run_id
  producer_actor_id uuid not null references actors(id),
  identity jsonb not null,             -- IdentitySnapshot (DF-006)
  identity_canonical bytea not null,
  identity_actor_id uuid generated always as
    ((identity->'actor'->>'actor_id')::uuid) stored,
  detail jsonb not null,               -- EvidenceDetail (DF-002)
  detail_canonical bytea not null,
  detail_kind text generated always as (detail->>'kind') stored,
  gaps text[] not null default '{}',
  observed_at timestamptz not null,
  recorded_at timestamptz not null,
  log_digest bytea check (log_digest is null or octet_length(log_digest) = 32),
  artifact_digest bytea check (artifact_digest is null or octet_length(artifact_digest) = 32),
  readback_digest bytea check (readback_digest is null or octet_length(readback_digest) = 32),
  schema_version int not null,
  check (kind not in ('consumer-readback','github-readback',
                      'registry-install')
         or readback_digest is not null),   -- H12 one list
  check (kind = 'human-review' or log_digest is not null),
  check (detail_kind = kind),
  check (identity_actor_id = producer_actor_id
         or kind <> 'human-review'),        -- DF-002 rule 8 (full equality in verifier)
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
  scope_canonical bytea not null,
  scope_label text generated always as (scope->>'label') stored
    check (scope_label in ('packaging-only','local-verified',
      'fleet-live','governed-live','web-live')),
  subject jsonb not null,
  subject_canonical bytea not null,
  producer_refs jsonb not null,        -- derived (DF-001 rule 8)
  gaps text[] not null default '{}',  -- derived union of evidence gaps
  anchored_through_seq bigint,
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
  primary key (claim_id, evidence_id),
  unique (claim_id, slot, evidence_id) -- one record, one slot (NT-57):
                                       -- enforced with verifier matching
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
  kind text not null check (kind in (  -- DF-008 registry, exact
    'ledger.genesis','category.defined','policy.updated',
    'capability.granted','capability.revoked','identity.degraded',
    'action.rejected','evidence.recorded','claim.issued',
    'claim.superseded','claim.revoked','prd.compiled','prd.approved',
    'prd.superseded','gate.passed','gate.failed','gate.blocked',
    'question.asked','question.answered','question.deferred',
    'plan.proposed','plan.approved','plan.superseded','task.queued',
    'task.ready','task.blocked','task.done','task.failed',
    'run.started','run.checkpoint','run.succeeded','run.failed',
    'run.cancelled','run.timed_out','run.cap_exceeded',
    'run.allow_write_violation','run.escape_blocked',
    'receipt.verified','receipt.conflict','diff.opened',
    'diff.repaired','diff.accepted','fleet.checked','fleet.converged',
    'fleet.conflict','registry.snapshot','cap_policy.updated',
    'ledger.anchored','ledger.snapshot','actor.created',
    'function.called')),
  schema_version int not null,
  actor_id uuid not null references actors(id),
  identity jsonb not null,
  identity_canonical bytea not null,
  identity_actor_id uuid generated always as
    ((identity->'actor'->>'actor_id')::uuid) stored
    check (identity_actor_id = actor_id),
  entity text not null,
  entity_id uuid,
  payload jsonb not null,
  payload_canonical bytea not null,
  event_canonical bytea not null,      -- canonical(event - digest); hashed bytes
  function_name text,
  idempotency_key text,
  request_digest bytea check (request_digest is null
    or octet_length(request_digest) = 32),
  result_entity_id uuid,
  occurred_at timestamptz not null,
  recorded_at timestamptz not null,
  prev_digest bytea not null check (octet_length(prev_digest) = 32),
  digest bytea not null unique check (octet_length(digest) = 32)
);
create unique index events_idempotency_uq on events
  (actor_id, function_name, idempotency_key)
  where idempotency_key is not null;   -- scoped, not global (NT-85)
create index on events (entity, entity_id, seq);
create index on events (kind, seq);

create table cap_policies (
  version int primary key check (version >= 1),
  policy jsonb not null,               -- CapPolicy (DF-020)
  policy_canonical bytea not null,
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
(UUIDv7 is daemon-generated; DB UUID generation is not used for kernel IDs). PGlite
limits accepted: single process (daemon), no concurrent external
connections, file-based backup via snapshot+copy while daemon quiesced
or via logical dump.

JSONB discipline: every JSONB column's shape is a Zod schema in the
registry codebase; DB checks enforce discriminator fields and the
generated columns above are actual `generated always as … stored`
columns in the DDL (r6 P1-5 — "verified by trigger" is not asserted
for columns that are not generated). Triggers verify each JSONB
column equals `parse(<col>_canonical)` and each canonical column
re-hashes to its content digest where one exists. App validates full
shape before write; replay validates on read, from canonical bytes.

PGlite parity is **not** claimed identical (r6 P1-7): roles/triggers/
`FOR UPDATE`/`SKIP LOCKED` semantics in single-process PGlite are
unproven. Permission-error NTs (NT-32, AT-001.1, AT-015.3) are scoped
to server-Postgres mode until a spike proves them in PGlite; PGlite
mode wording is downgraded accordingly and the storage-mode tap
(§22) follows the spike, not precedes it.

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

- **Patrik tap after spike:** PGlite vs server Postgres (P1-7 above);
  approving before the spike approves NTs that may not run in the
  default mode.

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
2. **Canonical JSON**: RFC 8785 (JCS) exactly. The canonicalizer does
   **no** Unicode normalization; the DF boundary **rejects non-NFC**
   input (r6 §3.1(b)) so shared fixture digests match slop for NFC
   inputs and DF simply refuses the rest — no "[shared with slop]"
   identity is claimed beyond that subset until the shared fixture
   corpus proves it in both CIs. Kernel restrictions are *rejections*:
   duplicate keys, non-finite numbers, and **floats in hashed kernel
   documents (integers only** — ban `1.0` ambiguity, NT-71). Digests
   encoded as `"sha256:<64 lowercase hex>"` inside JSON, timestamps
   RFC 3339 UTC ms. `bytea` holds raw 32 bytes; APIs render strings.
3. **Hash preimage table (normative, r6 §3.1(c)).** Generic `*_hash`
   removal is banned (it strips nested provenance hashes). A digest
   field without a row is a validation error. Every digest is
   `sha256(domain || 0x00 || canonical(preimage))` unless the row
   says external bytes:

   | Digest | Domain | Preimage (fields excluded) |
   |---|---|---|
   | ledger event `digest` | `df-ledger-v1` | full event (only `digest`) |
   | verifier report digest | `df-verify-report-v1` | full VerifyReport (none; report carries no digest field) |
   | verify `input_digest` | `df-verify-input-v1` | VerifyInput, evidence sorted by id (none) |
   | `projection_digest` | `df-projection-v1` | DF-009 table dump (exclusions named there) |
   | `schema_hash` | `df-schema-v1` | sorted `(filename, file digest)` list (none) |
   | `registry_hash` | `df-registry-v1` | full registry content (its `content_hash`) |
   | `exposed_schema_hash` | `df-exposed-schema-v1` | per-surface exposed-only projection (none) |
   | anchor digest | `df-anchor-v1` | anchor record (signature) |
   | category/policy `content_digest` | `df-category-v1` / `df-policy-v1` | full object (its `content_digest`) |
   | grant `scope_digest` | `df-grant-scope-v1` | `{actor_id, capability, scope}` (none) |
   | PRD-IR `semantic_hash` | `df-prd-semantic-v1` | doc (both hashes, every `span`/`origin` recursively) |
   | PRD-IR `artifact_hash` | `df-prd-artifact-v1` | doc (both hashes; span kept) |
   | document `content_hash` | per-document `df-<kind>-v1` | doc (only `content_hash`; nested digests kept) |
   | `log/artifact/readback/image/model/source` digests | — | external bytes, recomputed from those bytes |

   Algorithm agility: digest strings carry the algorithm prefix so a
   future `sha3-256:` migration is representable without ambiguity.
   Envelope (r6 H28): records carry integer `schema_version` + a
   document-kind field; contracts' `schema: "df.x/1"` string is
   deleted. Strictness is kept (†): unknown kind/version/field/enum
   = refusal; additive change bumps `schema_version`.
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

- AT-016.1: JCS test vectors (RFC 8785 appendix + kernel restrictions
  + shared fixture corpus) pass; non-NFC string, duplicate key, float,
  NaN, abbreviated SHA each rejected at boundary with typed errors.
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
   `VALIDATION_FAILED`, `NOT_FOUND`, `DAEMON_READ_ONLY`,
   `CATEGORY_VERSION_MISMATCH`, `POLICY_VERSION_MISMATCH`,
   `PRODUCER_REFS_MISMATCH`, `EVIDENCE_IDS_MISMATCH`,
   `EVIDENCE_DETAIL_INCONSISTENT`, `SCOPE_ENVIRONMENT_MISMATCH`,
   `STATEMENT_SCOPE_LINT`, `SUPERSESSION_MISMATCH`,
   `CAPABILITY_SELF_GRANT`.
   Codes are contract; messages are explanation. Callers branch on code.
   **One code system (r6 H24):** wire/diagnostic code is contracts'
   `DF-<AREA>-<NNN>` with exit code (§12 there); the finding/error code
   above travels as the `finding_code` field. Mapping table is
   contracts §12; NT fixtures cite finding codes, CLI exits cite
   `DF-*`. Neither system exists without the mapping.
2. **Idempotency (†contracts required-for-actions, r6 P1-3/H23):**
   every **action** function requires `idempotency_key`
   (`^[A-Za-z0-9_-]{1,128}$`); queries/pure functions reject it.
   Scope is `(actor_id, function, key)` — never global (NT-85).
   Daemon stores request digest + result entity in the event row
   (DF-015 columns). Same scope + same request → original result, no
   new event. Same scope + different request →
   `IDEMPOTENCY_CONFLICT` (NT-33). **Only successful actions consume
   the key**; rejections are ledgered without consuming it, so a
   corrected retry with the same key succeeds (NT-86). Keys retained
   for ledger lifetime.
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
6. **Scanner limits stated honestly (r6 P1-8):** pattern scanning is
   defence in depth, not a guarantee — encoded/split/novel-format
   secrets, private repo names, PII, and machine paths in free text
   are not secret-shaped. Free text is therefore allowlisted by field:
   only `statement`, `coverage` (generated, DF-001), `exclusions`,
   and `description` may contain prose, each scanned + length-capped;
   fleet evidence follows a redaction checklist (repo names in fleet
   coverage are publishable only for public repos). NT-43 fixture
   allowlist entries are exact-digest + synthetic-marker + expiry,
   never a reusable bypass list.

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
   Defaults are **placeholder, unapproved numbers** (r6 P1-12):
   wall-clock 1800s, tokens 200k, retries 2, parallel 2, network
   `none`, `max_cost_czk` 0. Approving ADR-01 does **not** approve
   cap numbers; they are set after a hardware probe (§22). CapSet
   above is the one cap schema (r6 H30): contracts `Budget` /
   `max_cost_cents` are deleted; currency is CZK.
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

- Cap numbers after hardware probe, before P2; P0 needs only the
  shape. Placeholder numbers above approve nothing.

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
  commit + NT range passed **and the words `self-produced evidence`**
  (r6 P1-11). Rendered on CLI/API/MCP with label `local-verified`.
  Trust-root (a) human kernel review is recorded as `human-review`
  evidence for the kernel commit, or stated as a trust-root
  assumption with no evidence — never implied. Anchor integrity
  mechanism (DF-009) is trust-root item (f), upgraded from location.
- AT-021.2: Attempt agent-issued `governed-e2e` claim over
  self-produced evidence without independent human → rejected per
  DF-007 (NT-17/19 shape).

### Open Patrik decision

- None beyond DF-011 seed-PRD scope. Trust-root inventory approval is
  part of approving this set.

---

## 22. Consolidated open decisions for Patrik (in blocking order)

r6: defaults are proposals; approval is per-ADR sub-tap as amended,
never wholesale-default. Order harmonized with r5 synthesis §4.

| # | Decision | r6 text until tapped | Blocks |
|---|---|---|---|
| 1 | **Live issuability (P0-4): option (a)/(b)/(c)**, incl. designated humans beyond Patrik | `web-ux`/`governed-e2e` specified but unissuable solo; recommendation (c) web-ux, (a)-stated governed | DF-003/007 text, first live claim, governed-e2e gate/demo |
| 2 | Five scope labels + category table §3.3, incl. `packaging` strength (local proof vs `installable`/v2) and freshness (kernel 7 vs 30d) | Five labels; ADR packaging; 24h/7d/30d | P0 build |
| 3 | Anchor signing key holder + home (mechanism, DF-009) | Unsigned export, labelled unanchored | P0 gate tamper-evidence claim |
| 4 | Storage mode after PGlite role/trigger spike (P1-7) | Permission NTs scoped to server mode | P0 build mode |
| 5 | Pinned GitHub credential ref + scopes | `vault:github/patrik-main`, scopes TBD (DF-006) | P2 |
| 6 | Vault choice for secret refs | OS keychain on daemon host (DF-019) | P2 |
| 7 | Cap numbers after hardware probe | Placeholder, unapproved (DF-020) | P2 |
| 8 | Seed PRD scope P0–P1 exact vs P0–P3 aspirational | P0–P1 exact + STAGE nodes (DF-011) | P1 |
| 9 | Log/screenshot retention | Keep forever, content-addressed (DF-002) | Storage cost |
| 10 | Dockflow = target or parallel | Headless-first either way (DF-013) | P3 panel |
| 11 | Local model hardware (s002 no-POST) | Unresolved; P0/P1 need no model | P2 entry |

## 23. P0 gate restated as kernel claim

P0 is done when a `kernel` category claim can be issued with:

- `invariant-run` evidence: NT-01..NT-36, NT-39..NT-46, NT-49..NT-86
  green except phase-frozen rows (DF-005),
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

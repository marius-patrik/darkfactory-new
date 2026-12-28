# darkfactory-new contracts — exact schemas (pre-build, r6 2026-12-28)

Status: **contract only. Nothing built, nothing authorized.**
r6 truth harmonization applied (r5 adversarial A §3/§6): this file is
amended to ADR-01 (`dfnew-adr-01-truth-kernel.md`), which is canonical
for truth semantics; contracts is its schema projection. Binary scope,
`kernel-internal`, count-based independence, homebrew hashing, and
JSONB-only storage are deleted. †rules where contracts was stricter
(`allowed_events`, `requires_sbom_clean`, all-evidence-pass,
idempotency-required-for-actions, self-grant refusal, exit codes,
dead-exposure load error, exposed-set hash, strict versioning) are
kept and imported into ADR-01.
**Open Patrik tap (not scoped down):** live/`governed-e2e`/`web-ux`
issuability solo (ADR DF-007 P0-4 options a/b/c) — as written those
categories are specified but unissuable with one designated human.
Also tap: five-label/category table ratification incl. `packaging`
strength, anchor signing mechanism, storage mode after PGlite spike.
Companion: `dfnew-prd.md`. Scope = P0–P4 records. Anything outside a
closed enum here is refused, never approximated. `[v1-decision]` ≠
Patrik ratification.

Notation: TypeScript-flavoured schema text. `?` = optional field,
absent never `null` unless typed `| null`. Every object is
`additionalProperties: false`. Zod is the implementation source:
one registry → TS types + JSON Schema + DB checks; this file is the
normative shape that registry must generate. Postgres mapping is
ADR DF-015: **canonical bytes (`*_canonical bytea`) are stored and
hashed; JSONB is a derived index aid verified equal to parsed bytes**
— JSONB-only storage is deleted (r6 P0-7).

## 0. Conventions (normative for every schema)

### 0.1 Documents and versions

Envelope (r6 H28, ADR DF-016): every document carries
`document: "df.<kind>"` + integer `schema_version`. The pre-r6
`schema: "df.x/1"` string is deleted — one envelope, not two truths.

| Document | `document` value | § |
|---|---|---|
| Claim category | `df.category` | 4 |
| Evidence record | `df.evidence` | 5.1 |
| Claim record | `df.claim` | 5.2 |
| Ledger event | `df.event` | 6 |
| PRD IR | `df.prd-ir` | 7 |
| Gate report (+ question) | `df.gate` | 7.4 |
| Plan / task | `df.plan` / `df.task` | 8 |
| Run (+ run event, checkpoint) | `df.run` | 8.3 |
| Receipt | `df.receipt` | 8.4 |
| Diff / fleet report | `df.diff` / `df.fleet` | 8.5 |
| Function registry entry | `df.function` | 9 |
| Call envelope (API/MCP/CLI) | `df.call` | 9.3 |
| Diagnostic | `df.diagnostic` | 12 |

- Unknown `document`, unknown `schema_version`, unknown field,
  unknown enum value = refusal (`DF-SCHEMA-001`). No silent ignoring.
  Strictness kept (†): additive field/enum value bumps
  `schema_version`; no minor versions, no "tolerate unknown".
- Field order in files is irrelevant; canonical form (§0.3) sorts
  keys. Set-like arrays are sorted by their stated key before
  hashing; a validator rejects unsorted input in canonical files
  but accepts and normalizes hand-authored input.
- No secret values in any document (INV-F11): secrets appear only
  as `SecretRef` (§1). No absolute host paths/usernames/hostnames in
  hashed content; repo-relative `/`-normalized paths only.
  Timestamps only where typed `Timestamp`; IR/derived artifacts
  contain no timestamps (INV-F12).

### 0.2 Primitive formats

| Name | Format |
|---|---|
| `Uuid` | UUIDv7, lowercase, **daemon-generated**; client-supplied kernel IDs rejected (r6 H27) |
| `Hash`/`Digest` | `^sha256:[0-9a-f]{64}$` (one format; field names say digest/hash per §0.3 table) |
| `GitSha` | `^[0-9a-f]{40}$` (full SHA; short SHAs refused) |
| `NodeId` | `^(GOAL\|ACT\|PERM\|REQ\|SCR\|CMP\|FN\|API\|DATA\|EVT\|FLOW\|PLG\|CFG\|INV\|NFR\|STAGE\|DEC\|RISK)-[A-Z0-9]+(-[A-Z0-9]+)*$`, immutable |
| `FnName` | `^[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)+$` e.g. `claim.issue` |
| `Capability` | same shape as `FnName`, e.g. `claim.issue`, `git.push` |
| `CategoryId` | `^[a-z][a-z0-9-]*$` e.g. `governed-e2e`; `kernel` canonical |
| `Glob` | repo-relative POSIX glob, no `..`, no leading `/` |
| `Timestamp` | RFC 3339 UTC, millisecond precision, `Z` suffix |
| `DurationSec` | integer ≥ 0 (durations are integer seconds) |
| `SemVer` | `^\d+\.\d+\.\d+$` |
| `Span` | `{file, start:{line,col,offset}, end:{line,col,offset}}`, 1-based line/col, 0-based byte offset, repo-relative |
| `RepoRef` | `{owner:string, repo:string}` — exact case as read back |
| `SecretRef` | `{ref:string}` — opaque vault reference; never a value |

IDs stable across file moves. Renaming = new ID + supersession
(INV-F9). Ordering authority is ledger `seq`, never ID time.

### 0.3 Canonical JSON + hashing (r6 §3.1, ADR DF-016)

Canonical JSON is **RFC 8785 (JCS) exactly**. The canonicalizer does
no Unicode normalization; the DF boundary **rejects non-NFC** input,
so shared fixture digests match slop for NFC inputs and DF refuses
the rest. No identity with slop canonicalization is claimed beyond
that subset until the shared fixture corpus proves it in both CIs
(the pre-r6 "[shared with slop]" claim is deleted). Kernel
restrictions are rejections: duplicate keys, non-finite numbers,
**floats in hashed kernel documents (integers only)** — `1.0`
ambiguity banned. Digests `sha256:<64 hex>` in JSON, raw 32 bytes in
`bytea`. Hashes never trusted on read: recompute from canonical
bytes, mismatch = `DF-SCHEMA-002`.

**Explicit preimage table; generic `*_hash` removal is banned.**
A digest field without a row is a validation error. Every digest is
`sha256(domain || 0x00 || canonical(preimage))` unless external bytes:

| Digest | Domain | Preimage (excluded) |
|---|---|---|
| ledger event `digest` | `df-ledger-v1` | full event (only `digest`; identity + event `id` inside) |
| verifier report digest | `df-verify-report-v1` | full VerifyReport (none) |
| verify `input_digest` | `df-verify-input-v1` | VerifyInput, evidence sorted by id (none) |
| `projection_digest` | `df-projection-v1` | ADR DF-009 table dump (named exclusions) |
| `schema_hash` | `df-schema-v1` | sorted `(filename, file digest)` (none) |
| `registry_hash` | `df-registry-v1` | full registry (`content_hash`) |
| `exposed_schema_hash` | `df-exposed-schema-v1` | per-surface exposed-only projection (none) |
| anchor digest | `df-anchor-v1` | anchor record (signature) |
| category/policy `content_digest` | `df-category-v1`/`df-policy-v1` | full object (its `content_digest`) |
| grant `scope_digest` | `df-grant-scope-v1` | `{actor_id, capability, scope}` (none) |
| PRD-IR `semantic_hash` | `df-prd-semantic-v1` | doc (both hashes, `span`/`origin` recursively) |
| PRD-IR `artifact_hash` | `df-prd-artifact-v1` | doc (both hashes; span kept) |
| document `content_hash` | `df-<kind>-v1` | doc (only `content_hash`; nested digests kept) |
| `log/artifact/readback/image/model/source` digests | — | external bytes, recomputed from those bytes |

Shared canonicalization fixture corpus runs in both CIs when built;
divergence = both red.

### 0.4 Versioning rules

- Breaking or additive change bumps integer `schema_version` (†
  strictness); old documents remain readable forever (replay).
  Migration = explicit converter + supersession, never in-place
  rewrite of issued records. Payload upcasters are pure (ADR DF-009);
  unknown version without upcaster = replay hard fail naming seq.
- Category, trust policy, cap policy, registry are versioned data;
  every claim records `category_version` + `policy_version` it was
  pinned to, and the verifier checks supplied objects against those
  pins (§5.2) — category/policy pinning is normative, not advisory.
- Handshake: daemon/clients exchange `registry_hash` + `schema_hash`;
  mismatch = refusal naming both (`DF-SURFACE-004`). Clients cache
  tool lists against per-surface `exposed_schema_hash`, never the
  full-registry hash.

### 0.5 Cross-reference rule

JSON Schema cannot express reference integrity; §13 lists checks a
validator runs after schema validation, with §12 codes.

## 1. Shared types

```text
ActorRef = {
  actor_id: Uuid,
  kind: "human" | "agent" | "app" | "system" | "model",  // model: local executor (H14)
  display_name: string,
  external_ref: string | null      // "github:user:12345"; null for system
}

IdentitySnapshot = {               // ADR DF-006; bound to every event/evidence
  actor: ActorRef,
  credential_ref: string,          // vault ref, NEVER the secret value
  credential_kind: "github-oauth" | "github-pat" | "gh-cli" | "session"
                 | "local-model" | "system" | "none",
  observed_scopes: string[] | null,// read back from provider; null = unknown
  scopes_observed_at: Timestamp | null,
  delegation: DelegationStep[],    // [] = acting directly
  degraded: boolean,               // RECOMPUTED per ADR DF-006 truth table,
                                   // never asserted by caller
  degradation_reasons: string[],
  imported?: boolean,              // evidence import >24h gap
  schema_version: 1
}
DelegationStep = { from: ActorRef, to: ActorRef, capability: string,
  granted_at: Timestamp, expires_at: Timestamp | null, grant_id: Uuid }

ProducerRef = { actor: ActorRef, run_id?: Uuid, session_id?: string,
  root_run_id?: Uuid, tool: string }   // root compares for independence

IdentityRequirement =              // closed vocabulary (ADR DF-006 rule 8)
  "human:named" | "human:designated" | "github:authenticated"
| "identity:not-degraded" | "local-model:only" | "app:declared"

CapabilityGrant = {
  id: Uuid, actor_id: Uuid, capability: Capability,
  scope: Json,                     // per-capability schema registry (ADR DF-006
                                   // rule 7); unknown scope keys rejected
  scope_digest: Hash,
  granted_by: Uuid,                // self-grant refused DF-CAP-002 (NT-77);
                                   // grant beyond grantor scope refused (NT-78)
  granted_at: Timestamp, expires_at?: Timestamp, revoked_at?: Timestamp,
  schema_version: 1
}

ClaimSubject =                     // 7-variant union (ADR DF-001, H2)
  { kind:"repo_commit", repo:string, commit_sha:GitSha, tree_sha:GitSha }
| { kind:"artifact", name:string, version:string, digest:Hash }
| { kind:"deployment", url:string, commit_sha:GitSha, deployed_digest:Hash }
| { kind:"fleet", fleet_id:string, repo_count:int, converged_count:int,
    ineligible_count:int, conflict_count:int, manifest_digest:Hash }
| { kind:"prd", prd_id:Uuid, prd_version:int, ir_digest:Hash }
| { kind:"run", run_id:Uuid, head_sha:GitSha }
| { kind:"system", name:string, commit_sha:GitSha, config_digest:Hash }
  // matching per variant: ADR DF-001 rule 7 (artifact digest decides;
  // deployment URL normalized; fleet manifest+counts; run head_sha)

ScopeLabel = "packaging-only" | "local-verified" | "fleet-live"
           | "governed-live" | "web-live"     // five labels only (H1)
Environment = "local" | "ci" | "consumer" | "production" | "fleet"
ClaimScope = {
  label: ScopeLabel,               // = pinned category label, stored
  environment: Environment,        // DERIVED from category, not caller-supplied
  coverage: string,                // GENERATED from subject per category
  exclusions: string[]             // category-mandated always merged in
}

CapSet = {                         // one cap schema (ADR DF-020, H30);
  wall_clock_seconds: int,         // numbers placeholder/unapproved until
  max_tokens: int, max_retries: int, max_parallel_runs: int,  // hardware probe
  network: "none" | "allowlist",
  max_cost_czk: int                // 0 while local-only; CZK, never cents
}

Verification = {
  invariants: string[], commands: string[],
  evidence_kinds: EvidenceKind[]
}
```

## 2. Evidence kinds and scopes (closed vocabularies)

```text
EvidenceKind =                     // union of both docs (H9): 12 kinds
  "local-suite" | "invariant-run" | "ledger-replay" | "sbom"        // local
| "consumer-readback" | "registry-install" | "browser-session"
| "github-readback" | "fleet-reconcile"                             // live
| "actions-run"   // conditional-live: slot allowed_events, no producer
                  // synthetic dispatch, no pull_request for *-live
| "human-review"  // attestation: named human looked; not a live observation
| "slop-verify"   // RESERVED: satisfies NO slot until seam gate + NTs
```

Kind classification table, readback-required list
(`consumer-readback`, `github-readback`, `registry-install` — one
list generated into DB check + verifier + ADR DF-002), and
detail-consistency rules are ADR DF-002 rules 1/7. Scope is the
five `ScopeLabel`s + structured `ClaimScope` (§1); the binary
`packaging-only | live` model is deleted everywhere. A `*-live`
category definition is validated by property (ADR DF-003 rule 5):
every slot requires ≥1 live kind, no local/attestation alternative
to a live kind — `local-suite` satisfying a live category is
unrepresentable at define time and re-checked at issue time.

Negative tests: canonical catalogue is ADR-01 DF-005 **NT-01..86**
(r6 adds NT-49..86). This file carries no second NT list.

## 3. (reserved)

Gate IDs `G0`–`G7` are defined in §7.4; `G4`–`G7` shapes are
reserved, implementing them is not P1 scope (PRD REQ-P1-12).

## 4. Claim category table — `df.category`

Categories are versioned data (ADR DF-003), not code enums and not a
single table document: each `(category, version)` row is immutable
once referenced; claims pin `(category, category_version)`.
`category.define` is human-only; weakening a row is a new version.

```text
ClaimCategory = {
  document: "df.category", schema_version: 1,
  category: CategoryId,            // "kernel" canonical (H3)
  version: int,                    // >=1
  scope_label: ScopeLabel,
  scope_environment: Environment,  // derived into every claim scope
  mandated_exclusions: string[],   // merged into every claim; cannot empty
  description: string,             // what it does/does not prove; rendered
  slots: EvidenceSlot[],           // ALL slots must be satisfied (H4)
  min_independent_issuers: int,    // ADR DF-007 three distinctness checks;
                                   // NOT a count of evidence records (H15)
  freshness_seconds: int | null,
  subject_kinds: string[],
  created_by: ActorRef, created_at: Timestamp,
  content_digest: Hash             // §0.3 preimage; recorded in verify report
}
EvidenceSlot = {
  slot: string,
  kinds: EvidenceKind[],           // any ONE satisfies, subject to DF-003 rule 5
  min_count: int,                  // distinct records; one record = one slot
  environments: Environment[],
  distinct_producers: boolean,
  identity_requirements: IdentityRequirement[],  // listed per slot (§1 vocab)
  allowed_events?: string[],       // actions-run only (†H4)
  requires_sbom_clean?: boolean    // sbom slot only (†H4)
}
```

Table v1 (r6 §3.3, **Patrik tap** with issuability — ADR §22 #1–2):

| Category | Label | Slots | Indep. | Freshness |
|---|---|---|---|---|
| `kernel` | `local-verified` | `invariant-run` + `ledger-replay` + `local-suite` (local) | 0 | 7d |
| `packaging` | `packaging-only` | `local-suite` (local\|ci) + `sbom` clean; description: no install/use proven | 0 | 30d |
| `fleet` | `fleet-live` | `consumer-readback` + `github-readback` + `fleet-reconcile` (fleet) | 1 | 24h |
| `governed-e2e` | `governed-live` | `consumer-readback` + `github-readback` + `human-review` (consumer) | 1* | 24h |
| `web-ux` | `web-live` | `browser-session` + `human-review:designated` (production) | 1* | 24h |

\* Unissuable solo as written until P0-4 tap (ADR DF-007). Contracts'
former rows are deleted: `packaging` actions+registry proof is a
different stronger claim (`packaging` v2 or sixth category
`installable`, tap — H5); `governed-e2e` without consumer and
`web-ux` without human review were weaker than their labels (H6/H7);
7d-live / 30d-kernel freshness deleted. Per-slot identity
requirements: ADR DF-003 rule 7. `valid_until = min(slot evidence
observed_at) + freshness_seconds`; age per ADR DF-002 rule 5
(provider timestamp, else recorded_at for live kinds).

## 5. Evidence and claims

### 5.1 Evidence record — `df.evidence`

Immutable, append-only (ADR DF-002). **The verifier recomputes from
detail; it never trusts `verdict`** (r6 P0-5).

```text
Evidence = {
  document: "df.evidence", schema_version: 1,
  id: Uuid, kind: EvidenceKind,
  verdict: "pass" | "fail" | "inconclusive",  // inconclusive satisfies
                                              // no slot (H10, honest non-result)
  subject: ClaimSubject,
  producer: ProducerRef,           // incl. root_run_id
  identity: IdentitySnapshot,      // never null, never ambient
  environment: Environment,
  observed_at: Timestamp, recorded_at: Timestamp,
  detail: EvidenceDetail,          // typed union per kind (ADR DF-002),
                                   // detail.kind == kind (DB generated check)
  gaps: string[],                  // sorted (†H11); non-empty blocks slot in v1
  log_digest: Hash | null,         // REQUIRED except human-review (H11)
  artifact_digest: Hash | null,
  readback_digest: Hash | null,    // REQUIRED consumer/github/registry (H12)
  content_hash: Hash
}
```

`EvidenceDetail` variants are exactly ADR DF-002's union (12 kinds,
incl. `fleet-reconcile {manifest_digest, counts}` and reserved
`slop-verify {producer_block_digest}`; slop producer-block shape is
carried by digest until the seam gate — `gaps` = every
unverified/refused line + zero-executed class, never absent).
Detail-consistency table (pass requires, recomputed): ADR DF-002
rule 7 — e.g. `local-suite` exit 0 ∧ tests_failed 0; `actions-run`
conclusion success (†) ∧ event ∈ slot `allowed_events`;
`sbom` license_violations [] ∧ gaps [] (†`requires_sbom_clean`);
`browser-session` console_error_count 0; `ledger-replay`
projection_digest compared, not merely present. Violation →
`EVIDENCE_DETAIL_INCONSISTENT` (NT-55). `human-review`:
reviewer = identity actor = producer actor (NT-64).

### 5.2 Claim record — `df.claim` + verifier

```text
Claim = {
  document: "df.claim", schema_version: 1,
  id: Uuid,                        // UUIDv7 daemon-generated
  category: CategoryId, category_version: int,   // pinned
  scope: ClaimScope,               // structured; generated fields (§1)
  subject: ClaimSubject,
  statement: string,               // display only; scope-word linted (NT-60)
  status: "issued" | "superseded" | "revoked",
  issuer: ActorRef,
  producer_refs: ProducerRef[],    // DERIVED from evidence; checked (NT-51)
  evidence_ids: Uuid[],            // == evidence array IDs (NT-52)
  gaps: string[],                  // derived union of evidence gaps (†H26)
  verifier_report_digest: Hash,
  policy_version: int,             // pinned trust policy
  supersedes: Uuid | null,         // same category/subject (NT-81)
  issued_at: Timestamp,
  valid_until: Timestamp | null,   // min(observed_at)+freshness (NT-66)
  anchored_through_seq: int | null // >= claim seq or coverage says unanchored
}
```

Verifier (pure, ADR DF-004 — this paragraph is a pointer, ADR text
normative): input includes `issuer_identity`, `issuer_run_ref`,
category/policy **fetched from ledger-projected pinned rows by
`claim.issue`** (caller-supplied objects never accepted) with
content digests recorded in the report. Checks: category/policy
pinning equality (`CATEGORY_VERSION_MISMATCH` NT-49 /
`POLICY_VERSION_MISMATCH` NT-50); producer derivation; **all listed
evidence pass + subject-matching + detail-consistent** (†P1-1,
NT-56); slot matching one-record-one-slot (NT-57); scope
environment/coverage/exclusions generated (NT-58/59); statement lint
(NT-60); identity-requirement vocabulary evaluation; freshness age
single definition, `stale` = would-pass-except-freshness (NT-68);
independence three distinctness vs every derived producer;
fleet counts vs `fleet-reconcile` detail. `input_digest` sorts
evidence by id, excludes nothing else. Passing is necessary for
`claim.issue`; `claim.verify` re-derives from records alone — stored
status/verdict is never trusted. Projection rule (INV-F3): every
surface renders `{category, scope{label,environment,coverage,
exclusions}, subject, gaps, evidence_ids}` generated, verbatim.

## 6. Ledger event — `df.event`

Append-only, hash-chained, single-writer daemon (ADR DF-008/009).
**Full-event digest** (r6 P0-6/§3.4):

```text
LedgerEvent = {
  document: "df.event", schema_version: int,  // payload schema version
  seq: int,                        // >=1 gapless, daemon-allocated under lock
  id: Uuid,                        // UUIDv7, INSIDE digest preimage
  kind: EventKind,                 // closed registry below
  actor: ActorRef,
  identity: IdentitySnapshot,       // full snapshot INSIDE digest (NT-69)
  entity: string, entity_id: Uuid | null,
  payload: Json,                   // closed schema per kind (ADR DF-008 rule 7),
                                   // full projected record, canonical bytes stored
  idempotency: { actor_id: Uuid, function: string, key: string } | null,
  function: string | null,
  occurred_at: Timestamp, recorded_at: Timestamp,
  prev_digest: Hash,               // genesis = sha256: + 64 zeros, never null
  digest: Hash  // sha256("df-ledger-v1"||0x00||canonical(event - digest))
}
EventKind = ADR DF-008 registry exactly (44+ kinds incl.
  ledger.genesis/anchored/snapshot, actor.created, action.rejected,
  function.called restricted, run.cap_exceeded, run.timed_out,
  run.escape_blocked, plan.superseded). Deleted names:
  claim.rejected (= action.rejected, function claim.issue),
  run.cap_hit (= run.cap_exceeded).
```

Append law: domain events + `action.rejected` for gated attempts;
queries never; `function.called` only for actions with no domain
kind, never double-append. Idempotency scope `(actor, function,
key)`, required for actions, only success consumes key (NT-85/86).
Storage: `event_canonical`/`payload_canonical`/`identity_canonical`
bytea stored; JSONB derived + verified (ADR DF-015). Replay: fold in
seq order, verify chain over stored canonical bytes, upcast payloads;
unknown kind/version = hard fail naming seq. Projection digest per
ADR DF-009 spec (table list/order/exclusions) — "state hash" is that
digest, one name (H29). Snapshot digest ledgered before use; prod
restore verifies projection (NT-72). Anchor record signed by key
outside DB (tap); unsigned anchor labelled unanchored (NT-73).
Truncation honesty in every replay report: chain proves
modification/reorder, anchor bounds truncation, neither proves
producer honesty. Forks named by anchor/head comparison (NT-74).

## 7. PRD IR — `df.prd-ir/1`

### 7.1 Document

```text
PrdIr = {
  document: "df.prd-ir", schema_version: 1,
  project: { slug: string, repo: RepoRef, default_branch: string },
  version: int,                     // per project, monotonic
  status: "draft" | "approved" | "superseded",
  source_digest: Hash,              // canonical bytes of source markdown set
  nodes: PrdNode[],                 // sorted by id, unique
  edges: PrdEdge[],                 // sorted by (from,to,rel)
  supersedes_version?: int,
  semantic_hash: Hash,              // §0.3, span/origin excluded
  artifact_hash: Hash               // §0.3, span kept (was content_hash)
}
```

Compile is pure/deterministic (INV-F12): no timestamps, host
data, or map-iteration order in IR. Same source → byte-identical
canonical IR.

### 7.2 Node and edge

```text
NodeKind = "GOAL"|"ACT"|"PERM"|"REQ"|"SCR"|"CMP"|"FN"|"API"|"DATA"
         | "EVT"|"FLOW"|"PLG"|"CFG"|"INV"|"NFR"|"STAGE"|"DEC"|"RISK"

PrdNode = {
  id: NodeId,                       // prefix == kind; immutable, never reused
  kind: NodeKind,
  status: "draft" | "approved" | "implemented" | "verified" | "dropped",
  title: string,                    // one testable claim for REQ nodes
  body: Json,                       // kind-specific typed block; schema per
                                    //   kind in registry, versioned with IR
  owner?: string,
  span?: Span,                      // source location; excluded from
                                    //   semantic_hash, kept in artifact_hash
  supersedes?: NodeId,              // dropped/changed node successor
  drop_reason?: string              // required iff status="dropped"
}

PrdEdge = {
  from: NodeId,
  to: NodeId,
  rel: "traces" | "acceptance" | "depends" | "exposes"
     | "constrains" | "supersedes"
}
```

Node status transitions are evidence-gated (§10): `implemented`
requires a succeeded run touching the node's tasks' `allow_write`;
`verified` requires an issued claim. Status in IR is a
projection of ledger state, never hand-set (INV-F1).

### 7.3 Derived artifacts (shapes, P1)

Skeleton files, definition-site contracts and the task plan
(§8) are derived deterministically from IR; each generated file
carries a header `{generator, prd_version, semantic_hash}` and
its content hash is recorded, so human edit = hash mismatch =
three-way conflict (INV-F10, `DF-DERIVE-002`).

### 7.4 Gate report + question — `df.gate/1`

```text
GateId = "G0" | "G1" | "G2" | "G3" | "G4" | "G5" | "G6" | "G7"
  // G0 well-formedness, G1 traceability, G2 ambiguity,
  // G3 contract completeness; G4-G7 reserved (REQ-P1-12)

GateReport = {
  document: "df.gate", schema_version: 1,
  id: Uuid,
  prd_version: int,
  prd_semantic_hash: Hash,
  gate: GateId,
  verdict: "pass" | "fail" | "blocked",
  findings: Finding[],              // sorted by (node_id, code)
  question_ids: Uuid[],             // questions raised by this run
  actor_id: Uuid,
  created_at: Timestamp,
  content_hash: Hash
}

Finding = {
  node_id?: NodeId,                 // absent = document-level finding
  severity: "error" | "warning",    // warning never substitutes for refusal
  code: string,                     // DF-GATE-* (§12)
  message: string,                  // names node/construct, no bare "invalid"
  span?: Span
}

Question = {
  id: Uuid,
  prd_version: int,
  node_id?: NodeId,
  kind: "choice" | "score" | "noul",
  prompt: string,
  options?: string[],               // required iff kind="choice", >=2;
                                    //   order is semantic (tap order)
  recommendation: string,
  consequence: string,
  status: "open" | "answered" | "deferred",
  answer?: Json,                    // choice: option string; score: int;
                                    //   noul: boolean [v1-decision]
  answered_by?: Uuid,
  answered_at?: Timestamp,
  revisit_trigger?: string          // required iff status="deferred"
}
```

Gate verdict ≠ approval: `prd.approve` / `plan.approve` are
separate human-gated functions (§9) emitting their own events.


## 8. Plan, task, run, receipt, diff, fleet

### 8.1 Plan — `df.plan/1`

```text
Plan = {
  document: "df.plan", schema_version: 1,
  id: Uuid,
  prd_version: int,
  prd_semantic_hash: Hash,
  version: int,                     // per PRD version, monotonic
  status: "proposed" | "approved" | "superseded",
  task_ids: Uuid[],                 // sorted; DAG via task.depends_on
  approved_by?: Uuid,               // human actor; required iff approved
  approved_at?: Timestamp,
  content_hash: Hash
}
```

### 8.2 Task — `df.task/1`

```text
Task = {
  document: "df.task", schema_version: 1,
  id: Uuid,
  plan_id: Uuid,
  node_id: NodeId,                  // every task traces to a PRD node
  title: string,
  allow_write: Glob[],              // non-empty, sorted; sandbox-enforced
  depends_on: Uuid[],               // task ids, sorted; acyclic (G1/§13)
  verification: Verification,
  cap_set: CapSet,                  // snapshot; numbers placeholder (ADR DF-020)
  capabilities: Capability[],        // granted to the run, sorted;
                                    //   default [] = no net, no push
  priority: int,                    // default 0; order semantic within ready
  status: "queued" | "ready" | "running" | "blocked"
        | "done" | "failed" | "dropped",
  drop_reason?: string,             // required iff dropped
  content_hash: Hash
}
```

`done` is terminal and evidence-gated: verification evidence
recorded + claim or invariant result per `verification`
(§10). Reopen = new task superseding, never status flip back.

### 8.3 Run — `df.run/1`

```text
Run = {
  document: "df.run", schema_version: 1,
  id: Uuid,
  task_id: Uuid,
  actor_id: Uuid,                   // executor agent identity
  identity: IdentitySnapshot,
  sandbox: {
    runtime: "docker" | "podman",   // default per PRD §12.7
    image_digest: Hash,             // pinned image, never floating tag
    worktree: string,               // repo-relative id, not host path
    network: "none" | "allowlist",  // allowlist entries = capabilities
    allow_write: Glob[]             // copy of task's; enforced (INV-F7)
  },
  model: {                          // local-only (NG-2)
    backend: "ollama" | "llama.cpp" | "vllm" | "none",
    model_id: string,               // exact local model identifier
    model_digest?: Hash
  },
  base_sha: GitSha,
  head_sha?: GitSha,                // present once commits exist
  status: "queued" | "running" | "succeeded" | "failed"
        | "cancelled" | "timed_out",
  exit_code?: int,                  // recorded always on finish
  changed_files: string[],          // sorted, repo-relative, observed
  cap_set: CapSet,                  // snapshot enforced for this run
  usage: { wall_clock_sec: DurationSec, tokens?: int, retries: int },
  checkpoints: Checkpoint[],        // order semantic (append order)
  log_digest?: Hash,
  failure?: { code: string, message: string },  // DF-RUN-* (§12)
  started_at?: Timestamp,
  finished_at?: Timestamp,
  content_hash: Hash
}

Checkpoint = {
  seq: int,                         // per run, gapless from 1
  head_sha: GitSha,
  note?: string,                    // display only
  created_at: Timestamp
}

RunEvent = {                        // run-scoped stream; ledger keeps
  run_id: Uuid,                     //   only state transitions (§6)
  seq: int,
  kind: string,                     // closed per-run vocabulary in registry
  payload: Json,
  created_at: Timestamp
}
```

Run rules: exit-0 + empty `changed_files` ⇒ `failed`
(`DF-RUN-003`); changed file outside `allow_write` ⇒ `failed`
+ `run.escape_blocked` ledger event; budget exceeded ⇒ hard
stop, `timed_out` or `failed` with `run.cap_exceeded` event; model
prose never sets status (INV-F1). Draft PR creation is a
GitHub-adapter action recorded as evidence, not a run status.

### 8.4 Receipt — `df.receipt/1`

```text
Receipt = {
  document: "df.receipt", schema_version: 1,
  id: Uuid,
  project_slug: string,
  kind: string,                     // e.g. "fleet-install"
  owner: string,                    // must match readback owner
  source_branch: string,            // must match readback branch
  tag: string,
  sha: GitSha,
  digest: Hash,
  file_hashes: { [path: string]: Hash },  // repo-relative paths
  verified_at: Timestamp,
  content_hash: Hash
}
```

Ownership/branch/digest mismatch on readback = conflict,
fail-closed per repo (`DF-RECEIPT-001`, `receipt.conflict`
event); never force-retired (PRD REQ-P3-04).

### 8.5 Diff + fleet report — `df.diff/1`, `df.fleet/1`

```text
Diff = {
  document: "df.diff", schema_version: 1,
  id: Uuid,
  project_slug: string,
  prd_version: int,
  kind: "missing" | "drift" | "extra" | "stale" | "unverifiable",
  node_id?: NodeId,
  path?: string,                    // repo-relative
  detail: Json,
  status: "open" | "accepted" | "repaired" | "ignored",
  opened_at: Timestamp,
  resolved_at?: Timestamp,
  age_sec: DurationSec              // derived at read; escalation input
}

FleetRepo = {
  repo: RepoRef,
  eligibility: "eligible" | "ineligible-empty" | "ineligible-archived"
             | "conflict" | "pending-current" | "converged",
  reason: string,                   // always present, human-readable
  receipt_id?: Uuid,
  pending_since?: Timestamp,        // pending-current aging (REQ-P3-04)
  last_checked_at: Timestamp
}

FleetReport = {
  document: "df.fleet", schema_version: 1,
  id: Uuid,
  release_tag: string,
  repos: FleetRepo[],               // sorted by owner/repo
  counts: { [eligibility: string]: int },  // exact, sums to total
  converged: int,
  total: int,                       // rendered "converged: n/N" verbatim
  mutations_outside_lanes: int,     // must be 0; >0 = defect, report fails
  created_at: Timestamp,
  content_hash: Hash
}
```

Partial convergence is the report, never a boolean (INV-F8):
no `success` field exists on `FleetReport` **[v1-decision]**;
consumers render `converged/total` + counts.

## 9. Function registry + API/MCP/CLI parity

### 9.1 Registry entry — `df.function`

One registry, generated projections (ADR DF-013). Hand-written
per-surface handlers are drift.

```text
FunctionDef = {
  document: "df.function", schema_version: 1,
  name: FnName,
  kind: "query" | "action" | "pure",
  description: string,
  input_schema: Json, output_schema: Json,  // generated from Zod
  capability: Capability | null,    // SINGULAR (H22); scope per ADR DF-006
  exposure: { gui: boolean, cli: boolean, tui: boolean,
              mcp: boolean, api: boolean, webhook: boolean },
                                    // panel = gui projection; worker is a
                                    // client, not a surface (H20)
  human_only: boolean,              // THE human_only source (ADR DF-006 r7)
  destructive: boolean,
  mcp_write_opt_in?: boolean,       // required true for action on mcp (†)
  ledger_event?: EventKind,         // actions only; absent => function.called
                                    // restricted rule (§6)
  since_phase: "P0" | "P1" | "P2" | "P3" | "P4"
}
Registry = { functions: FunctionDef[], version: int, content_hash: Hash }
```

`claim.issue` is **not** registry human-gated for a scope class:
human-issuer requirement lives in trust policy only (H21, ADR
DF-007 tap). Dead exposure = load error (†, NT-83): exposure true
with no adapter at phase refuses load. `exposed_schema_hash` per
surface over exposed-only projection `{document:"df.exposed-schema",
schema_version:1, surface, functions:[{name,kind,input_schema,
output_schema,human_only,destructive,capability}]}` sorted by name;
`registry.describe` returns caller's exposed set only (NT-84).
Dashboard expose-all never sets factory exposure.

### 9.2 Function catalogue (v1; phase = earliest availability)

| Function | Kind | Phase | Human-only | Ledger event |
|---|---|---|---|---|
| `claim.issue` | action | P0 | policy (DF-007 tap) | `claim.issued` |
| `claim.verify` | pure | P0 | no | — |
| `claim.get` / `claim.list` | query | P0 | no | — |
| `evidence.record` | action | P0 | no | `evidence.recorded` |
| `evidence.get` / `evidence.list` | query | P0 | no | — |
| `category.define` | action | P0 | yes | `category.defined` |
| `category.list` / `category.get` | query | P0 | no | — |
| `policy.update` | action | P0 | yes | `policy.updated` |
| `cap_policy.update` | action | P0 | yes | `cap_policy.updated` |
| `capability.grant` / `capability.revoke` | action | P0 | yes | `capability.granted/revoked` |
| `ledger.replay` | action | P0 | no | produces `ledger-replay` evidence |
| `ledger.head` | query | P0 | no | — |
| `registry.describe` | query | P0 | no | — (exposed set only) |
| `prd.compile` | pure→action* | P1 | no | `prd.compiled` |
| `prd.approve` | action | P1 | yes | `prd.approved` |
| `gate.run` | action | P1 | no | `gate.passed/failed/blocked` |
| `question.list` / `question.answer` | query/action | P1 | answer: yes | `question.answered/deferred` |
| `plan.propose` / `plan.approve` | action | P1 | approve: yes | `plan.proposed/approved` |
| `task.list` / `task.get` | query | P1 | no | — |
| `reconcile.run` | action (read-only) | P1 | no | `diff.opened` |
| `diff.list` | query | P1 | no | — |
| `run.start` / `run.cancel` / `run.get` | action/action/query | P2 | no | `run.started/cancelled` |
| `receipt.verify` | action | P2 | no | `receipt.verified/conflict` |
| `fleet.check` | action | P3 | no | `fleet.checked/converged/conflict` |
| `fleet.report` | query | P3 | no | — |

\* `prd.compile` computation pure; persisting IR is the ledgered
action. No `pr.merge`, `release.publish`, or `spend.*` function.

### 9.3 Call envelope + surface projections — `df.call/1`

```text
CallRequest = {
  document: "df.call", schema_version: 1,
  function: FnName,
  input: Json,                      // validated vs input_schema
  actor_id: Uuid,
  identity: IdentitySnapshot,
  idempotency_key?: string          // REQUIRED for actions (†H23), scope
                                    // (actor,function,key); queries reject it;
}                                   //   replay of same key = same result,
                                    //   no second ledger event
CallResult = Success | TypedFailure | DiagnosticFailure
             // annex C4 three-case envelope, additionalProperties:false
Success           = { ok: true,  value: Json, meta: Meta }
TypedFailure      = { ok: false, error: { name: string, fields: Json },
                      meta: Meta }   // domain refusal as value, exit 1
DiagnosticFailure = { ok: false, diagnostics: Diagnostic[], meta: Meta }
Meta = { trace_id: string,
         ledger_event: { seq: int, digest: Hash } | null,
         registry_hash: Hash, exposed_schema_hash: Hash,
         idempotent_replay?: true, warnings?: Diagnostic[] }
```

Typed failures are anticipated domain outcomes, exit 1, identical
on every surface: claim verification failure
(`ClaimVerificationFailed{category, codes[]}`), gate fail/blocked
when forced (`GateNotPassed{gate, verdict, finding_codes[]}`),
fleet partial (`FleetPartial{converged, total}`), capability/human-gate
domain refusal where §12 assigns exit 1. A function whose declared
output **is** a report (e.g. `gate.run`, `claim.verify`,
`fleet.report`) returns that report as `Success.value`; CLI exit
is 1 when the report verdict is fail/blocked/partial, 0 otherwise
— envelope case and exit are both stated here, never inferred.
Diagnostics (validation, invariant, transport, internal) are
never typed failures and vice versa. Warnings ride in
`meta.warnings` on success only; failure diagnostics are all
`severity:"error"`. `meta.ledger_event` is `null` for queries,
pure functions, typed failures, and replays carry the original
`{seq,digest}` + `idempotent_replay:true`.

- **HTTP API:** `POST /v1/functions/:name` with `CallRequest`
  body → `CallResult`; `GET /v1/projections/:name` for read
  projections (claims, fleet, ledger timeline) generated from
  records, scope included verbatim. No other write routes.
- **MCP:** one tool per registry function with `exposure.mcp`,
  tool name = function name, input schema = `input_schema`
  verbatim, result = `CallResult` JSON. Generated, never
  hand-written. Write tools appear only with `mcp_write_opt_in`
  (§9.1); `tools/list` ≡ mcp-exposed set, cached against
  `exposed_schema_hash`.
- **CLI:** `df <function> [--json] [flags…]`; flags generated
  from `input_schema`; `--json` prints exactly one `CallResult`
  object on stdout; human mode renders the same value with
  scope/gaps always shown for claims/fleet. Exit codes §12.
- **TUI/gui-panel/webhooks/worker-clients (P3):** same `CallRequest`
  through the daemon; webhooks are outbound notifications of
  ledger events, never inbound write authority **[v1-decision]**.
- **Parity invariant:** same function + input + actor ⇒ same
  guard outcome, same envelope case, same error code, same
  ledger event shape on every exposed surface; tested by parity
  trace (AC-P0-4/P3-3).
  A surface that cannot express a function sets its exposure
  `false` in the registry — declared, never silent omission.


## 10. State machines (normative transitions)

One machine table, mirroring ADR DF-011/012 exactly (H25). Any
transition not listed = `DF-STATE-001`. Gated illegal attempts are
ledgered `action.rejected`; pure validation failures are not.

```text
PRD:    draft -> approved -> superseded; draft -> superseded (reason)
Node:   draft -> approved -> implemented -> verified
        draft|approved -> dropped (reason, human); implemented cannot drop
Task:   queued -> ready (deps done) -> running
        running -> done (verification evidence) | failed | blocked
        queued|ready|running -> blocked (open question / gate fail)
        blocked -> queued (answered/passed; readiness re-evaluated)
        queued|ready|blocked -> dropped (human, reason); done/failed/
        dropped terminal; retry = new task with retry_of
Run:    queued -> running -> succeeded | failed | cancelled | timed_out
        (exit-0-empty-diff = failed; cap = run.cap_exceeded)
Claim:  issued -> superseded (same category/subject, NT-81) | revoked
Gate:   per run pass | fail | blocked (immutable; approval separate)
Fleet:  eligible -> pending-current -> converged | conflict
        any -> ineligible-* (reason); conflict|ineligible -> eligible
        (human reclassification, reason)
Question: open -> answered | deferred (revisit_trigger required)
        deferred -> answered | deferred (new trigger) | open (trigger
        fired) — deferred is never terminal (NT-82)
Plan:   proposed -> approved -> superseded; proposed -> superseded
Grant:  active -> revoked; active -> expired (derived at check time)
```

## 11. Invariants INV-F1…F12 (enforcement + counter fixture)

Fixture names normative; repo must contain them under
`fixtures/` when built. Negative tests are ADR DF-005 NT-01..86
(canonical catalogue; no second list here).

| ID | Enforced at | Counter fixture |
|---|---|---|
| F1 status only from evidence | state machines §10 evidence gates; prose fields display-only | task `done` via prose note, no evidence → `DF-STATE-002` |
| F2 mock ≠ live | category table validation + verifier (§2/§4/§5.2) | neg. 1: `local-suite` for `fleet` → `DF-CLAIM-002` |
| F3 scope never elided | generated projections; drift test CI | neg. 7: packaging-only rendered live → drift test fails build |
| F4 identity binding | `IdentitySnapshot` required; degraded recomputed; no fallback | NT-21/22/79/80 |
| F5 independent issuer | verifier three distinctness vs derived producers | NT-17/18/19/53/54 |
| F6 ledger replay | hash chain §6; replay verifier | planted chain break / unknown kind → `DF-LEDGER-001/002` at seq |
| F7 allow_write sandbox | container mount/policy; changed-files check | write outside glob → run failed + `run.escape_blocked` |
| F8 per-unit fail-closed, `n/N` | fleet report §8.5 (no success field) | neg. 10/11: empty repo crashes batch / partial = success → fixture fails |
| F9 IDs immutable, supersede | registry/DB uniqueness; supersession records | reused NodeId / in-place scope upgrade → `DF-STATE-003` |
| F10 generated = regenerable | header + recorded content hash §7.3 | hand-edited generated file → `DF-DERIVE-002` conflict |
| F11 secrets are refs | `SecretRef` type; CI secret scan | literal secret in record → `DF-SCHEMA-003` / scan failure |
| F12 deterministic compile/derive | pure compiler; canonical JSON §0.3 | compile twice, diff bytes → must be identical; host/clock leak fails |

## 12. Error codes + diagnostics — `df.diagnostic/1`

Toolchain refusals/failures are coded, stable forever (a code's
meaning never changes; new failures get new codes). Domain
outcomes (gate fail, fleet conflict, claim gaps) are data in
reports, not diagnostics, unless a caller tries to force them.

```text
Diagnostic = {
  document: "df.diagnostic", schema_version: 1,
  code: string,                     // DF-<AREA>-<NNN> wire code (H24)
  finding_code?: string,            // ADR SCREAMING_SNAKE finding/error code;
                                    // mapping below is normative, NT fixtures
                                    // cite finding_code, CLI exits cite code
  severity: "error" | "warning",    // warnings never substitute for refusal
  message: string,                  // names record/node/path; no bare "invalid"
  entity?: string, entity_id?: Uuid,
  node_id?: NodeId, span?: Span,
  hint?: string                     // honest alternative, when one exists
}
```

Exit codes (CLI; API/MCP carry the same codes in `CallResult`;
annex C4): `0` success · `1` typed/domain refusal returned as
value (gate fail, claim verification fail, fleet partial,
idempotency conflict) · `2` validation/refusal (schema, compile,
gate-input, capability) · `3` invariant/state violation incl.
live-path ledger corruption (`DF-LEDGER-004`) · `4`
transport/daemon/sandbox failure · `5` verification divergence
(replay/verify-found chain failure, drift, readback mismatch) ·
`6` internal error (always with diagnostic, never stack-only).

| Code | Meaning | Exit |
|---|---|---|
| `DF-SCHEMA-001` | unknown schema/field/enum/kind (fail closed) | 2 |
| `DF-SCHEMA-002` | hash mismatch on read (content/semantic/registry) | 2 |
| `DF-SCHEMA-003` | secret value where `SecretRef` required (INV-F11) | 2 |
| `DF-SCHEMA-004` | dangling reference (node/task/evidence/claim/fn) | 2 |
| `DF-SCHEMA-005` | duplicate id/name/path | 2 |
| `DF-IDENT-001` | identity degraded/mismatched for claimed scope | 2 |
| `DF-IDENT-002` | silent-fallback identity detected (actor ≠ declared) | 3 |
| `DF-CAP-001` | actor lacks required capability | 2 |
| `DF-CAP-002` | self-grant (`CAPABILITY_SELF_GRANT`) / grant beyond grantor's scope | 2 |
| `DF-CAP-003` | human-gate function called by non-human | 2 |
| `DF-CLAIM-001` | unknown category / table version | 2 |
| `DF-CLAIM-002` | evidence kind cannot satisfy category (incl. local→live) | 1 |
| `DF-CLAIM-003` | subject SHA/tree mismatch (stale evidence) | 1 |
| `DF-CLAIM-004` | readback missing or digest mismatch | 1 |
| `DF-CLAIM-005` | event/ref not allowed for scope; non-final attempt | 1 |
| `DF-CLAIM-006` | evidence outside freshness window | 1 |
| `DF-CLAIM-007` | independent-issuer minimum unmet | 1 |
| `DF-CLAIM-008` | SBOM/license/advisory gaps block packaging claim | 1 |
| `DF-CLAIM-009` | zero evidence / non-pass verdict offered | 1 |
| `DF-CLAIM-010` | category table weakened without governed change | 3 |
| `DF-CLAIM-011` | category/policy pin mismatch (`CATEGORY_VERSION_MISMATCH`/`POLICY_VERSION_MISMATCH`) | 1 |
| `DF-CLAIM-012` | producer/evidence-ids derivation mismatch (`PRODUCER_REFS_MISMATCH`/`EVIDENCE_IDS_MISMATCH`) | 1 |
| `DF-CLAIM-013` | detail-inconsistent pass (`EVIDENCE_DETAIL_INCONSISTENT`) | 1 |
| `DF-CLAIM-014` | scope generated-field mismatch / statement lint (`SCOPE_ENVIRONMENT_MISMATCH`/`STATEMENT_SCOPE_LINT`/`COVERAGE_MISMATCH`) | 1 |
| `DF-CLAIM-015` | supersession mismatch (`SUPERSESSION_MISMATCH`) | 1 |
| `DF-LEDGER-001` | hash-chain verification failure at seq | 5 |
| `DF-LEDGER-002` | unknown event kind / seq gap on replay | 5 |
| `DF-LEDGER-003` | append attempted by non-daemon writer | 3 |
| `DF-LEDGER-004` | chain corruption hit on live mutation path (annex C4) | 3 |
| `DF-PRD-001` | PRD parse error at span | 2 |
| `DF-PRD-002` | construct/node kind outside closed set | 2 |
| `DF-GATE-001` | gate finding: well-formedness (G0) | 1 |
| `DF-GATE-002` | gate finding: traceability (G1) | 1 |
| `DF-GATE-003` | gate finding: ambiguity, question raised (G2) | 1 |
| `DF-GATE-004` | gate finding: contract incompleteness (G3) | 1 |
| `DF-DERIVE-001` | derive input not approved/gated PRD | 2 |
| `DF-DERIVE-002` | generated file hand-edited (three-way conflict) | 5 |
| `DF-STATE-001` | illegal state transition | 3 |
| `DF-STATE-002` | evidence-gated transition without evidence | 3 |
| `DF-STATE-003` | ID reuse / in-place upgrade or overwrite | 3 |
| `DF-RUN-001` | sandbox setup failure (image/worktree/policy) | 4 |
| `DF-RUN-002` | write outside `allow_write` / egress blocked | 3 |
| `DF-RUN-003` | exit-0 empty diff | 1 |
| `DF-RUN-004` | budget cap hit (wall-clock/tokens/retries) | 1 |
| `DF-RUN-005` | model backend unavailable (local-only; no fallback) | 4 |
| `DF-RUN-006` | undeclared structure proposed by executor | 2 |
| `DF-RECEIPT-001` | receipt ownership/branch/digest conflict | 1 |
| `DF-FLEET-001` | repo ineligible (empty/archived/no-ref), reason given | 1 |
| `DF-FLEET-002` | mutation outside lane detected | 3 |
| `DF-SURFACE-001` | function not exposed on this surface | 2 |
| `DF-SURFACE-002` | input fails function input_schema | 2 |
| `DF-SURFACE-003` | idempotency key reused with different input (annex C4: caller-state conflict) | 1 |
| `DF-SURFACE-004` | schema/registry hash handshake mismatch | 4 |
| `DF-INTERNAL-001` | toolchain bug; diagnostic + reproduction input | 6 |

## 13. Validation order (what a builder implements, in order)

1. Parse JSON from canonical bytes; reject duplicate keys / non-NFC /
   floats in hashed kernel documents at boundary. Check
   `document` + `schema_version` known. (`DF-SCHEMA-001`)
2. Schema-validate: required fields, closed enums, formats §0.2,
   `additionalProperties:false`, conditional rules.
3. Recompute hashes (§0.3) from canonical bytes — never JSONB
   re-serialization, never trust stored verdict/status/hash.
   (`DF-SCHEMA-002`)
4. Reference integrity + uniqueness + task DAG acyclic.
   (`DF-SCHEMA-004/005`)
5. Identity + capability: degraded recomputed (ADR DF-006 table),
   self-grant/scope-schema checks, human_only, identity-requirement
   vocabulary. (`DF-IDENT-*`, `DF-CAP-*`)
6. Claim verification (§5.2 / ADR DF-004): pinned category/policy
   fetched from ledger projections, producer derivation,
   detail-consistency recompute, slot matching, generated scope.
   (`DF-CLAIM-*`)
7. State-machine legality + evidence gates (§10). (`DF-STATE-*`)
8. Ledger append (daemon only, §6 append law + full-event digest +
   canonical bytes stored). (`DF-LEDGER-*`)
9. Projections regenerated; scope/gaps/`n/N` verbatim; drift check.

Steps 1–7 pure given documents + ledger state + explicit `now`.

## 14. JSON examples (abbreviated hashes; shapes normative)

### 14.1 Packaging claim (five-label structured scope)

```json
{
  "document": "df.claim", "schema_version": 1,
  "id": "0190f62-1c4a-7d2e-9a01-000000000001",
  "category": "packaging", "category_version": 1,
  "scope": {"label": "packaging-only", "environment": "ci",
            "coverage": "darkfactory-new@0.1.0 sha256:27e2…",
            "exclusions": ["no installation or use anywhere proven"]},
  "subject": {"kind": "artifact", "name": "darkfactory-new",
              "version": "0.1.0", "digest": "sha256:27e2e37c000000000000000000000000000000000000000000000000000d2012"},
  "statement": "Artifact builds and local tests pass.",
  "status": "issued",
  "issuer": {"actor_id": "0190f62-1c4a-7d2e-9a01-000000000003",
             "kind": "agent", "display_name": "df-builder",
             "external_ref": null},
  "producer_refs": [], "evidence_ids": ["0190f62-1c4a-7d2e-9a01-000000000002"],
  "gaps": [], "verifier_report_digest": "sha256:0000000000000000000000000000000000000000000000000000000000000000",
  "policy_version": 1, "supersedes": null,
  "issued_at": "2026-12-27T21:00:00.000Z",
  "valid_until": "2027-01-26T21:00:00.000Z", "anchored_through_seq": null
}
```

Same evidence offered for `fleet` (`fleet-live`) → verifier
`SLOT_UNSATISFIED` / wire `DF-CLAIM-002`, no claim issued, attempt
ledgered `action.rejected` with `function: "claim.issue"`.

### 14.2 Ledger event

```json
{
  "document": "df.event", "schema_version": 1, "seq": 42,
  "id": "0190f62-1c4a-7d2e-9a01-000000000042", "kind": "claim.issued",
  "actor": {"actor_id": "0190f62-1c4a-7d2e-9a01-000000000003",
            "kind": "agent", "display_name": "df-builder",
            "external_ref": null},
  "identity": {"actor": {"actor_id": "0190f62-1c4a-7d2e-9a01-000000000003",
               "kind": "agent", "display_name": "df-builder",
               "external_ref": null},
               "credential_ref": "vault:df/builder", "credential_kind": "session",
               "observed_scopes": [], "scopes_observed_at": null,
               "delegation": [], "degraded": false,
               "degradation_reasons": [], "schema_version": 1},
  "entity": "claim", "entity_id": "0190f62-1c4a-7d2e-9a01-000000000001",
  "payload": {"category": "packaging",
              "scope_label": "packaging-only"},
  "idempotency": {"actor_id": "0190f62-1c4a-7d2e-9a01-000000000003",
                  "function": "claim.issue", "key": "issue-42"},
  "function": "claim.issue",
  "occurred_at": "2026-12-27T21:00:00.000Z",
  "recorded_at": "2026-12-27T21:00:00.000Z",
  "prev_digest": "sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "digest": "sha256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"
}
```

### 14.3 Call envelope (any surface)

```json
{"document": "df.call", "schema_version": 1, "function": "claim.verify",
 "input": {"claim_id": "0190f62-1c4a-7d2e-9a01-000000000001"},
 "actor_id": "0190f62-1c4a-7d2e-9a01-000000000003",
 "identity": {"actor": {"actor_id": "0190f62-1c4a-7d2e-9a01-000000000003",
              "kind": "agent", "display_name": "df-builder",
              "external_ref": null},
              "credential_ref": "vault:df/builder",
              "credential_kind": "session", "observed_scopes": [],
              "scopes_observed_at": null, "delegation": [],
              "degraded": false, "degradation_reasons": [],
              "schema_version": 1}}
```
→ `{"ok": true, "value": {"verdict": "pass", "scope_label": "packaging-only", "gaps": []}, "meta": {"trace_id": "tr-…", "ledger_event": null, "registry_hash": "sha256:…", "exposed_schema_hash": "sha256:…"}}`
identically via CLI/API/MCP. Task example shape is §8.2 with
`cap_set` (numbers placeholder).

## 15. Non-goals of this contract

No wire format for model-gateway internals; no Dockflow panel
component contract (gui projection consumes §9 only); no slop IR
shapes (reserved `slop-verify` carries producer block by digest
until seam gate); no `.df` syntax; no multi-user auth model; no
merge/publish/spend functions. Postgres DDL + canonical-bytes
storage is ADR DF-015; this file contracts the JSON shapes.

# DF r5 adversarial track A — truth kernel

Date: 2026-12-28. Read: `dfnew-adr-01-truth-kernel.md` (DF-001..021, §22–23),
`dfnew-contracts.md` (§0–15), `slop-df-harmonization-r4.md`,
`slop-df-adversarial-r4.md`. No build, no other files touched.

## Verdict: do not approve wholesale

ADR-01 is the stronger design and should win over contracts where they
conflict (r4 harmonization P0-2). But ADR-01 **as written** contains
internal contradictions that make its own negative tests unimplementable
and its live categories possibly unissuable, and contracts is not a
second view of the same kernel — it is a different kernel. Approving
both, or approving ADR-01 with "(default)" wholesale approval (§22),
ratifies contradictions Patrik has not seen. P0 items below must be
fixed on paper first; several need no Patrik decision, only honesty.

Severity: **P0** = blocks ADR approval / P0 scaffold. **P1** = blocks
the phase that first exercises it; fix in ADR text now while free.

---

## 1. P0 flaws

### P0-1. Independence is uncheckable by the verifier as specified
DF-004 `VerifyInput` carries `claim_draft.issuer: ActorRef` — no issuer
`IdentitySnapshot`, no issuer credential_ref, no issuer run/session.
DF-007 requires distinct actor **and credential and run**; NT-18 (same
credential) and NT-19 (spawned session) therefore cannot be evaluated
by the pure verifier. Either the daemon checks them outside the
verifier (then the passing report digest does not bind the check, and
replay cannot re-derive it — DF-004/DF-009 promise broken), or the
input grows. Fix: `VerifyInput += issuer_identity: IdentitySnapshot`,
`issuer_run_ref`, and producer identity is already in evidence.
Report digest then binds all three distinctness checks.

### P0-2. `producer_refs` is attacker-controlled input to independence
DF-001 claim carries `producer_refs[]`; DF-004 step 4 checks issuer
against "every producer". Nothing requires `producer_refs` to equal
the producers derived from the evidence records. Omit a producer →
independence passes. Fix: verifier derives producers from evidence,
rejects `producer_refs` mismatch (`PRODUCER_REFS_MISMATCH`, new code),
or drops the field from the draft and derives it at issuance.

### P0-3. Verifier does not bind category/policy objects to pinned versions
DF-004 input takes full `category` and `trust_policy` objects; claim
pins `category_version`/`policy_version`. Algorithm step 1 never checks
`category.category == claim.category`,
`category.version == claim.category_version`, or
`policy.version == claim.policy_version`. A caller supplying a weaker
category object with the same label passes; "category exists" is
uncheckable in a pure function. Fix: normative equality checks +
`claim.issue` MUST fetch pinned rows from ledger-projected tables and
the report records their content digests. Same hole: `evidence_ids`
in draft vs `evidence[]` array — no equality check specified.

### P0-4. Live categories are unissuable solo — internal contradiction
DF-003 `web-ux` requires `human-review` by Patrik/designated human
(rule 3); DF-007 v1 `human_issuer_for: [governed-e2e, web-ux]`,
`designated_humans: [Patrik]`; DF-007 rule 1+3: issuer independent of
**every** producer, incl. the human-review producer. If Patrik reviews
(producer) and Patrik issues → `ISSUER_NOT_INDEPENDENT`. The only
escape is encoding the agent who *recorded* the review as producer —
which falsifies producer semantics and defeats rule 3. Same shape for
`governed-e2e` whenever Patrik is reviewer. r4 adversarial §1.5 and
harmonization P1-5 flagged unissuable-under-reused-identity; this is
worse: unissuable **by construction** with one designated human, even
with a GitHub App. Fix options (Patrik tap): (a) human-review producer
is exempt from independence but issuer must still be designated human
and review must predate issuance — state the weaker guarantee plainly;
(b) second designated human; (c) drop `human_issuer_for` where
human-review slot already forces a human, issuer = independent agent.
Recommendation: (c) for `web-ux` (Patrik's screen is in the evidence,
not the issuance click), (a) stated explicitly for `governed-e2e`.

### P0-5. Verifier trusts `verdict: "pass"` against contradicting detail
DF-004 step 3 checks kind/verdict/environment/subject/identity/
freshness/readback-presence. It never checks detail-internal
consistency: `local-suite` pass with `tests_failed > 0` or
`exit_code != 0`; `invariant-run` pass with
`negative_tests_failed > 0`; `actions-run` pass with
`conclusion: "failure"` (contracts §5.1 has this check, ADR lost it);
`sbom` pass with non-empty `license_violations` (contracts
`requires_sbom_clean`/`gaps`, ADR `packaging` slot accepts it);
`browser-session` pass with `console_error_count > 0` (or is that
allowed? unspecified); `ledger-replay` pass whose
`projection_digest` nobody compares. This is r4 "shape lies stopped,
producer lies not" — but these are shape lies *inside* the record.
Fix: per-kind pass-consistency table in DF-002 + finding
`EVIDENCE_DETAIL_INCONSISTENT`; NT for each kind.

### P0-6. Ledger digest does not cover identity or event id
DF-008 digest preimage: seq, prev, kind, schema_version, canonical
`{actor_id, entity, entity_id, occurred_at, recorded_at,
idempotency_key, payload}`. **Identity snapshot is not hashed.**
Scopes, degraded flag, credential_ref, delegation can be altered in
the DB without breaking the chain — INV-F4 evidence is tamperable
inside the tamper-evident ledger. Event `id` also unhashed (swap ids
between events freely). Contracts §6 hashes the whole event minus
digest (better) but has no event id / idempotency / occurred_at at
all. Fix in §3 ledger harmonization: hash canonical(full event minus
digest) with domain prefix; every field except digest itself.

### P0-7. JSONB storage destroys the canonical bytes the digest needs
DF-015 stores `payload`, `subject`, `detail`, `identity`, `scope` as
JSONB. Postgres JSONB reorders keys, drops duplicate keys, normalizes
numbers — the stored value is not the canonical byte string DF-008/
DF-016 hash. Replay recomputing digest over JSONB-round-tripped
payload verifies a *re-serialization*, and duplicate-key/non-NFC
payloads are silently normalized instead of rejected at the boundary
(AT-016.1 untestable post-storage). Fix: store canonical bytes
(`payload_canonical bytea`) alongside or instead of JSONB; digest and
replay operate on bytes; JSONB is a derived index aid verified equal
to parsed bytes. Same for evidence/claim JSONB fields that feed
`verifier_report_digest` reproduction (AT-004.2).

### P0-8. Replay cannot reconstruct projections from unspecified payloads
DF-009: projections are pure folds of events. But DF-008 never defines
payload shape per event kind. Where do `actors` rows come from (no
`actor.created` kind)? `claim_evidence.slot` assignment (only inside
verifier report in `claim.issued` payload — stated for report, not
for claim record itself)? Capability grant scope, category slots,
policy body, evidence full record — assumed in payload, nowhere
normative. `projection_digest` (DF-002/DF-009) has no definition:
which tables, row order, timestamp rendering, inclusion of
`ledger_head`/`snapshots`/`version` counters? Two honest replay
implementations will differ. Fix: payload schema per kind (closed,
versioned) + projection-digest spec (table list, canonical row dump,
exclusions) as part of DF-008/009, with test vectors (DF-016 promises
vectors; none exist for projection digest).

### P0-9. Anchors are unsigned, unbound, and late
DF-009 rule 5: anchor = export `(seq, head_digest)` to private-agents
file and/or public repo (default both). Nothing signs it; a rewritten
anchor file / force-pushed public commit re-anchors a truncated chain
(NT-29 then passes against the *new* anchor). `ledger.anchored`
payload undefined; snapshot `projection_digest` is not bound to the
chain (rule 4 verifies snapshot against from-genesis replay only "in
CI, not necessarily in prod" — prod restore can import a snapshot
whose head matches but projection is forged). Daily anchoring by a
daemon that may be down = unbounded unanchored tail; live-claim
anchoring happens at issuance — is the claim inside the anchored
prefix or after it? Unspecified. Fix: anchor record signed by a key
outside DB (or commit to public repo with branch protection stated as
trust-root item DF-021.2(f) — currently anchor *location* is listed,
its integrity mechanism is not); snapshot digest ledgered as event
before use; claim issuance for live categories anchors *including*
the claim event and claim record cites `anchored_through_seq >= seq`
or is labelled unanchored in coverage.

### P0-10. Freshness is forgeable and `valid_until` is undefined
DF-002 rule 5: freshness from producer-claimed `observed_at`;
`recorded_at` only triggers import capability after 24h gap. A
producer recording old observations with `observed_at = now` is
indistinguishable from fresh evidence — the 24h live window (DF-003)
is producer-asserted. DF-001 `valid_until` "derived from category
freshness" — formula never given: `issued_at + freshness` lets
nearly-stale evidence mint a full new window; correct is
`min over slot evidence (observed_at + freshness)`. `claim.verify`
`stale` semantics (DF-004) vs `valid_until` vs category freshness at
re-verify `now` are three overlapping definitions. Fix: freshness
age = `now - max(observed_at, recorded_at - import_allowance)`… or
simpler and honest: for live kinds, age from `recorded_at` unless
evidence carries a provider timestamp inside readback digest;
`valid_until = min(observed_at)+freshness` normative; one stale
definition. Contracts §4/§5.2 has the same hole (window relative to
what is unstated).

### P0-11. Scope fields the verifier never checks
DF-004 checks label == category label and fleet counts. It does not
check: `scope.environment` vs category/slot environments (a
`packaging` claim with `environment: "production"` passes);
`coverage` string for non-fleet categories (arbitrary text rendered
everywhere, INV-F3 surface); `exclusions: []` on `packaging` (DF-003
rule 2 description rendering helps, but claim-level exclusions may be
empty while statement says "live in production" — DF-001 rule 1
explicitly refuses prose checks, yet statement is rendered to humans;
a lying statement beside a correct label is still a false-green
vector for the reader). Fix: environment derived from category, not
free; coverage generated from subject fields per category (fleet
already is); category-mandated exclusions merged into every claim of
that category at issuance (cannot be []); statement either dropped
from projections or linted against banned scope words
(`live|production|deployed|verified` when label is not `*-live`) —
display-only cannot mean consequence-free.

### P0-12. Category-definition validation does not enforce INV-F2 generally
DF-003 rule 5 bans a `*-live` category whose slot is satisfiable by
`local-suite` alone. Loopholes: slot kinds `[local-suite,
consumer-readback]` — local-suite alone *does* satisfy it, wording
ambiguous; live category requiring only `sbom` + `human-review`, or
`invariant-run` + `ledger-replay`, or synthetic `actions-run` — all
local/producer-controlled, none banned. Rule bans one kind, not the
property. Fix: kind classification table (local / live / attestation)
in DF-002 is already half-written (rule 1); rule 5 becomes: every
slot of a `*-live` category must require ≥1 live kind, and no slot
may list a local kind as an alternative to a live kind. Also
`actions-run` liveness (DF-002 rule 1: synthetic dispatch by producer)
is not operationalized — which `event` values, compared against which
identity field? Contracts §4 `allowed_events` + `pull_request`
restriction is the missing mechanism; ADR dropped it.

### P0-13. Two kernels: contracts ≠ ADR-01 (full divergence in §2)
Not just scope labels. Evidence kinds, verdicts, subjects, identity,
registry functions, error codes, idempotency obligation, human gates,
event kinds, state machines, hash construction all differ. A builder
given both files builds whichever they read last. One must be declared
superseded/regenerated before approval — approving "the ADR set"
while contracts stands is approving ambiguity. r4 harmonization §0
named three false harmonies; §2 below is the complete list for the
truth kernel specifically.

### P0-14. `human-review` / identity-requirement vocabulary is undefined
DF-003 slots carry `identity_requirements: string[]` with examples
(`"github:authenticated"`, `"human:named"`); the v1 table never lists
them per slot, and DF-004 never defines evaluation. AT-003.3
(agent-authored human-review rejected) and NT-20/NT-23/NT-48 depend on
this undefined mechanism. Who is the reviewer vs producer vs identity
actor in a `human-review` record (DF-002 detail has `reviewer`, record
has `producer` + `identity` — equality constraints unstated)? Fix:
closed requirement vocabulary + evaluation table + reviewer ==
identity.actor == producer.actor for human-review; list requirements
in the category table itself.

### P0-15. Self-grant and grant-scope holes
DF-006 rule 6: grants are rows; no ban on self-grant, no ban on
granting beyond grantor's scope (contracts DF-CAP-002 has both; ADR
lost them), grant `scope` JSON shape per capability undefined
(`{repos?, categories?}` example only) — NT-25 (repo:a grant used for
repo:b) needs scope semantics per capability to be testable.
`capabilities.human_only` (DF-015) duplicates `FunctionDef.human_only`
(DF-013) with no precedence rule. A `capability.admin` holder (human)
can grant themselves `category.define` + `claim.issue` + redefine
proof — human-gated, yes, but under reused GitHub identity (DF-006
rule 4) "human" is a credential an agent may be holding. Fix: import
DF-CAP-002, per-capability scope schema registry, one human_only
source, grant events carry scope digest.

---

## 2. Harmonization — complete divergence table (ADR-01 vs contracts)

Recommendation throughout: **ADR-01 model wins, contracts regenerated
from it**, except where contracts is stricter (marked † — keep
contracts rule, amend ADR).

| # | Aspect | ADR-01 | contracts | Fix |
|---|---|---|---|---|
| H1 | Scope | 5 labels + structured scope (DF-001) | binary `packaging-only\|live` (§2, §5.2) | ADR wins; binary deleted everywhere incl. examples §14 |
| H2 | Subject | 7-variant union (DF-001) | repo+head+tree+digests only (§1) | ADR wins; slop seam needs artifact subject (r4 C6) |
| H3 | Categories | `kernel` 7d, `packaging` 30d, live 24h (DF-003) | `kernel-internal` 30d, all else 7d (§4) | §3.3 table; one name: `kernel` |
| H4 | Category shape | slots: kinds alternatives ×count ×env ×distinct ×identity-req | `required_kinds` + `any_of_kinds` + flags (§4) | ADR slots; import †`allowed_events`, †`requires_sbom_clean` as slot/detail checks |
| H5 | `packaging` proof | local-suite + sbom | actions-run + sbom + (registry\|consumer), readback req. | Decide (§3.3): contracts version proves more; ADR version is issuable pre-CI. Cannot keep both meanings |
| H6 | `governed-e2e` proof | consumer + github readback + human-review | actions-run + human-review (no consumer!) | ADR wins; contracts row is weaker than its label |
| H7 | `web-ux` proof | browser + human-review (Patrik screen) | browser + (registry\|consumer), **no human** | ADR wins; contracts violates locked quality rule |
| H8 | `fleet` proof | consumer + github readback | consumer + fleet-reconcile | ADR + fleet-reconcile as the counts source; define which record's counts verifier trusts (P0-5/DF-004 step 5 currently trusts readback detail) |
| H9 | Evidence kinds | 10, incl. `github-readback` (DF-002) | 11, incl. `slop-verify`, `fleet-reconcile`, no `github-readback` (§2) | Union, with `slop-verify` reserved-satisfies-nothing until seam gate (r4 C6); `fleet-reconcile` detail shape defined |
| H10 | Verdict | pass/fail/**inconclusive** | pass/fail only; skipped = no record (§5.1) | ADR wins (honest non-result); contracts rule †pass⇒conclusion success imported (P0-5) |
| H11 | Evidence detail | typed union per kind; `log_digest` nullable | no detail union; `log_digest` required; `gaps[]` | ADR union + †`gaps` semantics folded into detail consistency (P0-5); log_digest required except human-review (state it) |
| H12 | Readback required | DB check: consumer+github (DF-015); rule text: `*-readback` | consumer+registry (§5.1) | One list: consumer, github, registry; DB check = verifier list = DF-002 rule, generated from one table |
| H13 | Identity | snapshot: credential_ref, observed_scopes, delegation, degraded computed (DF-006) | `{actor_id, app_id?, auth, permissions, degraded}` (§1) | ADR wins; contracts identity cannot express NT-18/21/22 |
| H14 | Actor kinds | human/agent/app/system/**model** | no model (§1) | ADR wins (local-only executor) |
| H15 | Independence | issuer vs every producer, 3 distinctness (DF-007) | `min_independent` = count of evidence with issuer≠claim issuer (§4) | ADR wins; contracts count lets one producer fill the minimum with many records |
| H16 | Hash | RFC 8785 JCS + NFC-reject + domain prefixes (DF-016, DF-008) | homebrew canonical, generic `*_hash` removal, no domains (§0.3) | §3.1; contracts §0.3 rewritten, "[shared with slop]" claim deleted until true |
| H17 | Ledger digest | domain‖seq‖prev‖kind‖ver‖canonical(subset) — identity unhashed (DF-008) | `sha256(prev‖canonical(event−digest))`, prev=null genesis (§6) | §3.4: canonical(full−digest) + domain; genesis prev = zeros, seq from 1 |
| H18 | Event kinds | 44 kinds incl. genesis/anchored/rejected/snapshot (DF-008) | ~36, incl. `function.called`, `run.timed_out/cap_hit/escape_blocked`; no genesis/anchor/rejected (§6) | One registry; `function.called` restricted per r4 C5 (not every call — contracts §6 vs its own §9.2 query rows `—`); cap/escape naming unified with DF-005 NT-38/47 |
| H19 | Registry fns | category.define, policy.update, cap_policy.update, ledger.head, registry.describe, category.list (DF-013) | categories.get only; no define/policy (governed change instead §4) (§9.2) | ADR set; contracts cannot define categories or update policy at all |
| H20 | Exposure | gui/cli/tui/mcp/api/webhook/**worker** booleans (DF-013) | cli/api/mcp/tui/**panel**/webhook (§9.1) | One surface list; panel=gui projection, worker is a client not a surface (DF-014) — decide and freeze |
| H21 | Human gate | `claim.issue` not human-only; policy may require (DF-013) | `claim.issue` human-gated for live scope (§9.1) | Resolve with P0-4; one rule, in trust policy, not both places |
| H22 | Capability field | singular `capability` per function (DF-013) | `capabilities_required[]` (§9.1) | ADR singular + scope; or list — pick one, NT-40/41 fixtures depend on it |
| H23 | Idempotency | key accepted (optional), global unique in events (DF-018/015) | required for actions (§9.3) | †Required for actions; scope = (actor, function, key), not global (P1-3) |
| H24 | Errors | `SCREAMING_SNAKE` finding+error codes, no exit codes (DF-004/018) | `DF-AREA-NNN` + exit codes 0–6 (§12) | One code system + mapping table; NT fixtures cite ADR codes, CLI needs contracts exit codes. Recommend DF-* as wire code, finding code as field — but pick before fixtures are written |
| H25 | Machines | task blocked→queued, failed terminal, no dropped; question deferred terminal (DF-011) | blocked→ready\|dropped; deferred→? (§10) | §4 P1-6; one table |
| H26 | Claim record | statement, scope struct, producer_refs, verifier digest, policy_version, valid_until (DF-001) | gaps, identity, content_hash; no statement/verifier/policy/valid_until (§5.2) | ADR + †gaps rendered (derived from evidence detail) |
| H27 | IDs | UUIDv7 daemon-generated, client IDs rejected (DF-016) | UUID any, `gen_random_uuid()` (§0.2) | ADR wins |
| H28 | Versioning | schema_version int per record; category/policy versioned data | `schema:"df.x/1"` string + additive = major bump (§0.4) | Pick one envelope; both present = two truths. Recommend ADR int + document-kind field; contracts §0.4 strictness †kept |
| H29 | Replay output | projection digest + anchored_through_seq (DF-009) | "state hash" (§6) | Same thing, one name, defined per P0-8 |
| H30 | Caps | CapSet incl. parallel, network, cost_czk 0 (DF-020) | Budget: wall/tokens/retries/cost_cents (§1) | ADR wins; currency one (CZK); numbers still placeholders (r4 B1 — cap arithmetic impossible at 20 tok/s) |

---

## 3. Harmonization fixes (normative proposals)

### 3.1 Hash (fixes H16, P0-6/7)
Adopt r4 C1 with DF specifics, written into DF-016 replacing both
texts: (a) canonical JSON = RFC 8785 exactly; kernel restrictions
listed as *rejections* (duplicate keys, non-finite, floats in hashed
kernel documents — integers only, ban `1.0` ambiguity); (b) NFC:
ADR rejects non-NFC, slop annex preserves bytes — pick **reject
non-NFC at DF boundary, canonicalizer itself does no normalization**,
so shared fixture digests match slop for NFC inputs and DF simply
refuses the rest; state this in substrate annex; (c) explicit
preimage table: every digest in the kernel (`ledger event`,
`verifier report`, `verify input`, `projection`, `schema`,
`registry`, `anchor`, `content/semantic/artifact` for PRD-IR) gets a
row: domain prefix, fields included, fields excluded. Generic
`*_hash` removal (contracts §0.3) deleted — it strips nested
provenance hashes (r4 §0.1). (d) `input_digest` preimage sorts
evidence by id and excludes nothing else; AT-004.1 shuffle test then
actually passes (currently report digest varies with evidence order
via input_digest — DF-004 step order vs AT-004.1 contradiction).
(e) Shared canonicalization fixture corpus in both CIs (r4 C1).

### 3.2 Scope (fixes H1/H2, P0-11)
ADR five labels + structured scope + subject union is canonical.
Contracts §2/§5.2/§14 regenerated. Additions: `scope.environment`
derived from category (not caller-supplied); coverage generated from
subject per category; category-mandated exclusions always present;
statement lint or statement dropped from projections (P0-11).
Subject-matching rule per variant written out (deployment: URL
normalization + deployed_digest; artifact: digest decides, version
is display; fleet: manifest_digest + counts; run: head_sha).

### 3.3 Categories + freshness (fixes H3–H8, P0-10/12)
One table, strongest honest version of each row:

| Category | Label | Slots | Indep. | Freshness |
|---|---|---|---|---|
| `kernel` | local-verified | invariant-run + ledger-replay + local-suite (local) | 0 | 7d |
| `packaging` | packaging-only | local-suite (local\|ci) + sbom-clean; **description states no install/use proven** | 0 | 30d |
| `fleet` | fleet-live | consumer-readback (fleet) + github-readback (fleet) + fleet-reconcile counts | 1 | 24h |
| `governed-e2e` | governed-live | consumer-readback + github-readback + human-review (consumer) | 1* | 24h |
| `web-ux` | web-live | browser-session + human-review:Patrik (production) | 1* | 24h |

\* subject to P0-4 resolution. Contracts `packaging` (actions +
registry/consumer) is a *different, stronger* claim — if Patrik wants
it, it is `packaging` v2 or a sixth category `installable`
(label `packaging-only` still), not a silent redefinition. Freshness:
live 24h (contracts 7d is a week-old "live" claim — reject), kernel
7d (contracts 30d lets month-old negative tests certify current
commit only if subject-bound — subject binding makes 30d defensible,
but 7d forces re-run discipline; Patrik tap, either is honest if
stated), packaging 30d (digest-bound artifact). `valid_until =
min(observed_at over slot evidence) + freshness`; age computed per
P0-10 fix. Category-definition validation per P0-12 property rule.

### 3.4 Ledger (fixes H17/H18, P0-6/7/8/9)
Seq from 1, genesis `prev_digest` = 32 zero bytes (never null),
digest = `sha256("df-ledger-v1"‖0x00‖canonical(event − digest))`
with **all** other fields inside: id, seq, kind, schema_version,
actor, full identity, entity, entity_id, payload, idempotency
(actor+function+key), occurred_at, recorded_at, prev_digest.
Canonical payload bytes stored (P0-7). Payload schema per kind
closed + versioned; unknown kind/version = replay hard fail (both
docs agree). Append law: domain events + `action.rejected` for gated
attempts; queries never; `function.called` only for actions with no
domain kind (r4 C5). Anchor: signed/exported per P0-9, claim cites
anchored-through. Truncation honesty sentence in every replay report
and README (r4 A8/K10): chain proves modification/reorder, anchor
bounds truncation, neither proves producer honesty.

### 3.5 Evidence seam (fixes H9)
`slop-verify` in enum, satisfies no slot until governed category
change + NTs (r4 C6). `fleet-reconcile` detail = counts + manifest
digest; verifier compares subject counts against it, not against
consumer-readback detail alone (DF-004 step 5 currently trusts the
readback producer for both observation and counts).

---

## 4. P1 flaws

- **P1-1 Extra/failing evidence cherry-picking.** DF-004 ignores
  non-candidate evidence; a claim may list failing/stale evidence
  beside passing and still pass (contracts §5.2: all verdict=pass —
  stricter, keep †). Also same evidence record may satisfy multiple
  slots (distinctness is per-slot only). Fix: all listed evidence
  must be pass + subject-matching; slot assignment in
  `claim_evidence` must be a matching where one record fills one
  slot unless category explicitly allows sharing.
- **P1-2 Supersession unconstrained.** DF-001/012: superseding claim
  need not share category/subject with superseded; a `fleet` claim
  superseded by `packaging` reads as downgrade-or-upgrade ambiguity
  in chains; revoked claim cannot be superseded (issued-only) so
  correction path after revocation is orphan claim. Fix: supersede
  requires same subject kind + same category (version may rise);
  revoked → new claim cites `supersedes` with revocation reason
  carried, or explicitly forbids and says why.
- **P1-3 Idempotency scope + failure semantics.** Global unique key
  (DF-015) lets one actor squat another's key; rejected actions
  ledgered with key would block corrected retry; result reference
  storage undefined (DF-018 promises original result, events table
  has no result/request-digest columns). Fix: unique
  (actor_id, function, key); request digest + result entity in
  payload; only successful actions consume key, rejections recorded
  without consuming.
- **P1-4 Degraded computation gaps.** DF-006 rule 3: "credentialed
  kind" undefined (session? local-model? none+system?);
  `scopes_observed_at: null` with scopes present; delegation chain
  expiry checked but grant existence/scope of each step not;
  degraded identity issuing `packaging` (AT-006.2) while packaging
  evidence identity degraded — claim identity vs evidence identity
  degradation rules conflated. Fix: truth table per credential_kind.
- **P1-5 DB checks weaker than ADR text.** DF-015: `scope_label` and
  `subject_kind` plain text, no check vs JSONB or label enum on
  claims; `detail.kind` vs `kind` column unchecked; `events.kind`
  unchecked vs registry; `identity.actor_id` vs `actor_id` unchecked;
  readback check omits registry-install (H12). "Verified by trigger"
  is asserted for generated columns that are not generated in the
  DDL. Fix: generated columns or triggers in the actual DDL text,
  since DDL is the contract builders copy.
- **P1-6 Machine dead ends.** Question `deferred` has no exit
  (DF-011) → dependent tasks blocked forever, deferral *is*
  disappearance. Task has no `dropped`; node `implemented` cannot be
  dropped; PRD `approved -> draft` absent (correct) but node status
  under superseded PRD undefined. Contracts §10 differs (H25). Fix:
  deferred→answered/deferred-again with new trigger; one machine
  table both docs.
- **P1-7 PGlite parity overclaimed.** DF-015 roles/triggers/`FOR
  UPDATE`/`SKIP LOCKED` semantics in PGlite (single-process, role
  enforcement) are asserted identical, NT-44 tests migration
  application + schema hash only. Permission-error NTs (NT-32,
  AT-001.1, AT-015.3) may be unimplementable in PGlite mode — the
  default mode (§22 #5). Fix: spike before approval (r4 P0-7), or
  scope those NTs to server mode and downgrade PGlite claim wording.
- **P1-8 Secret scanner is pattern theatre at edges.** DF-019:
  base64/hex-encoded, split, or novel-format secrets pass; private
  repo names, PII, machine paths in coverage/statement/exclusions
  are not secret-shaped and ledger is publishable-by-design.
  Synthetic NT-43 allowlist by exact digest in scanner config is a
  bypass list waiting for reuse. Fix: state scanner limits honestly
  (defence in depth, not guarantee), field-level allowlist of what
  may contain free text at all, redaction checklist for fleet
  evidence (r4 §4.16).
- **P1-9 Registry hash leaks unexposed functions.** DF-013/014
  handshake + `registry.describe` (capability null) exposes full
  function list incl. gated writes to any client; r4 C3 flagged
  exposed-only hashing for MCP. Also dead-exposure: `tui/gui/worker:
  true` in P0 with no adapter (DF-013 default all-surfaces for
  queries) is a dead knob. Fix: exposed-set hash per surface;
  exposure true requires adapter at current phase (load error).
- **P1-10 Webhook actor + evidence trust.** DF-013 rule 5: webhook
  translates to `evidence.record` for actions-run — but who verifies
  the readback vs trusting webhook payload fields (run_id,
  conclusion)? "Triggers to read back" is one clause; the adapter
  that reads back under which credential, and NT for forged webhook,
  are absent. P2-adjacent; freeze the rule now.
- **P1-11 Bootstrap circularity residue.** DF-021: first kernel claim
  human-issued over CI evidence — but verifier, fixtures, and claim
  issuance are the system under test; coverage must say
  `self-produced evidence` (rule 3) yet AT-021.1 coverage text omits
  it. Trust root (a) "kernel source reviewed by a human" — review
  evidence kind/record for that review undefined. Fix: AT-021.1
  coverage includes self-produced label; human-review evidence for
  kernel commit required in `kernel` v1 or stated as trust-root
  assumption with no evidence.
- **P1-12 Cap numbers remain fiction.** DF-020 defaults 1800s/200k
  tok/2/2 with no hardware probe; r4 §5.19 arithmetic (36k max at
  20 tok/s) stands. P0 needs shape only — but defaults in an approved
  ADR become defaults in code. Fix: mark numbers `placeholder,
  unapproved` in DF-020/§22 #8, approval of ADR-01 explicitly does
  not approve cap numbers.

---

## 5. Negative tests to add (NT-49+, same fixture discipline as DF-005)

Verifier/input binding:
- NT-49 Category object version ≠ pinned `category_version` (weaker
  slots, same label) → `CATEGORY_VERSION_MISMATCH`.
- NT-50 Policy object version ≠ pinned `policy_version` →
  `POLICY_VERSION_MISMATCH`.
- NT-51 `producer_refs` omits an evidence producer →
  `PRODUCER_REFS_MISMATCH`; NT-52 `evidence_ids` ≠ evidence array.
- NT-53 Issuer same credential, different actor row, identity supplied
  (makes NT-18 actually runnable); NT-54 issuer in producer session
  tree via root_run_id (NT-19 runnable).
- NT-55 Detail-inconsistent pass, one per kind: tests_failed>0,
  negative_tests_failed>0, conclusion=failure, license_violations
  non-empty, replay projection_digest mismatch →
  `EVIDENCE_DETAIL_INCONSISTENT`.
- NT-56 Extra failing evidence listed beside passing →
  `EVIDENCE_VERDICT_NOT_PASS`; NT-57 one record filling two slots.
- NT-58 Scope environment=production on packaging category;
  NT-59 exclusions=[] on packaging; NT-60 statement contains "live"
  on packaging-only claim (if lint adopted).
- NT-61 Live category defined with slot kinds
  `[local-suite, consumer-readback]` → `CATEGORY_DEFINITION_INVALID`;
  NT-62 live category with only sbom+human-review slots → same.
- NT-63 `actions-run` event=`pull_request` / synthetic dispatch by
  producer for live slot → rejected (allowed_events).
- NT-64 Human-review reviewer ≠ identity actor; NT-65 web-ux review
  by non-designated human.

Freshness/time:
- NT-66 Evidence observed 23h ago, recorded now, live claim →
  valid_until = observed+24h (1h left), not issued+24h.
- NT-67 Backdated-observation forgery shape: observed=now,
  readback provider timestamp old → stale/rejected per P0-10 rule.
- NT-68 `claim.verify` after valid_until → `stale`, status still
  issued, default list excludes it.

Ledger/replay/anchor:
- NT-69 Flip identity.scopes/degraded in stored event → digest
  mismatch at seq (P0-6 regression).
- NT-70 Swap event ids between two events → mismatch.
- NT-71 Duplicate JSON keys / non-NFC / float in payload → boundary
  rejection, no event (AT-016.1 as NT).
- NT-72 Snapshot head matches, projection forged, prod restore →
  `SNAPSHOT_DIGEST_MISMATCH` without CI.
- NT-73 Truncate tail + rewrite anchor file → detected (signed
  anchor) or claim labelled unanchored.
- NT-74 Fork: second DB copy diverges after seq N, both chains valid
  → anchor/head comparison names fork, neither certifies.
- NT-75 Replay with payload schema_version lacking upcaster →
  hard fail naming seq (extends NT-30).
- NT-76 Genesis payload/trust-root mismatch (schema hash, actor set)
  → replay refusal.

Identity/capability:
- NT-77 Self-grant; NT-78 grant beyond grantor scope →
  `DF-CAP-002` equivalent.
- NT-79 Degraded truth table: each credential_kind × scopes
  null/stale/missing-timestamp on live slot.
- NT-80 Agent holding Patrik's GitHub credential issues live claim
  as "human" → identity binding rejects or claim labelled
  credential-human-not-verified-human (whichever P0-4/P0-15 decides,
  test pins it).

Machines/registry:
- NT-81 Supersede fleet claim with packaging claim → rejected.
- NT-82 Deferred question answered after trigger → allowed;
  blocked task unblocks (dead-end regression).
- NT-83 Exposure true for surface with no adapter → registry load
  error; NT-84 `registry.describe` from MCP client omits unexposed
  write functions.
- NT-85 Idempotency key reused by different actor/function → no
  collision; NT-86 rejected action retry with same key + fixed
  payload → succeeds, one success event.

---

## 6. What must change before Patrik ADR approval

Paper fixes (no Patrik decision needed — do before asking):
1. Declare ADR-01 canonical; contracts regenerated from it or marked
   superseded. Divergence table §2 closed row by row. (P0-13)
2. Verifier input binding: issuer identity/run, producer derivation,
   category/policy/evidence-id equality. (P0-1/2/3)
3. Detail-consistency table + finding code. (P0-5)
4. Ledger digest covers full event; canonical bytes stored;
   payload schemas + projection-digest spec. (P0-6/7/8)
5. Freshness/`valid_until`/stale single definitions. (P0-10)
6. Scope environment/coverage/exclusions generation; statement rule.
   (P0-11)
7. Category-definition property rule + allowed_events. (P0-12)
8. Identity-requirement vocabulary + per-slot values in table.
   (P0-14)
9. Self-grant/scope-schema/human_only single source. (P0-15)
10. Hash preimage table + input_digest ordering; §0.3 rewritten.
    (§3.1)
11. NT-49..86 added to DF-005 catalogue (or explicit deferral per
    NT with phase). Finding/error code system unified (H24).
12. Cap numbers marked unapproved placeholders. (P1-12)

Patrik taps (approval bundle, in order):
1. **Live-claim issuability (P0-4):** option (a)/(b)/(c). Blocks
   DF-003/007 text. Recommendation (c) web-ux, (a)-stated governed.
2. Scope model five labels (r4 P0-2) + category table §3.3 incl.
   `packaging` strength (H5: local proof vs install proof) and
   freshness numbers (kernel 7 vs 30d).
3. Anchor integrity: signed anchor key holder + home (DF-009/§22 #4
   upgraded from location to mechanism). (P0-9)
4. Storage mode P0 (PGlite vs server) after PGlite role/trigger
   spike (P1-7, r4 P0-7) — approval before spike approves NTs that
   may not run in default mode.
5. Designated humans beyond Patrik (§22 #3) — now load-bearing, not
   "claims wait", per P0-4.
6. Existing §22 items 6–12 unchanged (credential ref, vault, seed
   PRD, retention, Dockflow, hardware) — none block kernel approval
   except as noted.

Approval form: approve DF-001..021 **as amended by items above**, in
one bundle with the amendment list attached — not wholesale-default
approval of current text. If amendments are not yet written, the
honest approval is "direction approved, text not yet ratified, no
scaffold." Anything else repeats, at ADR level, the exact failure
the kernel exists to prevent: a label (`approved`) wider than the
evidence under it.

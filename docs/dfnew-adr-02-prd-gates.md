# darkfactory-new ADR-02 — PRD format/compiler, gates G0–G3, derivers, reconciler

Status: **proposed, design only, 2026-12-27. No build authorized by this
doc.** ADRs DF-101..DF-113, pending Patrik approval. Scope: plan phase
**P1** (PRD compiler + gates, still no code-writing agents), standing on
P0 truth machinery (claim/evidence types, ledger, identity binding,
state machines, function registry).

Sources (only inputs):
- `darkfactory-new-plan-2026-12-27.md` (P0 truth → P1 compiler/gates →
  P2 sandbox → P3 fleet/Dockflow → P4 self-host; locked decisions §1)
- `darkfactory-factory-design-2026-12-27.md` (exact Postgres schema §3,
  state machines §5, INV-F1..F12 §9)
- `darkfactory-g0-corpus-spec-2026-12-27-1746.md` (fixture corpus
  DF-G0-001..015 / DF-EV-001..110; defaults there marked UNDECIDED are
  recommendations, adopted below only where stated)

Locked, inherited, not re-decided here: containers (Docker/Podman) per
run; executor models **local-only**; reuse existing GitHub identity;
factory UI inside dashboard as Dockflow panel (Percy builds Dockflow,
coordinate-only); all surfaces (GUI/CLI/TUI/MCP/API/DB server/
workers/webhooks) from one registry, human/agent parity; budget caps
defaulted but **adjustable**; seed = factory builds itself; dashboard
expose-all does **not** transfer — **factory writes stay gated**
(default-deny, merge/publish/spend/send need explicit go); app/dashboard
first, slop is the framework layer, no mutual blocking; dates dead,
quality first; done = evidence + Patrik's screen, never prose.

Each ADR: context / decision / alternatives / consequences /
acceptance / open decision. An ADR whose acceptance has not run is a
hypothesis and must be labelled as such wherever cited (DF-112).

---

## 0. Shared conventions (binding on DF-101..DF-113)

### 0.1 Verdict algebra — identical for every gate

```ts
type GateVerdict = "pass" | "fail" | "blocked";
type Severity = "error" | "warning" | "info";

interface Finding {
  code: string;              // e.g. "g0.duplicate_id" — stable, versioned
  gate: "G0" | "G1" | "G2" | "G3";
  severity: Severity;
  node_id: string | null;    // null only for document-level findings
  span: { path: string; line: number; col: number;
          end_line: number; end_col: number } | null;
  message: string;           // names the construct, never just "invalid"
  remediation: string;       // smallest edit that clears it
  question_id: string | null; // set iff finding is answerable via dialog
}

interface GateRun {
  id: string;                // uuid
  prd_id: string;            // uuid of prd_documents row
  prd_digest: string;        // sha256 hex of canonical IR (DF-102)
  gate: "G0" | "G1" | "G2" | "G3";
  verdict: GateVerdict;
  findings: Finding[];       // sorted by (node_id, code, span) — deterministic
  counts: { error: number; warning: number; info: number;
            checks_run: number; checks_skipped: number };
  skipped: { check: string; reason: string }[];  // skip ≠ pass, enumerated
  actor: { id: string; kind: "human" | "agent" | "app" | "system";
           identity_ref: string };               // INV-F4, no silent fallback
  compiler_version: string;  // semver of compiler+gate rule set
  created_at: string;        // ISO-8601
}
```

Verdict is a pure function of the run, never stored opinion:

```
verdict(run):
  if prerequisite gate verdict != "pass"        -> "blocked"
  else if counts.error > 0                      -> "fail"
  else if open blocking questions for this gate -> "blocked"   // G2/G3, DF-107
  else if counts.checks_run == 0                -> "fail"      // vacuous green guard
  else                                          -> "pass"
```

- Prerequisite chain: G0 → G1 → G2 → G3. A gate may still *run* in
  diagnostic mode when its prerequisite failed (findings emitted where
  computable, e.g. corpus DF-G0-012 claim-vs-state), but its verdict is
  `blocked`, never `pass`. Diagnostic findings are labelled as such.
- `warning` never blocks, never disappears: warnings render on every
  projection and can only be cleared by fixing the node or by a waiver
  record `{finding_code, node_id, waived_by, reason, expires_at}`
  approved by a human. Expired waiver = finding returns.
- `blocked` is not a softer `fail` and not a pass: plan approval
  (DF-109) requires `pass` on G0–G3 for the exact `prd_digest`.
- Requesting G4–G7 in P1 (reserved in factory-design §3 enum) fails
  closed: error `gate.not_implemented`, never a synthetic pass.
- Every gate run is a ledger event (`gate.passed|failed|blocked`)
  bound to `prd_digest` + `compiler_version`. Re-running gates on a
  superseded PRD version is allowed; its verdicts apply to that digest
  only and confer nothing on the successor.

### 0.2 IDs, digests, canonical form

- Node ID grammar: `^(GOAL|ACT|PERM|REQ|SCR|CMP|FN|API|DATA|EVT|FLOW|PLG|CFG|INV|NFR|STAGE|DEC|RISK)-[0-9]{3,}$`,
  prefix must equal node `kind`. IDs immutable, never reused; a dropped
  node is tombstoned (`status: dropped` + reason), its ID stays taken
  (INV-F9).
- Digest = SHA-256 hex over canonical JSON (RFC 8785 JCS: sorted keys,
  no insignificant whitespace, numbers in shortest round-trip form).
- All timestamps ISO-8601 with offset; all durations explicit units
  (`"30s"`, `"500ms"`, never bare numbers where a unit is meant).
- Secrets are refs only: `secret_ref:NAME` where
  `NAME = ^[A-Z][A-Z0-9_]{2,}$` (INV-F11). A literal secret anywhere in
  PRD source is a G0 error (DF-103), including in prose.

---

## DF-101 — PRD format: markdown shell, typed blocks are the program

### Context
Factory thesis: PRD is a program. Old DarkFactory PRD v2 (11 SCR, 5 API,
7 FN, INV-001..009, 6 stages) carried real defects — truncated Promise
types, incomplete LiteLLM URL, broken workflow formatting — under a
"zero ambiguity" claim (corpus §1, §5.2). Prose PRDs cannot be gated;
fully structured formats (pure YAML/JSON) lose the narrative Patrik
actually writes and reviews. Absorption-11 (spec format → PRD schema)
is still open; this ADR proposes the target format it would map to.

### Decision
A PRD is a directory: `prd.md` (entry) + optional `prd/*.md`, compiled
as one document. Three layers, strictly separated:

1. **Frontmatter** (YAML, required, closed schema):

```yaml
---
prd_schema: 1
project: darkfactory-new
version: 3
status: draft            # draft | approved | superseded — source-declared
supersedes: 2            # prior version int, or null
request_refs: [REQSRC-2026-12-27-001]   # DF-111 verbatim requests
owners: [patrik]
---
```

2. **Prose** (markdown outside typed blocks): commentary only,
   **non-normative**. Prose may explain, never specify. If prose and a
   typed block disagree, the block wins and G2 raises a question about
   the disagreement (DF-105) — prose is never silently promoted to a
   requirement, and a requirement that exists only in prose does not
   exist.
3. **Typed blocks**: fenced ` ```prd ` blocks containing strict YAML
   (duplicate keys = error, unknown fields = error, no anchors/aliases,
   no implicit typing surprises: `yes/no/on/off` are strings unless the
   field schema says boolean). One node per block.

Common node envelope (all kinds, closed schema per kind):

```yaml
id: REQ-014              # required, grammar §0.2, prefix == kind
kind: REQ                # required
title: string            # required, 3..120 chars
status: draft            # draft | approved | dropped ONLY in source;
                         # implemented/verified are derived, never authored
owner: patrik            # required, actor ref
traces: [GOAL-002]       # edges, rel=traces (kind-specific rules DF-104)
depends: []              # edges, rel=depends
supersedes: null         # node_id this replaces, or null
body: |                  # normative statement, kind-specific shape below
  ...
```

Per-kind required fields beyond the envelope (exact; missing = G0
`g0.missing_field`, wrong type = `g0.type_mismatch`):

| Kind | Required fields |
|---|---|
| GOAL | `outcome: string`, `measure: {metric, target, unit}` |
| ACT | `actor_kind: human\|agent\|app\|system`, `identity_ref: string` |
| PERM | `capability: string`, `scope: object`, `granted_by: ACT-id` |
| REQ | `statement: string`, `acceptance: [INV-id \| test-spec]`, `priority: must\|should\|could` |
| SCR | `route: string`, `components: [CMP-id]`, `states: [string]` (≥1, incl. empty/error) |
| CMP | `props: object` (typed), `adjustable: [string]` (every Patrik-mentioned element listed) |
| FN | `inputs: object`, `outputs: object`, `errors: [string]`, `exposure: [gui\|cli\|tui\|mcp\|api\|db\|worker\|webhook]`, `side_effects: [string]`, `permissions: [PERM-id]` |
| API | `method`, `path`, `request: object`, `response: object`, `errors: [string]`, `auth: PERM-id\|public` |
| DATA | `entity: string`, `fields: object`, `owner: CMP\|FN-id`, `migration: string` |
| EVT | `payload: object`, `producer: FN-id`, `consumers: [FN-id]`, `schema_version: int` |
| FLOW | `steps: [{id, actor: ACT-id, action: string, next: [step-id]}]` (structured, never prose arrows) |
| PLG | `provides: [FN-id]`, `capabilities: [PERM-id]`, `entry: string` |
| CFG | `key: string`, `type: string`, `default: any`, `range: object\|null`, `adjustable_by: ACT-id` |
| INV | `statement: string`, `verification: {kind: test\|invariant-run\|inspection, ref: string}` |
| NFR | `metric: string`, `bound: {op: "<="\|">="\|"==", value: number, unit: string}`, `verification: {...}` as INV |
| STAGE | `includes: [node-id]`, `exit_claim_category: string` |
| DEC | `question_ref: string\|null`, `chosen: string`, `alternatives: [string]`, `decided_by: ACT-id` |
| RISK | `likelihood: low\|med\|high`, `impact: low\|med\|high`, `mitigation: string`, `owner: ACT-id` |

Example (complete, would pass G0):

````markdown
```prd
id: FN-007
kind: FN
title: Run gate on compiled PRD
status: draft
owner: patrik
traces: [REQ-014]
inputs:
  prd_digest: {type: sha256hex}
  gate: {type: enum, values: [G0, G1, G2, G3]}
outputs:
  gate_run: {type: ref, to: DATA-003}
errors: [gate.not_implemented, prd.not_found, identity.degraded]
exposure: [gui, cli, mcp, api]
side_effects: [ledger.append]
permissions: [PERM-002]
```
````

Includes: `prd.md` may include sibling files via frontmatter
`includes: [prd/gates.md]`; include graph must be acyclic, every
included file hashed into the document digest. No remote includes, no
environment interpolation, no templating in P1 — what you read is what
compiles.

### Alternatives
- **Pure prose + LLM extraction**: rejected — extraction is a proposal,
  not a compile; ambiguity becomes invisible exactly where G2 must see
  it. (Local model may *draft* typed blocks; a human approves them as
  source. Drafting ≠ compiling.)
- **Pure YAML/JSON document**: rejected — loses reviewable narrative,
  hostile to hand-authoring the seed PRD; diffs unreadable at maturita.
- **Custom DSL now**: rejected — that is slop/framework layer, later;
  P1 must not block on it (plan §4 sequencing guard).
- **Frontmatter-only nodes (one file per node)**: rejected — 100+ file
  PRDs fragment review; blocks-in-markdown keeps one readable artifact.

### Consequences
- Authoring cost is real: every normative statement needs a block.
  Mitigated by derivers/templates (DF-108) and clarification dialogs
  that propose the block edit (DF-107), never by loosening the format.
- Prose/block disagreement becomes a first-class, gateable event.
- Corpus A3 typed blocks map 1:1 onto kinds; A2 defects become G0
  fixtures verbatim (DF-103 acceptance).

### Acceptance
- Golden corpus DF-G0-100/101 compiles; each A2 defect excerpt fails G0
  with span-accurate finding (DF-103).
- A PRD whose only statement of a requirement is prose compiles to IR
  with **no** corresponding node, and G1 reports the uncovered GOAL —
  prose promotion is demonstrably absent.
- Unknown field / duplicate YAML key / `status: verified` in source
  each fail G0 (closed schema; verified is derived, corpus DF-G0-014).

### Open decision
Absorption-11: does old DarkFactory spec format map into this format
(option A) or stay separate behind an adapter (option B)? This ADR is
written for A; B changes only the importer, not DF-102..DF-113.
Patrik decides; blocks corpus capture C-5, not P1 design.

---

## DF-102 — Compiler and IR: pure, deterministic, two hashes

### Context
IR is the contract every later stage trusts: gates judge it, derivers
expand it, reconciler diffs against it, tasks trace to it. INV-F12:
same input → byte-identical output. Slop alignment adds the
semantic-vs-artifact hash distinction; factory design §3 fixes the
Postgres landing tables (`prd_documents/nodes/edges`).

### Decision
Compiler is a **pure function**: `compile(source_bytes, compiler_version)
→ {ir, diagnostics}`. No model calls, no network, no clock, no
filesystem beyond the declared include set, no environment reads.
Kernel rule from factory design §1 holds: models propose, compiler
decides.

Pipeline, each stage total and fail-closed:

```
lex/parse markdown → extract frontmatter + prd blocks (spans kept)
→ strict YAML parse per block → envelope + per-kind schema validation
→ reference resolution (in-document + pinned external refs)
→ edge construction (traces/acceptance/depends/exposes/constrains/supersedes)
→ canonical IR emission (sorted nodes, sorted edges, sorted keys)
```

IR shape (canonical JSON; this exact object is what gets hashed):

```json
{
  "ir_schema": 1,
  "project": "darkfactory-new",
  "prd_version": 3,
  "source_digest": "<sha256 of concatenated source files, path-sorted>",
  "compiler_version": "0.1.0",
  "nodes": [
    {"id": "REQ-014", "kind": "REQ", "status": "draft", "owner": "patrik",
     "title": "...", "body": { "...": "kind fields verbatim, canonicalized" },
     "span": {"path": "prd.md", "line": 41, "col": 1, "end_line": 58, "end_col": 4}}
  ],
  "edges": [
    {"from": "REQ-014", "to": "GOAL-002", "rel": "traces"}
  ],
  "request_refs": ["REQSRC-2026-12-27-001"]
}
```

Two hashes, never conflated:
- **`semantic_digest`** = sha256 of IR with `span`, `compiler_version`,
  and formatting removed. Identifies *what the PRD says*. Gate verdicts,
  plan approval, and task traceability bind to this.
- **`artifact_digest`** = sha256 of full IR as emitted. Identifies *this
  compilation*. Recompiling unchanged source with a newer compiler may
  change artifact_digest; if semantic_digest changes, that is a
  compiler-semantics change and must ship with a changelog entry +
  corpus re-run, or it is a bug.

Persistence: IR lands in `prd_documents` (version, source_digest,
schema_version, status) + `prd_nodes` (node_id, kind, status, owner,
source_loc, body JSONB, supersedes) + `prd_edges` exactly as factory
design §3. Postgres 17 canonical, PGlite embedded local, same SQL.
One daemon owns the DB (single-writer ledger); GUI/CLI/TUI/MCP are
clients; schema-hash handshake on connect, mismatch = refusal naming
both hashes (plan §3).

Determinism rules: nodes sorted by `id`, edges by `(from,to,rel)`,
object keys JCS-sorted, floats rejected in normative fields unless the
field schema declares a decimal string (no binary-float drift in
bounds), string normalization = NFC, line endings normalized to LF
before hashing (recorded in source_digest inputs).

### Alternatives
- **IR as in-memory objects only, recompile on demand**: rejected —
  gates/tasks/claims must bind to a stored, hashable artifact;
  recompilation under a newer compiler would silently rebind history.
- **Single hash**: rejected — formatting-only edits would invalidate
  gate verdicts and plan approvals (churn), or semantic edits would
  hide inside formatting tolerance (false green). Two hashes separate
  the concerns.
- **Model-assisted compile (LLM normalizes prose into nodes)**:
  rejected for the compile step (see DF-101); allowed only as a
  drafting aid whose output is human-approved source.

### Consequences
- Every downstream record (gate run, question, plan, task, diff, claim)
  carries `semantic_digest`; "which PRD did this approve?" is always
  answerable exactly.
- Compiler upgrades are auditable events, not silent drift.
- IR is inspectable JSON — maturita-defensible, diffable, no binary
  opacity.

### Acceptance
- Same source compiled twice (fresh process, fresh DB) → byte-identical
  IR, equal semantic + artifact digests (corpus DF-G0-100).
- Whitespace/prose-only edit → semantic_digest unchanged, artifact
  digest changed, prior gate verdicts still bind.
- One-character change inside a typed block → semantic_digest changes;
  prior plan approval does not transfer (DF-109).
- Ledger replay on fresh DB reconstructs `prd_documents/nodes/edges`
  for the seed PRD (P0 gate, plan §2).

### Open decision
Seed PRD scope (plan §9 Q4): P0–P1 exact with later phases as STAGE
nodes (recommended there) vs P0–P3 aspirational. Affects first IR
content, not this ADR's mechanics. Patrik decides before P1 gate.

---

## DF-103 — Gate G0, well-formedness: exact pass/fail

### Context
G0 is the syntactic floor: if G0 passes a truncated type or a literal
secret, every later gate is theatre. Corpus §5.2 fixes the known-bad
set; corpus default boundary (syntax/reference/secret = G0) is adopted.

### Decision
G0 checks (each emits `error` unless marked warning; `checks_run`
counts checks actually executed, skips enumerated with reason):

| Code | Check | Fail condition |
|---|---|---|
| `g0.encoding` | UTF-8, LF-normalizable | invalid UTF-8 anywhere in include set |
| `g0.frontmatter` | present, closed schema, `prd_schema` supported | missing/unknown field/unsupported version |
| `g0.include_cycle` | include graph acyclic, all files present | cycle or missing file (never partial compile) |
| `g0.block_yaml` | strict YAML per block | parse error, duplicate key, anchor/alias use |
| `g0.unknown_field` | closed per-kind schema | any field not in DF-101 table |
| `g0.missing_field` | required fields present | absent or null where required |
| `g0.type_mismatch` | field types/enums/ranges | wrong type, enum outside set, number outside declared range |
| `g0.id_grammar` | ID regex + prefix == kind | malformed ID or prefix/kind mismatch |
| `g0.duplicate_id` | node IDs unique per document | duplicate (corpus DF-G0-004) |
| `g0.dangling_ref` | every referenced ID resolves in-doc or pinned external | unresolvable ref (DF-G0-005) |
| `g0.type_ref` | type expressions complete + resolvable | truncated/unknown type, e.g. verbatim A2 Promise defect (DF-G0-001) |
| `g0.url` | URLs absolute, parseable, https or declared placeholder | incomplete/broken URL, e.g. A2 LiteLLM defect (DF-G0-002) |
| `g0.flow_structure` | FLOW steps structured, step refs resolve, no orphan step | prose-arrow flow / broken formatting (DF-G0-003) |
| `g0.literal_secret` | no literal secrets; `secret_ref:NAME` only | secret-pattern match in blocks **or prose** (DF-G0-006) |
| `g0.cfg_range` | CFG default within declared range/type | out-of-range or unknown leaf (DF-G0-011) |
| `g0.size_cap` | document/node count within adjustable caps | cap exceeded → fail naming cap; **never truncate** |
| `g0.authored_status` | source status ∈ draft/approved/dropped | `implemented`/`verified` authored in source (DF-G0-014) |
| `g0.empty_prd` | ≥1 node, ≥1 GOAL | zero nodes or zero GOALs (vacuous-document guard) |
| `g0.title_quality` | warning only | title <3 chars or duplicates another node's title |

**Pass** iff verdict algebra (§0.1) yields pass: zero errors,
`checks_run > 0`, no skipped check without reason. Warnings may exist
and are reported. Any single error = `fail`; there is no partial G0.

Secret scanning is pattern + entropy based with an allowlist for
`secret_ref:` and clearly-marked example placeholders
(`secret_ref:EXAMPLE_*`); a finding names the span and the pattern
class, never echoes the matched value into logs, ledger, or UI
(public repo risk R8).

### Alternatives
- **Lenient parse, warn-and-continue**: rejected — that is how A2
  defects shipped under a zero-ambiguity claim.
- **G0 merged into compiler (compile error = no IR)**: rejected —
  diagnostics need an IR-shaped home so findings, spans, and corpus
  expectations are uniform; compiler emits partial IR + diagnostics,
  G0 judges. (Unparseable YAML yields a node-less diagnostic entry,
  still span-accurate.)
- **Entropy-only secret scan**: rejected — false negatives on
  structured keys; pattern classes are enumerated and versioned with
  the compiler.

### Consequences
- G0 is boring, total, and fast; it needs no model and no network.
- Author friction on unknown fields is intentional: extending the
  schema is a versioned compiler change, not an ad-hoc field.

### Acceptance
- Corpus DF-G0-001..006, 011, 014 each fail G0 with the table's code;
  golden DF-G0-100/101 pass G0. Passing any known-bad fixture =
  gate failure, reported as such.
- Planted literal secret in prose fails G0 and the value appears in no
  log/ledger/UI projection (grep-verified in test).

### Open decision
Cap defaults for `g0.size_cap` (document bytes, node count) — numbers
are Patrik's (plan §9 Q2 family); mechanism (adjustable, fail-not-
truncate) is decided here. Until set, caps default to generous-but-
finite and are labelled `default-unratified` in gate reports (DF-112).

---

## DF-104 — Gate G1, traceability & completeness: exact pass/fail

### Context
A well-formed PRD can still be a pile of disconnected wishes: REQs
with no acceptance, INVs nothing verifies, components nobody asked
for. G1 makes the graph honest. Corpus boundary adopted: completeness
= G1 (DF-G0-007..010, 012).

### Decision
G1 prerequisite: G0 pass (else verdict `blocked`, diagnostic findings
still emitted). Checks, all `error` unless marked:

| Code | Check | Fail condition |
|---|---|---|
| `g1.req_no_goal` | every REQ traces ≥1 GOAL | orphan REQ |
| `g1.req_no_acceptance` | every REQ `acceptance` ≥1 INV/test-spec, refs resolve | empty acceptance (DF-G0-008) |
| `g1.inv_no_verification` | every INV/NFR has `verification.kind` + resolvable `ref` | INV nothing can falsify (DF-G0-008) |
| `g1.unverifiable_claim` | INV verification is executable/inspectable, not prose | `ref` points at prose or missing artifact → error, labelled unverifiable, never passed |
| `g1.orphan_builder` | CMP/FN/API/PLG traces ≥1 REQ, or `infrastructure: true` + rationale + owner | unrequested structure (DF-G0-009) |
| `g1.fn_no_errors` | FN/API `errors` non-empty or explicit `errors: []` + `infallible_rationale` | silent error surface (DF-G0-010) |
| `g1.fn_no_exposure` | FN `exposure` declared; exposed FN has PERM per write capability | undeclared surface / write without PERM (DF-G0-010) |
| `g1.scr_coverage` | SCR components resolve; SCR traces REQ; states include empty+error | screen with no requirement or no failure state |
| `g1.act_perm` | every ACT in FLOW/FN permissions exists; destructive FN (side_effects ⊇ delete/publish/spend/send) has human-gate PERM | actor/permission gap |
| `g1.stage_coverage` | every approved node in ≥1 STAGE or explicitly `deferred: {reason, revisit}` | node in no stage and not deferred |
| `g1.dec_risk_linked` | DEC/RISK trace ≥1 node they affect | floating decision/risk |
| `g1.unbound_vagueness` | measurable adjectives in REQ/INV/NFR (`fast`, `scalable`, `secure`, `soon`, …versioned lexicon) require bound field (`bound`/`measure`) | vagueness without bound (DF-G0-007) |
| `g1.claim_vs_state` | document-level claims in frontmatter/prose (`zero ambiguity`, `complete`, `verified`) contradicted by open findings | claim present while contradicting findings exist (DF-G0-012) |
| `g1.supersede_chain` | `supersedes` target exists, same kind, not itself superseded twice | broken supersession |
| `g1.dropped_reason` | `status: dropped` requires `drop_reason` + DEC ref | silent drop |
| `g1.goal_no_req` | warning | GOAL with no REQ (aspiration, labelled) |
| `g1.req_no_stage_owner` | warning | REQ owner is a group/role, not an actor |

**Pass** iff G0 pass + zero G1 errors. The vagueness lexicon is
versioned data shipped with the compiler; adding a word is a compiler
change with corpus re-run, so G1 behaviour is reproducible per
`compiler_version`.

Note the G1/G2 split for vagueness: G1 checks a bound **exists**;
whether the bound is the *right* bound, or the term admits two
readings, is G2 ambiguity (DF-105). Existence is mechanical; meaning
needs a human.

### Alternatives
- **Traceability as report, not gate**: rejected — reports get ignored;
  #2718 was a report-shaped failure. Orphans block plan approval.
- **Allow `infrastructure: true` without rationale**: rejected — it
  becomes the universal orphan-laundering flag.
- **LLM judges completeness**: rejected for verdict; a local model may
  *propose* missing links as questions (DF-107), verdict stays rule-
  based and reproducible.

### Consequences
- Seed PRD authoring must wire every node; deriver-generated
  traceability table (DF-108) makes gaps visible before G1 runs.
- `infrastructure: true` nodes are visibly second-class in every
  projection (scope labelling, DF-112).

### Acceptance
- Corpus DF-G0-007..010, 012 fail/block exactly as tabled; golden
  DF-G0-101 (SCR+API+FN+INV+STAGE cross-referenced) passes G1.
- Removing one INV from golden flips G1 to fail naming the REQ that
  lost acceptance (mutation attributable to one defect).

### Open decision
Initial vagueness lexicon contents (EN + CZ terms?) — Patrik reviews
the list once; mechanism decided. Until ratified, lexicon ships
labelled `default-unratified` and findings say so.

---

## DF-105 — Gate G2, ambiguity: questions, never silent defaults

### Context
The expensive failure is a confident app built on an ambiguous PRD
(factory design §10). G2's job is not to resolve ambiguity — it is to
make ambiguity *visible and answerable* before tasks exist. Corpus:
DF-G0-013 (ambiguous REQ / param without range / wide exposure, no
PERM note → G2 question, no silent default); volume risk G9 (question
count on full PRD unknown until run).

### Decision
G2 prerequisite: G1 pass. G2 is a deterministic rule engine over IR;
each rule either passes silently or emits a **blocking question**
(DF-107 schema). Rules:

| Code | Trigger | Question shape |
|---|---|---|
| `g2.term_two_readings` | term in ambiguity lexicon with ≥2 enumerated readings in node body context | choice among readings + "other (edit node)" |
| `g2.missing_range` | CFG numeric without `range`, or REQ quantity without unit/bound | choice of proposed ranges / score |
| `g2.missing_default` | CFG/optional input with no default and no `required: true` | choice: default value vs required |
| `g2.wide_exposure` | FN exposure includes write-capable surface (api/webhook/worker) without PERM note | noul: intended? + choice of narrowing |
| `g2.actor_unclear` | FLOW step or REQ statement with no ACT subject | choice among declared ACTs |
| `g2.optional_vs_required` | field marked optional, referenced as mandatory elsewhere | noul |
| `g2.conflicting_nodes` | two nodes assert incompatible bounds/defaults/exposure | choice: which wins (loser superseded via DEC) |
| `g2.prose_block_disagree` | prose asserts what block denies or vice versa (DF-101) | choice: fix prose / fix block |
| `g2.error_behaviour` | FN errors listed, caller-visible behaviour per error unspecified | choice per error class |
| `g2.destructive_no_confirm` | destructive side effect, no confirmation/undo statement | noul + choice of guard |
| `g2.time_unspecified` | deadline/timeout/retention mentioned without value+unit | choice of values |
| `g2.scope_unbounded` | REQ scope phrase (`all`, `everything`, `etc.`) without enumerated set | choice: enumerate / bound by STAGE |

**Pass** iff G1 pass + zero open blocking questions + zero G2 errors.
**Blocked** iff questions are open or deferred (DF-107) — blocked is
the honest state of an ambiguous PRD, and plan approval refuses it.
G2 itself emits `error` only for rule-engine inconsistencies
(e.g. question references a dropped node).

Determinism: same IR + same rule-set version → same question set,
same order (sorted by node_id, code), same question IDs
(`q_` + sha256(semantic_digest, node_id, code)[:16]). Re-running G2
after an answer recompiles the PRD (answer lands as DEC + node edit,
DF-107); questions whose trigger disappeared close as
`resolved-by-edit`, never deleted.

A local model may propose *additional* questions or reword prompts;
proposals are labelled `proposed-by: local-model:<name>`, enter as
non-blocking until a human promotes them, and can never answer,
close, or suppress a rule-generated question. Local-only constraint
holds; P1 needs no model at all.

### Alternatives
- **Defaults with warnings** ("assumed X, proceeding"): rejected —
  that is silent-default ambiguity laundering, corpus DF-G0-013's
  exact defect.
- **Ambiguity score threshold** (pass if score < T): rejected — a
  number hides *which* ambiguity; Patrik answers questions, not scores.
  (Score-type questions exist inside dialogs; gate verdict is not one.)
- **Human review instead of rules**: rejected as sole mechanism —
  unreproducible, unscalable to full-PRD volume; human answers, rules
  ask.

### Consequences
- First run over the seed/full PRD may produce many questions (G9).
  That count is recorded and reported, thresholds are not pre-tuned to
  make it look small. Batching/dedup UX is DF-107's problem, honesty
  is G2's.
- Ambiguity debt is a visible, countable queue with owners — PRD rot
  (R6) gets a leading indicator.

### Acceptance
- Corpus DF-G0-013 yields ≥1 blocking question, verdict `blocked`,
  and no default appears anywhere in IR/derived plan.
- Answering all questions → recompile → G2 `pass`; deferring one →
  verdict stays `blocked` with revisit trigger rendered.
- Two G2 runs on identical IR produce identical question IDs/order.

### Open decision
Question-volume handling if seed PRD yields >N blocking questions
(batch by node vs by rule; N itself) — decide after first real run
records the count (G9), not before. Patrik + evidence.

---

## DF-106 — Gate G3, contract completeness: definition sites or nothing

### Context
Derivers (DF-108) generate contracts at definition sites; executors
(P2) fill bodies inside declared structure. If contracts are
incomplete, agents invent structure the PRD didn't declare — a named
failure mode (factory design §10). G3 is the last gate before a task
plan may be proposed.

### Decision
G3 prerequisite: G2 pass. Checks per kind, all `error` unless marked:

| Code | Applies | Fail condition |
|---|---|---|
| `g3.fn_io_typed` | FN/API/EVT | input/output/payload field without type, or type ref unresolved |
| `g3.fn_error_contract` | FN/API | error code without `{retryable: bool, caller_action: string}` |
| `g3.fn_idempotency` | FN with side effects | no `idempotency: key\|none+rationale` declaration |
| `g3.fn_budget` | FN | no budget block `{wall_clock, tokens}` (caps adjustable, DF-109; absent ≠ unlimited) |
| `g3.fn_observability` | FN | no declared ledger event / log digest behaviour |
| `g3.perm_scope` | PERM | scope empty or wildcard (`*`) without DEC + expiry |
| `g3.data_migration` | DATA | field change vs prior version without migration + compat statement |
| `g3.api_compat` | API | breaking change vs prior version (removed field/error, narrowed type) without version bump + DEC |
| `g3.evt_versioning` | EVT | payload change without `schema_version` increment |
| `g3.cmp_adjustable` | CMP | Patrik-mentioned element not in `adjustable` list, or adjustable entry without CFG backing |
| `g3.cfg_backing` | CFG | adjustable CFG with no default/range (G2 asked; G3 verifies answer landed) |
| `g3.plg_capabilities` | PLG | provides FN whose PERM not in PLG capabilities |
| `g3.contract_weakening` | all | contract weaker than prior approved version (dropped error, widened exposure, loosened bound, removed INV) without superseding DEC + rationale |
| `g3.verification_ref` | INV/NFR/REQ acceptance | verification ref not resolvable to a runnable check or named inspection |
| `g3.secret_refs` | all | capability needing a secret without `secret_ref:` declaration |
| `g3.exposure_parity` | FN | exposure surface declared but no projection rule (registry entry missing) — warning in P1, error from P3 when all surfaces exist |

Contract comparison baseline = last **approved** PRD version's IR.
First version has no baseline: weakening checks skip, enumerated in
`skipped[]` with reason `no-baseline` (skip ≠ pass, §0.1).

**Pass** iff G2 pass + zero G3 errors. G3 pass + G0–G2 pass on the
same `semantic_digest` is the precondition for `plan.propose`
(DF-109); it is not itself plan approval — that stays a human event.

### Alternatives
- **Contracts in separate interface files, PRD references them**:
  rejected — two sources of truth drift; definition site is the PRD
  node, generated contract files are projections (DF-108).
- **G3 folded into G1**: rejected — traceability (graph shape) and
  contract completeness (node interior) fail for different reasons,
  are fixed by different edits, and maturita explanation needs the
  separation.
- **Runtime contract tests instead of G3**: rejected as substitute —
  tests verify implementation against contract; G3 verifies the
  contract exists and is complete before implementation starts. Both,
  in that order.

### Consequences
- Weakening a contract becomes a visible, DEC-requiring act — invariant
  gaming (factory design §10) has to sign its name.
- Executor prompts in P2 can be generated from G3-passed contracts
  verbatim; anything not in contract is out of `allow_write` scope.

### Acceptance
- Golden PRD passes G3; removing one FN error's `caller_action` flips
  G3 to fail naming FN + error code.
- Weakening fixture: prior approved INV bound loosened without DEC →
  `g3.contract_weakening` fail; with DEC + rationale → pass, DEC
  linked in report.
- `plan.propose` against a digest without G3 pass is refused by the
  registry function, refusal ledgered.

### Open decision
`g3.exposure_parity` warning→error promotion point (P3 surface
completion) — Patrik confirms when TUI/webhooks land; until then
warnings render on every projection, never hidden.

---

## DF-107 — Clarification dialogs: tap-answerable, answer = DEC

### Context
Patrik's dialog preference is the UX spec (plan P1 item 7): choice /
score / noul questions, tap-answerable, recommendation + consequence
shown, one blocking decision at a time, reply item last. Questions
table already in factory design §3. Dialogs live in the Dockflow
panel (P3) but the record format must work headless from P1
(CLI/API/MCP parity).

### Decision
Question record (exact; extends factory-design `questions` table):

```json
{
  "id": "q_9f2c41aa07b3d5e1",
  "prd_digest": "<semantic_digest>",
  "node_id": "CFG-004",
  "gate": "G2",
  "kind": "choice",
  "prompt": "CFG-004 max_retries has no range. Allowed range?",
  "options": [
    {"id": "r0_3", "label": "0–3", "consequence": "bounded retry, cap kill-switch reachable"},
    {"id": "r0_10", "label": "0–10", "consequence": "longer runs, higher wall-clock exposure"},
    {"id": "edit", "label": "Edit node myself", "consequence": "question stays open until recompile clears it"}
  ],
  "recommendation": "r0_3",
  "recommendation_reason": "matches per-run cap defaults; adjustable later",
  "blocking": true,
  "status": "open",
  "answer": null,
  "answered_by": null,
  "answered_at": null,
  "revisit_trigger": null,
  "proposed_by": "rule:g2.missing_range"
}
```

Answer shapes by kind, closed schemas:
- `choice`: `{"option_id": string}` (+ `"option_ids": [...]` only if
  question declares `multi: true`). Free text is not an answer; "other"
  means edit the node, then recompile.
- `score`: `{"value": number}` within declared `{min, max, step}`;
  question declares the threshold rule that consumes it
  (e.g. `"value >= 4 → require PERM note"`), evaluated mechanically.
- `noul`: `{"value": "yes" | "no" | "unknown"}`. `unknown` is an
  honest answer that keeps the question blocking; it is never coerced.

Rules:
1. **Recommendation ≠ preselection.** UI may highlight the
   recommendation; answering requires an explicit tap/act by an
   identified human actor. Timeout, dismissal, or agent action never
   answers. Agents may not answer blocking questions (independent-
   issuer spirit, INV-F5); an agent-submitted answer is refused and
   ledgered.
2. **Answer lands as DEC + edit.** Answering creates a DEC node
   (`question_ref`, `chosen`, `alternatives` = unchosen options,
   `decided_by`) and the corresponding node edit in a new PRD version;
   recompile + gate re-run closes the question as `resolved-by-edit`
   or re-asks if the trigger persists. The Q&A pair is never only in
   chat/UI state.
3. **Deferral is explicit**: `status: deferred` requires
   `revisit_trigger` (date, stage, or event) + human actor. Deferred
   blocking question ⇒ gate verdict `blocked` (DF-105), plan approval
   refused. Deferral is visible in every projection with its trigger.
4. **Batching**: questions grouped by node, then rule; UI presents one
   blocking decision at a time (reply item last), with queue counts
   `answered n/N` — partial progress reported as counts, never as
   "mostly resolved" green.
5. **Adjustability**: every dialog element (option order, grouping,
   recommendation visibility, score step) is a CFG-backed setting per
   Patrik's UI rule; settings changes are ledger events, defaults
   labelled `default-unratified` until Patrik sets them.
6. **Parity**: identical question/answer records via GUI (Dockflow
   panel), CLI (`df question.answer`), TUI, MCP, API — one registry
   function, one guard, one ledger event shape (`question.answered`).

### Alternatives
- **Chat-thread clarification**: rejected — answers evaporate, no DEC,
  no recompile trigger; exactly the memory failure Patrik forbids.
- **Model answers with human veto window**: rejected — silence becomes
  consent; violates no-silent-default (DF-105) and writes-gated.
- **Free-text answers parsed by model**: rejected for verdict path —
  prose is never parsed for state (plan P2 rule, applied from P1).

### Consequences
- Every ambiguity resolution is attributable, reversible only by
  superseding DEC, and replayable from ledger.
- Dialog UX work in Dockflow (P3) is presentation over a frozen
  record; headless P1 loses nothing.

### Acceptance
- Answer via CLI, read back identical record via API + MCP; ledger
  contains `question.asked` + `question.answered` with actor identity.
- Agent-actor answer attempt refused + ledgered; timeout leaves
  question `open`, gate `blocked`.
- Answered question's DEC appears in next PRD version IR; unchosen
  options preserved as `alternatives`.

### Open decision
Score-question default scales (e.g. 1–5 risk appetite) and whether
noul `unknown` may ever be non-blocking for warning-level questions —
Patrik sets when first real dialog batch lands; defaults labelled
unratified until then.

---

## DF-108 — Derivers: skeleton, contracts, traceability — regenerable or conflict

### Context
IR derives skeleton, contracts at definition sites, task plan,
traceability (plan P1 item 8). INV-F10: generated files regenerable;
human edit = three-way conflict, never silent overwrite. INV-F12:
derivation deterministic.

### Decision
Derivers are pure functions `derive(ir, deriver_version, target_profile)
→ DerivedSet`, same purity rules as compiler (DF-102). Four derivers
in P1:

| Deriver | Input nodes | Output |
|---|---|---|
| `skeleton` | CMP/FN/API/DATA/PLG/SCR | file tree + stub bodies with `// df:generated` header, bodies empty/TODO-typed |
| `contracts` | FN/API/EVT/DATA/INV | contract files at definition sites (types, error enums, invariant test stubs) |
| `traceability` | all edges | matrix REQ↔GOAL↔INV↔FN↔STAGE, generated, never hand-edited |
| `task-plan` | approved IR + diffs | task records (DF-109; proposed, not approved) |

Every derived file carries a header and every DerivedSet a manifest:

```json
{
  "deriver": "contracts",
  "deriver_version": "0.1.0",
  "prd_digest": "<semantic_digest>",
  "target_profile": "ts-bun",
  "files": [
    {"path": "src/gates/contract.ts",
     "node_ids": ["FN-007"],
     "content_digest": "<sha256>",
     "kind": "generated"}
  ],
  "manifest_digest": "<sha256 of canonical manifest>"
}
```

Regeneration protocol (three-way, INV-F10):
- Inputs: last-generated manifest (base), current on-disk files
  (theirs), new derivation (ours).
- File unchanged since base → overwrite with ours, silently is fine
  (it is generated).
- File changed since base **and** ours differs from base → conflict
  record `{path, base_digest, disk_digest, derived_digest, node_ids}`,
  file left untouched, derivation of that file blocked, other files
  proceed (per-unit fail-closed, INV-F8). Resolution is human: edit
  PRD, accept disk version as hand-owned (file reclassified
  `hand-owned`, deriver stops touching it, reclassification ledgered),
  or discard disk edit explicitly.
- File deleted since base → regenerated, deletion noted in report
  (deletion of generated file is not a decision the system honours
  silently; hand-owned reclassification is the way to keep it gone).

Skeleton stubs are labelled `scope: skeleton-only` (DF-112): a stub
compiling is not a feature existing, and no claim category accepts
skeleton evidence. Derivers emit slop definitions only once slop L2
exists (plan §4 seam 2); P1 target profile is plain TS/Bun.

### Alternatives
- **Generate once, then hand-own everything**: rejected — PRD edits
  stop propagating; rot (R6) by design.
- **Overwrite always, git is the safety net**: rejected — silent
  overwrite of human edits violates never-lose-data; conflict must be
  explicit before loss, not recoverable after.
- **Derive into DB only, no files**: rejected — executors and humans
  work in repos; files are the interface, manifest is the truth about
  them.

### Consequences
- Generated-vs-hand-owned is a per-file, ledgered fact; reconciler
  (DF-110) reads it instead of guessing.
- Deriver version bumps produce reviewable manifest diffs, not mystery
  churn.

### Acceptance
- Derive twice from same IR → identical manifest_digest.
- Hand-edit a generated file, change its PRD node, re-derive →
  conflict record, disk file byte-unchanged, sibling files updated.
- Traceability matrix regenerated after node drop shows tombstone,
  not absence (IDs never reused, INV-F9).

### Open decision
Target profiles beyond `ts-bun` (Rust kernel later, slop ejection
P5+) — explicitly not P1; profile list is Patrik-gated per addition.

---

## DF-109 — Task decomposition: least-privilege tasks, human-approved plan

### Context
Task plan is where PRD becomes work agents may later execute (P2).
Plan P1 gate: derived plan a human reviews and approves. Writes stay
gated; caps defaulted-but-adjustable; seed PRD is the first plan's
subject.

### Decision
Decomposition is deterministic derivation (DF-108 `task-plan`) from
G0–G3-passed IR + open reconciler diffs (DF-110), producing a
**proposed** plan. Approval is a separate human ledger event
(`plan.approved`) binding `plan_digest` + `semantic_digest`; any PRD
semantic change supersedes the plan (approval does not transfer).
r6 binding (ADR-03 R6-1/R6-4/R6-7): `plan_digest` covers every
task's `task_digest`; task shape ≡ manifest shape for
`allow_read/allow_write/verification.argv/caps` (one `Caps`
schema, no separate `budget`); `allow_read` is mandatory and
least-privilege like `allow_write` (absent = derivation error,
whole-tree read only via `fs.read_tree`, never fleet/consumer);
approval records its ledger seq, which admission verifies while
recomputing the manifest from the approved task — approval of a
plan never approves a widened manifest. Human approval is
authenticated + digest-bound confirm (ADR-03 R6-5), never an
asserted `actor_id`, never via MCP in P0–P2.

Task record (exact; extends factory-design `tasks` table):

```json
{
  "id": "task_01J...",
  "plan_id": "plan_...",
  "node_ids": ["FN-007", "INV-003"],
  "title": "Implement gate.run contract body",
  "kind": "implement",
  "allow_write": ["src/gates/run.ts", "src/gates/run.test.ts"],
  "allow_read": ["src/gates/**", "prd/**"],
  "depends_on": ["task_01H..."],
  "verification": {
    "argv": [["bun", "test", "src/gates/run.test.ts"]],
    "invariants": ["INV-003"],
    "evidence_kinds": ["local-suite"],
    "claim_category": "packaging"
  },
  "caps": {"wall_clock_s": 1800, "model_tokens_in": 400000,
           "model_tokens_out": 30000, "model_calls": 200,
           "tool_calls": 500, "cpu_cores": 4, "cpu_seconds": 7200,
           "memory_mb": 8192, "scratch_mb": 2048,
           "worktree_growth_mb": 200, "output_bytes": 52428800,
           "pids": 256, "network_bytes": 0, "inodes": 10000,
           "disk_io_bytes": 1073741824, "retries": 2,
           "caps_source": "default-unratified"},
  "scope_label": "packaging-only",
  "status": "queued"
}
```

Decomposition rules:
1. **Coverage**: every approved REQ/INV in the plan's STAGEs maps to
   ≥1 task, or is listed in plan `exclusions[]` with reason + DEC ref.
   Unmapped + unexcluded = plan derivation error, not a smaller plan.
2. **No orphan tasks**: every task traces ≥1 node_id; infrastructure
   tasks trace their `infrastructure: true` node + rationale.
3. **Least-privilege `allow_write`**: explicit file paths derived from
   skeleton manifest node→file mapping; globs allowed only as
   `dir/**` where the node owns the whole directory, never repo-root
   `**`, never paths outside the project repo. Widening `allow_write`
   is a plan edit requiring re-approval.
4. **DAG**: `depends_on` from IR `depends` edges + file-overlap
   serialization (two tasks writing same file are ordered, never
   parallel). Cycle = derivation error naming the cycle.
5. **Verification block mandatory**: ≥1 argv entry (no shell
   strings, ADR-03 R6-3) or invariant ref,
   `evidence_kinds` from the claim category table (DF-113), exit-0-
   empty-diff = failure inherited from old DarkFactory (P2 enforces;
   P1 declares).
6. **Caps**: every task carries the full ADR-03 `Caps` object
   (identical schema in task and manifest, r6). Defaults are
   adjustable CFG values; until Patrik ratifies numbers (plan
   §9 Q2, after S2.1 probe) they render `default-unratified`
   everywhere and block P2 entry. Absent caps = derivation error
   (unlimited is unrepresentable); arithmetic consistency
   (`tokens_out ≤ wall_clock_s × probe_tok_s` etc.) is checked
   at derivation and admission (ADR-03 R6-7).
7. **Sizing**: task touching >N files or >M node_ids is split by
   node boundary or flagged `oversize` for human split; N/M are
   adjustable caps, same labelling rule.
8. **State machine** per factory design §5: queued → ready (deps
   done) → running → done (verification evidence) | failed | blocked;
   done is terminal, reopen = new task superseding.

Plan record: `{id, prd_digest, version, status: proposed|approved|
superseded, tasks[], exclusions[], derived_from: {manifest_digest,
diff_ids[]}, approved_by, approved_at}`. Approval UI is Dockflow
panel (P3) over the same registry function available headless in P1.

### Alternatives
- **Model-planned decomposition as source of truth**: rejected —
  planner proposals may *suggest* splits/merges as questions
  (DF-107); derived plan stays deterministic and reviewable.
  (Local-only model, proposal-labelled, human decides.)
- **One task per REQ, always**: rejected — file-overlap and contract/
  body splits make it both too coarse and too coupled; node-boundary
  derivation with sizing caps is the rule.
- **Approval implicit in gate pass**: rejected — gates judge the PRD,
  human approves the work; separate events, separate accountability.

### Consequences
- P2 executor receives tasks whose blast radius (`allow_write`),
  proof (`verification`), and cost ceiling (`budget`) are declared
  before any agent runs.
- Plan diffs between versions are exact (task-level), so re-approval
  review is proportional to change.

### Acceptance
- Seed PRD (P0–P1 scope) → G0–G3 pass → derived plan → human approval
  recorded; this is the P1→P2 gate artifact (plan §2).
- Mutation: delete a REQ's task mapping → derivation error naming
  REQ; introduce dependency cycle → error naming cycle; widen
  `allow_write` post-approval → plan superseded, approval void.
- Coverage report renders `mapped n/N` with exclusions listed —
  never binary "plan complete" (DF-112).

### Open decision
Cap numbers (wall-clock/tokens/retries, sizing N/M) — Patrik, plan
§9 Q2. Mechanism + unratified labelling decided here; P2 entry is
blocked on ratified caps, P1 is not.

---

## DF-110 — Reconciler: read-only diff, earns trust before repair

### Context
PRD rot (R6) and false status both come from IR and reality drifting
apart unobserved. Plan P1 item 9: reconciler read-only first; P1 gate
includes a truthful diff against old DarkFactory (with #2718/#2727 as
known drift). Corpus DF-G0-015: undeclared extra / missing /
weakened-contract drift set reported, writes nothing.

### Decision
Reconciler is a pure read: `reconcile(ir, repo_snapshot, manifests)
→ Diff[]`. It holds **no write capability** — enforced by capability
registry (the `reconcile.run` function is granted no `git.write` /
`fs.write` capability; attempting repair through it is a capability
refusal, ledgered). Repair is a separate, later, human-approved plan
(DF-109 tasks), never a reconciler side effect.

Repo snapshot identity is explicit and pinned:
`{repo, head_sha, tree_sha, captured_at, capture_mode: live|local|mock}`.
Diffs against a `mock` snapshot are labelled mock-scoped (DF-112) and
cannot support live claims.

Diff record (exact; extends factory-design `diffs` table):

```json
{
  "id": "diff_...",
  "project_id": "...",
  "prd_digest": "<semantic_digest>",
  "snapshot": {"repo": "marius-patrik/darkfactory-new",
               "head_sha": "...", "tree_sha": "...",
               "capture_mode": "live"},
  "kind": "drift",
  "node_id": "FN-007",
  "path": "src/gates/run.ts",
  "detail": {"expected_digest": "...", "actual_digest": "...",
             "classification_reason": "generated file modified since manifest base"},
  "status": "open",
  "first_seen_at": "...", "last_seen_at": "..."
}
```

Classification, exact and precedence-ordered (first match wins):
1. `unverifiable` — snapshot unreadable, path inaccessible, binary
   without declared hash rule, or capture_mode insufficient for the
   check. Reason mandatory. Unverifiable is a finding, never a pass.
2. `missing` — IR/manifest expects file/node/contract, snapshot lacks it.
3. `extra` — snapshot has file/surface no node or manifest declares
   (hand-owned reclassifications excluded, they are declared).
4. `drift` — present both sides, content/contract differs from
   derived expectation (incl. weakened contract vs IR, hand-edited
   generated file, hand-edited `verified` status).
5. `stale` — matches an older PRD version/manifest, not current
   `semantic_digest` (age = versions behind, rendered).

Report shape: counts per kind + `converged: n/N` over checked units +
diff list sorted by (kind, node_id, path). Binary "in sync" is
unrepresentable unless `n == N` and `unverifiable == 0`, and even
then the counts render. Diff age escalation: open diff older than
adjustable threshold raises severity in projections and appears in
the Dockflow panel queue; age never auto-resolves a diff.
Resolution statuses (`accepted|repaired|ignored`) are human ledger
events with reason; `ignored` requires expiry.

### Alternatives
- **Reconciler with auto-repair**: rejected for P1 — repair before
  trust repeats fleet-script history; read-only earns the right.
  (P3 fleet reconcile keeps per-repo isolation + `n/N`, plan §2.)
- **Diff by timestamps**: rejected — digests or it didn't happen;
  mtimes lie across machines.
- **LLM-judged drift**: rejected for classification; model may
  summarize a diff for display, labelled as summary, counts unchanged.

### Consequences
- Old DarkFactory diff becomes maturita evidence: known drift
  (#2718 claim scope, #2727 fleet state) appears as records, not
  anecdotes.
- Self-hosting (P4) work queue = reconciler diff vs own PRD; rot is
  visible as queue length.

### Acceptance
- Corpus DF-G0-015 drift set: all three kinds reported, zero writes
  (repo tree digest identical before/after, capability refusal tested
  on attempted write).
- Reconcile against old DarkFactory snapshot produces diff including
  #2718/#2727-class records; counts exact, `n/N` rendered.
- Same IR + same snapshot → identical diff IDs and order.

### Open decision
Diff-age escalation threshold + `ignored` max expiry — adjustable
caps, Patrik sets numbers; labelling until ratified per DF-109 rule.

---

## DF-111 — Provenance: verbatim request is the root of every trace

### Context
Patrik's standards: verbatim request + approval gates; provenance on
claims; never make him repeat himself. Interpretation drift starts
when a paraphrase quietly replaces what was actually asked. Seed
project makes this concrete: factory's own PRD must trace to Patrik's
actual words, including locked decisions and corrections.

### Decision
Every unit of work roots in a **request record**, captured verbatim
before interpretation:

```json
{
  "id": "REQSRC-2026-12-27-001",
  "verbatim": "<exact text as given, byte-preserved>",
  "verbatim_digest": "<sha256>",
  "source": {"kind": "chat|issue|mail|voice-transcript|doc",
             "ref": "<message/issue id or path>", "captured_at": "..."},
  "author": {"id": "patrik", "kind": "human"},
  "redactions": [{"span": "...", "reason": "secret|pii",
                  "replaced_with": "secret_ref:NAME"}],
  "supersedes": null
}
```

Rules:
1. **Verbatim means verbatim.** No cleanup, no typo fixing, no
   summarization in the `verbatim` field. Interpretation lives in
   separate records (PRD nodes, DEC nodes) that cite `request_refs`.
   A correction is a new request record superseding the old; both
   remain readable (never lose data).
2. **Trace chain is total**: request → PRD nodes (`request_refs` in
   frontmatter + per-node optional `request_refs`) → gate runs
   (digest) → plan/tasks → runs → evidence → claims. Any record that
   cannot walk back to a request or a DEC is an orphan and G1/plan
   derivation flags it (DF-104/DF-109).
3. **Redaction is recorded, never silent** (corpus §4.3): secret/PII
   spans replaced by `secret_ref:` placeholders with redaction
   records; digest is over the redacted stored form, and the record
   states that. Public-repo rule: verbatim records containing
   anything sensitive stay in private storage (private-agents /
   Postgres), referenced by ID from public artifacts — ID + digest
   public, bytes private.
4. **Approval binds to verbatim**: plan/PRD approval events cite
   request IDs + digests approved, so "approved" always answers
   "approved *what*, asked by whom, in which words".
5. Fixture provenance follows the same shape (corpus §4.1 manifest):
   source kind/repo/SHA/path/line-span/capture mode; hash mismatch on
   re-read = `stale`, gate fails loud, never auto-refresh.

### Alternatives
- **Summarized intent as root**: rejected — summary is interpretation;
  disputes become unresolvable.
- **Chat history as provenance**: rejected — unhashable, unqueryable,
  evaporates; records or it didn't happen.
- **Verbatim in public repo**: rejected — R8 secret/PII exposure;
  digest-public/bytes-private split keeps verifiability without leak.

### Consequences
- Maturita defense can walk any claim back to the exact ask.
- Storage grows append-only; that is the point (ledger discipline,
  INV-F6/F9).

### Acceptance
- Seed PRD frontmatter `request_refs` resolve to verbatim records
  whose digests verify; a paraphrased "verbatim" fixture fails digest
  check in test.
- Orphan task fixture (no node, no request chain) flagged by plan
  derivation.
- Redacted fixture renders redaction record in every projection;
  secret value absent from all stores (grep-verified).

### Open decision
Retention/access policy for verbatim records beyond Patrik-only
(e.g. maturita examiner view) — Patrik decides before any sharing;
default is private, digest-only externally.

---

## DF-112 — Scope labelling: scope in the record, projections never elide

### Context
INV-F3 + #2718: `packaging-only` evidence was projected as live
`fleet`/`governed-e2e`/`web-ux` success because scope lived in names,
not records. Risk R1: a new surface elides scope again. Corpus
DF-EV-007: packaging-only projected as live → drift check fails.

### Decision
Every status-bearing record carries an explicit **scope label** from a
closed vocabulary; projections are generated from the record and must
render the label verbatim. Label grammar:

```
scope_label := category ":" scope [ "@" subject_short_sha ]
category    := packaging | fleet | governed-e2e | web-ux | skeleton | fixture | plan | gate
scope       := packaging-only | live | local-only | mock | fixture | skeleton-only | partial | blocked
```

Examples: `packaging:packaging-only@7473f25`, `fleet:partial` (with
`converged: 11/21` counts), `gate:G2-blocked`, `fixture:mock`,
`skeleton:skeleton-only`. Rules:

1. **No bare green.** Any rendered status (GUI/Dockflow, CLI JSON +
   human, TUI, MCP tool result, API, DB projection, webhook payload,
   maturita handout) includes scope label + evidence/digest ref.
   A projection that cannot fit the label must not render the status.
2. **Partial is counts**: `n/N` with per-unit causes; binary success
   for partial convergence is unrepresentable in the schema
   (`status: converged` requires `n == N`, DF-110).
3. **Mock/fixture/skeleton are scopes, not footnotes**: fixture data
   in Dockflow panel, mock snapshots, skeleton stubs, local-suite
   evidence all carry their scope in the record type (DF-108/110/113);
   renaming cannot upgrade scope (corpus DF-EV-100 positive control).
4. **Unratified defaults labelled**: caps/lexicons/thresholds not yet
   set by Patrik render `default-unratified` wherever they affect a
   verdict or budget (DF-103/104/109).
5. **Hypothesis labelling**: ADR acceptance not yet run, gate not yet
   run, claim not yet issued → rendered as proposed/unverified, never
   in the visual language of done. Patrik's live view is UI acceptance;
   probes/screenshots are `fixture`-scoped evidence at best.
6. **Drift test in CI**: for each surface, render a known
   `packaging-only` claim and assert scope string present in output;
   failure blocks merge (P0 gate, plan §2; extended per surface as
   surfaces land in P3).

### Alternatives
- **Scope in documentation, status in UI**: rejected — that split is
  #2718 exactly.
- **Colour/icon-only scope**: rejected — inaccessible, elidable,
  ungreppable; text label mandatory, colour may supplement.
- **Free-text scope**: rejected — closed vocabulary is what makes
  drift tests and category tables (DF-113) mechanical.

### Consequences
- Every surface pays a small rendering tax forever; that tax is the
  product's core promise.
- Maturita demo shows scope on every green, by construction.

### Acceptance
- Corpus DF-EV-007 drift fixture fails CI drift test; DF-EV-100
  packaging-only record verifies and renders as packaging-only on
  CLI/API/MCP projections (P1), GUI/TUI added P3.
- Grep of projection code finds no status render path without
  `scope_label` (structural test, not eyeball).

### Open decision
Claim category v1 set (packaging/fleet/governed-e2e/web-ux proposed,
plan §9 Q1) — Patrik confirms; vocabulary above assumes it.

---

## DF-113 — Anti-false-green: claims bound to evidence, names prove nothing

### Context
P0 truth machinery is the precondition; this ADR binds P1 artifacts
(gates, plans, diffs) into it so compiler success cannot become the
new false green. #2718 root cause: `verifiedJobs` bound name + SHA +
attempt + success, with local/mocked suites behind live names.
INV-F1/F2/F4/F5/F8.

### Decision
1. **Claim = typed record** (factory design §3 `claims` +
   `claim_categories` + `claim_evidence`): category, scope, subject
   (repo/SHA/tree/digests), issuer, evidence links. Category table v1
   (proposed, Patrik confirms — DF-112 open decision):

| Category | Scope | Required evidence kinds | Min independent |
|---|---|---|---|
| `packaging` | packaging-only | local-suite + sbom | 0 |
| `fleet` | live | consumer-readback (per repo, digests) | 1 |
| `governed-e2e` | live | actions-run + human-review (independent human) | 1 |
| `web-ux` | live | browser-session (authenticated, screenshots + log digest) | 1 |

2. **Type-level evidence binding**: `local-suite`/`mock` evidence
   cannot satisfy a `live` category — enforced in verifier schema,
   not by convention. Evidence record must match claim subject
   (SHA/tree/artifact digest/readback digest), identity (actor/app/
   permissions, no silent token fallback — degraded identity ⇒
   degraded scope or rejection), and freshness window.
3. **Gate/plan/diff honesty**: gate `pass` claims only its gate +
   digest (DF-103..106); plan approval claims only the plan; diff
   `converged` only at `n == N` (DF-110). None of these is a
   product-live claim, and projections must not phrase them as one
   (DF-112).
4. **Vacuous-green guards everywhere**: zero checks run = fail
   (§0.1); skipped/cancelled/neutral ≠ pass, skips enumerated;
   exit-0-empty-diff = run failure (P2); zero-evidence claim rejected;
   unknown category rejected; weakened category table without governed
   change record (DEC + ledger) rejected.
5. **Independent issuer**: live claims require issuer ≠ run actor
   (INV-F5); agent approving own gate/claim refused + ledgered.
6. **Negative-test suite is the acceptance suite**, written first
   (plan P0): corpus DF-EV-001..010 must all reject, DF-EV-100
   positive control must verify as packaging-only and only that,
   DF-EV-110 replay must reproduce state hash. Suite runs in CI on
   every compiler/verifier/category-table change.
7. **Mutation honesty** (P4 preview, designed now): weakening an
   invariant/category/gate rule in a branch must surface as drift or
   claim failure in the factory's own CI; a mutation that passes
   silently is itself a failing finding.

### Alternatives
- **Status fields updated by jobs** (old DarkFactory shape): rejected
  — that is the defect being replaced.
- **Evidence as links in prose/PR body**: rejected — untyped,
  unverifiable, elidable.
- **Trust tiers by actor reputation**: rejected — evidence shape and
  independence decide; identity binds, reputation doesn't.

### Consequences
- Some true statements will be unclaimable until evidence producers
  exist (P2 live producers); records say `unverified`, which is the
  honest state and the maturita story.
- Verifier + category table become governed artifacts: changes are
  DEC + ledger + negative-suite re-run, never quiet edits.

### Acceptance
- DF-EV-001..010 reject with named reasons; DF-EV-100/110 pass as
  scoped. Planted mock-evidence substitution rejected live at P2 gate
  (plan §2), fixture-level at P1.
- Scope renders on all P1 projections; drift test green in CI
  (DF-112).
- Category-table weakening fixture rejected without governed change
  record.

### Open decision
Claim categories v1 + freshness windows per category — Patrik, plan
§9 Q1. Table above is the proposal; verifier mechanics do not wait
on it, category contents do.

---

## Consolidated open decisions (Patrik, in blocking order)

| # | Decision | Blocks | ADR |
|---|---|---|---|
| 1 | Claim categories v1 + freshness windows | P0 verifier contents | DF-112/113 |
| 2 | Seed PRD scope: P0–P1 exact + STAGE later (recommended) vs P0–P3 | P1 gate artifact | DF-102 |
| 3 | Absorption-11: map old spec format (A) vs adapter (B) | corpus capture C-5 | DF-101 |
| 4 | Cap numbers: size caps, task budgets, sizing, diff-age | P2 entry (not P1) | DF-103/109/110 |
| 5 | Vagueness/ambiguity lexicons (EN/CZ) ratification | G1/G2 default labelling | DF-104/105 |
| 6 | G2 question-volume batching after first real count (G9) | dialog UX tuning | DF-105/107 |
| 7 | Verbatim-record sharing policy (examiner view) | any external sharing | DF-111 |
| 8 | `g3.exposure_parity` warning→error at P3 | surface completion | DF-106 |

Nothing in this file builds, merges, publishes, spends, or sends.
Frozen repos untouched; old DarkFactory survives; darkfactory-new is
public (secret-scan + refs-only rules DF-103/111 apply from first
commit). Next step on Patrik approval: P0 negative-test suite +
seed PRD authoring against DF-101, corpus capture per corpus-spec §7.

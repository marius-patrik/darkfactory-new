# DF r6 truth fix report — lane B (paper only, 2026-12-28)

No build/code, no push. Exclusive writes only:
`dfnew-contracts.md` (1205→1132 lines, regenerated to ADR-01),
`dfnew-adr-01-truth-kernel.md` (2216→2742 lines, §3/§6 fixes +
†imports), this report. Sources: r5 synthesis, r5 adv-A (§2/§3/§5/§6).

## Verdict

Truth harmonization applied normatively on paper. **Not approval-ready
wholesale**: live issuability (P0-4) is an open Patrik tap and
`web-ux`/`governed-e2e` are specified-but-unissuable solo until he
taps — not silently scoped down. Anchor signing + category-table
ratification + storage spike also tap-gated (below).

## P0-1..15 dispositions

| P0 | Disposition | Where |
|---|---|---|
| P0-1 independence uncheckable | **fixed** — `VerifyInput += issuer_identity, issuer_run_ref`; all 3 distinctness checks in pure verifier, bound by report digest | ADR DF-004; contracts §5.2; NT-53/54 |
| P0-2 `producer_refs` attacker-controlled | **fixed** — derived from evidence, mismatch rejected; `evidence_ids` equality too | ADR DF-001 r8, DF-004 step 2; NT-51/52 |
| P0-3 category/policy unpinned | **fixed** — pinning equality, `claim.issue` fetches pinned ledger rows (caller objects never accepted), report records category/policy content digests | ADR DF-004 step 1; contracts §0.4/§5.2; NT-49/50 |
| P0-4 live unissuable solo | **TAP (blocking)** — options (a)/(b)/(c) + recommendation (c) web-ux, (a)-stated governed, recorded in tap box; AT-007.2 rewritten to prove unissuability pre-tap; `fleet` issuable. Not scoped down | ADR DF-007, §22 #1; contracts header/§4 |
| P0-5 verifier trusts `verdict:pass` | **fixed** — verifier recomputes; per-kind detail-consistency table, `EVIDENCE_DETAIL_INCONSISTENT`; †actions conclusion + sbom-clean imported | ADR DF-002 r7, DF-004 step 3; contracts §5.1; NT-55 |
| P0-6 ledger digest omits identity/id | **fixed** — `sha256("df-ledger-v1"‖0x00‖canonical(event−digest))`, full event incl. identity + id | ADR DF-008; contracts §6; NT-69/70 |
| P0-7 JSONB destroys canonical bytes | **fixed** — `*_canonical bytea` stored + hashed, JSONB derived/verified, boundary rejects dup-keys/non-NFC/floats | ADR DF-015, DF-008; contracts header/§6/§13; NT-71 |
| P0-8 replay payloads/projection undefined | **fixed (paper)** — closed payload schema per kind, full-record payloads, projection-digest spec (tables/order/exclusions). Residual: test vectors are a P0 build artifact, spec now exists to generate them | ADR DF-008 r7, DF-009 r1; contracts §6; NT-75/76 |
| P0-9 anchors unsigned/unbound/late | **TAP + residual** — mechanism specified (signed anchor record, snapshot digest ledgered pre-use, prod restore verifies, live issuance anchors incl. claim, `anchored_through_seq`/unanchored label, fork naming, truncation honesty). Key holder/home = tap; until then unsigned + labelled unanchored | ADR DF-009 r4–5, §22 #3; contracts §6; NT-72/73/74 |
| P0-10 freshness forgeable, `valid_until` undefined | **fixed** — single age definition (provider ts, else recorded_at for live), `valid_until=min(observed_at)+freshness`, one `stale` definition | ADR DF-001/002 r5/003 r9; contracts §4; NT-66/67/68 |
| P0-11 scope fields unchecked | **fixed** — environment/coverage generated, mandated exclusions merged, statement scope-word lint | ADR DF-001 r1/r6, DF-003; contracts §1/§5.2; NT-58/59/60 |
| P0-12 category validation loopholes | **fixed** — kind classification table + property rule (every live slot ≥1 live kind, no local alternative), †`allowed_events` | ADR DF-002 r1, DF-003 r5; contracts §2/§4; NT-61/62/63 |
| P0-13 two kernels | **fixed** — ADR-01 canonical, contracts regenerated to it, H1–H30 closed (below), grep-verified. Ratification of five labels/category table is tap §22 #2 | both headers; contracts §0–6/9/10/13/14 |
| P0-14 identity vocabulary undefined | **fixed** — closed `IdentityRequirement` vocabulary + evaluation table, per-slot values in category data, human-review reviewer=identity=producer | ADR DF-003 r7, DF-006 r8, DF-002 r8; contracts §1/§4; NT-64/65 |
| P0-15 self-grant/grant scope | **fixed** — †`DF-CAP-002` imported (self-grant + beyond-scope refused, DB check), per-capability scope schema registry, `human_only` single source (FunctionDef, DB column deleted), grant scope digest. Residual: agent holding Patrik's actual interactive credential is undetectable — trust-root custody, stated; agent-session-as-human rejected | ADR DF-006 r7–8, DF-013/015; contracts §1; NT-77/78/80 |

## H1–H30 closure (A §2)

H1 five labels · H2 subject union + matching rules · H3 `kernel`
canonical, 24h/7d/30d · H4 slots + †allowed_events/sbom-clean ·
H5 packaging strength = tap (v2/`installable`, not silent) ·
H6/H7 ADR governed/web-ux rows · H8 fleet + `fleet-reconcile` counts
source · H9 kind union 12, `slop-verify` reserved-satisfies-nothing ·
H10 inconclusive + †conclusion check · H11 detail union + †gaps,
log_digest rule · H12 readback list consumer/github/registry ·
H13 IdentitySnapshot · H14 model actor · H15 three-distinctness (not
count) · H16 RFC8785 + rejections + preimage table, slop-identity
claim deleted · H17 full-event digest, genesis zeros · H18 one event
registry, `function.called` restricted, deleted names named ·
H19 registry fn set incl. define/policy/head/describe · H20 one
surface list (panel=gui, worker=client) · H21 human gate in policy
only · H22 singular `capability` · H23 †idempotency required,
scoped (actor,function,key) · H24 `DF-*` wire + `finding_code`
mapping · H25 one machine table · H26 ADR claim + †gaps ·
H27 UUIDv7 daemon-generated · H28 int `schema_version` + document
kind, †strictness · H29 projection_digest one name/spec ·
H30 CapSet/CZK, numbers placeholder-unapproved.

## NT-49..86

Added to ADR DF-005 (canonical catalogue, grouped tables); contracts
§2 pointer only, no second list. Verified: every NT-49..86 present
in ADR; P0-done range updated (DF-005, §23) with phase-frozen rows
named. New finding codes added to DF-004/DF-018 + contracts §12
`DF-CLAIM-011..015` mapping.

## Also applied (A §4/§6 paper items in truth scope)

P1-1 all-evidence-pass † + one-record-one-slot · P1-2 supersession
constraints · P1-3 idempotency scope/consume-on-success · P1-4
degraded truth table · P1-5 DDL generated columns/checks actual ·
P1-6 deferred-question exits, task dropped · P1-7 PGlite parity
downgraded, permission NTs server-scoped, spike before tap ·
P1-8 scanner limits + free-text allowlist · P1-9 dead-exposure load
error + exposed-set hash · P1-10 webhook readback rule frozen ·
P1-11 self-produced coverage in AT-021.1 · P1-12 cap numbers
placeholder. Approval form: per-ADR sub-tap as amended, wholesale-
default deleted (ADR header/§22).

## Grep verification

Old divergence terms in both docs: binary `Scope`, `"scope":"live"`,
`kernel-internal`, `capabilities_required`, `human_gate`,
`prev_hash`, `gen_random_uuid`, `max_cost_cents`,
`category_table_version`, `required_kinds`/`any_of_kinds`,
count-`min_independent`, `panel/worker: boolean`, `Budget`,
`schema:"df.x/1"`, verdict-trust phrasing. Remaining hits are only
deletion/negation mentions (e.g. "`kernel-internal` … deleted",
"never trusts verdict"). No active divergent definition remains.

## Taps / residuals for Patrik (in order)

1. **P0-4 issuability (a)/(b)/(c)** + designated humans — blocks
   DF-003/007 final text and any governed-e2e gate/demo.
2. Five labels + category table incl. packaging strength, kernel
   freshness 7 vs 30d.
3. Anchor signing key holder/home.
4. Storage mode after PGlite spike.
Residuals: projection/canonical test vectors at build; credential-
custody trust root (NT-80); unsigned anchors labelled unanchored
until tap 3. Nothing built, nothing pushed.

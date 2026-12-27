# darkfactory-new — adversarial r5 synthesis + harmonization (2026-12-28)

Status: **proposed, no build. ADR approval NOT ready wholesale.**
Tracks: `dfnew-r5-adv-a-truth.md` (579), `dfnew-r5-adv-b-execution.md` (475),
`dfnew-r5-adv-c-schedule.md` (478). This file harmonizes them; on conflict
track files win on detail, this file wins on order/verdict.

## Verdict
Do not present 50 ADRs for approval yet. Paper fixes first (below),
then Patrik taps in §4 order, each ADR recorded sub-tap, DF build gate
separate and last. One-fanout ≠ done (Patrik correction stands).

## P0 clusters (deduped)
1. **Truth uncheckable** (A P0-1..15): independence inputs missing/
   attacker-controlled, category/policy unpinned, verifier trusts
   `verdict:pass` over contradicting detail, ledger digest omits
   identity/event-id, JSONB destroys canonical bytes, replay/anchor/
   freshness forgeable or undefined, scope fields unchecked,
   identity vocabulary undefined, self-grant holes.
2. **Live unissuable solo** (A P0-4, B P0-10): Patrik must review +
   issue + be independent of himself; `governed-e2e` in P2 gate/demo
   yet unissuable under reused identity. Tap first: second identity/
   GitHub App timing, or scope live claims down honestly.
3. **Two kernels** (A §2 30-row table, B P0-12, r4): ADR-01 vs contracts
   diverge hash/scope/subject/categories/freshness/ledger/registry/
   errors. Harmonized: explicit hash preimage table (slop r2 §6),
   five scope labels, strongest category table, `kernel` canonical,
   full-event digest, canonical bytes stored. Contracts amended to
   ADR, not vice versa, except †imports noted in A §2.
4. **Execution not bound** (B P0-1..9,11): plan approval ≠ manifest,
   mount-prefix widening, self-graded verification, `allow_read`
   vanished, surface identity asserted not authenticated (MCP stored
   injection chain), local-only = config not attestation, caps
   arithmetic/schema fork/no aggregate, secret+net+shell exfil,
   GitHub adapter unbound, host git/patch escape.
   Fixes: digest-bound manifest+admission recompute, argv verify in
   fresh container, actor classes + MCP read-only P0–P2 + digest-bound
   human confirm, define "local" + pin backend/tokenizer/template,
   aggregate caps after probe.
5. **Schedule/packet** (C): no durations, gated phases, 2-lane cap,
   Patrik/integrator serial, cap factor-3 ambiguity, tomorrow doesn't
   close, DF-301 missing from taps, no DF build-gate tap, bundle taps
   repeal approve-every-ADR, maturita 5min impossible / 16 vs 10min,
   scaffold owner/import/generated-file contradictions.

## Paper fixes before presentation (bounded)
A §3 harmonization applied to contracts+ADR-01; NT-49..86 added;
B checklist paper items (manifest digest, verify argv/fresh container,
actor classes, local definition, cap schema one fork);
C scaffold owner/import fixes; maturita arc re-timed honestly;
approval packet regenerated 50/50 + DF build gate.
Then re-audit diff only — not another full fanout.

## Patrik tap order (harmonized, C §5)
0. Rules/priority/staffing. 1. Substrate+truth (incl. issuability,
DF-301 restored). 2. Slop complete → slop build gate.
3. DF complete incl. PRD/contracts/scaffold wholesale → separate
DF build gate. 4. Provisional/maturita/caps-after-probe last.
Each ADR sub-tap recorded; no bundle approval.

## Non-goals held
No build, no merge/publish function, local-only no silent fallback,
slop seams conditional, P0 independent of slop/Dockflow.

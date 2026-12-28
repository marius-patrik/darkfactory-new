# darkfactory-new r6 execution fix report — lane C (2026-12-28)

Paper only. No build/code, no push. Writes: `dfnew-adr-03-execution.md`
(binding "r6 amendments" R6-1..13 superseding conflicts + in-place
manifest/DF-201/202/203/204/207/208 clause fixes),
`dfnew-adr-02-prd-gates.md` (DF-109 only: allow_read/gate binding,
argv, one caps schema), this report. Contracts/ADR-01/ADR-04 untouched.

## B-P0 dispositions

| # | Disposition | Where |
|---|---|---|
| B-P0-1 manifest binding | **Fixed (paper)** — plan/semantic/task digest + approval_event_seq + deriver_version in manifest; admission = deterministic re-derivation, exact equality or `manifest_mismatch`; non-derivable fields = closed `admission_inputs`, diff-shown at approval | R6-1; ADR-02 DF-109 binding para |
| B-P0-2 mount widening | **Fixed (paper)** — prefix binds deleted; file binds / mediated CoW overlay per-file glob check, no overlap-collapse; pre/post full-tree hash snapshots; escape suite +modify-verify-restore, +create-delete | R6-2, DF-201 §3 |
| B-P0-3 self-graded verify | **Fixed (paper)** — `argv: string[][]`, no shell, deriver/human authorship only, fresh container (base+in-lane patch, net none, no secrets, no shell), test files hash-pinned, test-edit downgrade + untouched invariant suite, image/argv/patch digests in evidence | R6-3; DF-109 argv |
| B-P0-4 allow_read vanished | **Fixed (paper)** — manifest `allow_read`+`build_inputs`, only lanes present, rest absent; `fs.read_tree` default off, never fleet/consumer, exfil consequence rendered | R6-4; DF-109 mandatory allow_read |
| B-P0-5 asserted identity/MCP | **Fixed (paper, ADR-03 side)** — actor classes human/operator-agent/executor-agent/system/external, credential-bound identity (asserted actor_id refused), digest-bound human confirm, MCP read-only P0–P2 (human-only list never MCP), untrusted-field wrapping, exposed-schema hash only. **Residual: ADR-04/DF-301 must mirror — other lane, not edited** | R6-5 |
| B-P0-6 local undefined | **Fixed (paper) + tap flagged** — local = same physical host as daemon; tailnet-host variant only by Patrik tap (mTLS+pinned host); pin +backend version/binary, tokenizer/template/adapter digests, full sampler, kv; admission digest re-verify, "configured not attested" downgrade; gateway egress audit; provenance `model_pin\|external-operator`; no silent fallback extended to host/backend/tokenizer/template/adapter/quant/sampler | R6-6, DF-203 pin |
| B-P0-7 caps | **Fixed (paper), numbers unratified** — one `Caps` schema (DF-109 `budget` deleted), +cpu_seconds/pids/network_bytes/inodes/disk_io, all-phase accounting, retries = attempts≤1+n, aggregate task/project/host/day reserve/settle + numbered concurrency, continuous enforcement, SIGSTOP grace, per-call max_tokens formula, arithmetic admission check; 100k-out withdrawn (1800×20=36k), placeholder 30k out, `default-unratified` blocks P2 | R6-7, DF-204; DF-109 caps |
| B-P0-8 secret+net+shell | **Fixed (paper)** — combination law (secret ⇒ net none + no shell; shell default off incl. self-build), egress method/path/byte caps, Host==SNI, redirect/private denial, allowlist-first DNS, encoded-secret scan, per-run canary, secret/egress refusal = immediate fail | R6-8 |
| B-P0-9 GitHub adapter | **Fixed (paper)** — per-run resource token {repo,branch,base_sha,ops}, manifest github_expectation + scope ceiling, excess scope = refusal (tapped exception = degraded), strict adoption, never force-push adopted, sanitize model/issue strings, markers forgeable | R6-9, DF-202 |
| B-P0-10 governed-e2e | **FLAGGED, not fixed — Patrik tap** (per lane instruction): second identity/GitHub App timing vs honest scope-down/removal from P2 gate/demo. Constraints recorded (re-readback, workflow digest + branch-protection, distinct-account review, ledger-receipt freshness). ADR-02 DF-113 row untouched in this lane | R6-10 |
| B-P0-11 host git/patch | **Fixed (paper)** — host git hardening flags, filters/hooks/fsmonitor off, `.git` absent (open closed), patch validate in throwaway container + path/symlink/mode/lane re-check, crafted-attributes/malicious-patch in S2.3 | R6-11, DF-201 open |
| B-P0-12 scope fork | **Partial + flagged** — canonical form fixed to RFC 8785 JCS + duplicate-key refusal in ADR-03; vocabulary/annex unification is other lane (contracts/ADR-01), approval order must follow annex tap; annex difference = schema_version bump | R6-12 |

Also folded (B P1, cheap): gateway per-run socket binding +
rate limit, package-install integrity/cache preference (R6-13).

## Residuals / taps / spikes (not paper-closed)
1. **Patrik tap: governed-e2e issuability** (B-P0-10) — identity/App
   timing or scope-down; blocks P2 gate/demo wording honesty.
2. **Patrik tap: tailnet-host "local" variant** (R6-6) — default now
   same-host only; s002-as-model-host needs this tap + mTLS design.
3. **Other lane: ADR-04/DF-301 mirror** of R6-5 actor/MCP law;
   **contracts/ADR-01 annex + scope vocabulary** (B-P0-12).
4. Cap numbers + probe thresholds after S2.1; spikes S2.1/S2.3
   (extended cases)/S2.5 re-readback/MCP injection fixture still
   gate the claims they gate. Nothing here is verified by execution.
5. Amendment-section form: R6 supersedes conflicts; fold into
   DF-201..209 body at build so no reader must reconcile two texts.

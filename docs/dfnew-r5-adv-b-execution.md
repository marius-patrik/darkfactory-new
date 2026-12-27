# darkfactory-new r5 adversarial B — execution, surfaces, local-only, caps, governed-e2e, MCP, sandbox

Date: 2026-12-28. Audit only; nothing built/authorized. Read:
`dfnew-adr-02-prd-gates.md` (DF-101..113), `dfnew-adr-03-execution.md`
(DF-201..209), `dfnew-adr-04-surfaces-selfhost.md` (DF-301..307),
`dfnew-prd.md`, `dfnew-risks-spikes.md`, `slop-df-adversarial-r4.md`,
`slop-df-harmonization-r4.md`. Refs are `file:line`.

Verdict: **do not approve ADR-03/04 as written; ADR-02 approvable only
with DF-109/112/113 amendments below.** The design is strong against
an agent *claiming* success. It is weak against four quieter things:
(1) approved plan ≠ executed manifest, (2) verification graded inside
the poisoned worktree, (3) identity asserted rather than authenticated
on MCP/API/CLI, so "human-only" is a label, and (4) producer/registry/
gateway trust roots that can mint the truth they check. Local-only and
caps are currently *configured*, not *proven/bounded*. `governed-e2e`
is admitted unissuable yet remains in gates/demo/category tables —
that residue is exactly how #2718 wording returns.

P0 = fix in ADR text before approval (paper-fixable unless marked
Patrik/spike). P1 = fix before the phase that first exercises it;
record now so approval does not silently ratify it.

---

## P0 — approval blockers

### B-P0-1. Plan approval does not bind the manifest (authority gap)
DF-109 approval binds `plan_digest + semantic_digest`
(`dfnew-adr-02-prd-gates.md:877`), but `RunManifest` carries only
`plan_id/prd_id/node_id/approved_by` — no plan/PRD digest, task
digest, approval-event id, or interpretation-approval ref
(`dfnew-adr-03-execution.md:34-54`). Admission checks only that an
approved plan exists (`dfnew-adr-03-execution.md:323-324`:
`plan_not_approved`). Nothing requires admission to **recompute**
`allow_write/capabilities/network/secret_refs/caps/model/verification`
from the approved task and compare. A deriver/executor bug — or a
compromised daemon path — widens lanes, adds `net.fetch:<host>` +
`secret.use:<name>`, raises caps, swaps verification commands, and
the manifest is internally consistent, digest-ledgered, and false.
Ledgering a widened manifest proves only that widening was recorded.
Fix: manifest adds `plan_digest, task_digest, approval_event_seq`;
admission = deterministic re-derivation from approved plan+task,
digest equality or `run.rejected{manifest_mismatch}`; any field not
derivable from the approved task (host, image, model pin, runtime)
is enumerated as admission-time input shown in the approval UI as a
manifest diff, not buried in plan prose. Acceptance: mutate one
capability post-approval ⇒ rejection, sealed fixture.

### B-P0-2. Mount plan widens lanes; modify-verify-restore is undetectable
DF-201 binds each lane's *static directory prefix* RW over the RO tree
and collapses overlaps to the widest
(`dfnew-adr-03-execution.md:140-147`). So `allow_write:["src/*.ts"]`
makes all of `src/` writable during the run; `src/gates/run.ts`
(DF-109 example, `dfnew-adr-02-prd-gates.md:889`) is ambiguous —
file bind or `src/gates/` bind is unspecified. Layer 2 checks the
*final* diff (`dfnew-adr-03-execution.md:166`), which the ADR itself
rejects as sole mechanism because read-modify-restore is
undetectable (`dfnew-adr-03-execution.md:203`) — then reintroduces
it inside every prefix. Concrete kill: agent edits a test/verifier/
fixture inside the prefix, runs verification green, restores it;
final diff is clean, in-lane, `succeeded`. Same for editing a
dependency/lockfile/generated file then restoring, or creating and
deleting an exfil staging file. "Attempt observable in tool logs"
(`dfnew-adr-03-execution.md:175`) does not help under `tool.shell`,
where writes are not tool calls. Fix, choose and write it: (a)
file-level binds / copy-on-write overlay with per-file write
mediation, or (b) prefix mounts **plus** full-tree content-hash
snapshot before agent phase, after agent phase, and **verification
in a fresh container** built from `base_sha` + extracted in-lane
patch only (see B-P0-3). (b) is cheaper and also kills
checkpoint/resume contamination. Escape suite (5 cases,
DF-201 acceptance) must add modify-verify-restore and
create-delete cases; S2.3 (`dfnew-risks-spikes.md` §S2.3) inherits.

### B-P0-3. Verification is self-graded, string-typed, and shell-shaped
`verification.commands: string[]` (`dfnew-adr-03-execution.md:51`);
`run_command` accepts an exact string match to a declared command
(DF-207 decision 2); `tool.test/build/lint` are "command classes"
with no mapping to argv. Unspecified: who authors commands (PRD?
deriver? planner proposal?), whether they run via shell (then
`bun test x; curl …` is one declared string away, and quoting/
env expansion is an injection surface), in which container/network/
secret context, and whether test files are inside `allow_write`
(DF-109 example puts `run.test.ts` in-lane,
`dfnew-adr-02-prd-gates.md:889` — agent edits code *and* its test).
Exit-0 + commands-pass in the agent's own worktree is the old
acceptance-by-name in miniature. Fix: commands are `argv[][]`, no
shell, authored only by deriver from PRD node or human-approved
plan (never model proposal without re-approval); verification runs
in a **separate fresh container**: pristine `base_sha` + in-lane
patch, `network:none`, no secret injection, no `tool.shell`, test/
verifier files hash-pinned to base unless the task node is
explicitly a test-edit task (then evidence kind downgrades and a
second, untouched invariant suite must also pass). Record verifier
image digest + command argv digests in evidence.

### B-P0-4. `allow_read` exists in DF-109, vanishes in ADR-03 — whole tree readable
DF-109 tasks carry `allow_read` (`dfnew-adr-02-prd-gates.md:890`);
the manifest has no read lane and the container sees all of
`/workspace` RO (`dfnew-adr-03-execution.md:139`). Least-privilege
is write-only. Consequences: private-repo content, fixtures with
real data, other nodes' PRD, `.git` metadata (absent-or-RO, open at
`dfnew-adr-03-execution.md:242`) are all readable and exfiltratable
through legitimate channels — in-lane diff encoding (comments,
identifiers, ordering), PR body fields derived from task title,
allowlisted egress (B-P0-8), or model transcript stored host-side.
For self-build on a public repo this is survivable; for fleet/
consumer repos (DF-304) it is a confidentiality design flaw being
ratified by silence. Fix: manifest carries `allow_read`; mount plan
exposes only read lanes + declared build inputs; everything else
absent (not RO). If whole-tree read is truly needed for build
tools, say so as capability `fs.read_tree`, default off, never for
fleet/consumer lanes, and state the exfiltration consequence in
DF-304. Harmonize DF-109 task shape = manifest shape (also
`budget`/`claim_category`/`scope_label`, B-P0-7).

### B-P0-5. MCP/API/CLI identity is asserted, not authenticated — "human-only" is unenforceable
DF-301: capability grants are per-actor
(`dfnew-adr-04-surfaces-selfhost.md:74`), MCP is a stdio proxy to
the daemon (`:86`), API has no unauthenticated non-loopback bind
(`:92`), auth mechanism open (`:185-186`). Nowhere is actor identity
*established*: loopback/stdio means any local process — including a
sandbox escapee, a postinstall script on the host, another agent,
or Annie herself — can present as any `actor_id` the protocol
accepts. DF-207 "human-only, never in an agent manifest:
`plan.approve`, `cap.adjust`, `capability.grant`, `claim.issue`"
guards the *executor manifest*, not the surface caller. P0 exposes
`claim.issue` + `capability.grant` on CLI/API/MCP
(`dfnew-adr-04-surfaces-selfhost.md:122-124`; PRD REQ-P0-12,
`dfnew-prd.md:307-309`). Stored-injection chain (slop r4 #17/A7,
unapplied to dfnew): executor/operator agent reads untrusted
issue/PRD/claim/evidence text via MCP read tools, then in the same
session calls a write tool the injected text names. DF-207 decision
2 ("tool results are data") binds the executor loop, not the MCP
operator loop — and PRD U-3 makes Annie/an MCP client a first-class
operator (`dfnew-prd.md:77`), collapsing executor-agent vs
operator-agent vs human into one capability vocabulary. Fix before
approval, as registry law (harmonization C3/C7): (i) actor classes
`human|operator-agent|executor-agent|system|external`, each surface
binds a credential to a class (daemon token per class minimum;
human actions additionally require a confirmation bound to the
exact digest being approved/granted/issued — what-you-see-is-what-
you-sign, panel and CLI alike); (ii) MCP default **read-only**;
`capability.grant`, `plan.approve`, `cap.adjust`, `claim.issue`
(live *and* non-live), `run.start/cancel`, question-answer are
never MCP-exposed in P0–P2 (opt-in later is a new ADR, not a
registry toggle); (iii) all MCP/API read results wrap untrusted
fields (issue body, PRD prose, evidence notes, tool descriptions
generated from registry text) as labelled data, and registry
descriptions are reviewed text, not model-writable; (iv) full-
registry handshake hash must not leak unexposed function names to
MCP clients (harmonization C3) — exposed-schema hash only.
Acceptance: planted-instruction fixture read via MCP cannot reach
a write; forged `actor_id` refused on every surface (front-door,
S3.3-style, at P0 not P3).

### B-P0-6. Local-only is a config shape, not an attestation; "local" is undefined
DF-203: gateway schema has no remote field
(`dfnew-adr-03-execution.md:400-405`) — good, and insufficient.
(a) *Where is local?* Backends are "loopback or host-gateway"
(`:400-401`) yet `ModelPin.host` is `s002|desktop|mac` (`:412`):
if the daemon/container is on one machine and the model on
another, traffic crosses the tailnet to a network service with no
auth/TLS/pinning specified — substitution/MITM on the tailnet, and
"local" silently means "owned-ish LAN". (b) *Served ≠ pinned:*
`model_digest` is "sha256 of weights as loaded/verified" (`:413`)
but verification method per backend is open (`:521`, r4 B2: Ollama
may not expose a verifiable digest); a local runtime can also proxy
to a cloud model, serve a LoRA/adapter, different tokenizer/chat
template/system prompt/sampler defaults — none are in the pin
(`:409-417`: no backend version, tokenizer digest, template digest,
adapter, context/KV config). Probe freshness is 7 days proposed
(`:425`), invalidated by "driver/runtime/model change" with no
detection mechanism; nothing re-verifies at admission/run start.
(c) *Scope leak:* local-only binds the executor; interpretation,
planner proposals (DF-109 alternatives), question generation, and
Annie-as-operator are cloud-model work that can author the plan,
tasks, and effectively the code, with the local model as
rubber stamp. Governed/self-host wording must not imply otherwise.
Fix: define `local` = same physical host as daemon, or explicitly
tailnet-owned host with mTLS + pinned host identity (Patrik tap);
pin gains backend name+version+binary digest, tokenizer/template/
adapter digests, full sampler config; admission re-checks digest
(or downgrades claim wording to "configured local, not attested
local" where backend cannot prove it); gateway host egress is
audited (gateway process network namespace/firewall: no non-
loopback egress except declared tailnet peer); every model-assisted
artifact (interpretation, plan proposal, questions) records
`model_pin | external-operator` provenance. Probe must also measure
task success, not only tok/s/schema (r4 #20, S2.1 ≥10 trials is the
only capability evidence — keep it as P2 entry, run during P0/P1).

### B-P0-7. Caps: arithmetic still impossible, accounting still porous
r4 #19 stands and ADR-03 numbers worsen it: 1800 s × 20 tok/s =
36k output tokens max, yet `tokens_out:100k, tokens_in:400k`
(`dfnew-adr-03-execution.md:599-600`); DF-109 budget is a single
`tokens:200000`, `wall_clock:"30m"` string, `caps_source`
(`dfnew-adr-02-prd-gates.md:898`) vs DF-204 split fields/seconds —
two cap schemas (harmonization P1-4 unresolved in ADR text).
Accounting holes, each a cap bypass: wall-clock covers container
start→teardown only — queue/`wait_for_host` (DF-203 decision 4),
interpretation/planning model calls, verification, PR/producer
phases are unmetered; `retries:2` vs "attempt ceiling"
(`dfnew-adr-03-execution.md:552`) is ambiguous (2 or 3 attempts?)
and retries multiply every other cap with no **aggregate** task/
project/day/host budget — fleet lanes (DF-304) each get full caps,
concurrency is unnumbered config (`dfnew-adr-03-execution.md:1028`);
`tool_calls:500` counts mediated calls while one `tool.shell` call
spawns unbounded subprocesses (pids mentioned `:187`, no pids field
in `Caps`); cpu_cores is not cpu-seconds; no network-bytes, disk-IO,
inode, or gateway-host VRAM/RAM cap; `worktree_growth_mb`/
`output_bytes` measurement timing unspecified (post-hoc = sparse-
file/fill-then-delete bypass); token counts are backend-reported or
gateway-estimated (`:455-456`) with prompt re-send per call burning
`tokens_in` invisibly (r4 #19); cap-kill grace 10 s (`:581`) is an
exfil/delete window; `max_tokens` derivation open (`:638`).
Fix: one cap schema (DF-109 ≡ DF-204), numbers **derived from S2.1
probe** before ratification (r4 B1 — placeholders must render
`default-unratified` per DF-112 and block P2, not P1); caps cover
all phases incl. queue wait; aggregate budget ledger
(task/project/host/day) with reserve/settle across attempts and
fleet lanes; add `cpu_seconds, pids, network_bytes, inodes`;
continuous enforcement (cgroup + watchdog sampling), not post-run
totals; grace = SIGSTOP then kill, no agent execution during grace.

### B-P0-8. Egress + secrets combination is an exfiltration channel by design
DF-206 allowlist is host+port only (`dfnew-adr-03-execution.md:774-784`):
no method/path/byte/upload constraint, so an allowlisted registry/
docs host is a write channel (package publish endpoints, gist/
paste-like paths on shared CDN hosts, query-string encoding to any
allowlisted host that logs). SNI-check ≠ Host-check; domain
fronting/shared-hosting and redirects to private addresses are
unaddressed beyond resolved-IP check (`:783-784`); proxy resolving
arbitrary names leaks via DNS query names even for denied hosts
unless resolution is allowlist-first (r4 B3 partially answered at
`:792-794`, query-name leak not). DF-205 injects task secrets as
tmpfs readable by every process in the container incl.
postinstall/verification (`:680-687`), redaction is exact-value +
patterns (`:688`) — base64/split/reversed/encrypted secret in diff,
log, or checkpoint patch passes scan; checkpoint scan is exact-
value only (`:686-687`). Nothing forbids `secret.use:*` +
`net.fetch:*` + `tool.shell` in one manifest. Fix: capability
combination law — secret injection ⇒ `network:none`, no
`tool.shell` default, verification container secret-free unless
the secret *is* the verification input (then producer-side, DF-209
consequence already says this); egress proxy enforces
method+path-prefix+byte caps per host, Host==SNI, no redirects to
non-allowlisted/private, allowlist-first DNS; redaction/scan adds
normalized-encoding detection (base64/hex/reverse/chunked) + canary
secret per run whose appearance anywhere = policy violation.
Acceptance adds encoded-secret and allowlisted-host-upload cases.

### B-P0-9. GitHub adapter: function-typed, resource-unbound, excess scope accepted
Adapter ops are typed (`dfnew-adr-03-execution.md:269`) but no
parameter binding to manifest `repo/base_sha/branch/head` is
specified — capability checks the function, not the resource, so a
bug/injection reaching the adapter can branch/PR/comment on another
repo. Token with *more* scope than declared is "recorded as-is"
(`:282`): recording excess authority is not bounding it; manifest
has no expected `{login,id,scope_ceiling}` to check the identity
endpoint response against (`:274-275`). Idempotent adoption trusts
branch name + marker comment (`:996-999`): a pre-planted `df/…`
branch (same base) or marker comment by another actor/run is
adopted; force-push reset of a no-PR branch can then destroy
human commits on an adopted branch. Trailers/marker are forgeable
text. PR body/title from task title = markdown stored injection
toward Patrik/Annie. Fix: manifest pins expected identity + scope
ceiling, excess scope = admission refusal (or Patrik-tapped
exception recorded as degraded scope, INV-F4); adapter capability
is resource-scoped token `{repo, branch, base_sha, ops}` minted
per run host-side; adoption requires author==expected identity +
head/base match + marker digest == ledger manifest digest, else
`stale_base`/conflict, never force-push an adopted branch; all
model/issue-derived strings sanitized/escaped in PR/comment
rendering. Token-scope minimisation stops being "open" — it is
the blast radius (DF-202 consequences) and gates P2.

### B-P0-10. `governed-e2e` unissuable, yet load-bearing in gates and demo
DF-209 admits the category is unissuable under reused identity
(`dfnew-adr-03-execution.md:1141`, `:1183`); DF-113 still tables it
as live with `actions-run + human-review`
(`dfnew-adr-02-prd-gates.md:1239`); PRD REQ-P2-07 requires its
producer and AC-P2-3 requires *each* live category verified by its
real producer (`dfnew-prd.md:408-409`), while the P2 gate/demo arc
shows issue→draft-PR as the live loop. Independence as defined —
issuers distinct from executor and claim issuer
(`dfnew-adr-03-execution.md:1122`) — is actor-row independence:
Patrik approves plan, reviews his own factory's PR, merges, and
issues the claim (r4 #5). `human-review` is "named human, recorded
decision" (`:1148`) with no readback requirement (GitHub review by
distinct account + branch-protection state), and `actions-run`
binds workflow identity in prose (`:1147`) but the category table
does not require workflow-file digest — an agent whose lane
includes `.github/workflows/**` mints its own green CI at the
subject SHA. Fix: until App/second human exists, `governed-e2e`
is **removed from P2 gate, AC-P2-3, and demo wording** (category
row stays, labelled unissuable in README from first commit, r4
A8); category table requires for any live claim: producer digest
pinned in evidence, independent **re-readback** by verifier (not
producer-supplied digest alone, r4 B4/S2.5), workflow digest +
branch-protection readback for `actions-run`, distinct-account
review readback for `human-review`; `observed_at` is producer
clock (`:1100`) — freshness must use ledger receipt time/seq, or
backdating defeats freshness. Same producer-trust fix applies to
`fleet`/`web-ux` (staged readback/screenshot with correct shape).

### B-P0-11. Host-side git/patch handling is an un-sandboxed escape surface
The agent is caged; the host executor then runs git operations on
agent-crafted trees: `git diff` (`dfnew-adr-03-execution.md:166`),
worktree creation, checkpoint patch creation, and
`resume_from_checkpoint` patch application (`:1013`). Crafted
`.gitattributes` (clean/smudge filters, textconv, external diff),
`.gitmodules`, symlinked paths, and patch path traversal execute/
write **host-side**, outside every DF-201/206/207 control. RO
`.git` bind (`:136`) leaks config/hooks metadata into the
container; worktree `.git` file points at host gitdir. Nothing
specifies host git hardening. Fix: host git runs with
`--no-ext-diff --no-textconv`, filters/hooks/fsmonitor disabled,
`core.hooksPath=/dev/null`, submodule recursion off, attribute
drivers ignored; patch apply is path/symlink/mode-validated in a
throwaway container or with `git apply --check` + lane re-check
before touching the real worktree; `.git` absent in container
(close the `:242` open item as absent). Add crafted-attributes
and malicious-patch cases to S2.3.

### B-P0-12. Scope/evidence vocabulary still forked (harmonization P0-2/P0-3, execution consequences)
DF-112 scope grammar (`dfnew-adr-02-prd-gates.md:1162-1164`),
DF-209 `environment: live|local|fixture` stamped from producer
registration (`dfnew-adr-03-execution.md:1105-1107`), PRD binary
`packaging-only|live` categories, and harmonization's ADR-01
five-label model cannot all be ratified; `slop-verify` kind exists
in contracts satisfying nothing while DF-303 proposes adding
`verification-report` later (`dfnew-adr-04-surfaces-selfhost.md:454`).
Execution impact: DF-209 verifier, DF-303 seam-1, and demo wording
all key on whichever model wins. Approving ADR-02/03/04 before the
substrate annex (harmonization C1/C5/C6: canonical hash preimage
table, ledger genesis/digest/append law, evidence mapping) bakes
the fork into the manifest digest itself — ADR-03 canonical_json
"keys sorted" (`dfnew-adr-03-execution.md:57`) does not specify
code-point vs UTF-16 sort, number form, or duplicate-key refusal.
Fix: bundle order per harmonization §6 — annex + scope model
tapped **before** ADR-02/03/04 approval; manifest/evidence hash
fields cite annex preimage rows.

---

## P1 — fix before the exercising phase; do not ratify by silence

1. **Sandbox depth.** Container = shared kernel (r4 #18); DF-201
   specifies cap-drop/no-new-privileges/seccomp-default but not
   rootless/user-namespace, uid mapping, `/scratch`+`/tmp`
   `noexec/nosuid/nodev`, device cgroup, or image provenance
   (digest pinned, builder/base unpinned). Windows/macOS bind-mount
   + case semantics acknowledged (`dfnew-adr-03-execution.md`
   DF-201 consequences) yet host class only downgrades evidence —
   a lane escape on an unverified host is still an escape. State:
   untrusted-repo tasks require microVM/rootless+userns or do not
   run; executor host allowlist is admission-checked.
2. **`tool.shell` default for self-build** (open,
   `dfnew-adr-03-execution.md:943-945`) negates mediated-tool audit
   exactly where self-hosting claims are minted. Default off
   everywhere; per-task grant with reason in plan approval.
   Refusal threshold ≥5 (`:910`) is gameable (4 refusals × many
   capabilities); count total refusals + any secret/egress refusal
   = immediate fail.
3. **Gateway as confused deputy.** Unix-socket/host-gateway reach
   (DF-206 decision 1) has no per-run authentication: any container/
   local process can call `complete/decide`, burn another run's
   caps, or probe the model. Bind socket to run_id + manifest
   digest token, rate-limit, `decide` results never widen scope.
4. **Package installs** (DF-206 decision 4): lockfile-pinned
   versions, but registry metadata/tarball integrity, install-script
   network, and cache poisoning across runs unspecified. Prefer
   pre-fetched cache + `network:none` (already the stated
   preference); allowlist installs only with integrity hashes
   verified host-side before container start.
5. **Retry/idempotency edges.** `executor_error` auto-retry on
   "checkpoint progress" is undefined; lease expiry + reaper can
   double-run if the original worker is partitioned not dead
   (fencing token on ledger appends/external effects missing);
   cancellation grace same issue as cap grace (SIGSTOP first);
   evidence/claim uniqueness keys need the annex canonical form
   (B-P0-12) or duplicates differ by serialization.
6. **Workers/webhooks/DB projections.** Inbound webhook "bound
   actor" (`dfnew-adr-04-surfaces-selfhost.md:102-104`) with signing/
   replay unspecified; outbound signing open (`:189`); DB read
   projections have no credential/row-scope story and can leak
   private repo names/digests (risks R6). No webhook/DB surface
   ships before its auth+replay+redaction contract; dead-surface
   rule (DF-301 decision 6) applies until then.
7. **Fleet denominator gaming.** DF-304 `n/N` is honest arithmetic
   over classifications the factory itself assigns; classifying
   hard repos `ineligible-*/conflict` shrinks N visibly but still
   shrinks it. Eligibility changes need human-approved membership
   (already recommended, DF-304 open) + classification evidence
   readback; `permission-denied` state missing (risks S3.1 has it,
   DF-304 decision 1 does not); classify→mutate TOCTOU (repo
   archived/branch moved between) needs re-check at lane start.
8. **Self-hosting chain gaps.** DF-305 requires independent issuer
   "where the category requires it" (`dfnew-adr-04-surfaces-selfhost.md:629`)
   — for self-host it must, unconditionally, or Patrik-issued
   self-host claim is self-approval; out-of-band change detection
   assumes no direct push to main (branch protection readback not
   required); `recurring` N=5 window is cherry-pickable unless
   window start is pre-registered in ledger. Plan approval per
   task until recurring (DF-305 open recommendation) — ratify it.
9. **Probe quality.** Structured-output probe N unspecified,
   schema-valid ≠ correct (DF-203 decision 3 admits this); context
   probe at declared size ≠ useful context (r4 #20); throughput on
   fixed prompts is gameable by caching. S2.1 task-success bar
   (≥30 trials, r4 B1) gates P2 entry; probe record includes
   failures, not only verdict.
10. **Panel approval UX.** DF-302 fixture labelling and handshake
    are good; missing: panel session auth/CSRF, approval dialog
    showing manifest digest + capability/network/secret/cap diff
    (B-P0-1/B-P0-5), and tap-fatigue guard (batch approve =
    rubber stamp; DF-107 question volume). Patrik's screen remains
    acceptance (DF-302), probes are fixture-scoped (DF-112).
11. **Slop seam execution.** Seam-1 `slop verify` inside task
    verification: binary provenance/digest, report producer
    identity, zero-executed-class = gap (harmonization C6) must be
    in DF-209 evidence shape before seam code; V-tier never upgrades
    scope (DF-303 decision 2 — keep). Seam-2 deriver emitting slop
    definitions is code generation: same lane/verification rules
    as any generated file, provenance in receipt.
12. **Acceptance independence.** Escape/cap/injection suites
    authored by mechanism builders = count theatre (r4 #2/#3).
    Sealed fixtures, same-model limitation stated in wording;
    suite must include B-P0-2/3/5/8/11 cases or P2 gate is green
    by construction.

---

## Harmonization with slop (adopt, don't re-litigate)

- Annex C1/C4/C5/C6/C7 (hash preimage, envelope, ledger law,
  evidence seam, identity/capability/effects vocabulary) supersede
  conflicting DF text; B-P0-12 is the execution-side consequence.
- r4 A7 (MCP stored injection) applies to **both** systems;
  B-P0-5 is the dfnew instance. One rule, both READMEs.
- r4 B1–B4 (probe-derived caps, priced hardware, egress/DNS,
  producer honesty) are B-P0-6/7/8/10 here — same fixes, DF-20x
  clause-level. Cap numbers remain Patrik's, after probe data.
- Scope/rung law is one law: dfnew scope labels ≡ slop rung
  sentence; cutting `governed-e2e`/panel/TUI swaps wording same
  commit (DF-301 decision 6/7, DF-306 cut order).
- No mutual blocking stands (DF-303 decision 4): none of the P0s
  above require slop to exist; seam-1 evidence kind stays reserved-
  unusable until its gate (harmonization C6).

## Fixes before ADR approval — checklist

Paper amendments (no Patrik tap needed beyond bundle approval):
B-P0-1 manifest binding, B-P0-2/3 fresh-container verification,
B-P0-4 read lanes, B-P0-5 actor classes + MCP read-only default,
B-P0-7 cap schema/accounting (numbers excluded), B-P0-8 combination
law + egress/secret hardening, B-P0-9 resource-scoped adapter,
B-P0-10 governed-e2e gate/demo removal + re-readback, B-P0-11 host
git hardening, B-P0-12 annex-first ordering.

Patrik taps (in order): (1) scope model + substrate annex
(harmonization §8.2–3); (2) `local` definition + hardware path
with S2.1 probe data, cap numbers after probe (r4 taps 8–9);
(3) GitHub App/second-identity trigger — or accept governed-e2e
unissuable through maturita and say so in demo arc; (4) token
scope ceiling for reused identity; (5) `tool.shell`/`fs.read_tree`
defaults (recommend off/off).

Spikes that must precede the claims they gate: S2.1 (capability+
caps), S2.3 extended with B-P0-2/8/11 cases, S2.5 extended with
staged-producer re-readback (B-P0-10), MCP injection fixture at P0
(B-P0-5). Until then: P0/P1 truth machinery may proceed once
B-P0-5/12 land; P2 executor claims, governed wording, and
self-hosting wording do not exist yet — stated plainly, per DF-112.

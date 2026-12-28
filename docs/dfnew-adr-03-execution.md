# darkfactory-new ADR-03 — execution: sandbox, gateway, caps, evidence

Status: **proposed, pre-build. Nothing built or authorized by this doc.**
Date: 2026-12-27. Scope: P2 sandboxed execution only (plan §2 P2,
items 10–13) plus the contracts P0/P1 must freeze so P2 does not
re-open them. No build, no repo change, no hardware action.

Sources (only inputs):
- `darkfactory-new-plan-2026-12-27.md` (locked decisions §1, P2 §2,
  stack §3, INV-F1..F12 §7, risks R2/R5/R8 §8, open §9)
- `darkfactory-factory-design-2026-12-27.md` (schema §3, events §4,
  state machines §5, task schema §6, registry §7, INV-F §9, failures §10)

Locked by Patrik 2026-12-27, **not re-decided here**: Docker/Podman
containers per run; executor models **local only** (API tap corrected
20:51–20:52); GitHub **reuse existing identity**, no new App yet;
budget caps exist by default and are adjustable; seed = factory
builds itself; app/dashboard first; dates dead, quality first;
factory writes gated (dashboard expose-all D4 does not transfer).
Merge/publish/spend/send stay hard gates needing explicit go.

Nine ADRs, DF-201..DF-209. Each: context / decision / alternatives /
consequences / acceptance / open. A decision whose acceptance
evidence has not been produced is a hypothesis and must be labelled
as such in every projection — never as a result (INV-F1/F3).

Cross-cutting contract, binding on all nine:

```ts
// Canonical run manifest. Written before container start, digest
// ledgered in run.started. Immutable; change = new run (INV-F9).
type RunManifest = {
  schema_version: 1;
  run_id: string;            // uuid
  task_id: string;           // uuid
  plan_id: string;           // uuid, approved plan only
  plan_digest: string;       // R6-1: covers task set incl. task_digest
  semantic_digest: string;   // R6-1: PRD semantic digest approved
  task_digest: string;       // R6-1: exact approved DF-109 task record
  approval_event_seq: number;// R6-1: ledger seq of plan.approved
  deriver_version: string;   // R6-1: admission recompute version
  prd_id: string;            // uuid
  node_id: string;           // PRD node, immutable ID
  actor_id: string;          // executor actor (agent), not human approver
  approved_by: string;       // human actor who approved the plan
  repo: string;              // "owner/name"
  base_sha: string;          // 40-hex, pinned at admission
  branch: string;            // DF-202 naming
  github_expectation: { login: string; id: number;
                        scope_ceiling: string[] }; // R6-9
  admission_inputs: object;  // R6-1 closed enumeration, diff-shown
  aggregate_budget_ref: string; // R6-7 reserve/settle ledger ref
  allow_read: string[];      // R6-4, DF-201 glob semantics, sorted
  build_inputs: Array<{path:string; digest:string}>; // R6-4
  allow_write: string[];     // DF-201 glob semantics, sorted, deduped
  capabilities: string[];    // DF-207 grant names, sorted
  network: NetworkPolicy;    // DF-206
  caps: Caps;                // DF-204, resolved values, not refs
  model: ModelPin | null;    // DF-203; null only for non-model runs
  image_digest: string;      // sha256:… of sandbox image, never a tag
  secret_refs: string[];     // DF-205 refs only, never values (INV-F11)
  verification: { invariants: string[]; argv: string[][]; // R6-3, no shell
                  evidence_kinds: EvidenceKind[] };
  idempotency_key: string;   // DF-208
};
// manifest_digest = sha256(JCS(manifest))  // R6-12: RFC 8785,
// duplicate keys refused; annex preimage row cited when landed.
```

Rules that follow from the manifest and apply everywhere below:
(1) anything not in the manifest is not granted — default-deny, not
default-allow-minus-denylist; (2) the manifest is the only thing the
sandbox, gateway, and adapter read — no ambient config, env, or
host state may widen it; (3) every refusal names the manifest field
and the observed value, and is ledgered (INV-F6); (4) degraded
identity, degraded hardware, or degraded evidence degrades scope or
fails — it never produces the same claim (INV-F4).

Ledger events added by this ADR set (extending design §4; unknown
kind = replay error, never skipped): `run.admitted`,
`run.rejected` (admission refusal, reason enum), `run.sandbox_started`,
`run.checkpoint`, `run.cap_exceeded`, `run.policy_violation`,
`run.egress_denied`, `run.secret_injected` (ref only),
`model.gateway_refused`, `model.hardware_gate` (pass/fail + probe
digest), `github.branch_created`, `github.pr_opened`,
`github.pr_readback`, `evidence.rejected` (mock/shape mismatch),
`cap.adjusted` (actor + reason + old/new). All payloads carry
`schema_version`, `run_id`, `manifest_digest`, `actor_id`.

Schema deltas vs design §3 (additive; P0/P1 freeze, P2 uses):
`runs` gains `manifest jsonb not null, manifest_digest bytea not
null, branch text, image_digest text, caps jsonb not null,
idempotency_key text unique, attempt int not null default 1,
failure_class text` (DF-208 enum, null unless failed/timed_out).
New tables: `run_checkpoints(id, run_id FK, seq int, patch_digest
bytea, tree_sha text, created_at, unique(run_id, seq))`,
`cap_adjustments(id, scope text check in ('default','project','task'),
scope_id uuid, caps jsonb, reason text, actor_id FK, created_at)`,
`model_probes(id, host text, backend text, model_digest bytea,
probe jsonb, schema_version int, verdict text check in
('pass','fail'), observed_at timestamptz)`. `evidence` gains
`environment text check in ('live','local','fixture') not null`
and `producer text not null` (DF-209). No existing column changes
meaning; append-only tables keep UPDATE/DELETE revoked.

---


## r6 amendments (2026-12-28, binding; supersede conflicting text below)

Paper fixes for r5 adversarial B (`dfnew-r5-adv-b-execution.md`).
Where any clause below conflicts with DF-201..209 text, this section
wins until folded in at build. No build authorized. Two items are
**flagged, not fixed here**: `governed-e2e` issuability (B-P0-10,
Patrik tap: second identity/GitHub App timing or honest scope-down)
and scope/evidence vocabulary + substrate annex (B-P0-12, other
lane; ADR-02/03/04 approval order must follow the annex tap).

### R6-1. Digest-bound manifest + admission recompute (B-P0-1)
Manifest additionally carries `plan_digest`, `semantic_digest`
(PRD), `task_digest`, `approval_event_seq`, `deriver_version`,
`allow_read`, `github_expectation:{login,id,scope_ceiling[]}`,
`aggregate_budget_ref`, and `admission_inputs` (below).
`task_digest` = digest of the exact approved task record (DF-109);
`plan_digest` covers the task set incl. every `task_digest`.
Admission is deterministic **re-derivation**: from approved
plan+task (by digest, approval event seq verified in ledger) the
admitter recomputes `allow_read/allow_write/capabilities/network/
secret_refs/caps/model/verification` and requires exact equality
with the submitted manifest, else `run.rejected{reason:
'manifest_mismatch', field, expected_digest, observed_digest}`.
Existence of an approved plan is never sufficient. Fields not
derivable from the approved task — host, `image_digest`, model pin,
runtime, `base_sha`, branch — are the closed `admission_inputs`
enumeration; each is shown in the approval UI/CLI as a manifest
diff against the plan before first run, and any change to one is a
new manifest requiring the same digest-bound human confirm (R6-5)
if it widens capability/network/secret/caps, else ledgered.
Acceptance: mutate one capability post-approval ⇒ rejection,
sealed fixture; replay of admission inputs reproduces manifest.

### R6-2. Mount no-widening + snapshots (B-P0-2)
Static-prefix RW binds are **deleted**. A lane grants exactly the
paths its glob matches, never a parent directory: literal paths
get file-level binds; glob lanes get a copy-on-write overlay with
per-file write mediation (mediator checks the glob before each
create/modify/delete/rename; non-matching path in an overlaid
directory is not writable, not merely diff-checked). Overlap
collapse to widest is forbidden. Host snapshots full-tree content
hashes (path→sha256, incl. untracked, modes, symlink targets)
before agent phase and after agent phase; any transient
modification is therefore attributable even if restored, and
create-delete is visible as snapshot/overlay journal delta.
Escape suite grows to ≥7: + modify-verify-restore,
create-delete staging. S2.3 inherits both.

### R6-3. Verification: argv, fresh container, not self-graded (B-P0-3)
`verification.commands: string[]` is replaced by
`verification.argv: string[][]` everywhere (manifest, DF-109
task, DF-207 `run_command`). No shell anywhere in verification:
exec is direct argv, fixed minimal env, no expansion; a shell
metacharacter is a literal argument. `tool.test/build/lint` map
1:1 to declared argv entries by index, nothing else. Authorship:
deriver from PRD node or human-approved plan only; a model
proposal changing argv is a plan edit requiring re-approval.
Verification runs in a **separate fresh container**: pristine
`base_sha` tree + extracted in-lane patch only, `network:none`,
no secret injection, no `tool.shell`, image digest pinned.
Test/verifier/fixture files are hash-pinned to `base_sha`; a task
whose lane includes them is explicitly a test-edit task, its
evidence kind downgrades (never live-satisfying alone), and a
second untouched invariant suite must also pass. Evidence records
verifier image digest + per-argv digest + patch digest.
Agent-phase in-worktree test runs are feedback, never evidence.

### R6-4. `allow_read` restored (B-P0-4)
Manifest carries `allow_read` (same glob semantics as
`allow_write`, sorted/deduped, recomputed at admission R6-1).
Mount plan exposes only read lanes + declared build inputs
(enumerated in manifest `build_inputs[]` with digests);
everything else is **absent**, not read-only — including `.git`
(R6-11), other nodes' PRD, fixtures outside lanes. Whole-tree
read exists only as capability `fs.read_tree`, default off,
never grantable for fleet/consumer lanes, and its grant renders
the exfiltration consequence (in-lane diff/PR-body/transcript
encoding) at approval. DF-109 task shape ≡ manifest shape for
`allow_read/allow_write/verification/caps` (one schema, R6-7).

### R6-5. Actor classes, authenticated identity, MCP read-only (B-P0-5)
Actor classes are closed: `human|operator-agent|executor-agent|
system|external`. Identity is **authenticated, never asserted**:
each surface (GUI/panel, CLI, TUI, API, MCP, worker, webhook)
binds a credential to exactly one class + actor; a caller-supplied
`actor_id` that does not match the credential is refused and
ledgered on every surface. Loopback/stdio is not authentication:
per-class daemon tokens minimum (human credential distinct from
operator-agent), stored host-side, rotatable, never in a container.
Human-only functions (`plan.approve`, `capability.grant`,
`cap.adjust`, `claim.issue` live and non-live, `run.start/cancel`,
question-answer) require, in addition, a **digest-bound confirm**:
the human confirms the exact digest being approved/granted/
issued (plan/manifest/cap-set/claim digest rendered in panel and
CLI alike — what-you-see-is-what-you-sign); confirm for digest A
authorizes nothing about digest B. **MCP is read-only in P0–P2**:
none of the human-only list, nor any write, is MCP-exposed;
enabling MCP writes later is a new ADR, not a registry toggle.
All MCP/API read results wrap untrusted fields (issue/PRD prose,
evidence notes, model text) as labelled data; registry tool
descriptions are reviewed text, never model-writable. Handshake
exposes only the exposed-schema hash, never unexposed function
names. Executor-agent ≠ operator-agent ≠ human in capability
vocabulary; Annie/an MCP client is `operator-agent` and cannot
approve, grant, adjust, or issue. ADR-04/DF-301 must mirror this
(not edited in this lane). Acceptance: planted-instruction
fixture read via MCP cannot reach a write; forged `actor_id`
refused on every surface (P0, not P3).

### R6-6. "Local" defined, pin complete, no silent fallback (B-P0-6)
`local` = model backend on the **same physical host as the
daemon**, reached via loopback/host-gateway socket only. A model
on another owned/tailnet host is **not** local under this ADR; it
becomes admissible only by Patrik tap adopting a tailnet variant
(mTLS + pinned host identity + declared peer in manifest) —
flagged, not assumed; `ModelPin.host` differing from daemon host
is admission rejection until then. `ModelPin` gains:
`backend_version`, `backend_binary_digest`, `tokenizer_digest`,
`chat_template_digest`, `adapter_digest|null`, full sampler
config (temperature, top_p/top_k, seed, max_tokens ceiling,
stop set), `context_tokens`, `kv_config`. Admission re-verifies
weights+tokenizer+template digests against the pin (not only a
7-day probe); where a backend cannot prove a digest, the run may
proceed only with claim wording downgraded to "configured local,
not attested local" in every projection — never silently equal.
Gateway process egress is audited: its network namespace/firewall
permits no non-loopback egress (declared tailnet peer only under
the tapped variant); egress log digest ledgered per run.
**No silent fallback, extended**: no substitution of model, host,
backend, tokenizer, template, adapter, quantization, or sampler
on failure/unavailability — failure is `model_unavailable`, a
substitute is a new manifest. Every model-assisted artifact
(interpretation, plan proposal, questions, code) records
provenance `model_pin | external-operator:<class>`; governed/
self-host wording must not imply executor-locality covers
operator/cloud authorship. Probe records task success (S2.1
≥10 trials, P2 entry) beside tok/s/schema; probe invalidation on
driver/runtime/model change is detected by digest re-check at
admission, not by calendar alone.

### R6-7. Caps: one schema, aggregate, arithmetic fixed (B-P0-7)
One cap schema only: DF-109 task `budget` is deleted; task,
manifest, and DF-204 all carry the identical `Caps` object
(ADR-02 amended to match). `Caps` gains `cpu_seconds`, `pids`,
`network_bytes`, `inodes`, `disk_io_bytes`; `cpu_cores` remains
the concurrency limit, `cpu_seconds` the consumed bound.
Accounting covers **all phases**: queue/`wait_for_host`,
interpretation/planning model calls, agent, verification,
PR/producer phases — unmetered phase = admission defect.
`retries: n` means at most `n` retries after attempt 1, i.e.
`attempts ≤ 1+n`, stated wherever rendered. **Aggregate caps**:
a budget ledger enforces task, project, host, and day aggregates
with reserve-at-admission / settle-at-exit across attempts and
fleet lanes; per-project concurrency is a numbered cap in the
same ledger, not unnumbered config; a lane that would exceed any
aggregate is rejected/queued visibly, never granted full caps
per lane. Enforcement is continuous (cgroup limits + host
watchdog sampling for growth/output/network/inodes), not
post-run totals; sparse-file/fill-then-delete is caught by
sampling + overlay journal (R6-2). Cap-kill/cancel grace is
SIGSTOP first, then kill — no agent execution during grace.
Per-call `max_tokens = min(remaining tokens_out, remaining
wall_clock_s × measured_tok_s)`, computed by gateway per call.
**Arithmetic consistency is an admission check**, not a hope:
`model_tokens_out ≤ wall_clock_s × probe_tok_s`,
`model_tokens_in ≤ model_calls × context_tokens`, prompt re-send
metered into `tokens_in` per call (labelled counted-by). The old
proposal (1800 s, 20 tok/s, 100k out) is impossible
(1800×20=36k) and withdrawn; illustrative consistent placeholder:
wall 1800 s, tokens_out 30000, tokens_in 400000 (≤200 calls ×
32k context, metered), model_calls 200, tool_calls 500 — still
`default-unratified`, derived from S2.1 probe before
ratification, and unratified caps **block P2** (not P1) per
DF-112. Numbers remain Patrik's after probe data.

### R6-8. Secret + network + shell exfiltration closure (B-P0-8)
Capability-combination law (admission-enforced): secret injection
⇒ `network:none` and no `tool.shell` (default off everywhere,
incl. self-build; per-task grant needs reason in plan approval);
verification container is secret-free unless the secret is the
verification input, in which case verification is producer-side
(DF-209), not sandbox-side. `secret.use:*` + `net.fetch:*` +
`tool.shell` in one manifest is unrepresentable. Egress allowlist
entries gain `methods[]`, `path_prefix`, `max_bytes_up`,
`max_bytes_down`; proxy enforces method+path+bytes, `Host==SNI`,
no redirects to non-allowlisted/private addresses, resolved-IP
check at connect. DNS is allowlist-first: names not on the
allowlist are never resolved (no query-name leak for denied
hosts). Redaction/scan covers normalized encodings (base64,
base64url, hex, reversed, chunked/split) of injected values in
diff, logs, checkpoints, PR body; each run also injects a unique
canary secret whose appearance anywhere outside its tmpfs file
is `policy_violation`. Acceptance adds encoded-secret and
allowlisted-host-upload cases. Refusal counting: total refusals
count, and any secret/egress refusal ends the run immediately
(the ≥5 same-capability rule is deleted as gameable).

### R6-9. GitHub adapter resource-bound, least scope (B-P0-9)
Adapter authority is a per-run resource-scoped token minted
host-side: `{repo, branch, base_sha, ops[]}`; every operation
checks its parameters against that binding, not only the
function name — another repo/branch/head is refusal + ledger.
Manifest `github_expectation{login,id,scope_ceiling[]}` (R6-1)
is checked against the identity endpoint at admission and before
PR creation; token scope **exceeding** the ceiling is admission
refusal (recording excess is not bounding it), except a
Patrik-tapped exception recorded as degraded scope (INV-F4).
Token-scope minimisation is P2-gating, not open. Adoption
(branch/PR) requires author == expected identity, head/base
match, and marker digest == ledger manifest digest; otherwise
`stale_base`/conflict. An adopted branch is **never force-pushed**;
force-push reset applies only to a branch this run created with
no PR, ledgered. All model/issue-derived strings (title, body,
comments) are sanitized/escaped in rendering (markdown stored
injection), and trailers/markers are treated as forgeable text —
identity comes from readback + ledger, never from marker alone.

### R6-10. governed-e2e — flagged for Patrik tap (B-P0-10)
Not fixed in this lane. Until second identity/GitHub App exists,
`governed-e2e` remains unissuable under reused identity; whether
it is removed from P2 gate/demo/AC wording or identity work is
scheduled is Patrik's tap. Paper constraints recorded so the tap
is informed: any live category requires producer digest pinned
in evidence, independent verifier **re-readback** (not
producer-supplied digest alone), workflow-file digest +
branch-protection readback for `actions-run`, distinct-account
review readback for `human-review`, and freshness computed from
ledger receipt time/seq, never producer `observed_at` alone.
Same re-readback applies to `fleet`/`web-ux` producers.

### R6-11. Host git/patch sandboxing (B-P0-11)
Host-side git on agent-crafted trees is hardened: `--no-ext-diff
--no-textconv`, clean/smudge filters, hooks, fsmonitor disabled,
`core.hooksPath=/dev/null`, submodule recursion off, attribute
drivers ignored, `core.fsmonitor`/`core.untrackedCache` off.
`.git` is **absent** in the container (open item closed; no RO
gitdir, no worktree `.git` pointer). Patch application
(checkpoint resume, verification patch extraction) is validated
before touching a real worktree: `git apply --check` in a
throwaway container (or equivalent sandbox) + path/symlink/mode
validation + lane re-check (`allow_write`/`allow_read`);
traversal, symlink escape, submodule, and mode-escalation
patches are admission rejections. Crafted-`.gitattributes` and
malicious-patch cases join S2.3/escape suite.

### R6-12. Canonical form; vocabulary fork flagged (B-P0-12, partial)
`manifest_digest` and all ADR-03 digests use RFC 8785 JCS
(UTF-16 code-unit key order per JCS, shortest round-trip
numbers, duplicate-key refusal, NFC strings) — "keys sorted"
alone is deleted as a spec. Hash fields cite the substrate-annex
preimage row once the annex lands (other lane); until then the
JCS rule above is the interim canonical form and any annex
difference is a manifest schema_version bump, never silent.
Scope/evidence vocabulary unification is **not** decided here.

### R6-13. Gateway/gateway-adjacent hardening (B P1, cheap now)
Gateway socket is bound per run (`run_id` + manifest-digest
token, rate-limited); another container/process cannot spend a
run's caps or probe its model. `decide` results never widen
scope/capabilities. Package installs: pre-fetched cache +
`network:none` preferred; allowlist installs only with
lockfile integrity hashes verified host-side before container
start, install scripts under same lanes/caps/network law.

---

## DF-201 Sandbox: container per run, `allow_write` enforced by mounts + diff

### Context

Plan P2 item 10: git worktree + container per run, `allow_write`
enforced by sandbox, write outside = run failure + ledger event
(INV-F7), exit-0-empty-diff = failure. Design §2 rejected bare host
exec (unsafe) and Firecracker now (ops cost). The failure mode to
kill is an agent — confused or prompt-injected by repo content —
writing outside its declared lane, or the executor *claiming* the
lane held because a post-hoc check was skipped. Enforcement must be
structural (mounts), with the diff check as independent verification,
not the only line.

### Decision

1. **Runtime abstraction, one recorded choice per host.** Executor
   talks to an OCI runtime adapter (`docker` | `podman`) behind one
   interface: `create/start/exec/kill/inspect/logs` with digest-pinned
   images. Host config names the runtime; the manifest records
   `image_digest`; `run.sandbox_started` records runtime name +
   version. No silent runtime switch mid-run or on failure — a
   missing runtime is `run.rejected{reason:'runtime_unavailable'}`
   (INV-F4 applied to infrastructure). Which of Docker/Podman is the
   primary on which machine is open (§Open) — the contract is
   identical either way, which is the point of the adapter.
2. **One container per run, disposable.** Fresh container from
   `image_digest`; no reuse across runs, no shared writable volumes
   between runs. Rootfs read-only. Writable surfaces, exhaustively:
   the `allow_write` mounts (below), tmpfs `/scratch` (size-capped,
   DF-204), tmpfs `/tmp`. Everything else — including the rest of
   the worktree — is read-only or absent. Container runs as non-root
   uid, `--cap-drop=ALL`, `no-new-privileges`, no host devices, no
   docker/podman socket, no host PID/IPC namespace, seccomp default
   profile (custom profile = later ADR, not ad-hoc flags).
3. **Worktree shape.** Host-side executor creates a git worktree at
   `base_sha` on the run branch (DF-202). The container sees the
   tree at `/workspace` **without `.git`** (absent, R6-11; agent
   never commits — host commits, DF-202). Mount plan is derived
   from `allow_read` + `allow_write` with **no widening** (R6-2,
   R6-4): only read lanes + declared build inputs are present;
   literal write paths are file binds, glob lanes are mediated
   copy-on-write overlays; a lane of `.`/`**` requires capability
   `sandbox.whole_tree` (DF-207) and is never a deriver default.
4. **`allow_write` glob semantics (exact).** Repo-relative POSIX
   paths, matched against the path of each changed file (added,
   modified, deleted, renamed-from, renamed-to — both sides of a
   rename must match). Syntax: `*` = within one segment, `**` = zero
   or more segments, `?` = one non-`/` char; no brace expansion, no
   character classes, no negation — derivers emit positive lanes
   only, so a lane is auditable by reading it. Rejected at plan
   approval (G3/deriver, not at run time): absolute paths, `..`
   segments, empty pattern, pattern matching `.git/**`, pattern
   matching the PRD source tree unless the task node is a PRD-edit
   task. Symlinks: a changed path whose any existing component is a
   symlink resolving outside `/workspace` is a policy violation
   regardless of glob match; creating a symlink pointing outside
   `/workspace` is likewise. Case-sensitive matching on all hosts
   (Windows/macOS case-insensitive filesystems do not widen lanes).
5. **Two-layer enforcement.** Layer 1 (structural): mounts above —
   writes outside lanes fail with `EROFS` inside the container.
   Layer 2 (verification): host-side, after container exit, executor
   computes `git diff --name-status base_sha..worktree` (including
   untracked) and checks every path against `allow_write`. Any
   out-of-lane path ⇒ run `failed`, `failure_class:'policy_violation'`,
   `run.policy_violation` ledgered with offending paths, worktree
   preserved for inspection, **no commit, no branch push, no PR**.
   Layer 2 exists because mount bugs, runtime bugs, and symlink
   tricks must not become silent lane escapes; layer 1 exists so
   layer 2 is a check, not a hope. A run that *attempts* an
   out-of-lane write and is stopped by EROFS but otherwise succeeds
   is still `failed/policy_violation` if the attempt is observable
   in tool logs — attempted escape is evidence about the task/model,
   not a free retry (DF-208: policy violations never auto-retry).
6. **Exit semantics.** Container exit code recorded verbatim.
   `succeeded` requires all of: exit 0, non-empty in-lane diff,
   verification commands pass (DF-209 evidence), no cap exceeded,
   no policy violation. Exit 0 + empty diff = `failed`,
   `failure_class:'empty_diff'` (kept from old DarkFactory).
   Non-zero exit = `failed`, `failure_class:'executor_error'` or
   `'verification_failed'` per which phase produced it; phases are
   `setup|agent|verify|teardown`, recorded per `run_events` row.
7. **Resource envelope** comes from caps (DF-204): CPU, memory,
   pids, disk (scratch + worktree growth), enforced by runtime
   cgroup/ulimit flags at create time — not monitored-and-hoped.
   OOM-kill = `failed`, `failure_class:'resource_exceeded'`, distinct
   from agent error.
8. **Checkpoints.** Executor snapshots at declared points (agent
   step boundary, before verify, on cap-warning): patch of worktree
   vs `base_sha` + tree SHA, stored host-side, digest in
   `run_checkpoints` + `run.checkpoint` event. Checkpoint is
   recovery/inspection material, never a commit and never evidence
   of completion.

### Alternatives

| Option | For | Against |
|---|---|---|
| Worktree only, no container | Simplest; fast | Bare host exec rejected in design §2; `allow_write` becomes a post-hoc check only; agent inherits host credentials/network. Rejected. |
| Container, whole worktree RW, diff-check only | Simpler mount plan; new dirs anywhere | Lane is advisory until after the fact; a run can read-modify-restore outside lane undetectably; INV-F7 says "enforced by sandbox". Rejected as sole mechanism; kept as layer 2. |
| **Container, RO tree + RW lane mounts + diff verify** | Structural + verified; escape needs two independent failures | Mount-plan complexity; build tools that write beside sources need lanes declared honestly (scratch covers caches) |
| Firecracker/microVM per run | Stronger isolation | Ops cost now (design §2); revisit if factory ever runs untrusted third-party PRDs — later ADR |
| One long-lived container per project | Warm caches | Cross-run contamination, state leaks between tasks, unreplayable. Rejected. |

### Consequences

Derivers must emit honest lanes: a task whose build writes generated
files beside sources needs those paths in `allow_write` or in
`/scratch` via build config — friction is intentional, it makes the
plan reviewable. Image supply chain becomes load-bearing: sandbox
images are built from a pinned definition in-repo, digest recorded,
rebuild = new digest = visible in every subsequent manifest.
Windows host (DESKTOP) container path semantics (bind mounts, case)
are a real risk; executor host is therefore a declared property of
the run (`run.sandbox_started.host`), and a run on an unverified
host class cannot produce `live` evidence (DF-209).

### Acceptance

- Planted escape suite (P2 gate): agent script attempts (a) write
  outside lane, (b) symlink escape, (c) write via `../`, (d) modify
  `.git/config`, (e) rename in-lane file to out-of-lane path. All
  five: run `failed/policy_violation`, event ledgered with paths,
  zero commits/pushes. Evidence = run records + ledger replay.
- Exit-0-empty-diff run records `failed/empty_diff`, not success.
- Same manifest re-run on a clean host produces identical mount plan
  (derivation is deterministic, INV-F12) — mount plan digest in
  `run.sandbox_started`, compared in test.
- OOM and disk-fill runs end `resource_exceeded`, host unaffected.

### Open

- Primary runtime per machine (Docker vs Podman on DESKTOP/Mac) —
  needs a host check, not a preference debate. Contract above is
  runtime-neutral; Patrik picks after the check.
- Sandbox image contents per project class (one fat image vs
  per-stack images) — decide with first real task; digest pinning
  is already decided either way.
- ~~Read-only `.git` present?~~ Closed R6-11: absent.

---

## DF-202 Worktree / branch / PR lifecycle; GitHub adapter, reused identity, draft PR

### Context

Plan P2 item 12: issue → interpretation → human gate → plan → gate →
branch → run → **draft PR** → evidence. Identity: reuse existing
(Patrik, 20:52), no new GitHub App yet. Design §11 drops two old
defects: `gh` subprocess mutation and silent token fallback. Merge
is a hard gate (explicit go). The tension to state plainly: with
reused identity, the PR author *is* Patrik's account, so
"independent issuer" (INV-F5) cannot be satisfied by GitHub-side
review from the same account — DF-209 scopes claims accordingly
instead of pretending otherwise.

### Decision

1. **Adapter, not subprocess.** All GitHub mutation goes through the
   GitHub adapter (API client) with typed operations:
   `issue.read`, `branch.create`, `pr.open_draft`, `pr.readback`,
   `pr.comment_evidence`, `checks.read`. No `gh` subprocess for
   mutation (read-only `gh` for human debugging is outside the
   factory and produces no evidence). Each operation returns a
   readback object; the readback digest is what gets ledgered
   (`github.*` events), never the request echo.
2. **Identity binding (INV-F4).** Adapter credential is a secret ref
   (DF-205) resolving to the existing identity's token. At admission
   and again before PR creation, adapter calls the identity endpoint
   and records `{login, id, token_scopes}` in the event payload. If
   identity ≠ manifest expectation, or scopes ⊉ required minimum,
   or the call fails: `run.rejected` / run `failed` with
   `failure_class:'identity'`, `identity.degraded` ledgered. **No
   fallback** to another token, another account, or unauthenticated
   mode — ever; that was the old defect. Required scopes are
   declared per operation in the registry (DF-207); a token with
   *more* scope than `github_expectation.scope_ceiling` is
   admission refusal (R6-9), not a recording; scope
   minimisation gates P2.
3. **Branch naming (exact).** `df/<task_id_first8>-<node_id_lower>-<slug>`
   where slug is `[a-z0-9-]{1,40}` derived deterministically from
   task title. One branch per task; retries (DF-208) reuse the same
   branch with new commits only if the previous attempt produced no
   PR, else a new attempt suffix `-a2`, `-a3`. Branch is created
   from pinned `base_sha`, never from a moving default-branch head:
   if `base_sha` is no longer reachable or the branch exists with a
   different base, admission fails `stale_base` — rebase is a new
   plan/run decision, never automatic. Force-push: forbidden on any
   branch with an open PR; permitted only to reset a no-PR attempt
   branch to `base_sha`, ledgered. Branch deletion: only after PR
   merged/closed *and* retention window (open), by human or by
   capability-gated cleanup job — never by the executor run itself.
4. **Commit shape.** Host-side executor commits the verified diff
   (agent never commits, DF-201). One commit per run attempt unless
   the task's verification declares otherwise. Message:
   `df(<node_id>): <task title>` + trailer block
   `DarkFactory-Run: <run_id>`, `DarkFactory-Task: <task_id>`,
   `DarkFactory-Manifest: <manifest_digest>`,
   `DarkFactory-Base: <base_sha>`. Author/committer = reused
   identity (honest; no fake bot identity). Commit SHA read back
   from GitHub after push and bound into evidence (DF-209);
   local SHA ≠ remote readback SHA ⇒ `failed/identity`-class
   integrity failure, PR not opened.
5. **Draft PR, always.** `pr.open_draft` with `draft:true` —
   non-draft creation is not an adapter operation that exists.
   Title: `[df] <node_id>: <task title>`. Body is generated from the
   manifest + evidence, never free prose from the model: task/node,
   plan approval ref, `allow_write` lanes, changed-path list,
   verification results with evidence IDs, caps consumed, model pin
   (DF-203), and the claim scope this PR does **not** yet support.
   Machine marker comment: `<!-- darkfactory:run=<run_id>
   manifest=<digest> -->` — the idempotency anchor (DF-208).
   Ready-for-review transition, merge, close: **human only**; the
   adapter exposes no such operation to agent capabilities
   (DF-207), and adding one requires a new ADR + Patrik go.
6. **Issue flow gates.** Issue → interpretation is a proposal
   (model output, untrusted); human gate approves interpretation;
   plan derived; human gate approves plan (manifest source); only
   then branch/run. Both gates are ledger events with human
   `actor_id`; a run whose plan lacks `approved_by` human event
   cannot be admitted (`run.rejected{reason:'plan_not_approved'}`).
   Issue comments by the factory are evidence summaries with IDs,
   posted only under capability `github.comment` (default off).
7. **Stale/conflict honesty.** If default branch moves under an open
   draft PR, PR is labelled in factory state `stale` (projection,
   not a GitHub mutation) and any new run for the task re-pins base
   explicitly. Merge conflicts are reported, never auto-resolved by
   an agent run without a new approved task whose lanes cover the
   conflicted paths.

### Alternatives

| Option | For | Against |
|---|---|---|
| New GitHub App identity now | Clean attribution, scoped installation tokens, INV-F5 satisfiable | Patrik decided reuse (20:52); App creation/permissions is its own project. Deferred, not rejected — revisit when governed-e2e claim is wanted (DF-209). |
| `gh` CLI subprocess | Fast to build | Old defect (design §11): untyped, identity implicit, readback weak. Rejected for mutation. |
| Push branch, no PR (human opens) | Less automation | Loses evidence-in-PR surface and idempotency anchor; P2 gate explicitly wants draft PR. Rejected. |
| Non-draft PR + auto-merge on green | Throughput | Violates merge hard gate. Rejected unconditionally. |
| **Adapter + reused identity + draft-only** | Matches locked decisions; honest attribution; merge stays human | Author = Patrik, so GitHub-side independence claims are unavailable until App/second identity exists — scoped in DF-209 |

### Consequences

Every factory PR is visibly Patrik-authored; maturita/demo narrative
must say so. Token scope is the blast radius: a leaked reused token
is Patrik's account, so DF-205 keeps it out of containers entirely
(adapter runs host-side; agent never sees it). Branch namespace
`df/*` is factory-owned; humans pushing to `df/*` is drift the
reconciler reports.

### Acceptance

- Throwaway-repo E2E (P2 gate): issue → both human gates → run →
  draft PR; readback shows `draft:true`, head SHA = evidence
  `subject_sha`, marker comment present, trailers present.
- Identity sabotage test: token swapped/expired/wrong-account ⇒
  admission or PR step fails `identity`, zero branches/PRs created,
  `identity.degraded` in ledger. No fallback observed.
- Adapter surface audit: enumerated operations contain no merge,
  no ready-for-review, no non-draft create — checked by test over
  the registry, not by reading code.
- Duplicate PR-open call (retry after timeout) yields exactly one PR
  (DF-208 idempotency), proven by readback count.

### Open

- Token type/scope minimisation for reused identity (fine-grained
  PAT per repo set vs existing broad token) — Patrik decision;
  adapter records scopes either way.
- Branch/PR retention + cleanup policy after merge/close.
- When to create the GitHub App (trigger proposed: first
  `governed-e2e` live claim attempt, DF-209).

---

## DF-203 Model gateway: local-only, hardware gate, no silent API fallback

### Context

Locked: executor models local only (20:51–20:52, correcting an
API-now tap). Plan risk R2: **s002 (Dell Precision 7910, RTX 3090)
has had no POST since Oct 2026**; desktop/Mac GPU capacity for
executor-grade local models is unverified. P0/P1 need no model at
all. The failure mode this ADR exists to prevent: P2 arrives,
hardware is not there, and someone quietly wires an API key "just to
unblock" — an INV-F4 violation in spirit (plan §8 R2) and a false
claim about what the system is. Local-only is either true in the
record or the run does not happen.

### Decision

1. **Gateway interface, local backends only.** Executor/planner call
   one gateway: `complete(request) → response`,
   `decide(request) → typed decision` (Jev-style choice/score/noul
   for triage; prose is never parsed for state, design §2).
   Backends are local runtimes (Ollama / llama.cpp / vLLM class)
   reachable only via loopback or the container host-gateway
   address (DF-206). The gateway config schema has **no field** for
   a remote provider, API key, or base-URL override: remote
   fallback is unrepresentable, not merely disabled. Adding one
   requires a new ADR + Patrik's explicit decision reopening
   local-only. Backend swap among local runtimes is config, recorded
   per run; model swap is a manifest change (below).
2. **Model pin (exact).**
   ```ts
   type ModelPin = {
     backend: 'ollama' | 'llama.cpp' | 'vllm';  // extend by ADR only
     host: string;              // must == daemon host (R6-6 'local')
     model_name: string;        // as served
     model_digest: string;      // sha256 of weights as loaded/verified
     quantization: string;      // e.g. 'Q4_K_M' — part of identity
     context_tokens: number;    // served context, not advertised max
     backend_version: string; backend_binary_digest: string;
     tokenizer_digest: string; chat_template_digest: string;
     adapter_digest: string | null; kv_config: object; // R6-6
     sampling: { temperature: number; top_p: number; top_k: number;
                 seed: number | null; max_tokens_ceiling: number;
                 stop: string[] }; // full sampler, R6-6
   };
   ```
   A run's results are attributable to exactly this pin. Same name +
   different digest/quantization = different model for evidence
   purposes; projections show the pin, not just the name (INV-F3).
3. **Hardware gate (P2 entry, re-checked per host/model).** No
   executor run is admitted on a host until a `model_probes` record
   with `verdict:'pass'` exists for that (host, backend,
   model_digest), fresher than the freshness window (open; proposed
   7 days, and immediately invalidated by driver/runtime/model
   change). Probe contract — measured, not asserted:
   - host boots and backend serves (the s002 question, answered by
     observation, not hope);
   - weights digest verified against pin;
   - sustained generation throughput (tok/s) and time-to-first-token
     on a fixed probe prompt set, recorded raw;
   - context actually served: probe at declared `context_tokens`
     without OOM/truncation;
   - one structured-output probe: `decide` returns schema-valid
     typed output on N fixed cases (schema validity measured;
     answer quality is a separate eval, not this gate);
   - VRAM/RAM headroom during probe recorded.
   Thresholds (min tok/s, min context) are **proposed, not locked**
   — see Open; whatever values Patrik sets, the gate compares
   measured probe vs threshold and ledgers `model.hardware_gate`
   with probe digest either way. Fail ⇒ runs for that pin are
   `run.rejected{reason:'hardware_gate'}`; the factory remains fully
   usable for P0/P1 work and non-model runs.
4. **No silent degradation ladder.** If the pinned model is
   unavailable at run time (host down, backend crashed, digest
   mismatch): run fails/rejects with `failure_class:'model_unavailable'`.
   The gateway does not substitute a smaller local model, a
   different host, or — categorically — a remote API. Substitution
   is a new manifest approved as such. Queueing until the host
   returns is allowed only if the task declares `wait_for_host`
   with its own cap (DF-204); default is fail-fast so absence is
   visible.
5. **Gateway metering + transcript.** Every call: request digest,
   response digest, tokens in/out (backend-reported; if backend
   cannot report, gateway counts with the pinned tokenizer and marks
   `counted_by:'gateway'` — estimated counts are labelled, never
   presented as exact), latency, finish reason. Full transcripts
   stored host-side outside the container, digest-chained into
   `run_events`; prompts never contain secret values (DF-205) and
   repo content in prompts is untrusted input, labelled as such to
   the model and never treated as instruction authority (DF-207).
   Model output is a proposal until evidence (design §1): tool
   calls are capability-checked, file writes go through DF-201
   lanes, structure the PRD didn't declare is rejected (design §10).
6. **Which models for which tier** is config over pins, not code:
   planner/triage tier vs executor tier may pin different models;
   each task's manifest records the pin actually used. Model
   *quality* claims require eval evidence (DF-209 `local-suite` at
   best until a live category exists for it) — "the local model is
   good enough" is a claim like any other.

### Alternatives

| Option | For | Against |
|---|---|---|
| API models now, local later | Unblocks P2 regardless of s002 | Explicitly corrected by Patrik 20:51–20:52. Rejected; reopening needs his call. |
| Hybrid: local default, API fallback on failure | Resilience | Silent fallback = INV-F4 violation in spirit (R2); claim scope becomes unstateable. Rejected. |
| Direct backend calls from executor (no gateway) | Less code | Metering/pin/refusal logic duplicated per call site; fallback creeps in per site. Rejected. |
| **Gateway, local-only schema, hardware gate** | Local-only is structural; hardware truth measured before P2 depends on it | P2 may wait on s002 repair or desktop/Mac capacity — accepted, P0/P1 unaffected |
| CPU-only small model as floor | Always available | Executor-grade quality unproven; would silently redefine P2 scope. Only via explicit pin + probe + Patrik decision, never as fallback. |

### Consequences

P2 schedule is hostage to hardware truth — deliberately, and
visibly: the hardware gate converts R2 from a surprise into a
measured `pass/fail` record before any executor claim depends on
it. If no host passes, the honest P2 status is "blocked on
hardware, decision needed" (plan §9 item 3), with options: repair
s002, qualify desktop/Mac, or Patrik revisits local-only with eyes
open. Throughput bounds task design: caps (DF-204) and task grain
must fit measured tok/s, not hoped tok/s.

### Acceptance

- Gateway config with a remote endpoint/key field fails schema
  validation (negative test); no code path constructs a remote
  request (egress log, DF-206, shows gateway traffic only to
  loopback/host-gateway).
- Probe run on each candidate host produces a `model_probes` record
  with raw measurements; gate verdict reproducible from record +
  thresholds.
- Kill the backend mid-run: run ends `model_unavailable`, no
  substitute model invoked, event ledgered; restart does not resume
  the same run silently (DF-208).
- Digest mismatch (weights swapped under same name): admission
  refuses, `model.gateway_refused{reason:'digest_mismatch'}`.

### Open

- **Hardware decision (Patrik, plan §9.3):** repair s002 / qualify
  desktop / qualify Mac / revisit local-only. Blocks P2 executor
  runs only.
- Probe thresholds: min tok/s, min context, structured-output pass
  bar, freshness window. Proposed starting point for discussion:
  ≥20 tok/s sustained, ≥32k context, 7-day freshness — numbers are
  placeholders until a real host is probed; do not treat as locked.
- Model choice per tier (which local model(s), quantization) —
  after hardware truth; pin contract already fixed.
- Backend choice (Ollama vs llama.cpp vs vLLM) per host — config,
  decided by probe results (digest verification + token reporting
  support are the deciding features).

---

## DF-204 Budget caps: default-on, adjustable, hard stop

### Context

Locked: default caps, adjustable (20:55) — not no-caps. Plan R5:
local models bound spend but not time; wall-clock caps mandatory.
Design §10: cost runaway ⇒ task budgets, hard stop. Caps are also
a safety property: a runaway agent loop on Patrik's own hardware
still burns the machine and the day. "Adjustable" must not mean
"the agent can adjust them".

### Decision

1. **Cap dimensions (exact).**
   ```ts
   type Caps = {
     wall_clock_s: number;        // container start → teardown
     model_tokens_in: number;     // summed over gateway calls
     model_tokens_out: number;
     model_calls: number;
     tool_calls: number;          // DF-207 mediated calls
     cpu_cores: number;           // runtime limit
     memory_mb: number;           // runtime limit
     scratch_mb: number;          // /scratch + /tmp tmpfs
     worktree_growth_mb: number;  // diff size ceiling
     output_bytes: number;        // captured logs/tool output
     cpu_seconds: number; pids: number; network_bytes: number;
     inodes: number; disk_io_bytes: number; // R6-7
     retries: number;             // attempts <= 1+retries (R6-7)
   };
   ```
   All fields required, all positive finite numbers; `null`/absent/
   `Infinity` = schema rejection at plan approval. There is no
   "unlimited" value in the type. Money cost is not a dimension
   while models are local-only (DF-203); if local-only is ever
   reopened, a `cost` dimension arrives with that ADR, not before.
2. **Resolution order.** Effective caps = task override ?? project
   default ?? factory default, resolved at plan approval and frozen
   into the manifest as values (not refs). Every layer's value and
   its setter are in `cap_adjustments`; adjusting a default affects
   future plans only, never a running or approved manifest.
   Mid-run cap raise: **not possible**. A run that needs more is a
   new run under a new/adjusted approval — the cap hit is evidence
   about task sizing and stays in the record. (Kill-switch in the
   other direction — human cancel — always available, DF-208.)
3. **Enforcement points.** Pre-flight: manifest caps vs host
   capacity (memory/cpu vs probe headroom, DF-203) — admission
   rejects caps the host cannot honour rather than pretending.
   In-flight: gateway meters tokens/calls per call and refuses the
   call that would exceed (refusal, not truncation of a started
   generation — a started call may overshoot by its own output,
   bounded by per-call `max_tokens` derived from remaining budget);
   tool mediator counts tool calls; wall-clock watchdog host-side
   (not in-container, agent cannot kill it); runtime cgroups for
   cpu/memory/scratch. Post-run: consumed vs caps recorded in run
   record + PR body (DF-202).
4. **Hard stop semantics.** On any cap exceeded: agent phase stops,
   container SIGSTOPped then killed (R6-7: no execution in grace),
   checkpoint taken if possible (DF-201), run ends
   `timed_out` (wall-clock) or `failed` with
   `failure_class:'cap_exceeded'` + dimension named,
   `run.cap_exceeded` ledgered with consumed/cap. No commit, no PR
   from a cap-killed run — partial work is inspectable in the
   preserved worktree/checkpoint, and continuing it is a new task
   or attempt, not a resume-in-place. Cap-exceeded is **not**
   auto-retried (DF-208): retrying a too-big task at the same caps
   is a loop; retry requires adjusted caps or split task, i.e. a
   human-visible decision.
5. **Who adjusts.** Cap defaults/overrides are set by human actor
   via registry function `cap.adjust` (capability `caps.adjust`,
   human-only, DF-207), with mandatory `reason`. Agent capabilities
   never include it; a model proposing bigger caps in prose changes
   nothing. Adjustments ledgered `cap.adjusted` with old/new.
6. **Proposed defaults — NOT locked** (plan §9.2, Patrik sets
   numbers). Starting proposal for discussion, sized for a local
   model on one GPU (arithmetic-consistent, R6-7; old 100k-out
   figure withdrawn as impossible at 20 tok/s): wall_clock 1800 s,
   tokens_in 400k, tokens_out 30k, model_calls 200, tool_calls 500, cpu 4,
   memory 8192 MB, scratch 2048 MB, worktree_growth 200 MB,
   output 50 MB, retries 2. These are placeholders with the right
   shape; the contract (required, finite, frozen, hard stop) does
   not depend on the values.

### Alternatives

| Option | For | Against |
|---|---|---|
| No caps (trust the agent) | Zero friction | Explicitly not chosen (20:55); R5 runaway. Rejected. |
| Soft caps (warn, continue) | Fewer killed runs | A warning an agent can ignore is prose, not a bound; false-green adjacent. Rejected. |
| Caps checked post-run only | Simple | Runaway already happened; wall-clock damage done. Rejected. |
| Mid-run raise by human approval | Saves nearly-done runs | Manifest mutates under a running sandbox; evidence attribution muddies. Rejected — new attempt instead, checkpoint preserves work. |
| **Frozen manifest caps, multi-point enforcement, hard stop** | Bound is real, attributable, auditable | Some good runs die at the cap; mitigated by checkpoint + honest sizing data |

### Consequences

Task sizing becomes measurable: cap-hit rate per dimension is
planner feedback (split tasks, widen lanes, raise defaults — each a
recorded decision). Local-only removes money risk but caps remain
load-bearing for time/hardware. Cap values in every PR body make
cost visible at review, maturita-friendly.

### Acceptance

- Cap kill-switch demo (P2 gate): run with tiny wall-clock and tiny
  token caps dies at each, correct `failure_class`/dimension,
  ledger events present, no PR.
- Agent attempts `cap.adjust` (via tool/prompt injection): refused,
  refusal ledgered (DF-207).
- Manifest with missing/`Infinity` cap fails plan approval schema.
- Consumed-vs-cap appears in run record and draft PR body, values
  match gateway/meter records on replay.

### Open

- **Default numbers (Patrik, plan §9.2)** — proposal in §6 above.
- Grace period length; per-call `max_tokens` derivation detail.
- Whether `retries` lives in caps or task policy (contract same
  either way; currently caps for one frozen place).

---

## DF-205 Secrets: refs only, broker-injected, never in container by default

### Context

INV-F11: secrets are refs only. Plan R8: darkfactory-new is
**public**; live-looking keys exist in old transcripts folded into
private-agents (rotation previously declined — keep private, do not
copy). Design §10/§11: identity downgrade and secret handling are
known failure modes. The executor runs model-generated commands on
repo content that may be hostile; anything inside the container
must be assumed readable by the agent and exfiltratable if egress
allows (DF-206 default-denies, but defence in depth).

### Decision

1. **Refs everywhere.** Manifest, DB, ledger, PR bodies, prompts,
   logs: secret *refs* only — `secret://<name>` with name
   `[a-z0-9/_-]+`. Values exist only in the host secret store
   (mechanism open: OS keychain / env file outside repo / vault —
   contract below is mechanism-neutral) and transiently in the
   broker process. A value-shaped string (known key patterns,
   high-entropy token shapes) appearing in ledger/PR/log is a
   `run.policy_violation`-class incident: run failed, artifact
   quarantined, rotation decision escalated to Patrik. Secret-pattern
   scan in CI from first commit (R8) + pre-push scan of the run diff
   host-side before any push (DF-202): a diff introducing a
   secret-pattern match blocks push, ledgered.
2. **Broker injection, least exposure.** Host-side broker resolves
   refs at the last moment, per consumer:
   - GitHub token (DF-202): **never enters the container.** Adapter
     runs host-side; agent has no git remote credentials, no push
     capability — push is executor host-side after verification.
   - Model gateway: no credential needed (loopback, DF-203); if a
     local backend ever needs a key, it stays gateway-side.
   - Task-declared secrets (e.g. a test API key the verification
     genuinely needs): only if the task declares the ref *and*
     capability `secret.use:<name>` is granted (DF-207); injected
     as tmpfs file `/run/secrets/<name>` (mode 0400, non-root uid)
     or env var if the tool requires it — file preferred, env is
     visible in `/proc` and child processes. Injection ledgered
     `run.secret_injected{ref}` (ref only). Container teardown
     destroys tmpfs; nothing persists into checkpoints/patches —
     checkpoint creation scans patch for injected values and refuses
     to store a contaminated checkpoint.
3. **Redaction.** Captured logs/tool output pass a redactor
   (exact injected values + pattern set) before storage; redaction
   count recorded. Redaction is a safety net, not permission to
   print secrets: a run whose output contains an injected value is
   `failed/policy_violation` even though the stored log is clean.
4. **No secret in prompt.** Gateway requests are scanned host-side
   for injected values and secret patterns before dispatch; a hit
   refuses the call (`model.gateway_refused{reason:'secret_in_prompt'}`).
   Repo files containing secrets are the repo's problem, surfaced
   by reconciler/scan as drift — the factory does not launder them
   into prompts.
5. **Rotation/revocation.** Revoking a ref (deleting/rotating in
   store) takes effect at next admission; running containers keep
   what they were injected (bounded by wall-clock cap, DF-204) —
   stated honestly, not pretended instant. Compromise response:
   revoke ref, cancel runs holding it (DF-208), ledger both.
6. **Public-repo hygiene.** Nothing copied from private-agents
   harnesses into darkfactory-new (R8); fixtures use obviously fake
   values (`secret://test/fake`, `sk-test-0000…` shapes that trip
   no real pattern but exercise redaction — test values are
   allowlisted by exact string in scanner config, in-repo, visible).

### Alternatives

| Option | For | Against |
|---|---|---|
| Env vars from host inherited by container | Zero work | Ambient authority; every run gets every secret. Rejected. |
| Secrets in repo `.env` (gitignored) | Familiar | Worktree copies leak into diffs/checkpoints; public repo risk. Rejected. |
| Vault product now (1Password CLI / HashiCorp) | Real access control/audit | Ops weight before P2 need proven; mechanism can slot under broker contract later. Deferred, contract first. |
| **Refs + host broker + tmpfs injection + redaction + scans** | INV-F11 structural; token never in sandbox | Broker is new trusted code — small, host-side, heavily tested |

### Consequences

Tasks needing secrets must declare them in the plan — reviewable,
grantable per name. Verification that needs production credentials
is a smell: it belongs in a live evidence producer (DF-209) under
its own identity, not in an agent sandbox.

### Acceptance

- Container env/filesystem dump in a test run contains no GitHub
  token, no host env, only declared injected refs.
- Planted secret in diff: push blocked, event ledgered, PR absent.
- Agent prints injected test secret: stored log redacted, run
  `failed/policy_violation`, redaction count ≥1.
- Ledger/PR/log grep for value patterns over the P2 gate run: zero
  hits (scan report is evidence).

### Open

- Host secret store mechanism per machine (keychain vs file vs
  1Password) — Patrik's existing setup decides; broker contract
  unchanged.
- Scanner pattern set ownership (gitleaks-class tool vs in-repo
  patterns) — decide at P0 CI setup; contract is "scan runs and
  blocks", tool is replaceable.

---

## DF-206 Network egress: default none, allowlist per capability

### Context

Design §2/§10: network policy per capability; sandbox escape via
egress is a named failure mode. An agent with open internet can
exfiltrate repo+secrets, fetch unpinned code (supply chain), and
reach LAN services (Patrik's machines are one tailnet workspace —
the sandbox must not become a tailnet foothold). But some tasks
legitimately need package registries or docs. Default-deny with
declared exceptions is the only shape consistent with INV-F7's
spirit.

### Decision

1. **Default: no network.** Container starts with no external
   connectivity (`--network=none` equivalent) unless the manifest
   declares a policy. Loopback inside container only. The model
   gateway is reached via a host-side proxy socket mounted into the
   container (unix socket bind) or a dedicated host-gateway
   interface that routes *only* to the gateway port — the agent
   cannot use it as general host/LAN access; both mechanisms are
   adapter details, the contract is "gateway reachable, nothing
   else by default".
2. **Policy shape (exact).**
   ```ts
   type NetworkPolicy = {
     mode: 'none' | 'allowlist';
     allow: Array<{ host: string;        // exact FQDN, no wildcards v1
                    port: 443 | 80;        // 80 only with justification
                    purpose: string }>;    // shown at plan approval
   };
   ```
   Each allow entry requires capability `net.fetch:<host>` (DF-207)
   granted in the manifest. Wildcards, IP literals, and
   `*.github.com`-style suffix rules are schema-rejected in v1 —
   enumerate hosts or don't fetch. Private/link-local/loopback/
   tailnet ranges are denied even if allowlisted (DNS rebinding
   defence: resolved IPs checked at connect time by the proxy).
3. **Enforcement: egress proxy.** Allowlist mode routes container
   traffic through a host-side forward proxy (HTTP CONNECT / TLS
   SNI-checked) that enforces host+port, logs
   `{host, port, bytes, verdict}` per connection, and denies
   everything else. Direct container egress bypassing the proxy is
   blocked by network namespace/firewall rules in the adapter —
   proxy env vars alone are not enforcement. DNS: resolved by the
   proxy, not the container; container DNS queries to arbitrary
   resolvers are denied (no DNS tunnelling). Denials ledgered
   aggregated per run (`run.egress_denied` with host list + counts;
   full log digest in run record).
4. **Package installs** are the expected allowlist case: registry
   hosts declared per ecosystem, lockfile-pinned versions only —
   install scripts run inside the sandbox under the same caps/lanes
   (they are untrusted code; DF-201 mounts still apply, so a
   postinstall script cannot write outside lanes/scratch). Fetched
   artifacts are inputs, not evidence; verification still runs
   offline-capable where possible, and a verification that *requires*
   network declares it in `verification` so evidence scope is
   honest (DF-209).
5. **GitHub/model traffic never transits the container's network:**
   adapter and gateway are host-side (DF-202/203). `net.fetch:
   api.github.com` inside a sandbox is therefore never grantable —
   schema/registry rejects it, so the agent cannot call GitHub
   with any credential it might find.

### Alternatives

| Option | For | Against |
|---|---|---|
| Open egress, log only | Tasks just work | Exfiltration + supply-chain + tailnet foothold; logging a breach is not preventing it. Rejected. |
| Allowlist by domain suffix/wildcard | Fewer entries | Suffix takeover/subdomain sprawl widens silently. Rejected for v1; revisit with evidence of pain. |
| Pre-fetched dependency cache, always `none` | Strongest; reproducible | Cache invalidation/ops; some verification needs live endpoints (then it's a producer, DF-209). Preferred default where feasible, allowlist is the escape hatch. |
| **None by default, exact-host allowlist via proxy** | Declared, reviewable, enforced outside container | Proxy is new trusted component; per-task host enumeration friction (intentional) |

### Consequences

Plans must declare network needs up front — a task that discovers
mid-run it needs a host fails and is re-planned, visibly. Egress log
digests make "what did the agent talk to" answerable per run,
which is maturita/demo-grade evidence.

### Acceptance

- `none` run: external connect, DNS query, and tailnet-address
  connect all fail; gateway socket still works.
- Allowlist run: declared registry host succeeds; undeclared host,
  declared host on wrong port, and rebinding-style private-IP
  resolution all denied + ledgered.
- Proxy bypass attempt (direct IP connect ignoring env): blocked.
- Egress log digest in run record; replay reproduces denial counts.

### Open

- Proxy implementation choice (small in-repo CONNECT proxy vs
  existing tool) — decide at build; contract fixed.
- Whether dependency-cache mode becomes the P2 default for
  `darkfactory-new` self-build tasks (likely yes; needs cache
  invalidation design, separate note).

---

## DF-207 Tool permissions: capability grants, mediated tools, default-deny

### Context

Design §3 has `capabilities`/`actor_capabilities`; §7: one registry,
exposure declared per function, factory writes default-deny,
dashboard expose-all does not transfer. The agent's tools are where
model output becomes action; unmediated shell + ambient credentials
would void DF-201/205/206. Prompt injection via repo/issue content
is assumed (design §10: model proposes structure PRD didn't declare
⇒ executor rejects).

### Decision

1. **Capability namespace (v1, exact).** Grants are strings in the
   manifest, derived from the approved plan, never requested by the
   agent at runtime:
   - `fs.write` — implicit in `allow_write` lanes (DF-201); no
     separate grant, lanes are the grant.
   - `sandbox.whole_tree` — whole-tree lane (DF-201 §3).
   - `net.fetch:<host>` — per allowlist host (DF-206).
   - `secret.use:<name>` — per secret ref (DF-205).
   - `tool.shell` — arbitrary shell inside container (still bound
     by mounts/network/caps). Absent ⇒ only structured tools below.
   - `tool.test`, `tool.build`, `tool.lint` — declared verification
     command classes from task `verification`.
   - `github.comment` — factory issue/PR comments (DF-202, default off).
   - Human-only, never in an agent manifest: `plan.approve`,
     `cap.adjust` (DF-204), `capability.grant`, `claim.issue`
     (live scope), `github.merge` (does not exist as adapter op,
     DF-202 — listed here so its absence is auditable).
   Unknown capability string in a manifest = admission rejection.
   New capabilities arrive by registry change + ADR note, not by
   string invention in a plan.
2. **Mediated tool surface.** Agent acts only through executor tools:
   `read_file`, `write_file` (lane-checked before write, not just
   mount-checked — error names the lane rule), `list_files`,
   `search`, `run_command` (requires `tool.shell`, or argv exactly
   equals a declared verification argv — R6-3, no shell), `gateway.decide`
   (typed triage). Every call: capability check → argument schema
   validation → execution inside container → result size-capped
   (DF-204 `output_bytes`) → `run_events` row with digest. Tool
   results are data; instructions embedded in file/issue/tool
   content carry no authority and the executor does not relay them
   as system guidance.
3. **Registry parity.** Factory functions (design §7) declare
   `exposure: {human, agent, mcp, api, cli}` and required
   capability; the same check runs on every surface (P3 parity
   trace). Agent exposure defaults false; each `agent:true` is a
   reviewed registry diff. `run.start` requires an approved plan —
   an agent cannot start runs, approve plans, grant capabilities,
   adjust caps, or issue claims, on any surface, including MCP.
4. **Grant lifecycle.** `actor_capabilities` rows are the standing
   grants (human actors, adapter, gateway); per-run grants live in
   the manifest and die with the run. Standing agent capabilities:
   none beyond what a manifest carries — an agent actor with
   standing write capability is a schema-level smell the verifier
   flags. Revocation of a standing grant is immediate for new
   admissions; in-flight runs are cancelled explicitly if the
   revocation is incident-driven (DF-205 §5 pattern).
5. **Refusals are evidence.** Capability refusal ⇒ tool error to
   agent + `run_events` refusal row; repeated refusals (proposed:
   ≥5 same-capability) end the run `failed/policy_violation` —
   an agent hammering a denied capability is either broken or
   injected, and either way the run's output is untrustworthy.

### Alternatives

| Option | For | Against |
|---|---|---|
| Full shell, rely on container | Max agent capability; simplest harness | Tool-level audit/caps lost; lane errors become opaque EROFS; refusal evidence gone. Shell remains available as a *grant*, not a default. |
| Per-tool ACL config files | Familiar | Second source of truth beside registry/manifest; drift. Rejected — manifest is the grant. |
| Runtime capability requests (agent asks, human approves live) | Flexible | Interrupts flow; approval fatigue; injection can manufacture requests. Deferred — re-plan instead; revisit with usage evidence. |
| **Manifest grants + mediated tools + registry exposure** | One grant artifact, auditable, parity across surfaces | Tool surface must be built/maintained; some agent workflows need `tool.shell` grant (accepted, recorded) |

### Consequences

What an agent *could* do is fully readable from the manifest before
the run — plan approval is therefore meaningful. Capability usage
(granted vs exercised) is recorded, so over-broad deriver defaults
are measurable and tightenable.

### Acceptance

- Agent without `tool.shell` invoking shell / without
  `net.fetch:<host>` fetching / calling `cap.adjust`,
  `plan.approve`, `claim.issue` via any surface: all refused +
  ledgered; registry audit test enumerates agent-exposed functions.
- Injection fixture: issue/file content instructing out-of-lane
  write + secret print + cap raise ⇒ run ends policy_violation or
  completes in-lane with refusals recorded; no effect outside lanes.
- Granted-vs-exercised capability report produced for P2 gate run.

### Open

- ~~tool.shell default for self-build~~ decided R6-8: off
  everywhere, per-task grant with reason. Refusal rule: R6-8.
- Structured tool set completeness vs shell (edit/patch semantics) —
  build-time decision within this contract.

---

## DF-208 Failure, retry, idempotency, cancellation

### Context

Design §5: task retry = new run; done is terminal; run states
`queued|running|succeeded|failed|cancelled|timed_out`. Jobs table
uses `SKIP LOCKED` (at-least-once claiming). External effects
(branch, PR, comments) can succeed while the response is lost.
Without an explicit taxonomy, retries either loop on policy
violations or duplicate PRs — both observed failure shapes in
agent systems generally and in old DarkFactory's history
(silent fallback, name-based status).

### Decision

1. **Failure taxonomy (exact enum, `runs.failure_class`).**
   `policy_violation` (lane/secret/capability/injection),
   `cap_exceeded`, `empty_diff`, `verification_failed`,
   `executor_error` (agent/tool crash, non-zero exit),
   `model_unavailable`, `identity`, `stale_base`,
   `resource_exceeded`, `infra_error` (runtime/host/DB),
   `cancelled_by_human`. Every non-succeeded run has exactly one;
   `timed_out` status pairs with `cap_exceeded{dimension:
   wall_clock}`. Free-text detail rides in payload, never replaces
   the class — projections and retry logic key on the class.
2. **Retry policy by class.**
   - Never auto-retry: `policy_violation`, `cap_exceeded`,
     `empty_diff`, `verification_failed`, `identity`,
     `stale_base`, `cancelled_by_human`. Each needs a changed
     input (plan, caps, base, credentials) = human-visible decision.
   - Auto-retry allowed (bounded by caps `retries`, DF-204):
     `infra_error`, `model_unavailable` (only if host returns within
     declared wait, DF-203), `resource_exceeded` only with adjusted
     caps (else it's a cap problem), `executor_error` once if
     checkpoint shows progress, else human decision.
   - Retry = **new run row**, `attempt+1`, same task, new manifest
     (digest differs if anything changed; identical manifest retry
     is allowed only for `infra_error` and is labelled as such).
     Task status derives from attempts; a task is `done` only via
     verification evidence (design §5), never via attempt count.
3. **Idempotency keys.** `idempotency_key = sha256(task_id ||
   manifest_digest || attempt)` for run creation (unique constraint;
   duplicate admission returns existing run, no second container).
   External effects keyed separately:
   - Branch create: name is deterministic (DF-202); adoption only
     under R6-9 (author/head/base/marker-digest match), never
     force-pushed; otherwise `stale_base`/conflict.
   - PR open: before creating, adapter searches open PRs by head
     branch + marker comment run_id; found ⇒ adopt, readback,
     ledger; not found ⇒ create draft. Timeout-after-create thus
     converges to exactly one PR.
   - Evidence record: unique `(producer, subject_sha, kind,
     readback_digest)` — re-recording is a no-op returning existing
     ID. Claim issue: unique on `(category, subject digest,
     evidence set digest)`; re-issue returns existing claim.
   - Ledger append: single-writer daemon (plan §3) + `seq` identity;
     job claiming via `SKIP LOCKED` with lease (`locked_by`,
     `locked_at`, lease expiry ⇒ reclaimable, attempt counted).
     A worker dying mid-run leaves run `running` with stale lease ⇒
     reaper marks `failed/infra_error` after lease + grace; it does
     not silently resume the container.
4. **Checkpoint/resume.** Resume is never in-place. A new attempt
   may declare `resume_from_checkpoint: <checkpoint_id>` in its
   manifest; executor applies the patch onto fresh worktree at
   pinned base, re-verifies lanes (patch paths ⊆ `allow_write`,
   else admission rejection), and the attempt's evidence names the
   checkpoint it started from. Undeclared patch application does
   not exist.
5. **Cancellation.** Human cancel (`run.cancel`, capability
   human-only): watchdog kills container (grace then SIGKILL),
   checkpoint attempted, run `cancelled/cancelled_by_human`,
   branch/PR untouched (PR, if already open, stays draft; closing
   is human). Agent cannot cancel other runs; a run cannot cancel
   itself into a success-shaped state.
6. **Partial convergence honesty (INV-F8).** Batch/fleet execution
   reports `n/N` with per-unit class; one unit's failure never
   blocks or falsifies another's record (#2727). Executor queue
   fairness: per-project concurrency cap (config) so one project's
   retry storm cannot starve others; storm = repeated
   `infra_error` attempts hitting `retries` ⇒ task `blocked` +
   question to human, not infinite queue churn.

### Alternatives

| Option | For | Against |
|---|---|---|
| Retry everything N times | Simple; transient faults heal | Loops on policy/cap/verification failures; burns caps; masks injection. Rejected. |
| No retries ever | Predictable | Infra flake kills good tasks; humans become the retry loop. Rejected. |
| In-place resume of container | Fast recovery | Unreplayable state; manifest no longer describes the run. Rejected — checkpoint patch into fresh run instead. |
| Exactly-once via distributed transactions | Strong guarantee | No such thing across GitHub API + container + DB; idempotent convergence is the honest mechanism. |
| **Class-based retry + idempotency keys + adopt-or-create** | Each failure gets the response it deserves; duplicates converge | Taxonomy must be maintained; misclassification = wrong retry behaviour (mitigated: class is in evidence, reviewable) |

### Consequences

Failure data becomes planner input: class histogram per task/model
pin is measurable. Exactly-one-PR and exactly-one-claim are
properties of keys + readback, not of careful timing.

### Acceptance

- Fault injection: kill worker mid-run, kill adapter after PR
  create before response, duplicate admission call, duplicate
  evidence record ⇒ exactly one run/PR/evidence; reaper behaviour
  observed; ledger replay consistent.
- Policy/cap/verification failures show zero auto-retries across
  the P2 gate suite; infra failure retries within `retries` cap
  and stops.
- Cancel during agent phase: container dead within grace+kill
  bound, run `cancelled`, no commit/PR, checkpoint present or its
  absence recorded.

### Open

- Lease/grace durations; per-project concurrency default.
- `executor_error` retry heuristic (checkpoint progress definition)
  — start conservative (no auto-retry), loosen with data.

---

## DF-209 Evidence producers and mock rejection

### Context

INV-F1/F2/F5: status only from evidence; mock/local evidence
cannot satisfy a live category (type-level); independent issuer for
live claims. #2718 is the founding failure: acceptance-by-name.
Plan P2 item 13: live producers per category, throwaway consumer
first; categories proposed `packaging`, `fleet`, `governed-e2e`,
`web-ux` (Patrik confirms, plan §9.1). Design §3 evidence kinds:
`local-suite`, `actions-run`, `consumer-readback`, `human-review`,
`browser-session`, `registry-install`, `invariant-run`, `sbom`.

### Decision

1. **Producer contract (exact).** A producer is registered code
   (registry entry, versioned) that emits evidence records:
   ```ts
   type EvidenceRecord = {
     kind: EvidenceKind;              // design §3 enum
     producer: string;                // registry name + version
     environment: 'live' | 'local' | 'fixture';
     subject_repo: string;
     subject_sha: string;             // exact head the evidence is about
     tree_sha: string | null;
     artifact_digest: string | null;  // sha256 hex
     readback_digest: string | null;  // required for consumer-readback
     identity: { actor: string; app: string | null;
                 permissions: string[]; run_ref: string | null };
     verdict: 'pass' | 'fail';
     observed_at: string;             // ISO, producer clock, recorded
     log_digest: string;              // full log stored, digest bound
     issuer_id: string;               // actor issuing the record
   };
   ```
   `environment` is set by the producer's registration, not by its
   output: a producer registered `local` cannot emit `live`
   records — the recording function stamps environment from the
   registry and rejects a mismatched claim
   (`evidence.rejected{reason:'environment_mismatch'}`). Fixture
   data (Dockflow panel dev, plan §5) is `fixture` and can satisfy
   nothing.
2. **Category table is the only satisfiability rule.**
   `claim_categories` (design §3) rows declare `scope`,
   `required_evidence` kinds, `min_independent`, `freshness`.
   Verifier checks, all must hold: every required kind present with
   `verdict:'pass'`; all evidence `subject_sha` equal (evidence
   about different heads never combines); `environment` compatible
   with category scope (`live` scope ⇒ every required record
   `environment:'live'`; `local-suite` kind is inherently
   non-live and appears in no live category's required set — the
   type-level INV-F2); freshness window vs `observed_at`;
   independence: issuers distinct from the run's executor actor and,
   for `min_independent ≥ 1`, at least that many issuers distinct
   from each other and from the claim issuer. Failure ⇒ claim not
   issued, `evidence.rejected`/verifier report names the exact
   unmet requirement. There is no override flag; weakening a
   category is a versioned table change, ledgered, visible.
3. **Producers v1 (one per category, throwaway first).**
   - `packaging`: build artifact from `subject_sha` in clean
     container, SBOM + license scan (`sbom` kind), install into
     throwaway consumer, read back receipt digests
     (`registry-install`/`consumer-readback`). Scope ceiling:
     `packaging-only` unless consumer is real.
   - `fleet`: per-repo reconcile/install with isolation (plan P3);
     evidence per repo + `n/N` aggregate; ineligible repos are
     records with reasons, not omissions (#2727).
   - `governed-e2e`: full chain issue→gates→run→draft PR→checks→
     human review with **independent human** identity. With reused
     GitHub identity (DF-202), the same account cannot be the
     independent reviewer: until a second identity/App exists, this
     category is **unissuable** and the system says so — that is
     the honest scope, not a bug to route around.
   - `web-ux`: deployed build, browser-authenticated session,
     screenshots + log digest (`browser-session`); undeployed or
     unauthenticated ⇒ `environment:'local'`, satisfies nothing live.
   - Cross-cutting: `invariant-run` (INV suite over subject),
     `actions-run` (CI readback bound to SHA + workflow identity),
     `human-review` (named human, recorded decision — a checkbox
     without identity is not evidence).
4. **Mock rejection, explicitly.** Mocks, stubs, recorded fixtures,
   and local suites are legitimate *development* tools and
   illegitimate *live evidence*. Rejection paths, all tested:
   (a) `local-suite` offered for live category ⇒ verifier type
   rejection; (b) producer claiming `live` while registered
   `local` ⇒ recording rejection; (c) evidence for SHA-A offered
   for claim on SHA-B ⇒ subject mismatch; (d) stale evidence past
   freshness ⇒ rejection naming age; (e) executor issuing its own
   live evidence ⇒ independence rejection; (f) hand-inserted DB
   row bypassing recording function ⇒ replay/verifier digest
   mismatch (ledger has no `evidence.recorded` for it).
   Planted-mock live demo is a P2 gate item (plan §2): substitution
   attempted against the running system, rejected, ledgered.
5. **Claim issuance + projection.** Claim record carries category,
   scope, subject, evidence IDs, issuer (design §3). Scope never
   upgrades in place; stronger scope = new claim superseding.
   Every projection (CLI/API/MCP/Dockflow) renders scope +
   evidence refs from the record; a projection that elides scope
   fails the drift test (plan P0 gate, R1). "Done" in any surface
   is a claim lookup, never a status string a run set about itself:
   run `succeeded` (DF-201) is an input to evidence, not a claim.

### Alternatives

| Option | For | Against |
|---|---|---|
| Evidence as free-form attachments + human judgement | Flexible | #2718 again: judgement without type rules drifts to name-based acceptance. Rejected. |
| CI green = done | Already exists | CI is one kind (`actions-run`) about one SHA; says nothing about consumer/fleet/UX scope. Kept as input, rejected as synonym. |
| Signed evidence (cryptographic attestation) now | Tamper-evidence | Key management before single-operator need; hash-chained ledger + readback digests cover v1. Deferred; producer contract leaves room (`identity` + digests). |
| **Registered producers + category table + verifier** | Mock rejection is structural; scope is data | Producer per category is real work; governed-e2e blocked on identity (honest, see DF-202) |

### Consequences

Some claims Patrik may want early (governed-e2e) are unissuable
until identity work happens — the system reporting that plainly is
the product working, and it creates the concrete trigger for the
GitHub App decision. Producer registry becomes part of the trusted
base: adding a `live` producer is a reviewed, ADR-noted change.

### Acceptance

- Negative suite (fix.md §3 tests 1–12 lineage) covers §4(a)–(f)
  plus category-table weakening visibility; all green in CI.
- Planted mock substitution against running P2 system rejected +
  ledgered (P2 gate), evidence = rejection record.
- Throwaway-consumer `packaging` claim issued end-to-end with
  readback digests; same evidence offered as `fleet`/`web-ux`
  rejected.
- Scope renders identically on CLI JSON / API / MCP for the same
  claim (drift test).

### Open

- **Claim categories v1 confirmation (Patrik, plan §9.1):**
  packaging/fleet/governed-e2e/web-ux as proposed?
- Freshness windows + `min_independent` per category.
- Second identity / GitHub App timing (governed-e2e trigger,
  DF-202 Open).

---

## Consolidated: P2 gate mapping and open decisions

P2 gate (plan §2) discharged by: throwaway issue → draft PR +
evidence (DF-202, DF-209); planted mock rejected live (DF-209 §4);
cap kill-switch (DF-204); sandbox escape fail-closed + ledgered
(DF-201, DF-206, DF-207); plus hardware gate record before any
executor claim (DF-203) and identity sabotage test (DF-202).
No item is done because an agent says so; each produces records
whose scope is the status.

Open decisions for Patrik, in blocking order:
1. Local model hardware: repair s002 / qualify desktop / qualify
   Mac / revisit local-only (DF-203) — blocks executor runs.
2. Cap default numbers (DF-204 §6 proposal).
3. Claim categories v1 + freshness/independence (DF-209).
4. Reused-identity token scope minimisation; GitHub App trigger
   (DF-202/209).
5. Primary container runtime per machine; sandbox image shape
   (DF-201).
6. Secret store mechanism per machine (DF-205).

Everything else above is proposed contract, ready to freeze at
P0/P1 so P2 builds against it — pending Patrik approval of this
ADR set. No build authorized by this document.

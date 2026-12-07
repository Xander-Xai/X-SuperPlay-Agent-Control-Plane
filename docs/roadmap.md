# Development Roadmap

Status: **conditional design roadmap; implementation NOT_RUN**

> 2026-12-07 superseding direction: bounded native-first comparison and approved budget gate take precedence over historical P0–P9 product-specific examples and gate names. Named adapter test cases below are applicable only if that adapter is selected, not mandatory completion prerequisites. No implementation authorization.

## Objective

Implement only the proven gaps in an owner-controlled, self-hosted-capable Agent Control Plane. Planner, controller, worker and independent reviewer are replaceable roles; every engineering task is isolated and reviewable by exact Git identity. Dots, Work and Codex Cloud are research-only and not dependencies. Implementation remains unapproved.

## Requirement set

This repository owns the following requirements:

1. Owner-controlled coordination and independent acceptance; no product-bound role.
2. One qualified native worker first, with scoped execution.
3. Bounded delegation through existing native tools or a minimal adapter only if needed.
4. Additional adapter only for a proven capability/replacement gap.
5. Provider-neutral planning artifacts, without a required hosted bridge.
6. Parallel workers are isolated by Git worktree and dependency/scope controls.
7. Completion is based on structured evidence and exact-head verification.
8. Failure of this project does not disable native Codex, Claude Code, or official Antigravity CLI.

## Fixed architecture constraints

```text
A. this repository = Agent Control Plane
B. it is not a model/API gateway
C. controller / dispatcher / independent reviewer are roles, not products
D. first qualified worker selected by evidence
E. additional native adapter optional, no mandatory commercial product
F. Task Contract / Evidence Bundle / Acceptance Result are project-owned contracts
G. one active task = one isolated worktree
H. parallel tasks require scope/dependency compatibility
I. worker self-report is never sufficient completion evidence
J. review is bound to exact head SHA
K. plan/task/review drift must be detected
L. native Codex / Claude / agy remain independent
M. external model gateways are optional integrations only
```

Any implementation that violates these constraints requires an explicit superseding architecture decision.

---

# P0 — Governance and architecture bootstrap

Deliverables:

- README product boundary;
- `AGENTS.md` governance;
- architecture document;
- reference-project adoption matrix;
- contracts design;
- authoritative roadmap;
- migration provenance.

### Acceptance

```text
repository_boundary_defined
role_model_defined
reference_inventory_defined
contracts_semantics_defined
roadmap_defined
```

---

# P1 — Machine-readable contracts

Create:

```text
schemas/task-contract.schema.json
schemas/evidence-bundle.schema.json
schemas/acceptance-result.schema.json
```

Add valid/invalid fixtures and deterministic schema tests.

Required Task Contract fields include:

- task id;
- plan revision;
- base SHA;
- objective;
- worker kind/profile;
- allowed/forbidden path scope;
- non-goals;
- acceptance commands/assertions;
- bounded execution policy;
- expected evidence.

### Acceptance

```text
task_contract_schema_pass
evidence_bundle_schema_pass
acceptance_result_schema_pass
missing_task_identity_rejected
missing_base_sha_rejected
invalid_scope_rejected
evidence_task_identity_mismatch_rejected
reviewed_head_sha_required
```

---

# P2 — Worktree and scope manager

Implement one-task-one-worktree lifecycle:

```text
create -> assign -> verify base SHA -> lock ownership -> execute -> inspect -> retain/remove
```

Capabilities:

- canonical worktree paths;
- task ownership metadata;
- base SHA pinning;
- stale/orphan detection;
- safe cleanup;
- changed-path recomputation;
- allowed/forbidden scope validation;
- same-worktree double-assignment rejection.

### Acceptance

```text
one_task_one_worktree_pass
parallel_worktree_isolation_pass
base_sha_pin_pass
stale_worktree_detection_pass
same_worktree_double_assignment_rejected
worker_cannot_silently_change_base_identity
scope_violation_detected
```

---

# P3 — First qualified native worker (historical Claude Code example)

Select an approved native worker by actual native trial evidence; official Claude Code headless behavior is only a historical adapter example.

Reference projects:

- `Qihao-Duan/claude-code-agent-for-codex`
- `thomaswitt/mcp-agents`

Required capabilities:

```text
prepare
start
status/progress
cancel
collect
```

Worker launch must receive:

- task id;
- exact worktree cwd;
- bounded task prompt derived from Task Contract;
- appropriate runtime/permission profile;
- bounded timeout/lifecycle policy.

Evidence collector must independently record:

- executable/version identity;
- process status;
- base/head SHA;
- changed paths;
- tests/commands;
- bounded logs;
- unresolved blockers.

### Acceptance

```text
worker_launch_pass
worker_worktree_cwd_pass
worker_bounded_lifecycle_pass
worker_progress_pass
worker_cancel_pass
worker_failure_classification_pass
worker_evidence_pass
worker_scope_violation_detected
worker_exit_zero_not_auto_accept
```

---

# P4 — Controller and independent reviewer

Reuse the native controller lifecycle; implement only missing capabilities:

```text
PLANNED
DISPATCHED
RUNNING
EVIDENCE_READY
REVIEWING
PASS | REJECT | BLOCKED | CANCELLED
```

Controller responsibilities:

- load exact plan revision;
- derive bounded Task Contracts;
- dispatch worker without doing the bulk implementation itself;
- observe/cancel runs;
- collect evidence;
- run independent scope/Git/test checks;
- review exact `head_sha`;
- emit machine-readable Acceptance Result;
- generate bounded remediation on REJECT.

### Acceptance

```text
controller_dispatch_pass
controller_can_delegate_qualified_worker
controller_worker_role_separation_pass
independent_exact_head_acceptance_pass
worker_narrative_cannot_override_failed_gate
reject_generates_bounded_remediation
blocked_state_truthful
```

---

# P5 — Parallel dependency and drift control

Before parallel dispatch detect:

- overlapping allowed paths;
- explicit task dependencies;
- conflicting/stale base SHAs;
- same worktree assignment;
- generated/shared-artifact coupling;
- plan revision changes.

Drift categories:

```text
plan drift
task drift
review drift
base identity drift
scope drift
```

### Acceptance

```text
independent_tasks_parallel_pass
overlapping_tasks_serialized_or_rejected
shared_worktree_rejected
dependency_order_enforced
plan_revision_change_invalidates_or_revalidates_dispatch
task_drift_detected
review_drift_detected
base_identity_drift_detected
```

---

# P6 — Optional second native adapter (historical Antigravity example)

Primary reference:

- `IlleJiViN/codex-antigravity-subagent`

Secondary reference:

- `thomaswitt/mcp-agents`

Requirements:

- verify `agy` executable/version;
- use locally authenticated official CLI/headless path;
- default to bounded/read-only or plan behavior where the task does not require edits;
- edit-capable execution only when Task Contract allows it;
- same worktree and Evidence contracts as any qualified worker;
- truthful auth/upstream/permission failures;
- no account rotation, quota evasion, or dangerous permission bypass as default behavior.

### Acceptance (only if a second adapter is justified and selected)

```text
optional_adapter_check_pass
optional_adapter_launch_pass
optional_adapter_worktree_isolation_pass
optional_adapter_plan_mode_pass
optional_adapter_edit_mode_requires_explicit_scope
optional_adapter_evidence_pass
optional_adapter_auth_failure_truthful
optional_adapter_does_not_require_model_gateway
no_account_rotation_evasion
```

---

# P7 — Provider-neutral planning handoff (historical Web bridge examples)

Primary reference:

- `naplesblue/codexbridge`

Secondary reference:

- `Dalomeve/codex-chatgpt-bridge`

Prefer local artifact handoff; a bridge is optional, never a hosted product requirement.

Target artifacts:

```text
.ai-control/intent.md
.ai-control/current-plan.md
.ai-control/acceptance.yaml
.ai-control/state.json
.ai-control/decisions/
.ai-control/tasks/
.ai-control/evidence/
```

Principles:

- Planner receives selected/bounded repository context;
- bridge defaults to read-mostly;
- writes are restricted to planning/control artifacts initially;
- full conversation transcript is not the source of truth;
- plan has explicit revision/hash;
- Controller consumes exact plan revision;
- execution evidence links back to plan/task identity;
- remote planning bridge does not silently invoke unrestricted local workers;
- local controller remains the execution authority.

### Acceptance

```text
planner_can_read_selected_project_context
planner_cannot_escape_workspace_scope
planner_can_handoff_plan_artifact
plan_revision_is_stable_and_auditable
controller_consumes_exact_plan_revision
execution_evidence_links_back_to_plan
stale_plan_dispatch_detected
full_chat_transcript_not_required
optional_bridge_does_not_directly_bypass_controller
```

---

# P8 — Failure isolation, recovery, and observability

Separate status domains:

```text
Control:
  plan / task / worker / worktree / evidence / acceptance

Worker runtime:
  executable / version / process / heartbeat / logs / failure class

External access (optional metadata only):
  native/direct vs explicitly configured gateway
```

Recovery requirements:

- stale worker detection;
- orphan process handling without killing unrelated processes;
- stale worktree detection;
- recoverable state reconstruction where safe;
- no automatic replay of an unknown-outcome implementation turn;
- native tools remain usable regardless of controller state.

### Acceptance

```text
controller_crash_selected_native_tools_survive
one_worker_failure_does_not_break_other_workers
stale_worker_detected
orphan_worktree_detected
unknown_outcome_not_auto_replayed
status_does_not_claim_global_health_from_single_component
```

---

# P9 — End-to-end promotion and exact-head verification

End-to-end scenario:

```text
plan revision
   -> Task Contract
   -> isolated worktree
   -> qualified native worker
   -> Evidence Bundle
   -> independent review at exact head
   -> PASS
   -> merge/promote
   -> post-merge exact main retest
```

### Acceptance

```text
end_to_end_qualified_worker_delegation_pass
optional_second_adapter_pass_if_required
end_to_end_provider_neutral_plan_handoff_pass
pre_merge_review_exact_head_pass
post_merge_main_identity_recorded
post_merge_exact_head_retest_pass
completion_report_contains_required_evidence
```

---

# Completion criteria (for an approved custom implementation)

```text
AGENT_CONTROL_COMPLETE =
    governance_landed
AND task_contract_schema_pass
AND evidence_bundle_schema_pass
AND acceptance_result_schema_pass
AND one_task_one_worktree_pass
AND parallel_worktree_isolation_pass
AND base_sha_pin_pass
AND qualified_worker_pass
AND controller_dispatch_pass
AND independent_exact_head_acceptance_pass
AND parallel_scope_dependency_control_pass
AND task_and_review_drift_protection_pass
AND required_adapter_capabilities_pass
AND provider_neutral_plan_handoff_pass
AND evidence_not_transcript_is_completion_basis
AND reject_remediation_scope_preserved
AND external_model_gateway_optional
AND native_tool_survival_independent
AND no_hosted_agent_dependency
AND cancel_revoke_reconcile_pass
AND post_merge_exact_head_retest_pass
```

## Explicit non-completion states (for an approved custom implementation)

The project is **not complete** if any of these are true:

- a claimed worker delegation is merely model routing, without native run evidence;
- multiple active workers edit one shared mutable worktree;
- worker exit code or narrative is treated as acceptance;
- task base/head identity is not recorded;
- acceptance reviews a different SHA from the promoted artifact;
- REJECT causes unbounded new work instead of scoped remediation;
- planning handoff requires a full conversation or a commercial hosted product as authoritative context;
- plan revisions can change without invalidating/revalidating in-flight tasks;
- a selected worker requires an unauthorized proxy or permission bypass;
- control-plane failure disables native Codex/Claude/agy;
- dangerous permission bypass or quota-evasion behavior is required for normal operation.

## Evidence required for final closure (applicable approved scope only)

Final acceptance report must include:

- exact main commit SHA;
- implementation file list;
- schema validation output;
- worktree/scope isolation output;
- qualified worker end-to-end evidence;
- independent exact-head review evidence;
- parallel/drift-control evidence;
- additional adapter evidence only if its use is approved and required;
- provider-neutral planning-handoff evidence;
- native-survival evidence;
- CI/local exact-head verification status;
- post-merge retest evidence;
- known limitations/deferred non-goals.

Completion claims without these artifacts are not completion evidence.


## Conditional validation and stop gate (2026-12-07)
- First: approved single native tool sandbox within a predeclared budget; measure mobile-to-node task, cancel/disconnect, exact SHA, permissions, native escape. If adequate, STOP custom controller development.
- Next: one real task using native run refs, independent evidence, waiting event only if repeated friction exists. Deduplicate events, revoke/cancel while waiting, restart/reconcile unknown outcome; do not replay unknown side effects. No second state store. No platform expansion.
- Later: only when authorized, self-managed node heartbeat/lease/offline waiting/recovery; workspace isolation incl. filesystem/network policy; worktree is not sandbox.
- Optional: activity projections and memory/skills feedback only if observed benefit; specialized business agents require separate evidence of demand. No repeated use or negative net savings -> freeze.
All additions are candidate semantics, not new hard budget, schema promotion, implementation or implementation authorization. Owner issue, native run and evidence remain separate authorities.


## Acceptance applicability
A native path that satisfies the authorized task and independent evidence is STOP_NATIVE_SUFFICIENT, not a failed custom build. Do not force P1–P9 or optional adapter/bridge tests without a verified gap and approval. For selected functionality, record goal reference and owner permission, test denial/revocation, duplicate wakeup, unknown-effect reconciliation, restart and exact artifact acceptance. Any vendor-specific reference is historical or conditional; product names are never universal gate identifiers. No actual run is claimed.

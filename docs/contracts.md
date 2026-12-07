# Control Contracts

Status: **design contract for implementation**

The control plane must converge on machine-readable contracts. The examples below define semantics; implementation should formalize them under `schemas/` and validate them in tests.



> **2026-12-07 autonomy decision (owner-confirmed direction; implementation NOT_RUN):** Dots, Work and Codex Cloud are research references only, never required runtime/hosted controller/worker/state source. Own the control and data plane; reuse mature self-hosted/native tools first. Optional model/CLI adapters require separate authorization and can be replaced. This design does not authorize implementation.

## 1. Task Contract

```yaml
task_id: TASK-003
plan_revision: PLAN-2026-09-05-r1
base_sha: <git-sha>
objective: >-
  Implement the specified bounded change.

worker:
  kind: <qualified-adapter-kind>
  profile: default

scope:
  allowed_paths:
    - src/provider/**
    - tests/provider/**
  forbidden_paths:
    - .github/**

non_goals:
  - do not change unrelated authentication
  - do not alter unrelated architecture

acceptance:
  commands:
    - <test command>
  assertions:
    - required behavior is observable
    - no changes exist outside allowed scope

execution:
  max_turns: 30
  timeout_policy: bounded
  commit_required: true

expected_evidence:
  - base_sha
  - head_sha
  - changed_files
  - git_diff_summary
  - test_commands
  - test_results
  - unresolved_risks
```

### Required semantics

- `task_id` is immutable for one logical task lineage.
- `plan_revision` pins the task to one planning artifact revision.
- `base_sha` is mandatory and must match the actual task worktree base.
- `allowed_paths` must be bounded; unrestricted root scope requires explicit policy approval.
- `forbidden_paths` overrides allowed globs.
- `non_goals` constrain drift.
- worker cannot modify its own authoritative Task Contract unless the controller explicitly issues a revision.

## 2. Worker Run State

```yaml
worker_run_id: <id>
task_id: TASK-003
worker_kind: <qualified-adapter-kind>
phase: queued | launching | running | collecting | completed | failed | cancelled # native example, not a new global enum
worktree: <canonical path>
base_sha: <sha>
started_at: <timestamp>
last_heartbeat_at: <timestamp>
ended_at: <timestamp | null>
process_exit_code: <int | null>
```

Process success and task acceptance are separate concepts.

## 3. Evidence Bundle

```yaml
task_id: TASK-003
plan_revision: PLAN-2026-09-05-r1
worker_kind: <qualified-adapter-kind>
worker_run_id: <id>
base_sha: <sha>
head_sha: <sha>
changed_files:
  - path/a
  - path/b
commands_run:
  - <test command>
results:
  - command: <test command>
    exit_code: 0
    summary: passed
scope_check:
  unexpected_files: []
unresolved: []
execution_access:
  mode: native | gateway
  gateway: optional
  provider_id: optional
  access_class: optional
```

### Evidence invariants

- `task_id` must match the Task Contract.
- `plan_revision` must match the dispatched task revision.
- `base_sha` must match the declared base.
- `head_sha` must exist and identify the artifact under review.
- changed files must be independently recomputed from Git; worker-provided list is not trusted by itself.
- required test results must be independently inspectable.
- evidence must not include API keys, OAuth tokens, cookies, or raw credential state.
- full worker transcript is optional diagnostic evidence, never sufficient completion proof.

## 4. Acceptance Result

```yaml
task_id: TASK-003
plan_revision: PLAN-2026-09-05-r1
reviewed_head_sha: <sha>
verdict: PASS | REJECT | BLOCKED
failed_gates: []
required_remediation: []
reviewed_at: <timestamp>
reviewer: <independent-reviewer-id>
```

### Acceptance gates

The independent reviewer must verify at least:

```text
scope
behavior
regression safety
artifact identity
plan revision freshness
unresolved blockers
```

A PASS is invalid if `reviewed_head_sha` differs from the artifact promoted later without a new review/retest gate.

## 5. Plan State

Recommended `.ai-control/state.json` concept:

```json
{
  "active_plan_revision": "PLAN-2026-09-05-r1",
  "base_sha": "...",
  "tasks": {
    "TASK-001": {
      "state": "PLANNED",
      "worker": null,
      "worktree": null,
      "reviewed_head_sha": null
    }
  }
}
```

Task state model:

```text
PLANNED
DISPATCHED
RUNNING
EVIDENCE_READY
REVIEWING
PASS | REJECT | BLOCKED | CANCELLED
```

## 6. Revision and drift rules

### Plan drift

If `current-plan.md` changes after dispatch and the change affects a task's objective, scope, dependency, or acceptance gate, the task becomes stale until the controller explicitly revalidates or revises it.

### Task drift

Workers report newly discovered work instead of silently expanding scope. Controller chooses one of:

```text
revise current task
create child task
mark follow-up/out-of-scope
block current task
```

### Review drift

A review is bound to one exact `head_sha`. Any subsequent code change requires re-review of the new identity.

## 7. Parallel dependency rules

Before parallel dispatch, controller must evaluate:

- allowed-path overlap;
- explicit task dependency;
- conflicting base SHAs;
- same worktree assignment;
- generated/shared artifact coupling;
- order-sensitive migrations or lockfiles.

If overlap is unsafe, serialize or reject parallel execution.

## 8. Schema acceptance requirements

When JSON Schemas are implemented:

```text
task_contract_valid_example_pass
missing_task_id_rejected
missing_base_sha_rejected
unbounded_invalid_path_scope_rejected
forbidden_path_override_pass

evidence_bundle_valid_example_pass
evidence_task_mismatch_rejected
evidence_base_sha_mismatch_rejected
evidence_head_sha_required
secret_fields_not_supported

acceptance_result_valid_example_pass
reviewed_head_sha_required
invalid_verdict_rejected
```


## 9. Cross-session and event semantics (design candidate; no schema promotion)
Reuse existing Task Contract, Run, Evidence and Acceptance identities; link the original owner issue/task and goal only by reference. Run/session identity is distinct from logical task; multiple runs may belong to one task. Native executor owns its run state. A waiting run/reference needs an event filter, dedupe key, plan/authorization revision, expiry and resume/reconciliation evidence only where the native executor lacks them. Do not add a parallel lifecycle or force new required fields before approved trial. On wake recheck permissions, task freshness, budget, node and known side effects; reject duplicate/stale events, cancel/revoke during wait, never auto-replay unknown outcome. Evidence records native run identity and exact artifact; completion requires independent verification, not process exit. Workspace is scoped; secrets excluded; approval cannot be self-issued by the model. Acceptance includes no-hosted-agent dependency, restart/cancel/revoke/duplicate-event negatives and safe native fallback. All NOT_RUN.


## 10. Goal reference and policy decision (conceptual examples, NOT_RUN)
A goal belongs to its owner/domain; use an existing authoritative goal/task reference. This illustrative example is not a new schema or authorization.
```yaml
goal: Deliver an accepted, bounded project improvement
owner: human
priority: high
status: active
responsible_system: originating_project
success_criteria: [independently verified acceptance]
allowed_actions: [inspect scoped files, run approved tests]
approval_required: [publish changes, expand scope]
stop_conditions: [owner pause, accepted result, goal revision]
```
A goal revision invalidates stale dispatch: stop new runs, revalidate linked task scope, permission, budget and acceptance, cancel revocable runs and reconcile unknown effects. Pause, cancel, failed, unknown and accepted outcomes are distinct. Resume only with current authorization. No central goal store or mandatory new fields.

Policy example: deterministic identity/scope/resource/data/risk/budget/expiry checks first. Explicit prohibition or invalid authorization → DENY; authorized low-risk deterministic pass → ALLOW; ambiguous/high-risk → REVIEW by an independent reviewer and the required human approver. Review cannot override a hard deny. Bind approval to action/target/version/expiry, recheck at execution, deny or hold on revocation/unknown. Negative cases: stale approval, unauthorized path, event after cancel, duplicate event, unknown effect and attempted reviewer self-authorization. Do not replace deterministic checks with model judgment or require two models for every action.

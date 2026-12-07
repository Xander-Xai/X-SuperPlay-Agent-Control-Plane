# X-SuperPlay Agent Control Plane

Evidence-driven orchestration for AI-native software development.

This project coordinates planning, task dispatch, isolated implementation workers, evidence collection, and exact-head acceptance. It is intentionally **not** a model/API gateway.



> **2026-12-07 autonomy decision (owner-confirmed direction; implementation NOT_RUN):** Dots, Work and Codex Cloud are research references only, never required runtime/hosted controller/worker/state source. Own the control and data plane; reuse mature self-hosted/native tools first. Optional model/CLI adapters require separate authorization and can be replaced. Existing ecosystem E1 is READY/PAUSED; no implementation is authorized by this document. [Ecosystem research §11 (candidate)](https://github.com/Xander-Xai/X-SuperPlay-Personal-OS/blob/governance/self-hosted-agent-os-20261207/docs/research/2026-12-04-deepseek-harness-ecosystem-adversarial-review.md).

## Product objective

Build an owner-controlled, self-hosted-capable development coordination plane. Planner, Controller, Worker and Independent Reviewer are roles, not mandatory products. The system preserves task/evidence identity, user authorization and native tool escape hatches. Existing CLI tools are optional adapter examples; choose the smallest proven solution, not a new generic runtime by default.

## Target architecture

```text
                         PLANNING PLANE
                       Planner
                  architecture / PRD / review
                              |
                         plan artifact
                              v
                  +-------------------------+
                  | Agent Control Plane     |
                  |                         |
                  | Codex Controller        |
                  | task / dispatch / state |
                  +-----------+-------------+
                              |
                +-------------+-------------+
                |                           |
                v                           v
       Claude Code Worker          Antigravity Worker
          (native adapter)          (native adapter)
                |                           |
                +-------------+-------------+
                              |
                              v
                    isolated Git worktrees
                              |
                    diff / tests / commit
                              |
                              v
                       Evidence Bundle
                              |
                              v
                        Independent Reviewer
                         PASS / REJECT
```

A separate model-access gateway may be used by a worker when explicitly configured, but it is **optional**. This control plane must support native/direct worker launch and must not require a proxy to exist.

## Responsibilities

This repository owns:

- Provider-neutral planning-artifact handoff;
- Autonomous controller / independent reviewer workflow;
- Worker A delegation;
- adapter capability and permission boundaries;
- generic CLI worker contracts;
- one-task-one-worktree isolation;
- Task Contract, Evidence Bundle, and Acceptance Result schemas;
- task dependency and parallel-scope control;
- task/review drift prevention;
- bounded worker lifecycle, progress, cancellation, and result collection;
- exact-head acceptance and post-merge verification;
- auditability of plan revision, base SHA, worker identity, and reviewed head SHA.

## Non-goals

This project must not become:

- a general-purpose model/API gateway;
- a credential aggregation service;
- a mechanism for evading provider quotas or account controls;
- a replacement for Git;
- a monolithic runtime whose failure disables native development tools;
- a system where a worker saying "done" is accepted without independent evidence.

## Core workflow

```text
User intent
   |
   v
Planner artifact
   |
   v
.ai-control/current-plan.md + acceptance.yaml
   |
   v
Autonomous controller
   |
   +--> TASK-001 -> worktree/TASK-001 -> Claude Code
   +--> TASK-002 -> worktree/TASK-002 -> Antigravity
   |
   v
Evidence Bundles
   |
   v
Independent exact-head review
   |
   +--> PASS -> merge/promote -> post-merge retest
   +--> REJECT -> bounded remediation against the same objective
```

## Planned repository structure

```text
X-SuperPlay-Agent-Control-Plane/
├── README.md
├── AGENTS.md
├── docs/
│   ├── architecture.md
│   ├── reference-projects.md
│   ├── roadmap.md
│   ├── contracts.md
│   └── provenance.md
├── schemas/
│   ├── task-contract.schema.json
│   ├── evidence-bundle.schema.json
│   └── acceptance-result.schema.json
├── controller/
│   └── <controller-adapter>/
├── workers/
│   └── <worker-adapter>/
├── bridges/
│   └── <optional-planner-adapter>/
├── worktrees/
├── acceptance/
└── tests/
```

Runtime worktrees, credentials, OAuth/session state, logs containing secrets, and local agent profiles must not be committed.

## Reference projects

The initial architecture is informed by these projects. They are **references, not automatic dependencies**:

- [`Qihao-Duan/claude-code-agent-for-codex`](https://github.com/Qihao-Duan/claude-code-agent-for-codex) — Codex delegates to the full `claude -p` agent loop over MCP; useful for Claude worker lifecycle, async jobs, progress, cancellation, runtime profiles, and permission tiers.
- [`thomaswitt/mcp-agents`](https://github.com/thomaswitt/mcp-agents) — shared MCP-style delegation surface for Codex, Claude Code, and Antigravity; useful for provider adapters, long-running jobs, cancellation, result paging, and durable controller-side state.
- [`IlleJiViN/codex-antigravity-subagent`](https://github.com/IlleJiViN/codex-antigravity-subagent) — Codex delegates bounded work to locally authenticated official `agy`; useful for safe Antigravity delegation and plan/edit modes without bypassing native auth or permissions.
- [`naplesblue/codexbridge`](https://github.com/naplesblue/codexbridge) — controlled ChatGPT Web ↔ local repository context and plan-handoff artifacts; useful for bounded repository exposure, `.ai-bridge/current-plan.md`-style handoff, safe local execution separation, and compact evidence flow.
- [`Dalomeve/codex-chatgpt-bridge`](https://github.com/Dalomeve/codex-chatgpt-bridge) — additional reference for ChatGPT/Codex local bridge patterns.

See [`docs/reference-projects.md`](docs/reference-projects.md) for the adoption matrix and what should or should not be copied from each project.

## Development phases

```text
P0  Architecture, governance, reference inventory
P1  Task / Evidence / Acceptance schemas
P2  Worktree manager and scope validation
P3  Worker A adapter
P4  Autonomous controller / reviewer state machine
P5  Parallel dependency and drift controls
P6  Second adapter only if replacement/real gap requires it
P7  Provider-neutral planning bridge
P8  Cross-plane failure isolation, recovery, audit, operations
P9  Exact-head end-to-end acceptance and post-merge retest
```

The authoritative task breakdown and gates live in [`docs/roadmap.md`](docs/roadmap.md).

## Completion gate

This project is not complete merely because Codex can call a Claude model or execute `claude` once.

```text
AGENT_CONTROL_COMPLETE =
    planning_artifact_protocol_defined
AND task_contract_schema_pass
AND evidence_bundle_schema_pass
AND acceptance_contract_schema_pass
AND controller_dispatch_pass
AND qualified_worker_pass
AND worker_isolation_pass
AND worktree_per_task_pass
AND parallel_scope_isolation_pass
AND task_revision_drift_protection_pass
AND evidence_not_transcript_is_completion_basis
AND exact_head_review_pass
AND reject_remediation_scope_preserved
AND post_merge_retest_pass
AND required_adapter_capabilities_pass
AND provider_neutral_handoff_pass
AND model_gateway_optional
AND native_tool_survival_independent
AND no_hosted_agent_dependency
AND authorized_cancel_and_recovery_pass
```

Completion claims without exact artifact identity, test evidence, scope evidence, and post-merge verification are not completion evidence.

## Migration provenance

The initial design was extracted from architecture work previously recorded in `yandexuanxuan/codex-proxy-suite` PR #25, merged as commit `70eba44917fcfd9000491dd6ebbd52b54abb0140`. This repository is now the intended authoritative home for Agent Control Plane work; the source repository should remain focused on model access only.


Existing historical reference projects and adapter examples are retained as evidence, not a mandatory build plan. Follow the ecosystem E1-B native-first comparison; stop custom dispatcher development when existing tools suffice.

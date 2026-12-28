# Agent Contracts

Load this reference before dispatching the first agent in a run. It defines the handoff schema 2 contract, role packets, report templates, and CLI dispatch ladder.

## Handoff contract

The main session writes one `handoffs/<handoff-id>.json` record before implementation and seals it into the project-external authority store before dispatch. A handoff ID contains only ASCII letters, digits, `.`, `_`, and `-`, starts with a letter or digit, does not end in `.`, is at most 128 characters, and is not a Windows reserved device name. The orchestrator excludes the global authority store from every implementation-agent filesystem capability. JSON is the canonical YAML 1.2-compatible encoding. An implementation session reads the record without changing task, stage, or delivery state and returns evidence under its `return` field.

```json
{
  "handoff_schema": 2,
  "handoff_id": "H-DEV-SKILL-20261027-01",
  "framework": "dev-mvp-spec",
  "project_path": "/absolute/path/to/spec",
  "implementation_path": "/absolute/path/to/implementation",
  "task_id": "S7-07",
  "delivery_id": "V1",
  "stage_id": "S7",
  "task_state": "active",
  "priority": "P0",
  "input_revision": {"path:PRD.md": "sha256:<digest>"},
  "implementation_scope": ["path:exact/scope"],
  "dependencies": ["S7-06"],
  "blockers": [],
  "required_checks": ["exact command"],
  "acceptance_criteria": ["binary decidable criterion"],
  "base_commit": "0123456789abcdef0123456789abcdef01234567",
  "handoff_state": "issued",
  "issued_by": "main-session",
  "issued_at": "2026-10-28T00:00:00Z",
  "issued_digest": "sha256:<canonical-issued-envelope-digest>",
  "state_history": [{"state": "issued", "actor": "main-session", "at": "2026-10-28T00:00:00Z"}]
}
```

Prerequisites before sealing: `TODOs.md` `Evidence.Checks` must be a non-empty JSON command array, and the target task must be the `Current task` of its `active` Stage in `PROGRESS.md`. `issued_digest` hashes the 19 `ISSUED_FIELDS` (`handoff_schema`, `handoff_id`, `framework`, `project_path`, `implementation_path`, `task_id`, `delivery_id`, `stage_id`, `task_state`, `priority`, `input_revision`, `implementation_scope`, `dependencies`, `blockers`, `required_checks`, `acceptance_criteria`, `base_commit`, `issued_by`, `issued_at`) serialized with `json.dumps(..., sort_keys=True, separators=(",", ":"), ensure_ascii=False)`. Each `state_history` event requires a timezone-aware ISO-8601 `at`, strictly increasing timestamps, valid `actor` (`main-session` for `issued`/`verified`/`expired`, `implementation-session` for `accepted`/`working`/`returned`/`conflict`/`blocked`), and `issued_at == state_history[0].at`.

Canonical `return` object (required when `handoff_state` is `returned` or `verified`; `return.handoff_state` stays `"returned"` even after outer state becomes `"verified"`, `changed_files` must stay strictly inside `implementation_scope` via `paths_within_scope`, `checks` must match `required_checks` exactly with `revision` equal to the bare `implementation_commit`, and `findings` must be `[]` with zero non-terminal Findings in `TODOs.md`):

```json
{
  "handoff_id": "H-DEV-SKILL-20261027-01",
  "handoff_state": "returned",
  "issued_digest": "sha256:<digest>",
  "implementation_commit": "abcdef0123456789abcdef0123456789abcdef01",
  "implementation_scope_digest": "sha256:<digest>",
  "changed_files": ["src/example.py"],
  "checks": [{"command": "exact command", "result": "passed", "exit_code": 0, "output_digest": "sha256:<digest>", "revision": "abcdef0123456789abcdef0123456789abcdef01"}],
  "findings": [],
  "summary": "Brief summary of changes."
}
```

Return acceptance requires clean specification and implementation worktrees outside the exact handoff and verification-receipt paths. The handoff file cannot attest its own verification. The main session writes a separate receipt at `handoffs/verifications/<handoff-id>.json` outside the implementation scope (`verified_by` must be `"main-session"`, `verified_at` must equal `state_history[-1].at`), then seals its digest into the project-external authority store:

```json
{
  "handoff_id": "H-DEV-SKILL-20261027-01",
  "issued_digest": "sha256:<digest>",
  "project_path": "/absolute/path/to/spec",
  "task_id": "S7-07",
  "verified_by": "main-session",
  "verified_at": "2026-10-28T01:00:00Z",
  "return_digest": "sha256:<canonical-return-digest>",
  "evidence_digest": "sha256:<digest>"
}
```

Allowed transitions are `issued -> accepted -> working -> returned -> verified`, `issued -> expired`, `accepted -> conflict`, and `working -> blocked`. The main session alone creates `issued`, records `expired`, and records `verified`. Implementation sessions report `accepted`, `working`, `returned`, `conflict`, or `blocked`; those reports do not change task state. Drift in any authority snapshot field (`project_path`, `implementation_path`, `task_id`, `delivery_id`, `stage_id`, `task_state`, `priority`, `input_revision`, `implementation_scope`, `dependencies`, `blockers`, `required_checks`, `acceptance_criteria`) causes the handoff to evaluate as `effective=expired` (only `issued -> expired` is a legal transition in `state_history`; sealed anchors are immutable, so recover from `expired`, `conflict`, or `blocked` by issuing a new handoff with a new `handoff_id`). A task has at most one handoff in `issued`, `accepted`, or `working`. `conflict`, `expired`, and `blocked` handoffs cannot support completion.

## Shared packet

Every packet identifies:

- role, task identifier, delivery, stage, priority, and objective;
- specification and implementation roots;
- authoritative inputs and source precedence;
- applicable non-goals and boundaries;
- allowed reads, allowed writes, and forbidden writes;
- acceptance checks, evidence requirements, and stop conditions.

> `dev-mvp-spec --packet` outputs the deterministic core payload (`input_revision`, `implementation_revision`, `allowed_writes`, `forbidden_writes`, `open_findings`, and `report_schema` in JSON mode). The main session supplies any additional prose such as `source precedence`, non-goals, exact check commands, and stop conditions when dispatching.

## Research and specification analysis

Grant read-only access to specification authorities. Permit external research only within the task's authorization.

Require (JSON mode matches the embedded `report_schema` with `"role": "research"`):

```text
Role: research
Task: <id>
Result: sufficient | gaps | conflict | decision-required
Authorities inspected: <paths>
Evidence: <sources or observations>
Proposed authority update: <owner document and exact semantic change>
Impacted tasks and gates: <ids>
Open questions: <items>
```

The main session decides and writes every authority update.

## Implementation

Grant writes only inside the assigned implementation scope.

Require:

```text
Role: implementation
Task: <id>
Delivery: <delivery>
Stage: <stage>
Priority: none | P0 | P1 | P2 | P3
Result: completed | partial | blocked | failed
Changed paths: <paths>
Requirement traceability: <authority -> change>
Checks: <command or check -> result>
Evidence: <artifacts or observations>
Deviations: <items>
Open risks and blockers: <items>
```

A discovered requirement or design change is a proposal, not implementation authority.

## Review and audit

Grant read-only access unless a separate repair task is assigned. Review actual changes against the authoritative packet, trust boundaries, regressions, and task scope.

Require (JSON mode matches the embedded `report_schema`: top-level `findings: [...]` array plus `residual_gaps`):

```text
Role: review | audit
Task: <id>
Input revision: <sha256:digest>
Implementation revision: <git:commit or sha256:scope-digest>
Result: clean | findings | blocked
Findings: (one entry per defect; empty array for clean)
  Finding: <stable id>
  Severity: <level>
  Expected: <authority or invariant>
  Actual: <observed behavior>
  Evidence: <source or reproduction>
  Affected scope: <paths or behavior>
  Acceptance check: <binary check>
Residual gaps: <unverified scope or none>
```

A clean result states inspected scope and residual gaps.

## Verification

Verify declared acceptance and stage gates against the current implementation and reproducible evidence.

Require (JSON mode matches the embedded `report_schema`: top-level `gates: [...]` array):

```text
Role: verification
Task: <id>
Input revision: <sha256:digest>
Implementation revision: <git:commit or sha256:scope-digest>
Gates: (one entry per task or stage criterion)
  Gate: <task or stage criterion>
  Result: pass | fail | blocked
  Check: <command or observation>
  Evidence: <output or artifact>
  Coverage: <scope proved>
  Gap: <scope not proved>
```

## Main-session handling

- Match every report to its role, task, stage, and dispatched scope.
- Inspect reported changes and verify cited evidence.
- Keep unsupported claims, partial coverage, skips, and platform limits open.
- Accept `ignored` and `waived` only with an explicit structured disposition (`source=<source>; reason=<reason>; evidence=<evidence>`).
- Route supported findings to repair before completion.
- Write specification and state authorities only after verification.

## CLI Dispatch Ladder

In local terminal CLI runtimes (`agy` / `codex` / `claude` / `gemini`), dispatch roles using this ladder:

1. **L1 (Default CLI path)**: Generate a deterministic, read-only dual-workspace packet first:
   - `dev-mvp-spec --packet <spec-path> --task <id> --role research [--format markdown|json]` -> dispatch `dev-reviewer` (`Read` only, zero shell/write)
   - `dev-mvp-spec --packet <spec-path> --task <id> --role implementation [--format markdown|json]` -> dispatch `dev-worker` (`Read/Write/Edit/Bash`, scoped to implementation workspace only)
   - `dev-mvp-spec --packet <spec-path> --task <id> --role review|audit [--format markdown|json]` -> dispatch `dev-reviewer` (`Read` only, zero shell/write)
   - `dev-mvp-spec --packet <spec-path> --task <id> --role verification [--format markdown|json]` -> dispatch `dev-verifier` (`Read/Bash`, no `Write/Edit`)
   - Companion minimal-privilege role templates are bundled under `assets/agents/` (`dev-worker.md`, `dev-verifier.md`, `dev-reviewer.md`, with no hardcoded `model` field); copy them into `~/.agents/agents/` or `.claude/agents/` to pre-register, or read them directly as dispatch prompts when not pre-registered.
2. **L2 (`agy` in-session orchestration via `run_workflow`)**: Drive `implementation -> parallel(review, audit) -> verification` using `--packet --format json` and `schema=pkt["report_schema"]` under `with_budget`. `args["cli_path"]` must be resolved from this skill's own `scripts/dev-mvp-spec` path (never a bare PATH lookup). Reference snippet:

```python
import json, subprocess

def get_packet(cli_path, spec_path, task_id, role):
    out = subprocess.check_output(
        [cli_path, "--packet", spec_path, "--task", task_id, "--role", role, "--format", "json"],
        text=True,
    )
    return json.loads(out)

async def run_task(cli_path, spec_path, task_id):
    with with_budget(max_agents=4):
        phase("Implementation")
        impl_pkt = get_packet(cli_path, spec_path, task_id, "implementation")
        impl_res = await agent(json.dumps(impl_pkt, ensure_ascii=False), schema=impl_pkt["report_schema"], role=f"impl:{task_id}", type_name="dev-worker")
        if impl_res["result"] != "completed":
            return {"status": "stopped-after-implementation", "implementation": impl_res}
        # Main session verifies scope & worktree before dispatching review/audit
        phase("Review & Audit")
        rev_pkt = get_packet(cli_path, spec_path, task_id, "review")
        aud_pkt = get_packet(cli_path, spec_path, task_id, "audit")
        rev_res, aud_res = await parallel(
            [("review", rev_pkt), ("audit", aud_pkt)],
            lambda item: agent(json.dumps(item[1], ensure_ascii=False), schema=item[1]["report_schema"], role=f"{item[0]}:{task_id}", type_name="dev-reviewer"),
        )
        if rev_res["result"] != "clean" or aud_res["result"] != "clean":
            return {"status": "findings", "implementation": impl_res, "review": rev_res, "audit": aud_res}
        phase("Verification")
        ver_pkt = get_packet(cli_path, spec_path, task_id, "verification")
        ver_res = await agent(json.dumps(ver_pkt, ensure_ascii=False), schema=ver_pkt["report_schema"], role=f"verify:{task_id}", type_name="dev-verifier")
        return {"implementation": impl_res, "review": rev_res, "audit": aud_res, "verification": ver_res}
```

3. **L3 (Optional cross-process isolation)**: Use `--handoff-seal` / `--handoff-check` / `--handoff-export` when dispatching an externally sandboxed process with restricted filesystem capabilities.
4. **No silent degradation**: If the host lacks subagents and isolated execution, stop and report the limitation instead of letting the main session self-implement, self-review, and self-audit.

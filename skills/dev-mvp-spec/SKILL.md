---
name: dev-mvp-spec
description: Initialize, register, migrate, check, inspect, pause, resume, archive, orchestrate, or diagnose a schema 4 MVP specification workspace paired with an implementation repository. Use this skill whenever the user manages separate spec and implementation repos, coordinates Delivery, Stage, and Task authorities with Evidence and Finding tables, migrates schema 3 MVP specs to schema 4, pauses/resumes/archives tasks, seals/checks/exports task handoff records with external verification receipts, or runs MVP spec status, check, or doctor diagnostics. Do not use for single-repo multi-round review loops (dev-review-loop), single-pass quick-test smoke runs (dev-quick-test), standalone PRD or document reviews, or ad-hoc bug fixes outside spec governance.
license: MIT
metadata:
  author: cycliclab
  category: workflow-orchestration
  tags: [MVP, Specification, Schema4, Orchestration]
---

# Dev MVP Spec

Apply the specification workspace's nearest `AGENTS.md` as the authority for documents, states, transitions, stage gates, and completion. Apply the implementation workspace's pointer `AGENTS.md` as its write boundary. This skill supplies the protocol and holds no project state.

Read [project format](references/project-format.md) before initialization, migration, or repair. Read [agent contracts](references/agent-contracts.md) before the first dispatch in a run.

## Authority

- Keep specification facts and implementation evidence in their declared workspaces.
- Keep each fact in one designated authority and reference it elsewhere so documents do not drift into conflicting copies.
- Let the main session originate every specification decision and state transition.
- Let agents modify only assigned implementation scopes or return proposals, findings, and evidence.
- Verify reports against authorities, revisions, worktrees, and reproducible checks before recording state.

## Modes

- With no mode flag, do not inspect or modify a project. Explain agent-session and CLI modes, path resolution, task selection, and schema migration.
- `--list-projects` runs the CLI without resolving the current project and reports every registered workspace pair and current schema.
- `--init <spec-path> [--implementation-path <path>]` initializes an existing empty specification directory (non-reserved files such as `.git` are allowed; creating the paired implementation directory if absent) or refreshes schema 4 managed blocks: full rules from [assets/AGENTS-MVP-SPEC.md](assets/AGENTS-MVP-SPEC.md) in the specification workspace and pointer rules from [assets/AGENTS-MVP-IMPLEMENTATION.md](assets/AGENTS-MVP-IMPLEMENTATION.md) in the implementation workspace. Existing older schemas, unmanaged authorities, or projects managed by `dev-review-loop`/`dev-quick-test` are refused (`--check` reports cross-framework conflicts as `MVS900`).
- `--migrate <spec-path>` (session-only) migrates an existing project to schema 4. For schema 3, preserve task, evidence, finding, and progress facts; back up pre-migration authority files under `.dev-mvp-spec/migrations/schema3/`; update schema markers and managed blocks in both workspaces; run the global check; then register the pair. Archived task revisions remain unchanged and are checked as historical metadata because archived tasks record the evidence that existed when they closed. Abort on ambiguous mappings or backup conflicts. Never pass `--migrate` to the CLI.
- `--check [spec-path] [--task <id>] [--implementation-path <path>]` uses the explicit path or nearest managed specification workspace. The unfiltered check is the only structural completion gate because filtered checks omit cross-task collisions and global stage/delivery invariants; `--task` diagnoses the selected task, its dependency closure, owning stage and delivery, and evidence.
- `--status [spec-path] [--task <id>]` reports task metadata and every Task, Finding, Review, and Audit status count, including zero values.
- `--archive <spec-path> --task <id> [--implementation-path <path>]` archives a complete task's Task, Evidence, and Finding rows into `archive/TODOs-<id>.md` after a passing global check (rolling back if post-archive check fails); global validation includes archived records for dependency and progress checks.
- `--packet [spec-path] --task <id> --role <research|implementation|review|audit|verification> [--implementation-path <path>] [--format markdown|json]` generates a read-only, dual-workspace dispatch packet with live `Input revision`, `Implementation revision`, and `Recommended agent` (`--format json` adds full structured fields and `report_schema`; direct CLI requires an explicit `<spec-path>`). Pair with minimal-privilege CLI agents `dev-worker` (`implementation`), `dev-verifier` (`verification`), and `dev-reviewer` (`research`/`review`/`audit`; templates bundled under [assets/agents/](assets/agents/)); stop explicitly rather than self-grading if the host lacks subagents.
- `--run [spec-path] [--task <id>]` (session-only) lists eligible runnable tasks (`active` tasks or dependency-satisfied `pending` tasks in the earliest ready stage) when omitted, then reconciles and continues the selected task. Never pass `--run` to the CLI.
- `--pause [spec-path] [--task <id>]` and `--resume [spec-path] [--task <id>]` list eligible tasks when the identifier is omitted. Persist the selected Task transition and affected Stage and Delivery states as one validated change; resume reconciles revisions, dependencies, blockers, and both worktrees before execution.
- `--handoff-seal [spec-path] --task <id>` is a main-session authority operation. Require cross-platform safe handoff identifiers and clean specification and implementation Git worktrees outside handoff infrastructure. Seal `issued` before dispatch and seal `verified` after the external receipt is written. Store anchors outside both project workspaces so an implementation agent cannot rewrite its own authority anchor. Dispatch implementation agents with a filesystem capability limited to their implementation scope and return file; a same-user unrestricted process is outside this authority model.
- `--handoff-status [spec-path]`, `--handoff-check [spec-path] --task <id>`, and `--handoff-export [spec-path] --task <id>` read schema 2 records from `handoffs/*.json`; they never dispatch agents or modify project state. Check or export requires `--task`. Reject records without a matching out-of-project authority anchor.
- A `verified` handoff requires a separate main-session receipt at `handoffs/verifications/<handoff-id>.json` and a sealed receipt digest; never accept verification embedded in the handoff file because self-attestation defeats independent review. Keep the receipt outside every implementation scope.
- `--doctor [spec-path]` reports package, documentation, compilation, tests, registry, framework-boundary, and handoff defects without repairing them.

Resolve the CLI from this skill's own `scripts/dev-mvp-spec` path (Windows: `scripts\dev-mvp-spec.cmd`). CLI modes require an explicit specification path except `--list-projects` and pathless `--doctor`. Agent-session modes may resolve the nearest registered pair. `--implementation-path` applies only to `--init`, `--check`, `--archive`, and `--packet`; when omitted, a spec directory ending in `-spec` pairs with the sibling directory without that suffix, otherwise `<spec-name>-implementation`. Exit codes: `0` ok, `1` check/status/handoff/doctor failure, `2` invalid arguments/path/encoding/format. Registry defaults to `${XDG_STATE_HOME:-~/.local/state}/codex/dev-mvp-spec/projects.json` (override with `DEV_MVP_SPEC_STATE_DIR`).

## Run

1. Resolve both roots and run the global structural check.
2. Select the active delivery, earliest ready stage, then highest-priority ready task with complete dependencies (if no delivery or stage is `active`, select and activate the earliest ready `pending` delivery and stage); preserve Task-table order among equal priorities and tasks with priority `none`.
3. Build a minimal packet from authority inputs, current revisions, acceptance, scope, blockers, applicable findings, checks, and allowed writes.
4. Dispatch implementation only within the declared scope and verify its report against the worktree.
5. Dispatch independent review and audit against the same authority packet and implementation revision.
6. Normalize supported findings in the Finding table, keep review or audit pending, repair, and repeat verification.
7. Record clean review and audit only when no supported finding remains at the recorded revision.
8. Apply Task, Stage, and Delivery gates in order, then run the global check.

## State Discipline

The main session is the sole writer of specification authorities. A helper may persist an authorized transition but never chooses it. Agents return reports and do not edit task, evidence, finding, progress, or decision state.

# AI Task Workflow Design

## Goal

This document defines a repo-native AI task workflow for reducing chat-context dependency, making work resumable across new sessions, and keeping project knowledge close to the codebase.

The workflow has three layers:

- `.ai/` stores lightweight project memory and task state.
- `task-*` skills manage task lifecycle and cross-session handoff.
- `superpowers:*` skills provide engineering discipline for design, planning, TDD, debugging, review, and verification.

The task workflow does not replace Superpowers. It persists context and routes work into the appropriate engineering workflow.

## User-Facing Commands

Users should only need two explicit task commands.

### `task-create <task description>`

Creates a new task under `.ai/tasks/active/`, records the original request, initializes task state, updates the project map if needed, and prepares the first handoff.

If the task involves feature work, behavior changes, architecture decisions, debugging, or implementation, `task-create` should route into the relevant Superpowers workflow after creating the task record.

`task-create` must not directly start implementation before the applicable design or planning gates are satisfied.

### `task-continue [task name | task id | latest]`

Continues an existing task in a new session.

It should read the minimum required context first:

1. Project instructions such as `AGENTS.md` if present
2. `.ai/README.md`
3. `.ai/project-map.md`
4. The task's `handoff.md`
5. The task's `task.md`

It should read `plan.md`, `progress.md`, source files, and historical artifacts only when needed.

If multiple tasks match the provided name, the user must choose one. `task-continue latest` resumes the most recently active unfinished task, preferring `.ai/tasks/active/` and then `.ai/tasks/blocked/`.

If the user enters only `task-continue` without a task name, ID, or `latest`, list unfinished tasks from `.ai/tasks/active/` and `.ai/tasks/blocked/` only. Show each task with a stable selection number, task ID, title, phase, directory state, and last updated time when available. Ask the user to enter the number to continue. Do not list archived tasks from `.ai/tasks/done/` unless the user explicitly asks to inspect completed tasks.

Archived tasks are read-only by default. `task-continue` must not resume or mutate a task under `.ai/tasks/done/` unless the user explicitly asks to reopen it. Inspecting a completed task may read `done/`, but it must not acquire a write lock or change task state.

`task-continue` should automatically use bounded subagent delegation for suitable subtasks unless the user or project instructions explicitly disable subagents. The current repository instruction grants standing permission, so no per-task or per-spawn confirmation is needed. The main agent still owns the task lock, integration, task-state updates, and completion decision.

## Skill Implementation Contract

Task workflow skills must be implemented as normal Codex skills installed in a discoverable skill directory, for example:

```text
$CODEX_HOME/skills/
  task-create/
    SKILL.md
    scripts/
  task-continue/
    SKILL.md
    scripts/
  task-maintain/
    SKILL.md
    scripts/
  task-final-review/
    SKILL.md
    scripts/
  project-map-maintain/
    SKILL.md
    scripts/
```

In this environment, `$CODEX_HOME` is typically `/Users/lijilong/.codex`.

After adding or updating skills, start a new Codex session or reload skills so the skill metadata appears in the available skills list. The current session may not automatically refresh skill discovery after files are written.

Each skill must include a `SKILL.md` with `name` and `description` frontmatter. Descriptions should describe triggering conditions, not the implementation workflow.

Recommended skill trigger descriptions:

```yaml
name: task-create
description: Use when the user asks to create, record, start, or register a project task with persistent cross-session state.
```

```yaml
name: task-continue
description: Use when the user asks to continue, resume, inspect, or work from an existing persisted project task.
```

```yaml
name: task-maintain
description: Use when an active persisted task is being executed and its phase, plan, progress, handoff, verification, or blocker state may need updating.
```

```yaml
name: task-final-review
description: Use when an active persisted task appears complete or ready for archive and needs final verification across its goal, plan, files, tests, and handoff.
```

```yaml
name: project-map-maintain
description: Use when project navigation metadata is missing, stale, or affected by changes to directories, entry points, tests, commands, configuration, or conventions.
```

### Inputs and Outputs

`task-create` input:

- Raw user command
- Current working directory
- Current date and time
- Project instructions such as `AGENTS.md`
- Optional task title or slug if provided
- Current worktree baseline, such as `git status --short` when the project uses Git

`task-create` output:

- New task directory path
- Task ID
- Initial phase
- Files created
- Recorded worktree baseline
- Next recommended workflow step

`task-continue` input:

- Task ID, task name, fuzzy search text, or `latest`
- Empty input, meaning interactive unfinished-task selection
- Current working directory
- Current date and time
- Current worktree baseline, such as `git status --short` when the project uses Git

`task-continue` output:

- Resolved task directory path
- Lock acquisition status
- Current phase
- Required next action
- Minimal context loaded
- Worktree baseline comparison if implementation will continue

`task-maintain` input:

- Active task directory
- Current phase
- Work performed
- Changed files
- Verification commands and results
- Blockers or decisions

`task-maintain` output:

- Updated task files
- Updated phase if needed
- Updated handoff
- Any plan drift recorded

`task-execute` / subagent orchestrator input:

- Active task directory
- Current lock status
- Current phase and next action
- Project instructions, especially subagent and branch rules
- Available subagent tools

`task-execute` / subagent orchestrator output:

- Completed, blocked, or continued task status
- Subagents spawned and their summarized results, if any
- Task-state updates recorded through `task-maintain`
- Final review/archive result if the task completed

`task-final-review` input:

- Active task directory
- Current plan and progress
- Current changed files
- Available verification commands

`task-final-review` output:

- Updated `review.md`
- Final phase decision
- Archive move if review passed
- Failure records and next action if review failed

`project-map-maintain` input:

- Current project tree summary
- Existing `.ai/project-map.md` if present
- Task-relevant files or changed paths
- Project conventions

`project-map-maintain` output:

- Updated `.ai/project-map.md`
- Known gaps if the map cannot be fully verified
- Last verified timestamp

### Write Permissions

Task workflow skills may write:

- `.ai/README.md`
- `.ai/project-map.md`
- `.ai/conventions.md`
- `.ai/conventions.pending.md`
- `.ai/convention-checks.md`
- `.ai/decisions.md`
- `.ai/tasks/**`
- `.ai/cache/**`

Task workflow skills must not write:

- `.ai/secrets/**`, unless the user explicitly asks and the file remains ignored
- Application source files, unless the current task has entered an implementation phase through the appropriate engineering workflow
- Git branches
- External directories outside the workspace

Only the lock-holding main agent may write `.ai/tasks/<state>/<task>/` files. Subagents may read task files and return findings, but should not update task state directly.

### Failure Behavior

If a required `.ai` project file is missing, initialize the minimum safe structure and record the initialization in `.ai/decisions.md` when no active task exists.

If a required task file is missing inside an active task, initialize the minimum safe file and record the initialization in that task's `progress.md`.

If a task cannot be resolved, list candidate tasks or state that none were found. Do not create a new task from `task-continue` unless the user asks.

If a task has ambiguous matches, ask the user to choose.

If lock acquisition fails, follow the concurrency rules before reading or writing task state.

If a verification command fails, record the failure in `progress.md` or `review.md`, set the phase to `blocked` or `review_failed` as appropriate, and continue only after the next action is clear.

If project conventions conflict with user instructions, user instructions win. Record the conflict in `progress.md` or `decisions.md` if it affects future work.

If a task under `.ai/tasks/done/` has a non-`archived` phase, or a task under `.ai/tasks/active/` has phase `archived`, treat it as an inconsistent state. `task-continue` must repair it only when the correct state is obvious from `review.md`, `handoff.md`, and directory location; otherwise it must report the inconsistency and ask before changing task files.

If a subagent fails, times out, or returns conflicting results, the main agent must decide whether to continue without it, spawn a narrower replacement, or block. Record only the decision and useful findings, not raw noisy transcripts.

## Internal Skills

The following skills are internal lifecycle skills. Users should not need to call them manually.

### `task-execute` / subagent orchestrator

Runs a writable active task with automatic bounded subagent delegation when project instructions allow it.

This may be implemented as a dedicated `task-execute` skill, or as shared instructions embedded in `task-create` and `task-continue`. In either form, it is the main-agent execution loop for a persisted task. It does not add a new user-facing command.

Responsibilities:

- Preserve the existing task lock model; the main agent remains the lock holder for `.ai/tasks/`.
- Read `task.md`, `plan.md`, `handoff.md`, and project instructions before each major execution phase.
- Run the applicable engineering workflow rather than bypassing planning, debugging, TDD, or verification gates.
- Decide which work should stay local and which independent sidecar work should be delegated.
- Spawn bounded subagents without asking again unless the user or project instructions explicitly disable subagent use.
- Use `task-maintain` after phase changes, file changes, verification, blockers, plan drift, or subagent findings.
- Use `task-final-review` when the implementation appears complete.

Subagent orchestration belongs inside this execution loop, not inside the task files themselves. A project-level instruction such as "Codex may autonomously create and use subagents for suitable split, parallel exploration, code review, or delegated implementation tasks" is standing permission to call `spawn_agent` for this task workflow.

The main agent may autonomously spawn subagents when all of the following are true:

- Subagents are not explicitly disabled by the user or project instructions.
- The subtask is bounded, independent, and materially advances the active task.
- The subtask has a clear role: exploration, implementation over a disjoint write set, review, or verification.
- The prompt tells the subagent it must not create git branches and must not update `.ai/tasks/`.
- The main agent can continue useful non-overlapping work while the subagent runs.
- The main agent will integrate or reject the returned findings and record task-state effects through `task-maintain`.

Recommended delegation patterns:

- Exploration: ask one or more subagents narrow codebase questions in parallel before implementation.
- Implementation: assign disjoint files or modules to worker subagents only when merge conflicts are unlikely.
- Review: ask a subagent to inspect the diff or changed-file set while the main agent prepares verification.
- Verification: ask a subagent to run or reason about an independent check while the main agent fixes or documents another area.

Avoid subagents when the next action is a tight critical-path edit, a user decision, a risky migration, a secrets-sensitive operation, or anything requiring direct task-state mutation.

### `task-maintain`

Runs while an AI is executing a tracked task.

Responsibilities:

- Update current phase
- Update completed and pending plan items
- Record changed files
- Record verification commands and results
- Record blockers, exceptions, and decisions
- Keep `handoff.md` short and current
- Check whether `plan.md` has drifted from the actual implementation

Only the main agent should write task state. Subagents may read task files and return findings, summaries, or patches, but the main agent owns `.ai/tasks/` writes.

### `task-final-review`

Runs when the AI believes a task is close to complete.

It must not archive immediately. It first performs final review:

1. Re-read the original goal, constraints, and acceptance criteria
2. Check all plan items
3. Review changed files
4. Run required verification commands
5. Check whether `.ai/project-map.md` needs updates
6. Record any abnormal findings in `review.md`
7. If issues are found, move the task back to implementation
8. Archive only after review and verification pass

### `project-map-maintain`

Maintains `.ai/project-map.md`.

It is triggered automatically by:

- `task-create`, when the map is missing or stale
- `task-continue`, when the current task needs navigation context
- Structural changes to source directories, entry points, tests, commands, or configuration
- `task-final-review`, when validating whether task changes affected project navigation
- Explicit user requests such as "refresh project map"

It should maintain navigation-level information only. It must not become a long-form architecture document or copy source code.

## Directory Layout

Recommended structure:

```text
.ai/
  README.md
  project-map.md
  conventions.md
  conventions.pending.md
  convention-checks.md
  decisions.md
  tasks/
    active/
      20260518-143012-login-page/
        task.md
        plan.md
        progress.md
        handoff.md
        review.md
        artifacts/
    done/
    blocked/
  cache/
  secrets/
```

Recommended git policy:

- `.ai/tasks/`, `.ai/project-map.md`, `.ai/conventions.md`, `.ai/conventions.pending.md`, `.ai/convention-checks.md`, and `.ai/decisions.md` may be committed if the team wants shared AI memory.
- `.ai/cache/` should be ignored.
- `.ai/secrets/` should be ignored.
- `.ai/tasks/**/.lock` and `.ai/tasks/**/.lock/` should normally be ignored or treated as ephemeral local state.
- Secrets, environment values, tokens, credentials, and private keys must never be written into task files.

## Project Conventions

Project-specific rules belong in `.ai/conventions.md`.

Examples:

- Prefer Tailwind CSS for styling.
- Define database schemas only in the `db` project.
- Do not introduce a new state management library without approval.
- Use existing UI components before creating new ones.
- Keep API client code inside the approved package.

`.ai/conventions.md` should contain enforceable project rules, not task progress or broad preferences. Each convention should include:

- Rule
- Rationale
- Scope
- Allowed exceptions
- How to verify

Suggested format:

```md
# Project Conventions

## Styling

**Rule:** Prefer Tailwind CSS utilities for application styling.

**Scope:** Frontend application code.

**Allowed exceptions:** Existing non-Tailwind modules, third-party component overrides, or cases explicitly approved by the user.

**Verification:** Search changed frontend files for new CSS files, inline style objects, or non-standard styling libraries.

## Database

**Rule:** Database schema definitions and migrations must live in the `db` project.

**Scope:** Schema, migration, seed, and database client generation work.

**Allowed exceptions:** Read-only generated clients imported by other packages.

**Verification:** Check changed files for schema or migration definitions outside the approved database project.
```

Conventions are loaded by:

- `task-create`, when defining constraints and acceptance criteria
- `task-continue`, before resuming implementation
- `task-maintain`, when recording drift or changed files
- `task-final-review`, before archive
- `project-map-maintain`, when navigation metadata depends on project rules

If a convention needs deterministic validation, add an entry to `.ai/convention-checks.md` with the command or search pattern. Do not rely on memory for rules that can be checked mechanically.

Suggested `.ai/convention-checks.md` format:

````md
# Convention Checks

## Styling: Tailwind Preferred

Run:

```text
rg -n "style=|styled\\.|\\.css'|\\.css\"" apps packages
```

Expected:

- No new styling approach unless listed as an allowed exception in the task.

## Database: Schema Location

Run:

```text
rg -n "model |CREATE TABLE|migration" .
```

Expected:

- Schema and migration changes appear only under the approved database project.
````

### Convention Maintenance

AI may maintain project conventions, but it must distinguish candidate conventions from confirmed conventions.

`.ai/conventions.md` is for confirmed project rules only. AI must not silently promote every user preference, one-off instruction, or task-local constraint into this file.

AI may infer a candidate convention when user language suggests a reusable project rule, such as:

- "以后..."
- "始终..."
- "默认..."
- "项目规定..."
- "加入规则..."
- "约定..."
- "只能..."
- "不要再..."

Candidate conventions should be recorded in `.ai/conventions.pending.md` or in the active task's `progress.md`.

Suggested `.ai/conventions.pending.md` format:

```md
# Pending Conventions

## Prefer Tailwind CSS

**Candidate rule:** Prefer Tailwind CSS utilities for frontend styling.

**Source:** User said "以后优先使用 Tailwind CSS".

**Scope:** Frontend application code.

**Why it may be reusable:** It affects styling decisions across tasks.

**Needs approval:** yes
```

A pending convention may be promoted to `.ai/conventions.md` only when:

- The user explicitly says to add, confirm, remember, or enforce it as a project rule
- The same rule appears across multiple tasks and AI asks for confirmation first
- The rule is already present in project documentation and AI is only synchronizing `.ai/conventions.md`

One-off task instructions must remain in the task file, not `.ai/conventions.md`.

When promoting a convention:

1. Add the rule to `.ai/conventions.md`
2. Add or update `.ai/convention-checks.md` if the rule can be checked mechanically
3. Record the source and promotion reason in `.ai/decisions.md` or the active task's `progress.md`
4. Remove or mark the pending convention as promoted

If a user instruction conflicts with a confirmed convention, the user instruction wins for the current task. AI should record the exception in the active task and ask whether the convention itself should be changed if the conflict looks reusable.

## Task File Responsibilities

Task files are Markdown for human readability, but core task metadata must also be machine-readable. Use YAML frontmatter in `task.md` unless a repository deliberately standardizes on a separate `task.json`.

Recommended `task.md` frontmatter:

```yaml
---
task_id: 20260518-143012-login-page
title: Login page
status: active
phase: created
created_at: 2026-05-18T14:30:12+08:00
updated_at: 2026-05-18T14:30:12+08:00
cwd: /absolute/workspace/path
---
```

The frontmatter is the source for task listing, fuzzy matching, latest-task selection, and phase-directory consistency checks. The Markdown body may explain the same facts for humans, but tools should parse the metadata instead of scraping prose.

### `task.md`

Stable task definition:

- Task ID and title
- Status and phase
- Original user command
- Goal
- Acceptance criteria
- Constraints
- Relevant context
- Worktree baseline at task creation or resume when relevant

### `plan.md`

Current implementation plan summary:

- Work breakdown
- Verification plan
- Known risks
- Current plan status
- Link or reference to any detailed Superpowers plan or spec when one exists
- Notes about intentional deviations from the detailed plan

`plan.md` is the task workflow's current plan summary, not a competing planning system. When `superpowers:writing-plans` produces a detailed implementation plan, `plan.md` should summarize the active plan, record where the detailed plan lives, and track whether implementation still matches it.

Historical or abandoned plans should be moved to an archive section or artifact, not kept as the active plan. If the detailed Superpowers plan changes, `task-maintain` must update `plan.md` with the new current summary and record the reason in `progress.md`.

### `progress.md`

Append-only execution log:

- Timestamps
- Completed steps
- Important observations
- Blockers
- Verification outputs summarized in prose

This file may grow over time. New sessions should not read it by default.

### `handoff.md`

Short resume context for new sessions.

It should remain concise, ideally 80-150 lines:

- Current phase
- What has been completed
- What remains
- Files currently relevant
- Last verification result
- Next recommended action
- Worktree baseline note if there were pre-existing changes

### `review.md`

Final review record:

- Final checklist
- Verification commands
- Results
- Issues found
- Fix loop history
- Archive decision

## Task Phases

Tasks should use explicit phases:

```text
created
planned
implementing
verifying
reviewing
review_failed
blocked
ready_to_archive
archived
```

Expected flow:

```text
created -> planned
planned -> implementing
implementing -> verifying
implementing -> blocked
blocked -> implementing
verifying -> reviewing
verifying -> blocked
reviewing -> ready_to_archive
reviewing -> review_failed
review_failed -> implementing
ready_to_archive -> archived
```

Do not archive a task from `implementing`, `verifying`, `reviewing`, `review_failed`, or `blocked`. A task must pass final review and enter `ready_to_archive` first.

## Phase and Directory Rules

Physical task directories are coarse-grained queues. `phase` is the fine-grained state inside `task.md`.

Directory rules:

- `.ai/tasks/active/<task>/` may contain phases `created`, `planned`, `implementing`, `verifying`, `reviewing`, `review_failed`, or `ready_to_archive`.
- `.ai/tasks/blocked/<task>/` must contain phase `blocked`.
- `.ai/tasks/done/<task>/` must contain phase `archived`.

Movement rules:

- When phase becomes `blocked`, move the task directory from `active/` to `blocked/`.
- When a blocked task is resumed, move it from `blocked/` back to `active/` and set the phase to `implementing` or the most precise resumed phase.
- When final review passes, set phase to `ready_to_archive` while the task is still in `active/`.
- After `ready_to_archive`, update `handoff.md` and `review.md`, set phase to `archived`, then move the task directory to `done/`.
- If a task in `done/` must be reopened, move it back to `active/`, set phase to `implementing` or `review_failed` as appropriate, and record the reopen reason in `progress.md`.

Consistency rules:

- A task in `done/` with a non-`archived` phase is invalid.
- A task in `blocked/` with a non-`blocked` phase is invalid.
- A task in `active/` with phase `archived` is invalid.
- `task-continue` must repair or report these inconsistencies before continuing.
- A task under `done/` is read-only unless explicitly reopened by the user.

## Final Review Checklist

Before archiving, `task-final-review` must verify:

- [ ] Goal satisfied
- [ ] Acceptance criteria satisfied
- [ ] Plan items completed or explicitly abandoned with reason
- [ ] Any Superpowers plan or spec referenced by `plan.md` is completed, updated, or explicitly superseded
- [ ] Changed files reviewed
- [ ] Required tests, build, typecheck, lint, or manual checks run
- [ ] Verification results recorded
- [ ] Project conventions checked
- [ ] Project map updated if structure, commands, tests, or entry points changed
- [ ] Task files and artifacts checked for secrets or private environment values
- [ ] Worktree baseline reviewed so pre-existing user changes are not misattributed
- [ ] Handoff says no remaining action
- [ ] No unresolved blockers remain

If any item fails, the issue must be written to `review.md`, the task phase must become `review_failed`, and execution should continue from the failed item.

If every item passes, set phase to `ready_to_archive`, update `handoff.md` with the final state, set phase to `archived`, then archive by moving the task directory to `.ai/tasks/done/`.

Recommended secret scan before archive:

```text
rg -n "AKIA|SECRET|TOKEN|PRIVATE KEY|BEGIN RSA|BEGIN OPENSSH|PASSWORD|DATABASE_URL|OPENAI_API_KEY" .ai/tasks/<state>/<task>
```

Expected:

- No real secrets, private keys, credentials, or sensitive environment values appear in task files or artifacts.
- False positives are explained in `review.md`.

## Superpowers Integration

The task workflow is the persistence layer. Superpowers remains the engineering method layer.

Use these boundaries:

- `task-create` and `task-continue` own task discovery, persistence, and handoff.
- `project-map-maintain` owns project navigation metadata.
- `task-maintain` owns ongoing task state updates.
- `task-final-review` owns final cross-session review and archive decisions.
- `superpowers:brainstorming` owns requirements and design for creative or behavioral work.
- `superpowers:writing-plans` owns detailed implementation plans when a spec exists.
- `superpowers:test-driven-development` owns feature and bugfix implementation discipline.
- `superpowers:systematic-debugging` owns root-cause investigation for failures.
- `superpowers:verification-before-completion` owns evidence-based completion claims.

`task-create` is the user-facing entry point. It may route into Superpowers, but it must not skip applicable Superpowers gates.

When a persisted task is active, `task-*` skills own lifecycle state and durable task files. Superpowers skills may own engineering method steps, but their outcomes must be reflected back through `task-maintain`.

Coordination rules:

- Run `task-create` or `task-continue` first to establish task context and lock state when the user explicitly starts or resumes a persisted task.
- Use Superpowers skills for their engineering responsibilities, such as design, implementation planning, TDD, debugging, and completion verification.
- Keep `plan.md` as the current task-level plan summary. It may reference a detailed Superpowers plan or spec, but it should not fork into a second divergent plan.
- After a Superpowers planning, implementation, debugging, or verification step changes the task state, run `task-maintain` to update `phase`, `plan.md`, `progress.md`, and `handoff.md`.
- Treat `superpowers:verification-before-completion` as the gate for claiming engineering completion. Treat `task-final-review` as the separate gate for archiving the persisted task.
- If Superpowers and task workflow instructions appear to overlap, prefer the narrower owner: Superpowers for engineering method, `task-*` for persistence, locks, phases, handoff, and archive.

## Project Map Rules

`.ai/project-map.md` should be short and navigational.

Suggested sections:

```md
# Project Map

## Last Verified

## Entry Points

## Major Areas

## Common Commands

## Test Strategy

## Task-Relevant Search Tips

## Recently Discovered

## Known Gaps
```

It should answer:

- Where should an AI start reading?
- Which directories own which responsibilities?
- What commands are commonly used?
- Where are tests?
- What search patterns are useful?
- What is known to be incomplete or uncertain?

It should not:

- Explain every function
- Copy source code
- Become a detailed architecture document
- Record task progress
- Pretend stale information is verified

## Concurrency Rules

Multiple sessions may attempt to continue the same task. To avoid accidental overwrite, every task mutation requires a lock.

Before writing any file under `.ai/tasks/<state>/<task>/`, the main agent must acquire:

```text
.ai/tasks/<state>/<task>/.lock
```

The lock path may be implemented as either a lock file or a lock directory. A lock directory is recommended because directory creation is atomic on common local filesystems:

```text
.ai/tasks/<state>/<task>/.lock/
  lock.md
```

Lock acquisition must use atomic create semantics where the platform allows it. Prefer a helper script or operation that creates the lock only if it does not already exist.

If the implementation uses a single `.lock` file instead of a `.lock/` directory, it must use exclusive create behavior such as `open(..., O_CREAT|O_EXCL)` through a script. Do not implement lock acquisition as a normal overwrite followed by hope. If only normal file writes are available, re-read the lock immediately after writing and verify that the current session owns it before making task changes; this is a fallback, not the preferred path.

For `task-create`, create the task directory first, then acquire `.lock/` or `.lock` before writing `task.md`, `plan.md`, `progress.md`, `handoff.md`, `review.md`, or `artifacts/`. If lock acquisition fails during creation, remove only empty files created by the failed initialization and report the conflict.

The lock must record:

```md
session: <short id or timestamp>
agent: <main agent name or model if known>
cwd: <absolute workspace path>
intent: <what this session is doing>
created_at: <timestamp>
updated_at: <timestamp>
ttl_minutes: 120
```

Lock rules:

1. A lock younger than its TTL is active.
2. A lock older than its TTL is stale, but takeover still requires warning the user unless the user explicitly asked to continue despite stale state.
3. The lock-holding main agent must refresh `updated_at` before and after substantial task-state writes.
4. All `.ai/tasks/` writes must be performed by the lock holder.
5. Subagents may not acquire task locks unless explicitly delegated ownership of a separate task directory.
6. If the lock holder changes phase or moves the task directory, it must move or recreate the lock consistently.
7. The lock file or lock directory is local coordination state, not durable task history. Durable events belong in `progress.md` or `review.md`.

If a new session sees an active lock, it should:

1. Warn that another session may be active
2. Read the latest `handoff.md`, `task.md`, and lock information
3. Ask the user before taking over
4. If the user approves takeover, record the takeover in `progress.md`, replace the lock, and continue

If a new session sees a stale lock, it should:

1. Report the stale lock timestamp and intent
2. Ask whether to take over if there is any sign of recent file changes
3. If takeover proceeds, record it in `progress.md`, replace the lock, and continue

Subagents should not directly update `.ai/tasks/` by default. The main agent coordinates task state updates.

## Worktree Baseline

Task state must distinguish task work from unrelated user or pre-existing changes.

When a repository uses Git, `task-create` should record a concise baseline from `git status --short` in `task.md` or `progress.md`. `task-continue` should compare the current status with the last recorded baseline before implementation resumes.

Baseline rules:

- Pre-existing changes are not automatically part of the task.
- If a changed file already existed in the baseline, the agent must inspect it carefully before editing and avoid reverting user work.
- If new unrelated changes appear during a task, record them as external changes and ignore them unless they affect the task.
- Final review should describe which changed files belong to the task and which were pre-existing or unrelated.
- Do not run destructive cleanup commands to force the worktree back to a clean state unless the user explicitly asks.

Suggested baseline entry:

````md
## Worktree Baseline

Captured at: 2026-05-18T14:30:12+08:00

```text
 M existing-user-file.ts
?? scratch-notes.md
```

Interpretation:

- These changes predate the task and must not be overwritten or claimed as task output without verification.
````

## Secret Handling

Task files, progress logs, review evidence, and artifacts must never store secrets, private keys, tokens, credentials, or private environment values.

Secret handling rules:

- Summarize command output instead of pasting full output when it may include environment values.
- Redact sensitive values before writing artifacts.
- Store intentional secret-related notes only under `.ai/secrets/`, and only when the user explicitly asks; `.ai/secrets/` must remain ignored.
- If a secret is accidentally written to task files, stop and ask the user how they want to rotate or clean it up. Do not silently rewrite history or delete evidence without approval.

## Naming Rules

Task directories should include timestamp and slug:

```text
YYYYMMDD-HHMMSS-short-task-slug
```

Example:

```text
20260518-143012-login-page
```

This avoids ambiguity while still allowing fuzzy lookup by task name.

## Drift Control

`task-maintain` should run a plan drift check at meaningful phase boundaries:

- Is `plan.md` still valid?
- Did implementation diverge from the plan?
- Was the divergence intentional and correct?
- Does the plan need to be updated?
- Does the handoff reflect the current state?

If plan and implementation diverge, update `plan.md` and record the reason in `progress.md`.

## Skill Validation Scenarios

The task skills should be tested with pressure scenarios before relying on them broadly:

- `task-create 开发登录页`
- `task-continue latest`
- `task-continue`
- `task-continue <missing task>`
- `task-continue <ambiguous name>`
- `task-continue <archived task>` should inspect only, unless the user explicitly asks to reopen it
- Task appears complete but tests fail
- Task appears complete but project map is stale
- Two sessions continue the same task
- A lock exists and is still active
- A stale lock exists with recent file changes nearby
- A task in `done/` has non-`archived` metadata
- A subagent returns findings that require task state updates
- Implementation diverges from `plan.md`
- Worktree has user changes before task creation
- Worktree gains unrelated changes while the task is active
- Sensitive environment values appear in command output

The expected behavior is:

- Create or locate the correct task
- Keep handoff concise
- Do not skip applicable Superpowers workflows
- Do not archive before final review
- Treat archived tasks as read-only unless reopened
- Record failures and continue fixing
- Preserve pre-existing user changes
- Avoid writing secrets
- Keep project map navigational and current

## Repository Constraints

The current repository instruction is:

```text
Do not automatically create git branches.
```

This workflow must honor that instruction. Skills and subagents may be used, but they must not automatically create git branches.

If subagents are allowed by project instructions, they may be used for exploration, implementation, and review when tasks are independent or benefit from separate context. The main agent remains responsible for integrating results and maintaining `.ai/tasks/` state.

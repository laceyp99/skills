---
name: assembly
description: >-
  Use when the user asks to execute an existing plan.md file, phase plan from somewhere else, or agreed implementation plan within conversational context.
  Trigger phrases include "implement this", "work through this", "continue from the previous phase", "commit out this plan", and any mention of "hand holding mode" or "autopilot mode".
  Do not use for creating a new plan.
---

# Assembly

Use this skill to turn a local implementation plan into small, inspectable work units. Work from facts first, preserve the user's worktree, and keep planning artifacts out of commits unless the user explicitly says otherwise.

## Initial Inspection

Before editing, inspect the repository state:

```powershell
git rev-parse --show-toplevel
git status --short --branch
git branch --show-current
git diff --stat
git diff --cached --stat
```

Read any workspace plans and decisions fully before making changes. Session artifacts default to repository-root `artifacts/<filename>`. Check whether Git tracks each target before writing; warn if unexpectedly tracked and do not change its tracking state or include its modifications in a commit.

Keep artifacts ignored and untracked; if needed, append `/artifacts/` to the local exclude file located by `git rev-parse --git-path info/exclude`.

If `plan.md` is missing, ensure you have enough conversational context to change intent map into work units, if not, stop and ask clarifying questions for direction.

## Determine Mode

Use the user's current request to choose the mode.

- **Autopilot mode**: The default. Use unless the user asks for hand holding mode. Complete the plan, commit its units, then use the `babysit` workflow to push the branch, publish the PR ready for review, and verify it.
- **Hand holding mode**: Use only when the user explicitly asks to walk through the plan together, review each unit before it is committed, make the commits themselves, or run in hand holding mode.

Treat plan commit entries as logical work boundaries in both modes. Do not run `git commit` in hand holding mode, even if the plan contains commit messages; just pass those onto the user.

Selecting autopilot authorizes ordinary commits, a normal push of the current non-default branch, publication of a ready-for-review pull request, and verification through `babysit`. It does not authorize force-pushing, rewriting history, or resolving synchronization conflicts.

## Build the Checklist

Extract the commit plan, phase list, or ordered task list from the plan into a working checklist. Keep the checklist in the conversation unless editing the plan file is appropriate.

You may update plan markdown files only for checkbox/status tracking and date entries. Do not alter the plan text, scope, task definitions, or acceptance criteria without explicit user direction. Keep any plan markdown changes out of commits by default.

## Delegated implementation

Delegate a bounded plan unit when it has clear ownership and doing so will isolate substantial implementation context or enable safe, disjoint work.

Give the worker:
- one concrete responsibility
- the minimum relevant plan and repository context
- the expected implementation and validation report
- explicit file and mutation boundaries
- a stopping condition for conflicts, blockers, or completion.

Prefer sequential delegation for context management. Use concurrent workers only when their file ownership is disjoint, their work does not depend on the same uncommitted changes, and their results can be integrated without ambiguity. The primary agent retains responsibility for checklist order, shared-worktree safety, integration, final validation, staging, commits, lifecycle handoffs, and communication with the user. Delegation does not expand the plan, authorization, or selected mode, and workers must not commit unless the user-authorized workflow explicitly assigns that responsibility.

If an appropriate worker role or delegation mechanism is unavailable, implement the unit directly and report the limitation when it prevents safe completion. Do not split a tightly coupled unit merely to use delegation.

## Agent decisions

While implementing, keep a running list in the conversation of taste and design decisions the user did not specify and might have made differently, with the other options you considered. Include those reported by workers.

## Docs and UI text

Keep docs and UI text scoped to the change. Edit only the docs, copy, and table rows this change makes wrong. Describe current behavior for current users; skip migration, legacy, and edge-case asides unless the plan asks.

## Hand Holding Mode

In hand holding mode, complete exactly one logical unit, then pause for user review to commit.

For the selected unit:

1. Confirm the unit being attempted.
2. Make the source, test, and documentation changes that satisfy the unit.
3. Run relevant validation, discovering repo scripts first.
4. Leave code changes unstaged by default so the user can inspect and selectively stage them.
5. Report changed files, validation results, agent decisions, remaining risks, and a suggested conventional commit message.
6. Stop and wait for the user before starting the next unit.

If plan status/date updates are made, keep them separate from source changes and explicitly mention that they should remain uncommitted unless the user wants otherwise.

## Autopilot Mode

In autopilot mode, work through plan units autonomously until the plan is complete or a blocker appears.

For each unit:

1. Implement one logical unit.
2. Run the narrowest relevant validation available from repo scripts.
3. Broaden validation when the unit touches shared behavior, public interfaces, packaging, CI, or cross-cutting code.
4. Stage only intended source, test, and documentation files; no planning artifacts.
5. Inspect the staged diff before committing.
6. Commit the unit with the repo's conventional commit style or the user's preferred style.
7. Continue to the next unit only after validation passes and the commit is made.

Never stage or commit `plan.md`, `decisions.md`, or another scratch/review markdown file. Do not commit a unit with failing validation unless the user explicitly overrides.

### Autopilot delivery

After the final plan unit is validated and committed:

1. Confirm there are no intended source, test, or documentation changes left uncommitted.
2. Load and follow the complete `babysit` skill workflow. Do not duplicate or weaken its branch, authentication, synchronization, testing, push, pull-request, or verification safeguards.
3. Publish the pull request ready for review and complete the bounded verification/watch loop. Leave it as a draft only when the user explicitly requests that status.
4. If `babysit` refuses because the repository is unsafe or not ready to publish, keep the completed local commits intact and report the exact blocker and safest next action.
5. If `babysit` is unavailable, finish the local implementation and commits, stop before pushing, and tell the user that PR delivery requires that skill.

The publication and verification phase is part of autopilot's normal completion target; do not request a second confirmation before an ordinary push, ready transition, or watch operation. Hand holding mode does not inherit this authorization and must only transition to `babysit` if the user requested publication.

In hand holding mode, the final report after the plan is complete is the implementation handoff. Do not create per-unit report artifacts. If the user wants behavioral validation, they may invoke `/gauntlet`; if they want publication, they may invoke `/babysit` in the same session or later from the same branch. The final report should give those next skills the changed files, validation already run, remaining risks, and the intended next action.

## Validation

Prefer the repo's documented scripts over ad hoc commands. For Python, prefer direct interpreters such as `.venv\Scripts\python.exe -m pytest`, `py -3.12 -m pytest`, or the repo-documented command.

If validation fails, fix obvious root causes and rerun with a changed approach. Do not repeatedly retry the same failing command without new information. Stop and report if the failure is unclear, caused by unrelated worktree changes, or requires a risky assumption.

## Stop Conditions

Stop and report instead of guessing when:

- The plan is missing, contradictory, stale, or does not match the repository.
- The working tree contains unrelated changes that conflict with the plan.
- Required validation fails and the fix is not clear.
- A rebase, pull, merge, or cherry-pick conflict appears.
- The next unit depends on a decision the user has not made.
- A tool is unavailable due to auth, sandbox, network, or environment issues.

## Final Response

End with a concise status report:

- Plan units completed.
- Commits made, if any.
- Files changed.
- Validation commands run and whether they passed.
- Agent decisions and the options considered for each, or "none".
- Planning artifacts or other files intentionally left uncommitted.
- PR URL and base/head branches, when autopilot delivery succeeds.
- Remaining risks, blockers, or manual checks.

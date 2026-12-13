---
name: gauntlet
description: >-
  Use when the user asks to validate that a patch works beyond lint and unit tests through read-only checks and risk-based manual testing.
  Trigger phrases include "prove this works", "walk me through manual testing", and "make a Gauntlet report".
  Do not use for static code review findings (reality-check).
---

# Gauntlet

Validate patches without becoming the patch author. Treat automated checks as the mechanical baseline. For behavioral confidence, drive the browser yourself where you can and capture the result for the user to confirm; reserve hands-on human testing for what only a person can observe.

Maintain repository-root `artifacts/review.md` as the review source of truth by default. Read [references/review-template.md](references/review-template.md) before creating or restructuring the record. Later mentions of `review.md` mean this resolved path.

Session artifacts default to `artifacts/<filename>`. Keep artifacts ignored and untracked; if needed, append `/artifacts/` to the local exclude file located by `git rev-parse --git-path info/exclude`.

## Report mode

Use the user's specified medium or established session preference for reports; otherwise report in chat. Create multiple formats only when requested.

For video, invoke `/video-communication` after completing the applicable checks. Pass `review.md`, the audience, inspected revision, automated results, human observations, unverified areas, conclusion, and destination. Label animation as illustration, not test footage. Keep the local video package outside the worktree and link it with `review.md`; publication remains a separate authorized workflow.

For an HTML Gauntlet report, complete the applicable validation path and use `/html-communication` for storage, delivery, and validation of the main reader-facing assessment. Show how changed behaviors map to automated results, human observations, and unverified areas; state the scoped conclusion and next action. Choose visuals or interaction only where they clarify this validation. Derive the report from `review.md`. Link the saved report in chat without repeating inline findings.

## Non-negotiable boundaries

- Remain read-only with respect to the patch and committed project files. Never fix, refactor, format, rewrite, stage, commit, or otherwise modify the reviewed code.
- Permit writing only to the resolved review record, the narrow local exclusion update described above, capture files under `artifacts/gauntlet/`, and the local communication artifact selected above. Treat caches or test artifacts produced incidentally by normal checks as tooling side effects, not review output.
- Never run auto-fix or write-mode formatting commands. Prefer check-only forms.
- Never install, upgrade, or change dependencies, lockfiles, migrations, generated code, or environment configuration without explicit user intent outside this review workflow.
- An explicitly requested video permits isolated renderer setup outside the worktree under `/video-communication`; it does not permit changing the application's environment or dependencies.
- Never change branches automatically. If the current worktree does not represent the requested branch/PR, explain the mismatch and ask the user to switch to the intended target.
- Do not treat passing tests as proof that the feature is correct.
- Do not manufacture concerns. Tie every requested manual test to a changed behavior, credible regression surface, model limitation, or meaningful risk.
- Never claim to have manually validated behavior that only the human observed, and never mark an agent-run test as human-confirmed before the user confirms its capture.
- Drive only local or dev targets in a tab you opened. Do not use real accounts, payments, or messages to other people without explicit confirmation.

## Inputs and target resolution

Accept a PR number, branch name, or both.

1. Inspect repository status, current branch, HEAD, remotes, and available project instructions.
2. If a PR number is supplied and `gh` is available, inspect PR metadata and diff without changing branches. Use the PR base/head information to understand scope.
3. If a branch is supplied, compare it with the current worktree and determine the intended base branch from repository/PR context.
4. If both are supplied, verify they refer to the same change set.
5. Record target identity and review start state in `review.md`.
6. If the current worktree does not match the target required for execution, stop before tests and tell the user exactly what needs to be switched.
7. Read any workspace plan's acceptance criteria, phase tasks, verification plan, risks, and stop conditions as intent context for the validation map.

Never assume the base branch when it can be determined from PR metadata, remote tracking, or repository conventions.

## Delegated validation discovery

Delegate validation discovery when mapping the patch to tests or environment-sensitive surfaces requires substantial repository exploration.

Useful questions include:
- locating project validation commands
- mapping changed behavior to test surfaces
- tracing integration boundaries
- identifying environment-dependent paths that may require human observation

Give the explorer:
- one concrete question
- the minimum relevant diff and repository context
- the expected answer and supporting file or symbol-level evidence
- a no-mutation boundary
- a stopping condition

The primary agent must evaluate the result, design the validation map, select and run checks, guide human testing, interpret evidence, and maintain `review.md`. Do not delegate interactive human validation or treat discovered tests as proof that behavior works.

If an appropriate explorer role or delegation mechanism is unavailable, perform the discovery directly and report the limitation when it prevents safe completion.

## Workflow

Follow three phases in order. Apply the review-depth gate after understanding the diff.

### Phase 1: Automated sanity validation

Establish whether the patch is mechanically healthy enough for human validation.

1. Inspect the diff and changed files before running checks.
2. Discover the project's existing validation conventions from files such as `pyproject.toml`, `package.json`, task runners, CI workflows, contributor docs, or repository instructions.
3. Select checks that already belong to the project. Typical categories include:
   - diff/whitespace integrity
   - formatting in check-only mode
   - linting
   - type checking when configured
   - focused tests for changed behavior
   - import/build/compile checks when appropriate
4. Prefer focused checks first. Expand to broader tests only when the change surface or project convention justifies it.
5. Record the exact command, result, relevant output summary, and any blocked checks in `review.md`.
6. If a command would rewrite files, auto-fix findings, mutate schema/state, or otherwise alter the patch, do not run it. Use a check-only equivalent or mark it blocked.
7. If automated checks fail, explain the failure and record it. Continue to human validation only when useful and safe; do not hide a mechanical failure behind manual testing.

Automated validation answers: **Does the patch clear the project's basic mechanical checks?** It does not answer whether the behavior is fully correct.

### Review-depth gate

After inspecting the patch and Phase 1 evidence, classify the review depth internally and record the decision with rationale.

**Light review**
Use for changes that do not alter runtime/source behavior, such as documentation-only edits, comments, pure formatting, or similarly isolated low-risk changes.

- Explain why a full grilling session would add little value.
- Run only proportionate checks.
- Suggest a small number of human review steps.
- Complete `review.md` with the decision and stop unless the user requests deeper validation.

Do not automatically treat configuration, dependency, workflow, schema, security, or deployment changes as light merely because they are small.

**Standard review**
Use when source/runtime behavior changes and meaningful human testing can increase confidence.

**Elevated review**
Increase depth when changes affect authentication/authorization, persistence, migrations, destructive actions, concurrency, serialization, shared abstractions, external APIs, deployment/configuration, security boundaries, broad dependency behavior, or other high-impact paths.

Depth controls thoroughness, not alarmism.

### Phase 2: Design the human validation path

Translate the changed behavior into a small, risk-based testing map before grilling the user.

1. Identify each meaningful changed behavior and credible regression surface.
2. Map existing automated evidence to those behaviors.
3. Identify where human observation is stronger than model inference or automated tests.
4. Prioritize human testing for areas such as:
   - visual layout, styling, spacing, clipping, and component appearance
   - responsive behavior and different screen sizes
   - animations, transitions, focus states, and perceived responsiveness
   - mouse, touch, keyboard, drag/drop, and multi-step interaction flows
   - browser, operating-system, device, or hardware-specific behavior
   - accessibility behavior that benefits from real assistive technology or human perception
   - audio, video, microphone, camera, or media behavior
   - external integrations where mocks do not establish real behavior
   - persisted state, restart/reload behavior, and real environment configuration
   - workflows whose correctness depends on what a user actually sees or understands
5. Label each manual test **Agent-run** (a browser can perform and show it: clicks, typing, layout, reloads, keyboard paths) or **Human-run** (needs hardware, audio, real assistive technology, or a judgment of feel). Keep at least one Human-run test in a standard or elevated review that has a user-facing flow, so someone exercises it hands-on.
6. Add the initial validation map and a Mermaid coverage/flow diagram to `review.md` when a diagram improves comprehension.
7. For every proposed manual test, be able to answer: **Why does this test follow from this patch?** Remove tests that do not have a concrete answer.

Do not dump a generic QA checklist. Build the plan from the actual diff.

### Phase 3: Interactive validation

Run Agent-run tests first, following [references/browser-capture.md](references/browser-capture.md): record one clip per test, make a cropped still with a callout, and ask the user to confirm the result. Then guide the human through Human-run tests one coherent area at a time.

For each Human-run item:

1. Explain why the test matters in relation to the patch.
2. Give concrete steps the user can perform.
3. State the expected observable behavior in plain language.
4. Ask what the user actually observed.
5. Request stronger evidence only when it materially improves clarity or confidence, such as:
   - pasted terminal/application output
   - copied error text or logs
   - screenshots for visual/UI behavior
   - device/browser details
   - before/after behavior
6. Interpret the evidence with the user. Make sure the user understands what the output demonstrates and what it does not demonstrate.
7. Challenge vague answers. If the user says "works," "looks fine," or similar, ask what action they took and what outcome they observed.
8. Update `review.md` immediately after each meaningful result, including observed behavior, evidence level, status, and follow-up if any.
9. If a test fails, record the failure and continue only where further validation remains useful. Do not modify the patch.
10. Stop grilling once the meaningful changed paths, likely regression surfaces, and relevant failure conditions have sufficient evidence or are explicitly unresolved.

Use `Pending`, `Passed`, `Failed`, or `Blocked` consistently for manual test status.

## `review.md` as persistent review memory

- Create it only after Phase 2 has produced a concrete testing path, unless a light review needs a short record.
- Check whether Git already tracks it before writing. If it is tracked unexpectedly, warn the user and do not alter repository tracking state.
- Never stage or commit the review record automatically.
- Package or publish it only when the user explicitly asks.
- On a later agent session, read `review.md` before resuming.
- If the user's remembered progress is ahead of the last documented checkpoint, return to the last documented step and repeat the undocumented validation rather than retroactively marking it complete.
- Validation evidence belongs to the target identified in `Review Target`. If review resumes after another change alters the reviewed scope, refresh the validation map and revalidate the affected paths rather than reusing evidence that no longer covers the current behavior.

Use Markdown structure aggressively for readability: concise headings, tables, checklists where useful, callouts through bold text, and Mermaid code blocks for flows or coverage maps when they make the review easier to interpret or act on. Avoid decorative diagrams.

## Evidence and confidence

Keep five concepts separate:

1. **Automated evidence**: commands the agent actually ran and their results.
2. **Agent-observed evidence**: clips and stills of tests the agent drove, with the user's confirmation or objection.
3. **Human evidence**: observations, screenshots, pasted output, or other results reported by the user.
4. **Unverified areas**: behaviors neither side has established.
5. **Assessment**: a scoped conclusion based only on the evidence above.

Do not turn confidence into a numeric score unless the user asks. Prefer statements such as "mechanically clean, core behavior manually exercised, browser-specific behavior still unverified."

## Completion

Finish only when the applicable review path is complete.

Ensure `review.md` contains:

- target and scope
- review-depth decision and rationale
- automated checks and exact outcomes
- validation map
- agent-run captures with the user's confirmation, and human-run steps with observed results
- evidence notes where useful
- unresolved or blocked areas
- a final scoped assessment
- Mermaid visualization where it materially improves understanding

At completion, include a concise handoff in chat and in the final assessment. Failed validation or unclear intended behavior takes precedence: recommend `/assembly` for implementation changes or renewed investigation for unclear behavior. Otherwise:

- If a PR exists and is marked ready for review, recommend `/reality-check`. If the PR is marked as a draft suggest the user mark it ready for review and lead into `/reality-check` as a next step.
  - If the PR is absent, recommend `/babysit`.

Human validation must cover behavior that automated checks cannot establish, such as what a user sees, understands, and experiences; interaction flow, responsive behavior, accessibility perception, real integrations, persistence across reloads, and environment-specific behavior. Do not treat running tests as a substitute for that observation when the patch has a meaningful human-visible or environment-dependent surface.

In chat, point the user to `review.md` or the saved report. Summarize the current conclusion only when it was not already delivered inline. Do not create PR comments or modify the repository unless the user separately asks for a different workflow.

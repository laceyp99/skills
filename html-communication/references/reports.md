# Saved HTML reports

Read when writing a saved report file, when another skill invokes HTML report mode, or when a page has interactive controls.

## Document and storage

The invoking skill defines the report's purpose and source of truth; preserve canonical plans and review records. Choose the structure that suits the material rather than a fixed template.

Use one self-contained document with inline CSS and only necessary vanilla JavaScript, without external runtime dependencies or network access. Choose one presentation by default; add variations only when requested. Share content between requested views instead of copying report bodies. Add controls only when they help the reader.

Save reports as portable UTF-8 files under repository-root `artifacts/reports/` with descriptive filenames. Outside a repository, use the requested destination or a local artifacts directory.

Keep artifacts ignored and untracked; if needed, append `/artifacts/` to the local exclude file located by `git rev-parse --git-path info/exclude`. Before writing, check whether Git tracks the target; if unexpectedly tracked, warn the user and leave its tracking state unchanged. Never stage or commit reports automatically. Keep file styling portable while honoring T3's inline layout guidance.

## Checks

- Default to one rendered inspection: `html_preview` for T3 delivery, or an available browser for file-only delivery. Inspect layout and console errors at a width suited to the content, and exercise meaningful controls such as navigation.
- Add checks for complex interactions, explicit accessibility requirements, or observed problems. Use another viewport only for a concrete layout or state concern, and recheck behavior affected by a fix. Do not repeat successful checks without a specific coverage gap.
- Run required repository checks. Separate HTML parsing, encoding, and JavaScript syntax checks are for diagnosing failures or covering a named gap, not routine prerequisites.
- The saved file and inline render use the same content; do not run a second validation cycle unless their behavior differs. Do not add a framework, dependency, app server, or general-purpose validation system for this workflow.

## Interaction

Selections in a page do not message the agent, record decisions, or authorize actions. Keep them ephemeral unless the user requested a separate recording workflow.

The collaborative browser is a separate automation surface. Do not assume an inline render has an automatable tab or shared state; verify access first. In-page assertions can check control logic but do not establish keyboard usability or replace a real browser journey when that behavior matters.

## Closeout

Follow the host's closeout format and link the saved file. Put findings in the report, not repeated in chat.

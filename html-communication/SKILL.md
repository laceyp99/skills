---
name: html-communication
description: >-
  Use when a reply explains a flow, compares options, shows before vs after, or reports results, even in an ordinary conversation where no visual was requested; also when another skill invokes HTML report mode or session instructions select HTML delivery.
  Trigger phrases include "explain this to me", "how does this work", "which should I pick", "what changed", "create a comparison", and "make a report".
  Do not use for one-line answers or quick status pings.
---

# HTML Communication

Produce brief inline visuals in chat, and full HTML reports when requested. Follow the user's requested delivery and session preferences; this skill does not make HTML the default medium for other skills' canonical artifacts. Video remains opt-in.

For a saved report, another skill's HTML report mode, or a page with interactive controls, also read [references/reports.md](references/reports.md) for storage, checks, and interaction rules.

## Inline visuals in chat

Reach for a brief inline visual when the reply would otherwise be a wall of text the user will skim, whether or not they asked for one. Pick the form from the question being answered:

| Question | Default form | Switch when |
|---|---|---|
| How does data or a request move? | Left-to-right step diagram, changed step highlighted; name the actor inside each step rather than drawing swimlanes | |
| What changed? | Before / after pair; for UI or rendered output, use screenshots or screen captures of both states at the same viewport and input | Only wording changed: inline word diff, removed words struck, added words highlighted |
| Which option? | Tradeoff table, options as columns, recommended column marked | Two or three criteria decide it: quadrant plot with axes crossing at the center, both ends of each axis labeled, and each quadrant named (such as "Goal: broad + stable"); show a third criterion with one extra visual cue, such as bubble size, color, or a badge on each point, and never stack more than one. Four or more: color the tradeoff table's cells good / mixed / bad |
| Did it work? | Summary bar of passed / failed / skipped counts, then list only the failed and skipped checks | |
| How much faster or bigger? | Paired bars per item from measured numbers, baseline and units named | |
| What does it look like? | Cropped zoom on the relevant area with a callout box drawn around the detail | The overall layout is the point: full screenshot |

When inline rendering is unavailable, fall back to a fenced `mermaid` block or a Markdown table carrying the same content. Skip the visual for one-line answers, yes/no questions, and status pings.

- Put the takeaway in the visual's title, so the first line delivers the point. Fit one screen.
- Keep it light: no saved file, no controls. Write the HTML to a scratch file, `html_preview` it by `path`, fix what the screenshot shows, then `html_render` the same `path` with the preview's content height.

### Text under an inline visual

The rendered visual sits above the reply, so write the reply as its guide rather than a second copy:

- Open with where to look first, naming the spot ("section 3, the green dot").
- Explain colors, marks, or axes the visual does not label itself.
- Point to parts of the visual instead of restating their rows or numbers.
- Close with what the visual cannot hold: the recommendation, the decision needed from the user, or a caveat.

## Stop conditions

Stop after delivery and the checks above. If a problem survives one focused fix, or a check is unavailable, report the exact gap instead of claiming a validated visual.

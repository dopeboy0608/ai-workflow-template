# Preset fragment: none (no large-task strategy)

Not offered for a frontend-only stack (see `presets.md`). The user does not want a separate large-task workflow. Every issue is implemented directly. This option removes the large-task path from the generated files instead of leaving a dead branch.

## Slot values

- No `{{STRATEGY_SKILL}}`, `{{STRATEGY_RULES}}`, `{{STRATEGY_PRECHECK}}`, `{{STRATEGY_INVOKE_NOTE}}` or `{{STRATEGY_TRACKER_NOTES}}`: delete the places that use them as described below. No `{{` may remain.
- Marker value: `strategy=none`.
- Requires (for the summary): nothing; say that large issues are not routed anywhere and the user should split them into smaller issues first.

## Changes to the common templates

| File | Change |
|---|---|
| `core/claude-md.md` | Drop the **Large task** bullet and the `{{STRATEGY_RULES}}` block. In "Starting work on an issue": reword the intro to "it reads the work item, prepares the branch, and starts implementation"; keep a single bullet "**Implement directly**: create the branch → implement → test/format/lint → (on request) commit/PR. The request or the work item is the spec; do not write a separate spec document."; replace the last paragraph by "Work follows the tracker and branch conventions above, and commit/PR only when the user explicitly asks." (no sentence about two paths, recommendation criteria, or strategy rules). |
| `trackers/github.md` (`{{ISSUE_LOOKUP}}`) | Drop the sentence "With a large-task strategy, pass these to the strategy skill …". |
| `core/architecture.md` | Replace the whole body of "Task routing criteria" (the intro line and every bullet) with one paragraph: all issues are implemented directly; if an issue looks too big or ambiguous, tell the user and suggest splitting it into smaller issues before starting. Remove the two Large/Small bullets and the "mixes both signals" line. |
| `core/architecture.md` (intro) | In the `>` note under the title, replace "the criteria that CLAUDE.md refers to (test harness criteria, task routing criteria)" with "the criteria that CLAUDE.md refers to (test harness criteria)". |
| `project-skills/issue-start.md` | Use the "Variant: no strategy" body in that file. |
| `trackers/github.md` | `{{STRATEGY_TRACKER_NOTES}}` is empty. |
| `trackers/none.md` | `{{LARGE_TASK_NOTE}}` is empty (no sentence about large-task documents). |

# Preset fragment: speckit

Target stack: any, recommended first for backend-only projects. Artifacts and rules for this strategy live only in this file. Spec Kit is an external CLI (`specify`) that installs slash commands into the project; it is not part of the `dopeboy0608-skills` plugin.

## Slot values

- `{{STRATEGY_SKILL}}` → `speckit-specify`. The full flow is `speckit-specify` → `speckit-plan` → `speckit-tasks` → `speckit-implement`; the user starts with `speckit-specify`. The separator is `-` for the Claude integration (Spec Kit installs them as skills named `speckit-*`), but the authoritative value is `invoke_separator` in `.specify/integration.json`, which exists only after `specify init`. the environment part of `ai-workflow-setup` re-checks it and corrects the documents if it differs (`strategy-hooks.md`).
- `{{STRATEGY_INVOKE_NOTE}}` → empty (the commands are installed in the project, no plugin prefix).
- `{{STRATEGY_TRACKER_NOTES}}` → empty.
- `{{STRATEGY_PRECHECK}}` → the whole bullet "   - **If the user chose B**, first check read-only that Spec Kit is installed: `.specify/` exists, or `.claude/skills/speckit-specify` or `.claude/commands/speckit*` exists. If none exists, do not run the common preparation and do not print a command; tell the user: "Spec Kit is not installed, so the large-task path cannot start. Install the `specify` CLI and run `specify init --here --integration claude` (or run `/ai-workflow-setup`, which guides you), then run `/issue-start` again. You can also choose A (small task) for this issue." and stop. If it exists, continue."
- Marker value: `strategy=speckit`.
- Requires (for the summary): the Spec Kit CLI and its project files. Without `specify init --here --integration claude` the `/speckit-*` commands do not exist and the large-task path does not work. the environment part of `ai-workflow-setup` checks this.

## Workflow rules (`{{STRATEGY_RULES}}`)

Write this block into CLAUDE.md, translated, directly after the "Starting work on an issue" section.

---BEGIN---
## Large-task workflow: speckit

- **Commands**: the user runs `/speckit-specify <feature description>` and then continues with `/speckit-plan`, `/speckit-tasks`, `/speckit-implement`, as Spec Kit defines them. `issue-start` hands over a paste-ready `/speckit-specify` command built from the issue. Do not imitate these commands in this conversation.
- **Artifacts**: spec, plan, and task list live under `specs/<NNN-slug>/` and project principles under `.specify/` (for example `.specify/memory/constitution.md`). These are the source of truth for the large task; do not duplicate them in `docs/`.
- **Work item link**: write the work item's identifier (as `issue-start` read it, or the task title) in the feature description and in the spec header so the work can be traced back. Do not turn the task list into separate tracker items.
- **Branch**: one branch per story. Spec Kit may create its own numbered branch; if it does, keep the work item's identifier in the name when the user agrees, and do not create a second branch for the same story.
- **Commits and PR**: commit only on the user's request, after the user has checked the result of a `/speckit-implement` run. Write closing keywords only where the tracker rules above define them.
- **Principles**: if `.specify/memory/constitution.md` exists, read it before planning and keep it consistent with this file; on a conflict, stop and ask the user which one wins.
- **Requires**: the Spec Kit CLI and `specify init --here --integration claude` run in this project.
---END---

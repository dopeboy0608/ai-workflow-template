# CLAUDE.md template

Source for the generated `CLAUDE.md`. Fill every `{{SLOT}}` from the interview and the selected presets, then translate all prose into the document language from interview question 1 (see the language table in `SKILL.md`). Keep every instruction below the marker line. Some bullets start with a stack condition in parentheses ("Frontend and full-stack projects only…", "Same condition."). Like the `{{SLOT}}` markers, these conditions are template markup: for a backend-only stack leave out the bullets they cover; otherwise keep those bullets without the condition text. Remove this header, and drop any section whose slot is empty only if the section says so.

Slots: `{{PROJECT_PURPOSE}}`, `{{COMMANDS}}`, `{{DIR_STRUCTURE}}`, `{{TECH_STACK}}`, `{{STRATEGY_SKILL}}` (once, in the large-task bullet; absent when the strategy is `none`), `{{TRACKER_RULES}}` (from `trackers/<tracker>.md`; the block of the selected tracker only — GitHub issue management, "Work tracking" for none, or the delegated section for another tracker), `{{STRATEGY_RULES}}` (from `strategies/<strategy>.md`, "Workflow rules" block; absent when the strategy is `none`, see `strategies/none.md` for the other edits), `{{MARKER}}` (the settings marker line), `{{LARGE_TASK_NOTE}}` (only inside the tracker `none` block), `{{TICKET_REF}}` (from the tracker fragment: `#N` for GitHub, the ticket key for another tracker; the line is removed for tracker `none`).

---BEGIN---
# CLAUDE.md

{{MARKER}}

## Project purpose / current scope

{{PROJECT_PURPOSE}}

Do not implement features outside the current scope without discussing it first. Details of the scope live in `docs/ARCHITECTURE.md`.

## Commands

{{COMMANDS}}

## Rules after writing code

- After writing or changing code, run the formatter/linter and fix issues before committing. If a pre-commit hook (husky + lint-staged, etc.) exists, make sure it runs on the changed files.
- (Frontend and full-stack projects only; leave out these two bullets for a backend-only stack, since both skills target React/TypeScript.) For **new code** (files/functions/components added in this task), finish by running `/code-organizer` (`dopeboy0608-skills`) to sort imports and the hook/state/effect layout inside components. Then, if it seems worthwhile, ask `/fowler-refactor` (same skill set) for structure improvements and review them; apply code changes only after the user approves. Neither skill changes behavior without a prior proposal, so they are safe on new code.
- (Same condition.) Do **not** auto-apply `/code-organizer` to **existing code**; large diffs collide with collaborators. Do it only when the user explicitly asks. Same for `/fowler-refactor`: use it on existing code only when the user invokes it.
- Leave comments that explain WHY (hidden constraints, non-obvious behavior, trade-offs). Express WHAT through names and do not repeat it in comments. In this project, prefer these comments over a "write no comments" default.

## Test harness criteria

Apply the following whenever you write or change code, even without a request, and tell the user in one line which of them you applied (see `docs/ARCHITECTURE.md`).

- Write the test first, then the implementation (TDD) for pure functions with clear inputs/outputs and no side effects. The target criteria are in "TDD criteria" of `docs/ARCHITECTURE.md`.
- When adding or changing external API calls, verify the success and error responses as tests (with MSW or similar on the frontend).
- When testing code that uses an SDK that needs network access or global scripts to load or initialize (maps, payments, editors, etc.), mock it instead of loading the real SDK. The strategy is defined in "External SDK mocking" of `docs/ARCHITECTURE.md`.
- After writing or changing code, run the tests and confirm they pass.
- Do not introduce E2E tests (Playwright, etc.) on your own; propose them first and apply only after the user agrees.

## Directory structure

{{DIR_STRUCTURE}}

## Tech stack

{{TECH_STACK}}

When extra libraries (TanStack Query, etc.) seem necessary, do not add them on your own: propose first and apply after the user agrees.

## Prohibited

- Keep environment-specific values out of the source code; use the project's environment configuration.
- Never hard-code API keys or other secrets in the source code, and never commit them.
- Do not implement features outside the current scope without discussing it first.

{{TRACKER_RULES}}

## Starting work on an issue

Start work with the `issue-start` skill (`.claude/skills/issue-start/`), once the work item is defined. It reads the work item and recommends one of two paths; the user always makes the final choice.

- **Small task (implement directly)**: create the branch → implement → test/format/lint → (on request) commit/PR. The request or the work item is the spec; do not write a separate spec document.
- **Large task**: the user runs `/{{STRATEGY_SKILL}}` (explicit-invocation skill); `issue-start` prepares the issue and hands over a paste-ready command. The procedure and artifacts follow that skill.

The recommendation criteria are in "Task routing criteria" of `docs/ARCHITECTURE.md`. Both paths follow the tracker and branch conventions above, and commit/PR only when the user explicitly asks (except where the strategy rules below say otherwise).

{{STRATEGY_RULES}}

## Keeping these documents in sync

This file, `docs/ARCHITECTURE.md`, and `.claude/skills/issue-start/SKILL.md` describe the project as it is today. When the user changes something they describe (package manager, framework, formatter/linter, test runner, CI or deployment setup, directory layout), update them in the same task so they never contradict the project.

- **What to update**: "Commands", "Tech stack", and "Directory structure" here; the matching lines of `docs/ARCHITECTURE.md`; the CI file under `.github/workflows/` if it runs the changed commands.
- **How**: show a short before/after of each document and write it only after the user approves. Change only the lines that the change affects.
- **Not automatic**: changing a workflow choice recorded in the marker affects the marker line (the first line under the title) and several sections. Do not patch these piecemeal; tell the user which sections are affected and edit them together when the user asks.
- If a document contradicts what the project actually does, say so and ask which one is right before editing.

## Daily work history log

Commit history alone does not explain why a change was made, so keep a per-day timeline in `docs/history/YYYY-MM-DD.md`. This directory is git-ignored (internal notes; track it in git instead if the repository is private).

- **Unit**: record once per completed user request (one task), not per commit.
- **When**: at the end of each task; mention the new entry in one line.
- **Format**:
  ```
  ## HH:MM — <title>
  - Reason: <why this work was done>
  - Changes: <what was changed and how>
  - Related issue/ticket: {{TICKET_REF}} (if any)
  - Related commit: <hash> (if any)
  ```

## Troubleshooting log

Conversations or work that count as problem solving (debugging, root-cause analysis, technical decisions such as why an approach does not work) are recorded cumulatively in `docs/TROUBLE_SHOOTING.md`. Unlike the history log, this file is tracked by git (a public reference for anyone who hits the same problem).

- **Record**: finding a root cause ("why it fails") or choosing between alternatives. Not plain feature work.
- **When**: at the end of each task; mention the new entry in one line.
- **Format**:
  ```
  ## YYYY-MM-DD HH:MM — <problem/topic>
  - Symptom: <what went wrong>
  - Cause: <root cause or review result>
  - Resolution/conclusion: <how it was fixed or what was decided>
  - Related issue/PR: <if any>
  ```
---END---

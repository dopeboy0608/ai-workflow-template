---
name: ai-workflow-setup
description: One-time setup for a project created from ai-workflow-template (also safe to re-run) — interviews the user, writes CLAUDE.md, docs/ARCHITECTURE.md, docs/TROUBLE_SHOOTING.md and an issue-start skill, then sets up the development environment (project generator CLI, dependencies, formatter/linter/test tools, CI, directories) with approval at each step. Use only when invoked explicitly via /ai-workflow-setup.
disable-model-invocation: true
---

# AI Workflow Setup

Initialize a project in two parts: **Part A** writes the rule documents that let an AI agent work the same way every time; **Part B** turns them into a working development environment. Nothing is written or run without the user's approval, and existing files are never overwritten or moved (they change only through edits the user approved).

> **Explicit invocation only.** Run only when the user calls `/ai-workflow-setup`.
>
> **Scope.** Large-task workflow: `feature-strategy`, `speckit`, a skill name the user types, or none. Issue tracker: GitHub issues, none (local documents only), or another tracker the user names (delegated, nothing tool-specific is written). Stack: frontend, backend, or full-stack. Do not improvise beyond these options.

All source material is in this skill's `references/` folder. Never clone, fetch, or link an external template repository, and do not write links to one into the generated files.

## References

| File | Used for |
|---|---|
| `references/core/claude-md.md` | `CLAUDE.md` |
| `references/core/architecture.md` | `docs/ARCHITECTURE.md` |
| `references/core/trouble-shooting.md` | `docs/TROUBLE_SHOOTING.md` |
| `references/core/gitignore.md` | `.gitignore` lines, `docs/history/.gitkeep` |
| `references/strategies/presets.md` | Strategy table, stack-based recommendation, fragment contract |
| `references/strategies/feature-strategy.md`, `speckit.md`, `custom.md`, `none.md` | Only the fragment of the **selected** strategy is read and used |
| `references/trackers/github.md`, `none.md`, `custom.md` | Only the fragment of the **selected** tracker is read and used |
| `references/project-skills/issue-start.md` | `.claude/skills/issue-start/SKILL.md` |
| `references/scaffold/fe-scaffold.md`, `be-scaffold.md` | Directory layout (B3) |
| `references/quality-tools.md` | Formatter, linter, test tools (B2c) |
| `references/ci-workflow.md` | CI workflow (B2d) |
| `references/strategy-hooks.md` | Per-strategy setup (B4) |

Slots are written `{{NAME}}`. Every slot must be replaced; no `{{` may remain in a written file.

## Where to start

- No `ai-workflow:` marker in `CLAUDE.md` → Part A, then Part B.
- Marker present → the rules already exist: create only missing targets (A1, "Re-run"), then Part B.

## Template files

A project made from `ai-workflow-template` starts with three things: this skill, a `README.md` that describes the template, and the template's `LICENSE`. This is the normal empty-project state, not existing work, so the directory counts as empty for the interview and for the project generator.

- `README.md` containing the line `<!-- ai-workflow-template -->` is the template's own README: do not take interview answers from it. In the A3 preview, offer to replace it with a short project README (name, purpose, commands). Replace it only if the user says yes; a README without that line is the user's and is never changed.
- `LICENSE`: in A3, say it is the template's license and ask whether to keep it. Delete it only if the user says so.

# Part A — Rule documents

### A1. Pre-check (no writes)
1. Look at the current directory: is it empty? Is it a git repository? Note which of these exist: `CLAUDE.md`, `docs/ARCHITECTURE.md`, `docs/TROUBLE_SHOOTING.md`, `.claude/skills/issue-start/SKILL.md`, `docs/history/.gitkeep`, `.gitignore`, `README.md`, `package.json` and similar manifests. If it is not a git repository, note it: the interview asks nothing extra, but the preview says that `issue-start` assumes git and asks whether to run `git init` (local only) after the files are written (see A3).
2. **Existing files are never overwritten.** Mark each existing target as `skip`. An existing `README.md` is not a target here (see "Template files"); read it only to prefill interview answers, unless it is still the template's own README.
3. **Re-run**: if `CLAUDE.md` contains the `ai-workflow:` marker, the project is already initialized. Read the strategy/tracker/stack/lang from the marker, do not repeat the interview, and only offer to create targets that are still missing (for example a deleted `issue-start`). If at least one target is missing, go to A3 (Preview and approval) for those targets only, then continue with Part B. On a re-run a missing `.gitignore` line or `docs/history/.gitkeep` counts as a missing target (append only the missing lines). A recreated `docs/ARCHITECTURE.md` needs purpose, stack and commands: read them from the existing `CLAUDE.md` and the marker, and write the "not decided" placeholder where a value cannot be found; do not interview. If nothing is missing, say that everything already exists and go straight to Part B without a preview.
4. If `CLAUDE.md` exists without the marker, do not touch it; tell the user and offer to generate only the other missing files, or stop.

### A2. Interview
**Open with a clear banner before the first question**, so the user knows this is a guided interview and not an error: say that this is an 8-question setup interview, that nothing has been written yet, and that files are written only after the user approves a preview. Number every question ("Question 2/8"), and show your recommended answer on its own line. Speak in the user's language from the very first message (use the language of their earlier messages or the project's language setting); if it cannot be told, write the banner and first question in both English and Korean. Do not narrate internal steps such as reading references.

**Output of every turn in the interview is only: the question, then the recommended answer.** Never write sentences like "I will record X and then ask about Y", "the project is empty so nothing is skipped", or a restatement of the previous answer; at most one short acknowledgment word. The recommended answer is a separate line in the form `> Recommended: <answer>` (in the user's language), under every question including questions 1–5; if there is nothing sensible to recommend, offer the most common answer.

**Question format** (use it for every question so the interview looks the same each time; translate the labels to the user's language):

```
### Question 3/8 · Tech stack
One line on why this is asked (what it decides later).

1. Frontend  ← recommended
2. Backend
3. Full-stack

> Recommended: 1. Frontend — one short reason.
```

Use a numbered list whenever there is a fixed set of choices, mark the recommended one with `← recommended`, and keep the whole question under ~8 lines (questions 7 and 8 may use more lines for the one-line option descriptions). Free-text questions skip the list and keep the title, one-line reason, and the `> Recommended:` line.

One question at a time, each with your recommended answer; skip anything already known from the pre-check. Wait for the answer before the next question. Order:

1. **Document language** — the language of the generated documents (`CLAUDE.md`, `docs/`, the `issue-start` skill). Offer `English`, `한국어`, and "other (type the language)", recommend the language the user has been writing in, and say that code, commands, file names, and skill names stay as they are. The interview itself continues in the user's language. Record the choice as `lang=<en|ko|code>` in the marker.
2. **Purpose and current scope** — what the project does and what is in scope now.
3. **Tech stack** — when asking, say plainly that **this workflow is optimized for frontend projects** (the directory layout, tool recommendations, and `feature-strategy` are frontend-oriented); backend and full-stack work too, with more general defaults. Asked before the strategy because the strategy recommendation depends on it; and whether it is **frontend / backend / full-stack** (ask directly if unclear). Language/framework, package manager, styling, state, routing, data fetching as relevant.
4. **Commands and quality tools** — dev, build commands, plus the **formatter/linter** and **test runner** the project will use (these make the "format/lint after coding" and "run tests" rules in `CLAUDE.md` executable). Recommend by stack: frontend → Biome and Vitest + Testing Library; backend → the stack's standard pair (for example ruff + pytest). If the stack is not decided yet, or the user answers only part of this question, write "to be decided after setup" for the missing parts instead of inventing commands or silently recording the recommended tools; Part B offers the tools when it installs the environment. Record the chosen tool names in `CLAUDE.md` "Commands" and "Tech stack" as planned, not as installed.
5. **Directory structure** — an existing plan, or "decide with the scaffolding in Part B".
6. **Out of scope** — features intentionally excluded for now.
7. **Large-task workflow** — ask this **after** the tech stack (question 3) is known; if the stack was "not decided", ask frontend / backend / full-stack first. Offer the options below (without "none" on a frontend-only stack) and put the stack-based recommendation first (see `references/strategies/presets.md`):
   - Frontend / full-stack → recommend `feature-strategy`. For a **frontend-only** stack do not offer "none"; if the user asks for it, explain that frontend projects always keep a large-task path and use `feature-strategy` (`speckit` or direct input are still allowed).
   - Backend only → say `feature-strategy` is a frontend-oriented skill and recommend `speckit`, direct input, or none instead; if the user still picks `feature-strategy`, follow it.
   - Show each option with the one-line description from `references/strategies/presets.md` ("One-line descriptions"), and for the recommended `feature-strategy` say in one sentence what it does before recommending it.
   - `speckit` (Spec Kit; needs the `specify` CLI, which you install yourself; Part B shows the commands and detects the result), **direct input** (ask for the skill name), **none** (every issue is implemented directly, no large-task path).
8. **Issue tracker** — three options, GitHub issues recommended:
   - **GitHub issues** (recommended): issues, labels, and sub-issues are managed with the `gh` CLI; creating any of them always needs your approval.
   - **None**: local documents only; no issues, labels, or `gh`. Large tasks are tracked in the strategy's documents (mention the `feature-strategy` detail — the story doc and one file per sub-task are the single source, sub-tasks numbered `01`, `02`, … — only when that strategy was chosen in question 7).
   - **Other (Jira, Linear, ...)**: ask for the tracker name only. The generated documents say to use that tracker's own tools; no tool-specific commands are written.
   Show the three options with these one-line descriptions. Nothing about the trackers that were not selected may appear in any generated file.

### A3. Preview and approval, then write
1. Build the contents in memory from the references: replace slots, apply the language rule below. Fill **only** the sections the user answered; if an answer is "not decided", write a short honest placeholder sentence in that section, not a `{{slot}}`.
2. Show the user a table: each file, `create` or `skip (already exists)`, and the substituted values (purpose, stack, strategy skill name, tracker, branch note). For `.gitignore`, list the lines that will be added. Show `issue-start` fully or its substituted lines. If the directory is not a git repository, also ask in this list: "Run `git init` (local only) after writing?" With a yes, the branch note names the branch `git init` will create (`git config init.defaultBranch`, else `master`); with a no, it reads "the default branch (set when git is initialized)". The `issue-start` frontmatter values must be double-quoted (see `project-skills/issue-start.md`, "Frontmatter safety"). Also list, one line each, what `CLAUDE.md` will make the agent do on its own: the daily history log, the troubleshooting log, and tests-first for pure functions, so the user approves them knowingly.
3. **Ask for approval.** If the user declines, write nothing and stop; offer to change answers.
4. After approval, write: `CLAUDE.md`, `docs/ARCHITECTURE.md`, `docs/TROUBLE_SHOOTING.md`, `docs/history/.gitkeep`, `.claude/skills/issue-start/SKILL.md`, then append missing `.gitignore` lines. Use the Write tool only for files marked `create`. If the user approved `git init`, run it last and report the branch it created.
5. The `{{STRATEGY_SKILL}}` slot is substituted in exactly one place in `CLAUDE.md` and one place in `issue-start`; the selected fragment's own rules block may also name its skill. Strategy-specific locations and rules (feature document directory, sub-issues, branch/commit/PR rules) appear only in the block inserted from the selected strategy fragment. Read only that fragment: nothing about a strategy that was not selected may appear in any generated file. For `none`, apply the edits listed in `strategies/none.md` and use the "no strategy" variant of `issue-start`.
6. **Marker**: the first line under the title of `CLAUDE.md` is `<!-- ai-workflow: version=1.0.0 strategy=<feature-strategy|speckit|custom:<skill-name>|none> tracker=<github|none|custom:<name>> stack=<frontend|backend|fullstack> lang=<en|ko|code> -->`, so that Part B and later runs know the choices and which skill version generated the documents. Also keep `version=1.0.0` current when this skill changes.


### A4. Summary, then continue
Report what was created and skipped (short list), and state the **requirement of the selected strategy** (from its fragment's "Requires" line). Do not mention strategies that were not selected, not even to say that no trace of them remains; say only "no leftover `{{slots}}`". Then ask: "Set up the development environment now? (yes / later)". With "later", say that running `/ai-workflow-setup` again continues from Part B, and stop.

# Part B — Development environment

Ask for confirmation between steps. Write all user-facing text in the language of the project's `CLAUDE.md` (`lang=` in the marker when present). Start with a one-line banner that lists the steps (read choices → CLI → dependencies → quality tools → CI → directories → tools and strategy hook → report), numbered "Step n/8" as you go (one number per item of that list: B0–B1 → 1/8, B2 → 2/8, B2b → 3/8, B2c → 4/8, B2d → 5/8, B3 and B3b → 6/8, B4 → 7/8, B5 → 8/8; the approval prompt of B3b is part of Step 6/8), so prompts are not mistaken for errors. Do not narrate internal steps such as reading references.

**Prompt format** (use it for every approval question in every step, so the steps look the same each time; translate the labels):

```
### Step 2/8 · Install a development environment
What this does in one sentence, and what it does NOT do.

1. Vite + React (npm)
2. Rsbuild + React (pnpm)  ← recommended
3. Next.js
4. Skip (I will set it up myself)

Command: `pnpm create rsbuild@latest`
Creates: package.json, rsbuild config, src/ entry files
> Run option 2 now? (yes / pick another / skip)
```

Always show: step title, one-sentence purpose, the choices (or the single proposed action), the exact command, what will be created or changed, and a closing one-line question. Mark the recommended choice with `← recommended`. Keep each prompt under ~12 lines.

### B0. Read the project's choices
Read `CLAUDE.md`. The marker `<!-- ai-workflow: version=… strategy=… tracker=… stack=… lang=… -->` gives the strategy, tracker, stack, and document language. If the file or marker is missing, do Part A first (if the user has their own `CLAUDE.md` without the marker, ask for the four values (strategy, tracker, stack, document language) and continue if they insist). Do not edit `CLAUDE.md` or `docs/` except in B3b and where a strategy hook in B4 says to.

### B1. Judge the stack
Use `stack=` from the marker; if absent or unclear, ask "frontend, backend, or full-stack?".

### B2. Development environment install via a project generator CLI (approval required)
This step **installs a development environment**: a generator CLI creates the manifest (`package.json`), bundler/framework config, source entry files, and may install dependencies. It is different from B3, which only creates empty folders. Say this in one sentence when you introduce the step, and title the prompt "Install a development environment (project generator)", not "scaffolding".
- If the project already has a manifest (`package.json`, `pyproject.toml`, `go.mod`, ...) or source folders, show what exists and skip the CLI. **Check that it is complete before treating it as done**: a manifest without a lockfile or `node_modules/`, or without an entry/source file, may be the leftover of an interrupted run. In that case say so, do not re-run the generator over it, and offer B2b (install) and a choice between repairing by hand or starting a new generator run in a temp directory.
- Otherwise, offer the options that fit the tech stack in `CLAUDE.md` as a short numbered list, recommend one, and always include "skip (I will set it up myself)". For a frontend or the frontend part of full-stack:
  1. Vite (React/TS template): `npm create vite@latest` (the project's package manager may differ)
  2. Rsbuild with **pnpm**: `pnpm create rsbuild@latest`
  3. Next.js: `npx create-next-app@latest`
  
  For a backend, if the framework is not decided, ask once which one (or skip) and do not guess a generator command; otherwise offer the framework's own generator (for example `nest new`) or skip. Prefer the package manager already named in `CLAUDE.md`; check that `pnpm` exists (`command -v pnpm`) before offering option 2 and say how to install it if missing, without installing it.
- The prompt shows the recommended option's exact command. If the user picks another option, show that command and what it will create and ask "Run it now?" again. Run a generator only after a yes.
- **Generating in a temp directory** (the usual case: after Part A the project already holds `CLAUDE.md`, `docs/` and `.claude/`, which most generators refuse): create the directory with `mktemp -d` (outside the project and outside this skill's folder), `cd` into it, and pass the generator only a relative name such as `app`. Before merging, list the result (`ls -A "<tmp>/app"`) and confirm it is under that temp directory; if it landed anywhere else, stop and tell the user where it went. Never write generator output into the skill or plugin folder.
- **Merging a temp-directory result**: copy only files that do not exist yet. Never overwrite. Special cases: `.gitignore` is merged by **adding the generator's missing lines** to the existing file (show the added lines first); an existing `README.md` or `AGENTS.md` is kept and the generator's version is only mentioned. Leave the generator's sample code (`src/App.tsx`, entry files, styles) untouched and do not move it into the directory layout; just tell the user it exists. Do not copy `node_modules/` (or other install output); B2b installs in the project. After the merge, `cd` back to the project root, tell the user the temp directory path and that it can be deleted. If a copy is refused or the user stops, report the temp directory path and the steps still left, and stop. A user who declines, or a stack with no CLI, simply skips this step.
- Create directories **only after** this step; creating them first conflicts with what the CLI generates. If the CLI refuses a non-empty directory (because of `CLAUDE.md`, `docs/`, `.claude/`), use the temp-directory flow above, or let the user decide; never delete the existing files.

### B2b. Install dependencies (separate approval)
If B2 was skipped and the project has no manifest, skip B2b and B2c: say that dependencies and quality tools need a manifest, and that running `/ai-workflow-setup` again after the user creates one is safe.
Right after the generator, ask separately: "Install dependencies now (`<pm> install`)?" with the package manager from `CLAUDE.md` or the generator choice. Run it only after a yes. Expected result: a lockfile (`pnpm-lock.yaml`, `package-lock.json`, ...) appears and `node_modules/` fills; check that `node_modules` is git-ignored and tell the user to commit the lockfile. If any other tracked file changed (`package.json`, config), show the diff. If the user declines, say that dev/build commands will not work until they install.

### B2c. Formatter, linter and test tools (separate approvals)
Follow `references/quality-tools.md`. **Detect existing tools first** (`biome.json`, `.eslintrc*`/`eslint.config.*`, `.prettierrc*`, `vitest`/`jest` in the manifest, existing `lint`/`test` scripts): keep what the project already uses, do not offer a replacement (except in the generator case below), and only offer the missing kind (for example a test runner when a linter exists). If the interview (A2) already recorded a choice in `CLAUDE.md`, install that; but when the generator itself added a tool of the same kind that differs from the recorded choice (for example ESLint or oxlint with a `lint` script while `CLAUDE.md` says Biome), show both and ask once: replace it (remove the generator's tool, install the recorded one, rewrite the `lint` script) or keep it and update `CLAUDE.md` in B3b. Never leave both installed. If `CLAUDE.md` records no choice, recommend the stack's defaults. These tools are what lets the rules in `CLAUDE.md` (format/lint after coding, run tests, TDD) actually run. Declining is fine: say which rule cannot be followed yet.

### B2d. CI workflow (approval required)
Follow `references/ci-workflow.md`: one GitHub Actions file that runs the scripts that exist (lint, typecheck, test, build) on pull requests. Needs a GitHub remote (any tracker); skip if the remote is not GitHub or the project has no scripts yet.

### B3. Add missing directories (folders only, no installation)
Say plainly that this step only creates empty folders (leaf folders get a `.gitkeep`); it installs nothing and creates no code files.
- Show what already exists (including what the CLI created).
- Frontend → `references/scaffold/fe-scaffold.md` (ask once which domain folders under `features/` to start with; an empty answer creates no domain folders); backend → `be-scaffold.md`; full-stack → show both and ask which layout goes where (for example `frontend/` and `backend/`, or the repository's existing split).
- Ask "Add this structure on top?". If yes, create **only the directories that do not exist yet**, each leaf directory with a `.gitkeep` (a parent that already holds one needs none). Never overwrite or move existing files and never create code files. Create the optional domain-only subfolders only when needed, as the reference says. Declining or "another structure already exists" skips the step.

### B3b. Sync the documents with what now exists
Part A may have left "not decided yet" sentences. After B2–B3, show the user a short before/after for these, and for any tool choice changed in B2c, and write them only after approval; change nothing else in the documents:
- `CLAUDE.md` "Commands": real commands from `package.json` scripts (or the stack's equivalent), including the scripts added in B2c; say plainly which of lint/format/test still do not exist instead of inventing them.
- `CLAUDE.md` "Tech stack" and "Directory structure", and the matching lines of `docs/ARCHITECTURE.md`: what the CLI and the scaffold actually produced.
- **Check `.gitignore`:** scaffolding CLIs may rewrite it. Confirm the `docs/history/*` lines from Part A are still there and re-add only the missing lines. Note that the CLI may also have created its own `README.md`; mention it and leave it as is.

### B4. External dependencies (only what the choices need)
- **`dopeboy0608-skills` plugin** (provides `code-organizer` and `fowler-refactor` for frontend and full-stack projects, and `feature-strategy` when selected; a backend-only project with another strategy needs none of them, so skip this item): check first whether the skills are present locally (`.claude/skills/code-organizer`, `.claude/skills/fowler-refactor`, and `.claude/skills/feature-strategy` when selected, or the same under `~/.claude/skills/`); if they are, treat the requirement as met and do not mention the plugin. A plugin install cannot be checked programmatically, so only when the local folders are missing, ask. If missing, give the install steps (`/plugin marketplace add dopeboy0608/skills`, `/plugin install dopeboy0608-skills`, `/reload-plugins`) but do not run them. Without it the `/code-organizer` rules in `CLAUDE.md` (frontend and full-stack) cannot apply, and the `feature-strategy` large-task path (if selected) does not work.
- **Strategy hook**: run the section of `references/strategy-hooks.md` that matches the marker's `strategy=` (and no other). It covers `speckit` (the user installs the CLI and runs `specify init` themselves; this skill shows the commands, waits for the user to say they are done, detects the result, then continues; the one-time `AGENTS.md` sync stays approval-based), a custom skill (guidance only, nothing is run), and `feature-strategy` / `none` (nothing extra).
- **Tracker `none`**: nothing to check; do not run `gh` and do not mention it.
- **Tracker `custom:<name>`**: do not install or run anything. Tell the user that <name> must be reachable from Claude (a connector, its CLI, or pasted tickets) and that they set it up themselves.
- **Tracker `github`** (only then): check `command -v gh`; if missing, tell the user how to install it and let them do it. Do not inspect the user's `gh` sign-in state; if a later `gh` command fails, report the error and tell the user to fix their `gh` setup themselves. Optionally check that `git remote` points to GitHub.
  - **Labels**: the workflow uses `bug`, `feature`, `chore`, `docs`, `in-progress`. With a GitHub remote and a working `gh`, run `gh label list` (read only; if it fails, say so and treat the labels as pending) and show which of the five are missing. Do **not** create labels yourself: print one `gh label create <name> --color <hex> --description "<text>"` line per missing label for the user to run (in Claude Code they can prefix a command with `!`), then ask with two options, `1. Done, check and continue` / `2. Skip for now` (the same wait-and-detect prompt as in `strategy-hooks.md`). After `1`, run `gh label list` again: continue when all five exist; otherwise say which are still missing and ask again (at most 3 checks, then recommend skipping). Skipping is recorded in the report as pending; the workflow still works, only the `in-progress` label step of `issue-start` is skipped. Never edit or delete existing labels. Without a remote, skip and say so.
- An interview-style plugin such as `grill-me` is optional; mention it in one line, never required.

### B5. Report
Short summary: stack judged, CLI run/skipped, directories added/skipped, dependency status, and whether the selected strategy's requirement is met (say plainly if the large-task path will not work yet and why), and the next action (for example: "Start work with `/issue-start` and the issue number, ticket key or task description, depending on the tracker"). Mention only the selected strategy.

## Language

Write generated documents in the **document language chosen in question 1** (not necessarily the language of the chat). The references are in English; translate all prose and headings into that language. For English, keep the headings as written in the references. For Korean, use these fixed section titles (this file is the one loaded at run time, so the table lives here). For any other language, translate the headings the same way and keep the meaning of each section.

| English | Korean |
|---|---|
| Project purpose / current scope | 프로젝트 목적 / 현재 범위 |
| Commands | 명령어 |
| Rules after writing code | 코드 작성 후 규칙 |
| Test harness criteria | 테스트 하네스 적용 기준 |
| Directory structure | 디렉터리 구조 |
| Tech stack | 기술 스택 |
| Prohibited | 금지 사항 |
| GitHub issue management / Work tracking / Issue tracker: `<name>` | GitHub 이슈 관리 / 작업 관리 / 이슈 트래커: `<name>` |
| Starting work on an issue | 이슈 작업 시작 워크플로우 |
| Large-task workflow: `<strategy>` (`feature-strategy`, `speckit`, `custom skill`) | 큰 작업 워크플로우: `<strategy>` (`custom skill` → 사용자 지정 스킬) |
| Keeping these documents in sync | 문서 동기화 규칙 |
| Daily work history log | 일별 작업 히스토리 로그 |
| Troubleshooting log | 트러블슈팅 로그 |
| Current scope / Structure overview | 현재 구현 범위 / 구조 개요 |
| TDD criteria / Task routing criteria | TDD 적용 기준 / 작업 분기 기준 |
| External SDK mocking / Out of scope (future) | 외부 SDK 모킹 전략 / Out of scope (future) |

Keep file names, commands, label names (`in-progress`, ...), and skill names untranslated. The `issue-start` skill is written in the same language; its `name` stays `issue-start`.

## What this skill does not do

- Run anything or write anything without approval, install plugins or tools on the user's behalf, or overwrite existing files (the template README is the one exception, after a yes).
- Create `docs/spec/` or a "write the spec first" rule; small tasks work from the request or ticket, and large tasks are documented by the selected strategy.
- Commit, push, or open PRs.
- Change the strategy or tracker after the fact (that is done by editing the affected `CLAUDE.md` sections together, as its "Not automatic" rule describes, on the user's request).

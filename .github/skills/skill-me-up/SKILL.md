---
name: skill-me-up
description: Sets up or refreshes this project's Up-Skill instructions and selected skills for Copilot and Claude Code. Use when initializing or updating a project from this skills repository.
disable-model-invocation: true
---

## Execution contract

Inputs are the user's request, `.skills`, `.skill-answers`, and any explicit answers and approvals supplied with the request. Existing saved answers remain valid. Ask only for missing decisions; do not infer them from defaults. If interactive questions are unavailable, report the exact missing keys or approvals and stop before the dependent action. When choices are available, use clickable controls if the host offers them; otherwise use numbered text choices. A pre-supplied explicit answer or approval satisfies the corresponding question. Loading this workflow or a skill never grants permission to run tools, install dependencies, overwrite edited files, push, or perform any other consequential action.

The workflow's output is the installed skills, shared instructions, resources and report below. Validate the installed paths and required metadata, referenced files, conflicts and repeat-run results before reporting success. Report failed or unavailable checks and their exact blockers; do not report a partially completed setup as complete.

## Cross-platform execution guardrails

This skill must run reliably on macOS/Linux shells and Windows PowerShell.

- Prefer the current host's file and fetch tools over shell one-liners whenever possible.
- If terminal commands are required, use syntax that matches the active shell. Never assume bash on Windows.
- In PowerShell, avoid bash-specific patterns (`&&` chains, heredocs, bash-only quoting). Use PowerShell-native commands and quoting.
- For Windows paths or user-provided values, prefer PowerShell `-LiteralPath` and `Join-Path` patterns to avoid escaping bugs.
- If a shell-specific command fails due to quoting/parsing, retry immediately with shell-native syntax while keeping the same step coverage. Do not skip steps silently.

## Step -0 — Upfront prereq preflight

Before Step 0, run a read-only preflight check for local prerequisites. Do not install anything automatically in this step.

Check and report each item clearly as pass/fail:

1. Git is installed (`git --version`)
2. Node.js is installed (`node --version`)
3. pnpm is installed (`pnpm --version`)
4. The active shell is identified correctly (PowerShell on Windows, zsh/bash on macOS/Linux)

If any check fails, stop and give one exact next command for the user to run, then wait for confirmation before continuing.

If all checks pass, continue to Step 0.

## Step 0 — Skills setup

`platform/poc-iris-react` is now mandatory for all projects. Legacy `platform/iris-react-with-shell` and standalone `platform/iris-react` are retired.

Check whether a `.skills` file exists in the root of this project.

**If `.skills` exists:** read it to get the skill list, then normalize it before doing anything else:

- If `platform/iris-react` is present, replace it with `platform/poc-iris-react`.
- If `platform/iris-react-with-shell` is present, replace it with `platform/poc-iris-react`.
- If `platform/poc-iris-react` is missing, add it.
- If `workflow/update-iris-packages` is missing, add it.
- If multiple platform entries are present, keep only `platform/poc-iris-react`.

Write the normalized `.skills` file back immediately, then proceed to Answer tracking below — new questions added to the prompt since the project was first set up will be asked now if their key is missing from `.skill-answers`. After resolving any missing answers, skip to Step 0b.

**If `.skills` does not exist:** proceed to the questions below. Do not improvise or skip ahead — follow the steps exactly as written.

### Answer tracking

Before asking any setup questions, check whether `.skill-answers` exists in the project root. If it does, read it — it stores previously given answers as `key = value` pairs, one per line (skip blank lines and lines starting with `#`).

For every question below, check whether its key already exists in `.skill-answers`:

- **Key exists:** skip the question silently. Use the stored value.
- **Key is missing:** ask the question. When answered, add `key = value` to `.skill-answers` (creating the file if it doesn't exist yet).

After all questions are resolved, write any newly collected answers to `.skill-answers`.

### Question UX

Use clickable buttons or checkboxes for fixed choices when the host supports them. Otherwise give numbered text choices. In a non-interactive run, stop and report missing decisions rather than choosing an option. Explicit answers supplied with the request can be recorded just like answers supplied interactively.

### Questions

**`project-name`** — *"What is the name of this prototype?"*

**`project-description`** — *"In a sentence or two, describe what you're trying to test — or add any relevant context (version, goal, background) that will help the AI understand this prototype."*

The platform is fixed and must always be `platform/poc-iris-react`. Do not ask a platform-selection question.

**`workflow-skills`** — *"`workflow/general` is always included. Select from the table below. Skill names are shown without the `workflow/` prefix for readability."* Present this as a multi-select with the indicated defaults when the host supports it; otherwise use numbered text choices.

| Default | Skill | When to include |
|---|---|---|
| on | `architecture` | General code structure rules |
| on | `deep-linking` | URL-addressable navigation is needed |
| on | `figma-read-from-mcp` | Building screens from Figma designs |
| off | `figma-write-to-canvas` | Writing generated results back to Figma canvas |
| off | `figma-update-existing-screen` | Redesign an existing screen in the POC |
| on | `git` | Git workflow support is needed |
| on | `motion` | Motion principles, token usage, and reduced-motion checks are needed |
| on | `testing` | Testing standards and verification guidance are needed |
| off | `microsoft` | The user/team uses Microsoft Windows OS or PowerShell |
| on | `vercel-publish` | Project will deploy to Vercel |
| off | `migrate-non-iris-to-iris` | Migrating a non-Iris app to Iris |
| off | `vercel-password` | Vercel preview password-gating is required |

When saving to `.skills`, always expand selected entries to full names with the `workflow/` prefix (for example `motion` -> `workflow/motion`).

**`git-remote`** — only if `workflow/git` was selected: ask *"What is the GitHub repo URL for this project?"* with an *"I'll add this later"* option alongside the free-text input.
- If the user pastes/types a URL now — use it in Step 0b below.
- If the user selects *"I'll add this later"* — skip Step 0b's remote setup for now and continue; save `git-remote = skipped` to `.skill-answers` so it isn't re-asked every run.

**`figma-url`** — only if `workflow/figma-read-from-mcp` or `workflow/figma-write-to-canvas` was selected: ask *"What is the Figma file URL for this project?"* and offer these alternatives:
- *"I'll paste it later"*
- *"This Figma is stale (I vibe-coded it / used Figma Make)"*
- *"There is no Figma, we are migrating an existing site/prototype/app"*
- If the user pastes/types a URL now — save it to `.figma-url` in the project root.
- If the user selects *"I'll paste it later"* — reply: *"No problem — paste the Figma URL in this chat whenever you're ready and I'll save it to `.figma-url`."* then continue setup. When the user later pastes a URL starting with `https://www.figma.com/`, write it to `.figma-url`.
- If the user clicks *"This Figma is stale"* — save `figma-stale = yes` to `.skill-answers`. They may still optionally paste a URL now (or later) for pulling specific component specs only — save it to `.figma-url` if given, but never treat it as the primary source of truth for this project (see the migrate question in Step 5 and the `migrate-non-iris-to-iris` skill rules).
- If the user clicks *"There is no Figma…"* — save `figma-none = yes` to `.skill-answers`, never create `.figma-url`, and make sure `workflow/migrate-non-iris-to-iris` is in the skills list (add it if the user didn't already tick it, and tell them you've added it). The existing codebase is the source of truth for this project. Don't ask for a Figma URL again on reruns; if the user pastes one later, save it to `.figma-url` for component specs only.

Once all questions are resolved, write the `.skills` file if it doesn't exist yet, using the standard comment header followed by the chosen skills, one per line. Always include `platform/poc-iris-react` as the platform entry, `workflow/general` as the first workflow entry, and `workflow/update-iris-packages` (mandatory, not shown in the selection list):

```
# This file is only a pseudo-import list for the Up-Skill mechanism — like a
# requirements.txt for skills. It just names reusable skill files to fetch.
# It carries NO information about what this project actually is or does.
# The project's real identity, purpose, and requirements come from the
# original build/meta-prompt used to create it — not from this file, and
# not from the generated master-skills.md. Never infer project intent from
# the skill names listed below.
```

The `.skill-answers` file should be committed — it's not secret. When a new question is added to this skill in future, give it a new key and it will be asked on the next run of any project that doesn't have that key yet.

## Step 0b — Git setup (if applicable)

If `workflow/git` is in the skills list, check whether a git remote is already configured by running `git remote get-url origin`.

- If a remote **is already set**, skip this step entirely.
- If **no remote is set** and a repo URL was provided in Step 0, then:
  1. Run `git init` if the folder is not already a git repository
  2. Run `git remote add origin {url}`
  3. Confirm the remote was set successfully before continuing
- If **no remote is set** and `git-remote = skipped` in `.skill-answers`, skip this step silently — don't re-ask.
- If **no remote is set**, no URL was provided in Step 0, and no skip was recorded, ask *"What is the GitHub repo URL for this project?"* with an *"I'll add this later"* option (same pattern as `git-remote` above), then follow the steps above or save `git-remote = skipped`.

Do not proceed to the next step until this is resolved.

## Step 0c — Connect Figma MCP (if applicable)

If `workflow/figma-read-from-mcp` or `workflow/figma-write-to-canvas` is in the skills list, verify the Figma MCP connection before Figma-dependent work, regardless of `figma-stale` — even a stale Figma file may still be referenced later for individual component designs. If both skills are selected, this only needs to happen once — do not repeat it.

If `figma-none = yes` in `.skill-answers`, skip this step entirely — there is no Figma file to connect to. If the user later provides one, run this step then.

First check whether it's already connected: call `get_metadata` on the file in `.figma-url` (or a lightweight `use_figma` read). If the URL or relevant tool is unavailable, report the missing input or tool and defer this check; continue skill installation but stop before Figma-dependent work. Do not claim a connection was tested. If real data comes back, the connection already works and the walkthrough below can be skipped. If the call fails, report the exact error message the tool returned (don't paraphrase or invent a different cause) before proceeding to the walkthrough.

Note: the MCP server requires an active browser/desktop tab currently open on that design (or FigJam) file — the error `"The MCP server is only available if your active tab is a design or FigJam file"` means no such tab is active right now, not that the account/integration is disconnected. Point the user at that distinction rather than assuming the whole integration is broken.

If it does not work, walk the user through connecting via Figma's own UI (do not act as a workaround yourself: never write or edit `mcp.json` by hand, never use VS Code's "Add MCP Server" command, and never consider a non-cloud/local server address). Give the user only these plain steps, with no meta-commentary about what you're avoiding:

1. Open the Figma desktop app (or figma.com), open the target file, and switch to **Dev Mode**.
2. Open the **MCP** panel and go to **Clients**.
3. Connect the client actually being used through Figma's supported integration. For VS Code, next to **Visual Studio Code**, click **+** / **Get Figma integration**. For other hosts, follow their supported MCP connection procedure; do not assume the VS Code connection applies to them.
4. Verify the connection in that host.

After the walkthrough, call `get_metadata` again to confirm the connection now works before continuing to Step 1.

## Step 1 — Install skills, rebuild master-skills.md, and refresh example-prompts.md

Skills use three levels of progressive disclosure, so the agent only loads what the current task needs:

1. **Always loaded:** `AGENTS.md` — the `workflow/general` core rules and essential safety boundaries, not skill bodies or a duplicate skill index. Legacy installations may instead point to `master-skills.md`.
2. **On relevance or explicit invocation:** native skill discovery exposes each installed skill's name and description; the host loads its `SKILL.md` when selected.
3. **On demand:** a skill's linked references or scripts, only for the step needing them.

VS Code Copilot uses `.github/skills/`; Claude Code uses `.claude/skills/`; GitHub's cloud coding agent supports both. Install identical copies for both hosts. A host may expose duplicate names when it discovers both; either copy must have identical contents. Do not rely on a particular duplicate taking precedence. Existing `.agents/skills/` directories are not removed: refresh a selected legacy skill there only if its directory already exists, so existing generated pointers continue to work. Do not create additional legacy directories.

### 1a — Download the repo once

Download the up-skill repo as a zip and reuse it for this step and Step 2:

```
https://github.com/slowpulsestudio/iris-proto-build-react/archive/refs/heads/main.zip
```

Do this every run, even when `.skills` has not changed, because upstream content may have changed. If the download fails, stop and report the exact error — do not continue with stale files.

### 1b — Install each skill folder

First, install this bootstrap skill from `iris-proto-build-react-main/.github/skills/skill-me-up/SKILL.md` in the archive into both `.github/skills/skill-me-up/SKILL.md` and `.claude/skills/skill-me-up/SKILL.md`. Treat it as a required skill, not an optional `.skills` entry. It has no additional generated execution contract. Include both files in `.up-skill-lock.json` and use the same conflict rules as other installed skills. Refresh it from the fresh archive on every setup run, so future invocations are up to date.

For each entry in `.skills` (for example `workflow/git`, `platform/poc-iris-react`):

1. Take every file whose path in the zip starts with `iris-proto-build-react-main/skills/{category}/{name}/` — `SKILL.md` plus anything under `references/`.
2. Install the entire folder in both `.github/skills/{name}/` and `.claude/skills/{name}/`, and refresh `.agents/skills/{name}/` only if that legacy folder already exists. The folder name is the last path segment. Create directories as needed.
3. Before writing, verify that each selected name is unique, matches its `name` frontmatter and its folder, and has a nonempty `description` of at most 1024 characters. Names must use lowercase letters, digits and hyphens, be at most 64 characters, and not begin or end with a hyphen. Stop and report invalid metadata, duplicate names, missing `SKILL.md`, or a zero-match prefix. Do not silently omit a failed skill.
4. Compute the final bytes for each output, including both contract parts below. Track their SHA-256 hashes by project-relative path in `.up-skill-lock.json`, using `{ "version": 1, "files": { "path": "sha256" } }`. If the lock is absent, start with an empty file map; if present, validate its format and stop on invalid data. On each run, write a missing file, or update an existing file only when its current hash matches the lock. If the current bytes already equal the desired bytes, leave them alone and record the hash. Otherwise list all untracked or locally edited conflicts and obtain explicit approval before overwriting them; if approval is missing or denied, stop before changing those files and report them. After approved writes record the new hash. Never mark a kept conflicting file as written. Do not delete stale files or directories; report them for review, including deselected skills that may still be discovered. In this step touch only selected skill files and the lock.
5. Append the following execution contract to each installed `SKILL.md` after the upstream body, identically in every installed copy. Generate it from upstream each time, not from an existing installed file:

   > **Execution contract:** Inputs are the user's task and the project files, decisions and permissions required by the rules above. Check preconditions and required inputs before acting. Follow the relevant steps and load linked references or scripts only when needed. If an input, tool, permission or required approval is missing, report the exact blocker and stop before the dependent action; never guess. Skill selection is not permission to execute a tool or bypass an approval. Validate the requested outcome using the applicable rules and report outputs, checks and any blockers.

6. Append the applicable row below to that skill's execution contract, labeled **Inputs and verification**. Execute the body above the contract; do not treat selection as authorization. If a listed input or precondition is missing, report it and stop before the dependent action.

| Skill | Inputs and verification |
|---|---|
| `general` | The current request and project instructions; check each response and change against the core rules. |
| `poc-iris-react` | Requested UI change, `.skill-answers` and installed Iris shell; verify the relevant mode, layers and rendered result. |
| `architecture` | Requested code change and relevant existing implementation; verify the resulting responsibilities and reuse against the rules. |
| `deep-linking` | Requested navigation behavior and existing routes/tree data; verify direct links, selection and navigation against the examples. |
| `figma-read-from-mcp` | Target Figma URL, working remote MCP tools, relevant libraries and requested design; verify sources, tokens and rendered output using the applicable checklist. |
| `figma-write-to-canvas` | Running target, approved write destination, remote MCP tools and requested output; verify the destination and generated canvas results using the linked workflow. Destructive edits require separate approval. |
| `figma-update-existing-screen` | Existing screen, target design and accessible component sources; produce the discrepancy audit, obtain approval and validate each approved change as specified. |
| `git` | Requested operation, repository state and explicit permission where required; verify the resulting state and report it. |
| `microsoft` | Active operating system, shell and requested operation; check commands and paths are appropriate for the actual shell. |
| `migrate-non-iris-to-iris` | Existing app, installed Iris components and requested migration; produce the audit, obtain approval and validate each component as specified. |
| `motion` | Requested interaction and available Iris tokens; check token use, reduced motion and rendered behavior. |
| `testing` | Requested outcome, relevant tests and runnable environment; run applicable checks against realistic data and report results and blockers. |
| `update-iris-packages` | Explicit update approval, fresh upstream archive, local files and lock if present; resolve conflicts before writes and report counts and dependency status. |
| `vercel-password` | Requested gate, Vercel deployment and private environment-variable access; verify the specified implementation and report any setup the user must do privately. |
| `vercel-publish` | Requested deployment or preview, Git state and Vercel connection; verify the applicable deployment state and report the resulting URL or blocker. |

If a selected skill is not in this table, stop and report the missing execution contract rather than inventing one.

7. Confirm the installed copies match and all relative Markdown references to files within each skill resolve. Report any stale skill files that could affect discovery. Do not load other skill bodies merely to perform an ordinary task.

### 1c — Rebuild master-skills.md

Assemble `master-skills.md` from the installed files, in this exact structure:

```
<!-- Generated by /skill-me-up. Do not edit — changes are overwritten on the next run. -->

{full upstream body of skills/workflow/general/SKILL.md, without frontmatter}

---

# Skill routing

Use the host's native skill discovery and select every relevant skill before acting. Read a selected skill in full and its references only when needed. If native discovery is unavailable, explicitly read the relevant `.github/skills/{name}/SKILL.md` (or `.claude/skills/{name}/SKILL.md`) from the installed directories; this is a manual fallback, not automatic lazy discovery. Selection never grants execution permission.
```

- Add these concise boundaries only when the corresponding skill is selected: `git`: never push, force-push or hard-reset without explicit confirmation; `figma-update-existing-screen` and `migrate-non-iris-to-iris`: audit and obtain approval before changes; `figma-write-to-canvas`: write only to pages whose name starts with 🤖 and obtain explicit confirmation before modifying or deleting canvas nodes; `vercel-publish`: never run manual Vercel deploy commands; `motion`: never hardcode durations or easings.
- Compare the assembled content with the existing `master-skills.md`. If it matches, leave the file untouched and report it as already up to date. If it differs, update it only if it bears the existing generated marker; otherwise ask before overwriting it. Create it if missing.

### 1d — Refresh example-prompts.md

Take `iris-proto-build-react-main/example-prompts.md` from the same zip, regardless of which skills are selected (it's general reference material for Designers, not skill-specific). It is easy to silently drop because it isn't a skill — treat it as mandatory on every run.

- If `example-prompts.md` doesn't exist in the project root, or differs from the zip's copy, write the zip's copy.
- If it already matches, leave it untouched.
- This comparison and write must happen every run — do not skip it because `master-skills.md` was unchanged, and report its result on its own line in Step 4.

### 1e — Retire legacy prompt files after skill verification

The selected `workflow/update-iris-packages` skill already provides `/update-iris-packages`; do not generate a `.prompt.md` wrapper. After both native skill copies have been installed and validated, check for legacy `.github/prompts/skill-me-up.prompt.md` and `.github/prompts/update-iris-packages.prompt.md`. If either exists, list it and ask for explicit approval to delete the old prompt file(s). Delete only after the user approves and the replacement skill is discoverable in the relevant host. If approval or host verification is unavailable, keep the prompt files and report that VS Code may continue to show them as migrations. Never delete unrelated prompts.

## Step 2 — Copy skill-bundled files

After installing the skill folders in Step 1, scan each selected skill's `.github/skills/{name}/SKILL.md` for a `## Resources` section. If a skill has no `## Resources` section, skip this step for that skill.

The `## Resources` section contains directory copy mappings, one per line, in the format:

```
source-folder/ -> dest-folder/
```

- `source-folder/` is a path relative to `skill-resources/{skill-name}/` in the up-skill repo. `{skill-name}` is the full name including its category folder (e.g. `platform/poc-iris-react`, not just `poc-iris-react`) — use it as-is when building this base directory, never just its last path segment.
- `dest-folder/` is the destination path relative to this project's root

For `platform/poc-iris-react`, do not use the steps below. Instead ask every run: *"Would you like to update the Iris packages to the latest version?"* (or, if `src/iris-shell/` doesn't exist yet: *"Would you like to install the Iris packages?"*). Never run it without explicit approval.
- If yes: load the installed `update-iris-packages` skill and follow it in full, reusing the zip from Step 1a.
- If no: leave `src/iris-shell/` untouched. If it doesn't exist, tell the user Step 2b will be skipped until it's installed, and that they can run `/update-iris-packages` any time.

For every other skill's mapping, use the zip already downloaded in Step 1a (download it now only if Step 1 was skipped):
1. The zip is `https://github.com/slowpulsestudio/iris-proto-build-react/archive/refs/heads/main.zip`.
2. Extract only the files whose path within the zip starts with `iris-proto-build-react-main/skill-resources/{skill-name}/{source-folder}/`.
3. Write each extracted file to `{project-root}/{dest-folder}/{relative-path}`, where `relative-path` is the portion after the prefix in step 2. Create any necessary directories.
4. If a file already exists at the destination and its content differs, warn the user and skip it — do not overwrite.
5. If a mapping matches zero files in the zip, this is an error, not an empty result — stop and report the exact prefix searched so the user can check the archive contents. Do not report it as "nothing to copy".

Reuse the same zip for all resource mappings across all skills.

After all files are copied, if `project-name` is known from `.skill-answers`, find `index.html` in the project (check `src/iris-ui/index.html`, then the project root — `src/iris-shell/index.html` is handled by `update-iris-packages`) and update the `<title>` tag to the project name. Skip silently if no `index.html` exists.

## Step 2b — Shell page selection (if applicable)

If `platform/poc-iris-react` is active, this must be resolved before continuing to Step 3, since it determines where the design gets built and what loads by default. This step happens after Step 2 so `src/iris-shell/src/lib/verticals.ts` exists in the project to read. If the user declined to install the Iris packages in Step 2 and `src/iris-shell/` doesn't exist, skip this step.

Check `.skill-answers` for `shell-product` and `shell-mode`.

- **If both exist:** skip silently.
- **If missing:** read `src/iris-shell/src/lib/verticals.ts` and ask *"What product is your prototype for?"* as a single flat list of product names — every known vertical by its `label` field (currently Active Roles, On Demand Services, Identity Manager, Safeguard, OneLogin), plus a final **"New product"** option. Do not group or label options by shell/standalone — that distinction is confusing to a Designer picking a product for the first time, and is resolved by the confirmation follow-up below instead, not by the initial picker.
  - Picking an existing vertical whose `mainNav` is non-empty infers `shell-mode = shell`. Picking one whose `mainNav` is empty (e.g. OneLogin) infers `shell-mode = standalone`. Either way, set `shell-product = {that vertical's id}`.
  - Picking **"New product"** asks for the new product's name, infers `shell-mode = standalone` (new/unknown products default to no shell until confirmed otherwise), and sets `shell-product = {the typed name}`. Do not create a `verticals.ts` entry for it — standalone products don't need one (see below).
  - **Confirm the inferred default** with a Yes/No follow-up before saving, marking the inferred answer as the recommended option:
    - If `shell-mode = shell`: *"So because you chose {product label}, I assume you want to include the Iris top bar and left navigation in your prototype?"* (Yes is the recommended/pre-selected button)
    - If `shell-mode = standalone`: *"So because you selected {product label}, I assume you do NOT want the standard Iris top bar and left navigation included in your prototype?"* (Yes is the recommended/pre-selected button)
    - If the answer confirms the default: keep `shell-mode` as inferred.
    - If the answer contradicts the default: flip `shell-mode` to the other value (`shell` <-> `standalone`), keeping the same `shell-product`.
  - Save `shell-mode` and `shell-product` to `.skill-answers`.
- **If `.skill-answers` has a `shell-page` value but no `shell-mode`/`shell-product` keys** (project set up before this question existed): treat as `shell-mode = shell` and skip silently — don't re-ask.

**If `shell-mode = standalone`:** skip the rest of this step entirely — no page selection, no `verticals.ts` edits. Build screens as bare pages using Iris UI components and tokens directly (no `AppShell`, `GlobalSidebar`, `AppHeader`, or vertical nav model). Do not save a `shell-page` value.

**If `shell-mode = shell`:** check `.skill-answers` for `shell-page`.

- **If it exists:** skip the page-selection question silently, then check `.skill-answers` for `shell-default-page`:
  - **If it exists:** skip silently.
  - **If missing:** no first-screen location is being chosen in this run, so ask the open form: *"What default page (navigation link) do you want this prototype to load on default?"* as a single flat list of every `mainNav` entry for `shell-product`. Update that vertical's `defaultRoute` to the chosen entry's route, and save `shell-default-page = {route}`.
- **If missing:**
  1. Read the `mainNav` entries for the vertical matching `shell-product`. Ask: *"Where should we build your design? In an existing left-navigation page, or a new one?"* List every existing `mainNav` entry for that product (including disabled/placeholder pages) as options, plus an **"Add new page"** option.
  2. If an existing page is picked, use its `value` as `shell-page`.
  3. If "Add new page" is picked, ask for the new page's name and use it as `shell-page`. Add it as a new `mainNav` entry in that vertical in `verticals.ts` — no need to explain the mechanics of `verticals.ts`, product chooser, or routing to the Designer, just do it.
  4. A location for the first screen was just chosen above, so ask the default-page question as a confirmation instead of the open form: *"You are building {shell-page label} first — would you like the prototype to open this screen on load as the default?"* (Yes is the recommended/pre-selected button).
     - If yes: the default route is `shell-page`'s route.
     - If no: ask *"What default page (navigation link) do you want this prototype to load on default?"* as a single flat list of every `mainNav` entry for this product, and the default route is the chosen entry's route instead.
  5. Update that vertical's `defaultRoute` to the resolved default route from step 4.
- Save the answer as `shell-page = {value}` in `.skill-answers`, and the resolved default route as `shell-default-page = {route}`.

## Step 3 — Create AI instruction files

Check for the following files and create them if they don't already exist:

**`AGENTS.md`** — copy the complete generated content of `master-skills.md`, then append: `Read prototype-specific-agent-instructions.md for project-specific instructions.` This puts the essential rules in a natively loaded instruction file without requiring the host to follow a link to get them. Create it if missing; record its SHA-256 in `.up-skill-lock.json`. On reruns, update it only if it matches the recorded hash; otherwise leave it untouched and report any needed changes for approval. Record the new hash after a permitted write.

**`CLAUDE.md`**
```
@AGENTS.md
```

VS Code Copilot and GitHub's cloud coding agent support `AGENTS.md`; Claude Code supports the `CLAUDE.md` import. The project-specific pointer still requires the host to read that file; a pointer alone does not guarantee inclusion. Do not generate a competing `.github/copilot-instructions.md`.

**`prototype-specific-agent-instructions.md`**
```
# Prototype-specific agent instructions

Add any instructions here that are specific to this prototype — design decisions, constraints, what you're testing, known issues, personas, etc. This file is never overwritten by /skill-me-up.
```

**`README.md`** — using `project-name` and `project-description` from `.skill-answers`, the URL in `.figma-url` (if it exists), and the skill list from `.skills`:
```
# {project-name}

{project-description}

Generated by [Up-Skill](https://github.com/slowpulsestudio/iris-proto-build-react) — an AI prototyping skills library. Core rules live in `AGENTS.md`; selected skills are installed in `.github/skills/` and `.claude/skills/`. To update them, run `/skill-me-up` in VS Code Copilot or Claude Code.

**Figma file:** {figma-url}
```

Omit the `Figma file` line entirely if `.figma-url` doesn't exist. Follow it with a `## Skills used` heading and a bullet list of every skill name in `.skills`, one per line.

Check whether `README.md` already exists in the project root before generating it. This check happens on every run, not just the first — if a project was set up before this step existed, or the file was otherwise never created, generate it now on this rerun.

Except for an unchanged, lock-tracked generated `AGENTS.md` as described above, leave existing files untouched — do not overwrite or append. Check existing `AGENTS.md` for the core rules or a pointer to `master-skills.md` and for the project-specific pointer; check `CLAUDE.md` for equivalent rules or its `@AGENTS.md` import. If absent or conflicting, report exactly what needs to be added and request approval before changing them; do not claim that host is configured until resolved. Keep existing `.github/copilot-instructions.md` untouched and report any conflicting or duplicative instructions.

## Step 4 — Report

When done, report:
- Which skills were installed into each native directory, which legacy copies were refreshed, and any stale files left for review
- The total line count of `master-skills.md`, and whether it was created, updated, or already up to date
- Whether `example-prompts.md` was created, updated, or already up to date
- Any skills that failed to install (missing from the zip)
- Whether the user chose to update the Iris packages, and if so the `update-iris-packages` report for `src/iris-shell/`
- Which other bundled files were copied (grouped by skill), and any that were skipped due to conflicts
- Whether `AGENTS.md`, `CLAUDE.md`, `prototype-specific-agent-instructions.md`, and `README.md` were created or already existed
- Any legacy prompt files kept pending explicit approval or native-host verification

## Step 5 — Post-setup actions (ask in order, only if applicable)

Ask the following questions one at a time, only for the skills that are active. Skip any that aren't. In a non-interactive run, perform an optional action only if its decision and any required approval were explicitly supplied; otherwise report it as deferred without saving an answer or treating it as completed. Preserve all audit and destructive-action approvals.

**If `workflow/git` is active:**
Check whether any files were actually changed or created during this run (e.g. `master-skills.md` or native skill directories were updated, new bundled files were copied, or instruction files were created).
- **If files were changed/created:** ask exactly: *"Would you like me to commit and push these changes to GitHub?"* — do NOT say "initial setup"; this may be a rerun.
  - If yes: stage all changed/new files, write a commit message that summarises what changed (e.g. `Update installed skills and copy bundled resources`), and push to origin.
- **If nothing changed:** skip — do not ask.
- If no: skip.

**If `workflow/vercel-publish` is active** (ask after the git question is resolved):
Check `.skill-answers` for `vercel-setup`, and whether `.vercel/project.json` exists.

- **If `vercel-setup = done` in `.skill-answers`, OR `.vercel/project.json` exists:** Vercel is already connected — skip this question entirely.
- **If `vercel-setup = no` in `.skill-answers`:** user previously declined — skip this question entirely.
- **Otherwise:** ask: *"Would you like me to walk you through setting up auto-publish from your GitHub repo to Vercel?"*
  - If yes: guide the user through connecting the repo to Vercel via the Vercel dashboard (Import Project → select repo). Once they confirm it's connected:
    1. Tell them to turn off **Vercel Authentication** (also called "Require Login") under Project Settings → Deployment Protection (`/~/settings/deployment-protection`) — otherwise preview/snapshot URLs will require a Vercel login to view, blocking Designers and stakeholders who don't have one.
    2. Point them to the project's **Deployments** tab in the Vercel dashboard — this is where they'll find build status, logs, and the URL for every push going forward.
    3. Save `vercel-setup = done` to `.skill-answers`.
  - If no: save `vercel-setup = no` to `.skill-answers` and skip.

**If `platform/poc-iris-react` is active AND (`workflow/figma-read-from-mcp` or `workflow/figma-write-to-canvas` is active) AND `.figma-url` exists** (ask after the Vercel question is resolved):
Check `.skill-answers` for `figma-build-prompted`.

Check `.skill-answers` for `figma-build-mode`.
- **If missing:** ask: *"When we build this screen, should we create a new screen from scratch, or update an existing screen from the `poc-iris-react` base?"*
- Save one of:
  - `figma-build-mode = create-new`
  - `figma-build-mode = update-existing`

- **If it exists:** skip silently.
- **If missing:** ask: *"You've got a Figma file connected — want me to start building out the design from it now{, into the `{shell-page}` page if shell-mode = shell}?"* (omit the page reference entirely when `shell-mode = standalone`).
- Save `figma-build-prompted = yes` or `figma-build-prompted = no` to `.skill-answers` regardless of the answer (so it's only asked once per project, not every rerun).
- If yes and `figma-build-mode = create-new`: proceed to implement using the `figma-read-from-mcp` skill rules, targeting `src/views/` and (when `shell-mode = shell`) the page named in `shell-page`. When `shell-mode = standalone`, build the screen as a bare page with no `AppShell`/shell chrome. After implementation, you must:
  1. Run a local build (`pnpm build`)
  2. Start or reuse the local dev server (`pnpm dev`)
  3. Open localhost to the new route and show the generated screen to the user before moving on
  4. Ask if they are happy with what was created
- If a required Figma tool, browser, local server or human confirmation is unavailable, report the exact blocker and stop before the dependent action; do not claim visual verification or satisfaction.
- If yes and `figma-build-mode = update-existing`: proceed using both `figma-read-from-mcp` and `figma-update-existing-screen` rules. Build-time flow must be:
  1. Produce the discrepancy audit table first (current code vs target design, plus check/cross columns for design-system availability and existing local implementation)
  2. Ask for approval of the audit
  3. Implement one discrepancy at a time
  4. Build locally and ask "are you happy with this change?" before moving to the next discrepancy
  5. Continue until all discrepancy rows are resolved or explicitly deferred
- If no: stop there — no further action.

**If `workflow/migrate-non-iris-to-iris` is active** (ask after the Figma build question is resolved):
Check `.skill-answers` for `migrate-prompted`.

- **If it exists:** skip silently.
- **If missing:** ask: *"Do you want to migrate the current project to the Iris prototype platform now?"*
  - Save `migrate-prompted = yes` or `migrate-prompted = no` to `.skill-answers` regardless of the answer (so it's only asked once per project, not every rerun).
  - If yes: load the `migrate-non-iris-to-iris` skill — audit the existing codebase first, present the audit for review, then migrate one component at a time only after confirmation. If `figma-stale = yes` or `figma-none = yes` in `.skill-answers`, the audit must be based on the current codebase already in this project (and its live deployment, if any) — do not ask for a separate prototype URL, and do not treat any Figma file as a source of truth for layout/content, only for specific component specs if needed.
  - If no: skip — the user can ask to migrate a component at any later time and the same rules apply.

## Step 6 — Final local run handoff (always)

After all previous steps finish, regardless of route taken, run this final handoff:

1. Run a local build (`pnpm build`) and report whether it passed.
2. In an interactive local environment, start or reuse a local dev server (`pnpm dev`) and provide its localhost URL.
3. In a hosted or non-interactive environment where a persistent server or browser is unavailable, report that limitation rather than presenting a nonfunctional localhost URL.

The final user-facing message must explicitly state:
- that a build was run
- whether it passed or failed
- the local server URL to open, or the exact reason it is unavailable

If the server cannot be started, explain the exact blocker and the next single command the user should run.

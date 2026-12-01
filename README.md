# AI Prototyping Skills

When you want to transform your Figma design into a fully interactive code prototype using Iris UI and/or pull a prototype back into Figma. keeping your components and tokens intact - use this setup wizard to get your design built, published and ready to refine, share, and user-test.

This repository contains a reusable library of AI prototyping instruction files ("skills") and a wizard to get your prototype set up.

It is the recommended approach for UX Research at One Identity as this prototype framework has been optimised for UX Tweak and our UX Research strategy.

## Two unique use cases

1. **Research prototype:** one per research round, frozen once testing starts.
2. **Product demo:** one per product, added to over time.

## The Problems This Repo Solves

Copilot agents by default are lazy and incompetent prototype builders - they need a whole load of guardrails and explicit instruction to act more like a human Senior Frontend Developer. This skills repo does just that.

For each of the scenarios:

1. **Research prototype:** We have a frozen demo that always matches what participants saw. Examples: IM Attestation flow, IT Shop wizard.

2. **Product demo:** Engineering resource limitations means we can't yet show all our designs working together, so each demo brings a product's prototypes into one place that we keep adding to. Examples: Safeguard (Simon), Active Roles (Ryan).


## How It Works

The skills in this repository are the **source of truth** for AI vibe prototyping guidance. They are designed to be maintained once and reused everywhere.

Each project gets three levels of progressive disclosure:

| Level | What | Loaded |
|---|---|---|
| 1 | `AGENTS.md` — core rules and safety boundaries; `CLAUDE.md` imports it | As a native project instruction file |
| 2 | `.github/skills/{name}/SKILL.md` and `.claude/skills/{name}/SKILL.md` — identical skill copies | Native discovery selects relevant skills from their metadata |
| 3 | Each skill's `references/` and other resources | When needed for the selected step |

The shared instructions include essential hard stops. Skill discovery and instructions guide an agent; they do not grant execution permissions or guarantee compliance.

This pulls components and tokens directly from the Iris Figma libraries, the specific product master libraries, but also the actual code from the `poc-iris-react` repo where it exists.

Eventually this will automatically refresh with the latest Iris code but for now Ryan manually updates the Iris files. If something you really need from Iris UI is missing, get in touch: `ryan.harte@oneidentity.com`. 

Once we get Angular Iris components built, we can make this update the Iris components dynamically in real time.


## Setup Steps

0. Setup your project

Create a fresh Github repo, create a new folder on your computer and open that folder in VSCode

1. Install the bootstrap skill

In the new repository, ask the agent to fetch this skill and save identical copies to both native skill locations:

```
Fetch `https://raw.githubusercontent.com/slowpulsestudio/iris-proto-build-react/main/.github/skills/skill-me-up/SKILL.md`.
Save identical copies to `.github/skills/skill-me-up/SKILL.md` and `.claude/skills/skill-me-up/SKILL.md`.
```

This bootstrap request is needed only before first setup. It requires network access and permission to write those files.

2. Run `/skill-me-up`

In VS Code Copilot or Claude Code, invoke the installed skill. It can take 15 mins:

```
/skill-me-up
```

For GitHub's hosted coding agent, ask it to follow the installed `skill-me-up` skill. Supply required setup answers and explicit approvals in a non-interactive request; otherwise the workflow reports missing decisions and stops before dependent actions. Download access, tools, MCP integrations and permissions depend on the host and organization.

3. Question time

The agent will ask you a bunch of questions to finish the setup and you are done. Depending on what skills you choose, different questions will follow. For more details on each skill, scroll down to the bottom of this document.

4. Prototype refinement

Now your prototype is setup, you can use this file for some examples of the kind of questions and direction you can give the agent: `example-prompts.md`.

I would recommend running the first example prompt in that file using the Claude - Opus model to get a full review of the Iris connections and fix any issues before iterating. Start with a nice, clean, connected Iris build.


---



# Detailed Concepts About This Repo

## UX Research considerations

If you really think about UX Research best practise - we don't want auto-refresh of Iris UI git update imports or fancy branching. When we decide to test a specific prototype - we want to stamp the current state in time and store that as a frozen branch for future reference.

## Design Principles

* One responsibility per skill.
* Skills are modular and reusable.
* Shared guidance lives in this repository in one place.
* Projects contain only project-specific context.
* AI agents load a small always-on index and pull in skills and references only when needed.

## Instruction Files

The agent generates `AGENTS.md` with the core rules and a pointer to `prototype-specific-agent-instructions.md`, and a `CLAUDE.md` that imports `AGENTS.md`. Legacy projects may have an `AGENTS.md` pointer to `master-skills.md` instead.

The instructions tell the agent to read `prototype-specific-agent-instructions.md`. A pointer alone does not guarantee inclusion: verify the host's session context. Existing instruction files are retained except for unchanged, lock-tracked generated `AGENTS.md` files; resolve missing or conflicting pointers or locally edited rules with approval.

| Target | Instructions | Skill discovery and invocation |
|---|---|---|
| VS Code Copilot | Root `AGENTS.md` | `.github/skills/`; skills load when relevant or by explicit invocation. |
| Claude Code | Root `CLAUDE.md` imports `AGENTS.md` | `.claude/skills/`; skills load when relevant or by explicit invocation. |
| GitHub hosted coding agent | Root `AGENTS.md` is supported | Project skills in `.github/skills/`, `.claude/skills/`, or `.agents/skills/`; ask for the workflow by name or explicitly reference its file. Do not assume local server access, interactive controls or MCP connections are available. |

Both native copies contain the same instructions. A host that discovers both may display duplicate skill names; do not rely on precedence. Legacy `.agents/skills/` copies are retained, and selected existing copies are refreshed subject to conflict checks. Stale copies are reported rather than deleted. If native discovery is unavailable, explicitly ask the agent to read the relevant installed `SKILL.md`; this manual fallback is not automatic lazy loading.

Sources: [VS Code skills](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference), [Claude Code skills](https://code.claude.com/docs/en/skills), [GitHub agent skills](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills), [instruction support](https://docs.github.com/en/copilot/reference/custom-instructions-support), [feature matrix](https://docs.github.com/en/copilot/reference/customization-cheat-sheet), and [Claude instructions](https://code.claude.com/docs/en/memory).

### Verify a downstream installation

1. In a fresh session for each host, confirm the project instructions and selected skills are discovered. Ask an unrelated question and inspect context or tool activity to check that unrelated skill bodies were not loaded; then ask a matching question and check the matching skill and necessary references were loaded.
2. Run setup again with the same answers and verify unchanged files remain unchanged. Test a locally edited installed skill in a disposable project: the workflow must report the conflict and wait for approval rather than overwrite it.
3. Check missing inputs, unavailable MCP tools and denied approvals are reported as blockers. On GitHub, provide follow-up information through the supported session or pull request workflow; do not assume an interactive prompt or a reachable localhost.

Discovery depends on host version, settings and policy, and does not guarantee that an agent selects or follows a skill. Static checks do not replace these fresh-session checks.

## This Repository Structure

```text
.github/skills/
    skill-me-up/
        SKILL.md           ← bootstrap workflow; mirrored to .claude/skills/
skills/
    platform/
        poc-iris-react/
            SKILL.md
            references/
    workflow/
        general/            ← always included; its SKILL.md is inlined into master-skills.md
            SKILL.md
            references/
        update-iris-packages/  ← always included; updates src/iris-shell/ when the user says yes
            SKILL.md
        architecture/
            SKILL.md
        figma-write-to-canvas/
            SKILL.md        ← level 2: rules and trigger
            references/     ← level 3: detailed procedures, loaded on demand
        ...                 ← one folder per skill: motion, testing, git, figma-read-from-mcp,
                              figma-update-existing-screen, deep-linking, vercel-publish,
                              vercel-password, microsoft, migrate-non-iris-to-iris
```

Each skill folder must cover **one topic only** and remain reusable across projects. A `SKILL.md` needs `name` and `description` frontmatter; the name must match the installed folder and the description explains what the skill does and when to use it. Keep `SKILL.md` short and move long procedures, code templates, and checklists into `references/` with a relative link and a note on when to read each one. The installer adds a common execution contract to each installed copy.


---



# Appendix


## Generated Project Structure

After running `/skill-me-up`, a downstream consumer project will contain the following files:

| File | What it's for |
|---|---|
| `.github/skills/skill-me-up/SKILL.md` | Required bootstrap workflow; installed for Copilot and mirrored to `.claude/skills/skill-me-up/` for Claude Code |
| `.skills` | Pseudo-import list of the skill names selected for this project |
| `.skill-answers` | Stores answers to setup questions so reruns don't re-ask them |
| `.figma-url` | The project's Figma file URL, if a Figma workflow skill was selected — read-direction reference only |
| `.figma-code-to-canvas-destination` | The '🤖'-prefixed Figma page URL locked in as the code-to-canvas write destination, if `figma-write-to-canvas` is in use — never the same file as `.figma-url` |
| `master-skills.md` | Generated core rules, safety boundaries, and concise skill routing. Rebuilt on every run; never edit it |
| `.github/skills/{name}/`, `.claude/skills/{name}/` | Identical selected skill bodies and resources for native discovery; updated with conflict checks |
| `.github/skills/update-iris-packages/`, `.claude/skills/update-iris-packages/` | Mandatory package-update skill; provides `/update-iris-packages` without a prompt wrapper |
| `.agents/skills/{name}/` | Legacy location retained if present; selected existing skill copies are refreshed with conflict checks |
| `.up-skill-lock.json` | SHA-256 hashes of installed skill files and generated `AGENTS.md` for repeat-run updates and local-edit conflict detection |
| `example-prompts.md` | Example prompts and direction to give the agent, refreshed from this repo on every run |
| `.github/copilot-instructions.md` | Existing file retained, not generated; conflicts with shared instructions must be reviewed |
| `AGENTS.md` | Contains generated core rules and points to `prototype-specific-agent-instructions.md`; automatically refreshed only when its hash matches the lock |
| `CLAUDE.md` | Imports `AGENTS.md` (`@AGENTS.md`), so Claude Code reads the same shared file even in sessions that only read `CLAUDE.md` by default |
| `prototype-specific-agent-instructions.md` | Project-specific instructions (design decisions, constraints, known issues) — never overwritten by `/skill-me-up` |
| `README.md` | Created only if it doesn't already exist — shows the prototype name, description, Figma link, generator and selected skills. Never overwritten once it exists |
| bundled skill resources (e.g. `src/iris-shell/`) | Files copied in from `skill-resources/` for skills that bundle a library or template, per each skill's `## Resources` mapping. `src/iris-shell/` is updated by `workflow/update-iris-packages` when the user says yes to the update question on each `/skill-me-up` run; files edited in the project are never overwritten without asking |
| `.iris-packages-lock.json` | Records which `src/iris-shell/` files were written and from which upstream version, so reruns can update untouched files and detect local edits |


## Setup Questions Reference

Fixed-choice questions use clickable buttons where supported, otherwise numbered text choices. Answers are stored as `key = value` pairs in `.skill-answers` so reruns don't re-ask — remove a line from that file to force a question to be asked again. Explicitly supplied answers can be used headlessly; missing decisions and approvals block their dependent actions.

| `.skill-answers` key | Question | Asked when |
|---|---|---|
| `project-name` | "What is the name of this prototype?" | First-time setup (free text) |
| `project-description` | "In a sentence or two, describe what you're trying to test…" | First-time setup (free text) |
| `workflow-skills` | Multi-select checkbox list of optional skills | First-time setup |
| `git-remote` | "What is the GitHub repo URL for this project?" | `workflow/git` selected and no git remote configured yet |
| `figma-url` / `figma-stale` / `figma-none` | "What is the Figma file URL for this project?" with an *"I'll paste it later"* button, a *"This Figma is stale (I vibe-coded it / used Figma Make)"* button, and a *"There is no Figma, we are migrating an existing site/prototype/app"* button | `workflow/figma-read-from-mcp` or `workflow/figma-write-to-canvas` selected |
| *(none — Iris packages)* | "Would you like to update the Iris packages to the latest version?" (or "…install the Iris packages?" if `src/iris-shell/` doesn't exist). Yes runs `workflow/update-iris-packages` | Every run |
| `shell-product` / `shell-mode` | "What product is your prototype for?" (flat list of product names, no shell/standalone grouping), followed by a Yes/No confirmation of the inferred shell mode with the default pre-selected | `platform/poc-iris-react` active (always, since it's mandatory) |
| `shell-page` | "Where should we build your design? In an existing left-navigation page, or a new one?" | `shell-mode = shell` |
| *(none — commit/push)* | "Would you like me to commit and push these changes to GitHub?" | `workflow/git` active and files were changed/created this run |
| `vercel-setup` | "Would you like me to walk you through setting up auto-publish from your GitHub repo to Vercel?" | `workflow/vercel-publish` active and not already connected |
| `figma-build-mode` | "When we build this screen, should we create a new screen from scratch, or update an existing screen from the `poc-iris-react` base?" | `platform/poc-iris-react` + a Figma workflow skill active + `.figma-url` exists |
| `figma-build-prompted` | "You've got a Figma file connected — want me to start building out the design from it now?" | Same as above |
| `migrate-prompted` | "Do you want to migrate the current project to the Iris prototype platform now?" | `workflow/migrate-non-iris-to-iris` active |


## Skills Catalogue

The Iris Shell foundation is included by default in every generated project.

The `poc-iris-react` baseline is manually updated by Ryan from Abhi's shell repo: `https://github.com/oi-eng/poc-iris-react`.

| Skill | When to include |
|---|---|
| `workflow/general` | Core execution rules — always include |
| `workflow/update-iris-packages` | Updates `src/iris-shell/` to the latest `poc-iris-react` when the user says yes on a `/skill-me-up` run, asking before overwriting locally edited files — always included |
| `workflow/architecture` | General code structure rules |
| `workflow/deep-linking` | URL-addressable tree navigation |
| `workflow/figma-read-from-mcp` | If the project uses Figma for design. Automatically gathers your products master library. Includes Iris UI design-style rules (tokens, elevation, themes, accessibility). |
| `workflow/figma-write-to-canvas` | Writing design frames to Figma canvas from code |
| `workflow/figma-update-existing-screen` | Audit-first flow for updating existing `poc-iris-react` screens one discrepancy at a time |
| `workflow/git` | Source control rules |
| `workflow/motion` | Motion principles, token usage, and reduced-motion requirements |
| `workflow/testing` | Testing standards |
| `workflow/microsoft` | Windows and PowerShell-safe execution guidance |
| `workflow/migrate-non-iris-to-iris` | Migrating a non-Iris app to Iris-UI |
| `workflow/vercel-publish` | If the project deploys to Vercel |
| `workflow/vercel-password` | Password gate for Vercel preview deployments |

The write-to-canvas skill documents workflows provided by Figma's MCP server.
Install the Figma MCP plugin for the agent, or download the skills from the
[Figma MCP skills repository](https://github.com/figma/mcp-server-guide/tree/main/skills).
This Up-Skill repository provides project guidance but does not install those
Figma skills or create their slash commands.

Existing downstream `.github/prompts/skill-me-up.prompt.md` and `update-iris-packages.prompt.md` files are legacy Copilot Local-harness prompts. Verify the replacement native skills in a fresh Copilot session before approving their removal. VS Code's migration notice may also include user-scope customizations, which must be reviewed separately in **Review Migrations**.


---

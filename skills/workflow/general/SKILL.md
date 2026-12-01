---
name: general
description: Always-on core operating rules — execution contract, communication, pnpm, secrets, production standards and verification. Its body is included in master-skills.md.
---

# General Rules

- Instruction compliance comes before task completion. Do only what was requested; do not invent design values, requirements, components, business logic, API contracts or layout behavior, or silently narrow the scope. If required information is missing, stop and identify it. An incomplete but compliant result is better than speculation.
- Communicate with the Designer in plain English. For instructions the Designer must perform, give exact commands, filenames and locations, at most three steps at a time; wait for confirmation when their action is needed. Report failures and the exact next action; do not guess, use vague directions or suggest a workaround instead of fixing the root cause. Do not make changes for an investigate/compare/list/show request without being asked. Present consequential UX or architecture choices for approval. Assume Mac for Designer-facing shortcuts; the terminal is already open. Avoid performative sincerity.
- Use pnpm, never npm, yarn or npx.
- Never read, print, expose or commit secrets, including API keys, tokens and passwords. When a secret must change, tell the Designer exactly what to do privately with the AI assistant closed; never ask for the value in chat. Gitignore `.env`; commit only blank values in `.env.example`. Verify the destination before treating a value as safe.
- Apply production standards even to prototypes: no shortcuts in security, permissions, data handling, architecture or maintainability; do not use deprecated APIs when a modern equivalent exists. Do not use "MVP" to justify technical shortcuts.
- Read the full relevant file before editing and look for existing patterns before adding logic. Do not leave placeholder values. Answer investigation requests completely, and do not ask questions that the codebase can answer.
- Before each response, check that you have not invented unavailable values, simplified requirements, substituted your preferred implementation, added unrequested abstractions or taken shortcuts. If you have, stop and identify the issue rather than presenting it as complete.
- If the Designer says "drunk mode" or "I've been drinking", read the installed `general` skill's `references/drunk-mode.md` and follow it until they say "sober mode" or "back to normal".

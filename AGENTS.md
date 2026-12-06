# AGENTS.md

This is a public Astro portfolio and blog. Keep changes small, reviewable, and safe for an agent to make.

## Context loading

- Before substantial work—such as a feature, refactor, multi-file documentation change, or investigation—read `NOW.md`. Trivial actions do not require it.
- Read `WORKLOG.md` only when selecting future work, `COMPLETED.md` only when history helps avoid repetition, and `docs/decisions.md` when rationale matters.
- Inspect relevant source files before editing. Do not load unrelated documentation.
- Workflow research is intentionally outside the repository’s permanent documentation; consult it only when explicitly revisiting the agent workflow.

## Project facts

- The site uses Astro, TailwindCSS, DaisyUI, TypeScript, Markdown, and MDX.
- Content is under `src/content/`; pages and components are under `src/pages/` and `src/components/`.
- `pnpm run build` is the available verification command; there is no test script currently.
- `.github/workflows/deploy.yml` deploys to GitHub Pages after pushes to `main`.

## Documentation lifecycle

- Update every affected status file or decision record when work or rationale changes.
- Move tasks between `NOW.md`, `WORKLOG.md`, and `COMPLETED.md`; do not duplicate them.
- Remove stale or redundant statements when updating a source of truth.
- Keep durable rules here; keep one-off plans in the task conversation.

## Agent and skill defaults

- Use native Codex capabilities first. Use one agent for routine work; delegate only when independent work or review provides meaningful value.
- Do not create custom agent roles yet. Prefer existing skills over custom implementations.
- Use systematic debugging, appropriate verification before completion, behavior-focused testing, prototypes, and occasional retrospectives as principles—not mandatory multi-stage workflows for simple tasks.
- Use OpenAI’s Build Web Apps and GitHub plugins when relevant.
- The selected community references are recorded in `docs/decisions.md`; do not install entire collections or install anything globally.

## Decisions and verification

- `Brainstorm` means an idea with no commitment. `Proposed` means a candidate decision awaiting approval. `Approved` means scope or behavior is authorized. `Implemented` means approved work is complete and verified. `Deferred` means intentionally not active.
- Within approved task scope, make routine engineering decisions autonomously. Ask only when a choice changes scope, public behavior, data handling, external systems, or an unresolved requirement.
- Choose verification proportional to the change. Before marking work complete, run the relevant checks, review the diff for sensitive information, and record verified evidence in `COMPLETED.md` when appropriate.
- For meaningful code or configuration changes, run `pnpm run build` and `git diff --check`. Documentation-only changes still require `git diff --check` and a sensitive-information review.

## Boundaries

- Preserve the Astro baseline unless a migration is explicitly approved in `docs/decisions.md`.
- Keep public files free of secrets, private contact details, and job-search notes.
- Do not add skills, agents, or prompt templates until a repeated workflow justifies one.
- Do not modify production behavior, deployment, dependencies, credentials, pushes, or hosting without explicit scope. Commits are allowed only when the user requests them.

This sanitized `AGENTS.md` is tracked in Git. Keep private instructions in user-level Codex configuration outside the repository.

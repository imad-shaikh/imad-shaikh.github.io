# Decisions

Short, durable decisions for the blog agent workspace. The three root status files own current, future, and completed work; this file owns rationale and status changes.

| ID | Status | Decision | Why / revisit when |
| --- | --- | --- | --- |
| D-001 | Implemented | Keep the agent workspace to `AGENTS.md`, `NOW.md`, `WORKLOG.md`, `COMPLETED.md`, one decision log, and only justified supporting notes. | Separates active, future, completed, and rationale contexts without duplicating tasks. Revisit if a repeated workflow cannot be expressed cleanly. |
| D-002 | Confirmed | Keep the current Astro site as the baseline while alternatives are evaluated. | The repository is already a working Astro/Tailwind template with content and deployment. Revisit after a rubric-based comparison. |
| D-003 | Approved | Use free static hosting where practical; retain GitHub Pages and the existing GitHub Actions deploy workflow for now. | It is already configured and meets the cost constraint. Revisit if dynamic features require another host. |
| D-004 | Proposed | Evaluate Next.js/React/TypeScript/MDX and open-source templates as possible V2 directions. | This is a preference from the prior discussion, not permission to rewrite. Revisit after evidence on recruiter signal, UX, maintenance, and migration cost. |
| D-005 | Approved | Treat original simulations and technically deep interactive content as a future differentiator. | They can demonstrate engineering judgment beyond a template. Revisit scope per content slice. |
| D-006 | Deferred | Defer social repurposing and publishing automation. | Site/content quality comes first; any future workflow must fit the roughly 20-minutes/day human budget and remain review-first. |
| D-007 | Deferred | Do not install or create skills, templates, or Codex configuration as part of this task. | Avoid premature abstraction while preserving a future reusable-skills goal. Revisit after repeated evidence across multiple projects. |
| D-008 | Approved | Preserve the public/private boundary. | The repository is public; private notes, credentials, and personal working data belong outside it. |
| D-009 | Approved | Keep workflow research outside the blog repository’s permanent project documentation. | It remains useful reference material without adding default agent context or public documentation bloat. |
| D-010 | Implemented | Persist project instructions by tracking a sanitized `AGENTS.md` and keeping private instructions in user-level Codex configuration. | The prior `.gitignore` entry was added in commit `9729cc5` without explanation; removing it keeps public instructions cloneable without exposing private notes. |
| D-011 | Approved | Make reusable cross-project skills an established goal, preferring existing skills before custom creation. | Reuse reduces maintenance and skill sprawl. Create a custom skill only after a repeated, documented gap remains. |
| D-012 | Approved | Use native Codex capabilities by default, one agent for routine work, and delegation only when independent work or review provides meaningful value. | Keeps the workflow simple and uses the platform’s built-in capabilities before adding orchestration. Revisit if repeated work shows a clear need. |
| D-013 | Approved | Treat the selected community skill references as principles and evaluation material, not installed dependencies. | Avoids installing entire collections, global changes, and mandatory multi-stage workflows for simple tasks. |

## Log format

Add one row only when a choice, constraint, or status change will affect future work. Prefer changing an existing row over adding a duplicate. Link to a task or source when the rationale would otherwise be hard to verify.

## Status vocabulary

- `Brainstorm` — an idea with no commitment.
- `Proposed` — a candidate decision awaiting approval.
- `Approved` — scope or behavior is authorized.
- `Implemented` — approved work is complete and verified.
- `Deferred` — intentionally not active.

## Selected skill references

- [Systematic debugging](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging)
- [Verification before completion](https://github.com/obra/superpowers/tree/main/skills/verification-before-completion)
- [TDD](https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd)
- [Prototype](https://github.com/mattpocock/skills/tree/main/skills/engineering/prototype)
- [Retro](https://github.com/mattpocock/skills/tree/main/skills/engineering/retro)

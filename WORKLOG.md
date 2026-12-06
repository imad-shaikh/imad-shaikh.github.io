# WORKLOG.md

Updated: 2026-12-06

Prioritized future work. Move an item to `NOW.md` when it becomes active; move it to `COMPLETED.md` when verified complete.

## Prioritized tasks

### P1 — Establish quality gates

- Add CI/CD quality gates around the existing build and deployment workflow.
- Preserve existing content and URLs while making site changes; add checks where practical.
- Add automated testing, accessibility validation, and performance validation with reviewable evidence.

### P1 — Evaluate the next site direction

- Compare a short list of open-source templates with the current Astro baseline.
- Use recruiter signal, accessibility, performance, maintainability, content workflow, and migration cost as the rubric.
- Decide between incremental Astro improvements and a separately planned migration.

### P1 — Build a reusable interactive-content foundation

- Define a reusable simulation architecture that can support multiple technically deep pieces.
- Create a dedicated playground for experiments without destabilizing the main site.

### P2 — Reusable cross-project skills

- Maintain a small reusable skill layer as an established cross-project goal.
- Prefer adopting existing skills; create custom skills only after a repeated gap is demonstrated.
- Use the selected references in `docs/decisions.md` as principles and evaluation material; do not install entire collections.

## Deferred ideas

- Framework rewrite or migration to Next.js/React/TypeScript/MDX.
- Social repurposing, auto-generated videos, and auto-posting.
- Paid AI subscriptions before a concrete bottleneck justifies them.
- Shared skills, subagents, prompt templates, or a user-wide Codex setup before repeated evidence.

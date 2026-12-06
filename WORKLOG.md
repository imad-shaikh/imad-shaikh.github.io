# WORKLOG.md

Updated: 2026-12-06

Prioritized future work. Move an item to `NOW.md` when it becomes active; move it to `COMPLETED.md` when verified complete.

## Prioritized tasks

### P0 — Blog V2 migration plan

1. Evaluate open-source Next.js templates against the existing site and the platform goals; do not install one before approval.
2. Freeze a manifest of articles, dates, URLs, images, portfolio content, assets, and current route behavior.
3. Scaffold the selected template with Next.js, React, TypeScript, Tailwind CSS, and MDX.
4. Port content and route compatibility before adding new learning-platform features.
5. Introduce UI-independent question data and simulation logic.
6. Add blog, portfolio, playground, and practice surfaces incrementally.
7. Add review questions, quizzes, learning paths, progress tracking, and spaced repetition only after the foundation is stable.
8. Validate static GitHub Pages output, preservation invariants, accessibility, performance, and CI evidence before merge.

### P1 — Expand quality validation

- Extend the CI build gate with automated testing when the test surface exists.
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

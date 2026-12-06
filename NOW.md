# NOW.md

Updated: 2026-12-06

## Current work

- Prepare Blog V2 on `website-v2` without choosing or installing a template.
- Keep `main`, the live deployment, and existing application content unchanged.

## Inventory baseline

- Stack: Astro 4, TypeScript, TailwindCSS, DaisyUI, Markdown/MDX, static output.
- Content: 23 blog posts, 3 store items, `Portfolio.md`, and 18 public assets.
- Routes: home, blog index/post/tag pages, CV, projects, services, store index/item pages, RSS, and 404.
- Functionality: pagination, tag filtering, RSS generation, image processing, view transitions, social links, and GitHub Pages deployment.
- CI: `.github/workflows/ci.yml` installs the lockfile and runs the existing build on pushes and pull requests.

## Migration guardrails

- Preserve article content, publication dates, URLs, images, portfolio content, and public assets.
- Keep question data and simulation logic independent from UI rendering.
- Retain free static GitHub Pages hosting; no runtime backend or paid service.

## Immediate next steps

1. Evaluate templates without installing one.
2. Freeze a content, route, URL, and asset manifest before scaffolding.
3. Start the Next.js migration only after template selection is approved.

## Blockers

- Template selection is pending; migration scaffolding is intentionally paused.

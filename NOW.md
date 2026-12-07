# NOW.md

Updated: 2026-12-06

## Current work

- Maintain the original Astro portfolio and blog independently.
- Keep Blog V2 work in the separate `learning-platform` repository.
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
- Transfer only reusable educational/public material to `learning-platform`; keep personal portfolio and contact material here.

## Immediate next steps

1. Continue normal Astro article and portfolio maintenance here.
2. Use this inventory as the source baseline for any future verified compatibility work.
3. Review `learning-platform` separately for all Blog V2 implementation work.

## Blockers

- Blog V2 template and platform brand selection remain pending in `learning-platform`.

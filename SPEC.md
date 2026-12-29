# Personal site specification

What the site must do and what it is not for. Drafted from claims the repo already makes ([README.md](README.md), [AGENTS.md](AGENTS.md), [CLAUDE.md](CLAUDE.md), the workflows in `.github/workflows/`, and `_config.yml`). Each requirement names its source and the check that guards it. The layout is in [ARCHITECTURE.md](ARCHITECTURE.md); the reasons are in [DECISIONS.md](DECISIONS.md).

Status: draft, to be confirmed by the maintainer

## Purpose

Colton Kawamura's personal website, published at `https://coltonkawamura.github.io` (`_config.yml`, `url`; name at lines 6-8). It is built on the al-folio v1.x starter, which the repo describes as "a thin Jekyll starter, not a theme" (AGENTS.md:5). Layouts, includes, Sass and feature code come from gems, not from this repo (AGENTS.md:5-7, 26-36). The site's own content is the pages, posts, projects, news, teaching, books, bibliography, data and assets that AGENTS.md lists (AGENTS.md:14).

## Requirements

| #   | Requirement                                                                                                                                                                  | Source                                                                             | Checked by                                                                                           |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| R1  | No runtime code in this repo: no `_layouts/`, `_includes/`, `_sass/`, `_scripts/`, `assets/tailwind/`, `tailwind.config.js` or `assets/webfonts/`. Those belong to the gems. | AGENTS.md:28-34                                                                    | `npm run lint:style-contract` (`test/style_contract.js`), run by `unit-tests.yml` (CLAUDE.md:36, 40) |
| R2  | `_config.yml` keeps `theme: al_folio_core` and the required plugins.                                                                                                         | AGENTS.md:43; CLAUDE.md:36                                                         | `style_contract.js` (CLAUDE.md:36)                                                                   |
| R3  | The `Gemfile` and the `plugins:` list in `_config.yml` agree: a plugin in only one of them is inert.                                                                         | AGENTS.md:43                                                                       | Not stated as checked. Review.                                                                       |
| R4  | Every `al-*` gem is pinned to an exact released version in the `Gemfile`. The `al_math` pin stays on a released version, not a git branch.                                   | CLAUDE.md:36, 46-48                                                                | The `al_math` pin: `style_contract.js` (CLAUDE.md:36). The others: not stated as checked.            |
| R5  | Files are Prettier-formatted (`@shopify/prettier-plugin-liquid`, `printWidth: 150`).                                                                                         | AGENTS.md:79; CLAUDE.md:43                                                         | `prettier.yml`, on push and pull request to `main`                                                   |
| R6  | The seven `test/integration_*.sh` scripts pass.                                                                                                                              | AGENTS.md:74; CLAUDE.md:40                                                         | `unit-tests.yml`                                                                                     |
| R7  | On a pull request that touches site files, rendered pages are compared with the production deployment, within per-route thresholds.                                          | `visual-regression.yml:71-91`; `test/visual/parity.spec.js:4-15`; commit `be00de0` | `visual-regression.yml`. See "Not yet specified" for the conflicting CLAUDE.md:41.                   |
| R8  | A local override of a plugin-owned file is audited, and `.al-folio-overrides.yml` is committed after review.                                                                 | AGENTS.md:81                                                                       | `upgrade-check.yml`, which runs `al-folio upgrade audit` (CLAUDE.md:42)                              |
| R9  | A push to `main` that changes site files is built with `JEKYLL_ENV=production`, purged of unused CSS, and published to the `gh-pages` branch.                                | `deploy.yml`; CLAUDE.md:27-28                                                      | `deploy.yml` itself; `broken-links-site.yml` runs after each "Deploy site" run                       |
| R10 | Google Scholar citation counts in `_data/citations.yml` are refreshed on a schedule, Monday, Wednesday and Friday.                                                           | `update-citations.yml` (`on:` schedule)                                            | The workflow run and its commit, "Update Google Scholar citations"                                   |
| R11 | Gem-owned behavior is fixed in the owning gem. This repo changes wiring, content and config only.                                                                            | AGENTS.md:5, 18-22, 36                                                             | Review. No automated check is named.                                                                 |
| R12 | The home page is the ridge walk, a moving pixel-art picture of the family. The page it replaced is at `/about/`. Without the scene the home page is a plain list of links.   | Colton, 2026-12-29 (chat): the request and his "approved" on the plan              | The ridge-walk repo's own tests. In this repo: review.                                               |
| R13 | Each bench on the home page lists the projects and the blog posts that carry its tag, `physics` or `software`, newest first (D20).                                           | Colton, 2026-12-29 (chat): the request and his "approved" on the tag list          | Review of the built page.                                                                            |

## Not goals

From the repo's own rules:

- Runtime code in this repo, including a starter-local Tailwind or CSS build pipeline (AGENTS.md:34).
- A theme. The starter is "a thin Jekyll starter, not a theme" (AGENTS.md:5).
- A new feature with no existing owner in this repo. Such a feature starts as a plugin proposal issue, then a standalone plugin repo (AGENTS.md:22).

## Done means

The repo's stated checklist: the "Before you open a PR" list (AGENTS.md:76-81) and the validated command set (AGENTS.md:46-72). In short, for a change:

1. `npm run lint:prettier` passes (AGENTS.md:79).
2. `npm run lint:style-contract` passes (AGENTS.md:53-54).
3. `bundle exec jekyll build --baseurl /al-folio` succeeds (AGENTS.md:55), and the integration scripts for the area changed pass (AGENTS.md:56-62).
4. If the change adds or keeps a local override, the override audit is run and `.al-folio-overrides.yml` is committed (AGENTS.md:81).
5. Long-form docs stay aligned with ownership, and each fact lives in one place (AGENTS.md:80).

## Not yet specified

- **Which baseurl is in effect.** AGENTS.md:44 says `_config.yml` sets the baseurl to `/al-folio`. `_config.yml` leaves `baseurl` blank (line 23) and sets `url` to `https://coltonkawamura.github.io` (line 22). The repo does not settle which one is served.
- **The visual baseline.** CLAUDE.md:41 says the baseline is a `v0.16.3` worktree. `visual-regression.yml` and `test/visual/parity.spec.js` use the production deployment (commit `be00de0`). This SPEC follows the workflow; CLAUDE.md:41 is stale and was not edited here.
- **What the site must show.** Apart from the home page (R12), the repo states no content requirements for pages, posts or publications.
- **Accessibility and performance thresholds.** `axe.yml` runs only on manual dispatch, and `lighthouse_results/` is committed, but no threshold is written down.
- **Lighthouse badges.** `lighthouse-badger.yml` checks out `master` (line 19), and this repo's branch is `main`. Whether that job runs or writes anything is UNVERIFIED.
- **Scheduled posts.** `.github/workflows/schedule-posts.txt` is a `.txt` file, so GitHub does not run it as a workflow. The repo states no requirement for scheduled publishing.

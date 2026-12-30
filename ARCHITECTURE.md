# Site architecture

Where the code and content are, what each part owns, and what writes to this repo on its own. Why it is this way is in [DECISIONS.md](DECISIONS.md). What the site must do is in [SPEC.md](SPEC.md). The routing table for changes is in [AGENTS.md](AGENTS.md); this file does not repeat it.

## What this repo is

- A personal Jekyll site on the al-folio v1.x thin starter (AGENTS.md:5). Runtime code comes from gems pinned in the `Gemfile` (CLAUDE.md:46-48).
- Commit `be00de0` calls this repo "this fork", which "has long diverged from the upstream starter". The starter's own long-form docs are in `docs/`.

## File and directory map

| Path                                                                            | Owns                                                                                                                                                                                                                |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `_config.yml`                                                                   | Site settings: name, `url` (`https://coltonkawamura.github.io`), feature flags, the `plugins:` list, `theme: al_folio_core`, collections and Scholar settings.                                                      |
| `Gemfile`, `Gemfile.lock`                                                       | Ruby gems. The `al-*` plugins are pinned in `group :al_folio_plugins`.                                                                                                                                              |
| `_pages/`                                                                       | Standalone pages: home, about, cv, publications, projects, blog, news, teaching, books, repositories, plugins, 404. `home.html` serves `/` without the theme and loads its scene from the `ridge-walk` repo (D19).  |
| `_overrides/includes/`                                                          | Site-local include overrides. `includes_dir` in `_config.yml` points here, so the gem-owned template is shadowed while `_includes/` stays absent (`lint:style-contract`). See D18 in [DECISIONS.md](DECISIONS.md).  |
| `_posts/`                                                                       | Dated blog posts. The tags `physics` and `software` put a post on that bench of the home page (D20).                                                                                                                |
| `_projects/`                                                                    | Project cards. Standalone project sites are linked from here, not built here (commit `691cda1`). The same two tags put a project on a bench (D20).                                                                  |
| `_news/`, `_teachings/`, `_books/`                                              | News items, teaching entries, and a book page.                                                                                                                                                                      |
| `_bibliography/papers.bib`                                                      | BibTeX for the publication list.                                                                                                                                                                                    |
| `_data/`                                                                        | YAML data: `cv.yml`, `citations.yml` (written by a bot), `coauthors.yml`, `featured_plugins.yml`, `repositories.yml`, `socials.yml`, `venues.yml`.                                                                  |
| `assets/`                                                                       | Images, the PDF CV, JSON, video, audio, Jupyter and Plotly demos, and `assets/rendercv/` (the RenderCV design, locale and settings).                                                                                |
| `bin/`                                                                          | Helper scripts: `al-folio` (CLI), `deploy` (manual gh-pages build), `cibuild`, `entry_point.sh` (Docker), `update_scholar_citations.py`, `generate_star_history.py`, `capture_screenshots.js`, `setup-python-deps`. |
| `test/`                                                                         | `style_contract.js`, the seven `integration_*.sh` scripts, and `visual/` (Playwright specs).                                                                                                                        |
| `docs/`                                                                         | The starter's long-form docs, such as `ARCHITECTURE.md`, `BOUNDARIES.md` and `CONTRIBUTING.md`. Not this file.                                                                                                      |
| `.github/workflows/`                                                            | CI, deploy and the bot workflows (below).                                                                                                                                                                           |
| `.github/copilot-instructions.md`, `.github/instructions/`, `.github/agents/`   | Guidance for other coding agents. Not covered here.                                                                                                                                                                 |
| `.agents/skills/`; `.claude/skills`, `.codex/skills`                            | Skills. The last two are symlinks to `.agents/skills` (AGENTS.md, last bullet; mode 120000 in `git ls-files -s`).                                                                                                   |
| `Dockerfile`, `docker-compose.yml`, `docker-compose-slim.yml`, `.devcontainer/` | Docker serving (CLAUDE.md:30-32).                                                                                                                                                                                   |
| `package.json`, `package-lock.json`, `purgecss.config.js`                       | JS tooling: Prettier, the style contract, and the CSS purge that deploy runs on `_site`.                                                                                                                            |
| `requirements.txt`                                                              | Optional Python tools (RenderCV, scholarly, nbconvert, pyyaml), installed separately (CLAUDE.md:26).                                                                                                                |
| `readme_preview/`, `lighthouse_results/`                                        | README screenshots (refreshed by a bot) and Lighthouse reports.                                                                                                                                                     |
| `robots.txt`, `.all-contributorsrc`, `LICENSE`, `README.md`                     | Site metadata. `README.md` is the starter's README.                                                                                                                                                                 |
| `AGENTS.md`, `CLAUDE.md`, `SPEC.md`, `ARCHITECTURE.md`, `DECISIONS.md`          | Agent instructions and the repo docs. `CLAUDE.md` imports `AGENTS.md`.                                                                                                                                              |

## Data flow

```
_pages, _posts, _projects, _news, _teachings, _books,    content and data (this repo)
_bibliography, _data, assets
        +
al-folio gems: layouts, includes, Sass, Liquid tags      (pinned in Gemfile; not in this repo)
        |
        v   bundle exec jekyll build                     (deploy.yml sets JEKYLL_ENV=production)
      _site/
        |   purgecss -c purgecss.config.js
        v
      gh-pages branch                                    (deploy.yml, JamesIves/github-pages-deploy-action)
        |
        v   GitHub Pages, build type "legacy", branch gh-pages (GitHub API, read 2026-11-29)
   https://coltonkawamura.github.io
```

`deploy.yml` also sets `giscus.repo` in the runner's copy of `_config.yml` with `commitChange: false`, so the committed file is not changed by the deploy.

## Build and deploy

- **Local:** `bundle install`, then `bundle exec jekyll serve` (dev server at `http://localhost:4000/al-folio/`, CLAUDE.md:15), or `bundle exec jekyll build --baseurl /al-folio` (AGENTS.md:55). The baseurl question is open; see the known gaps below.
- **Docker:** `docker compose up -d` bind-mounts the repo to `/srv/jekyll` and serves with `bin/entry_point.sh`. Build output goes to container-local `/tmp/_site` (CLAUDE.md:30-32).
- **Deploy** (`deploy.yml`): on push to `main` or `master` that touches site files, and on manual run. The `paths` list includes `**/*.md`, so a change to any root Markdown file, including this doc set, starts a deploy. Steps: Ruby 3.2, Python 3.13, Node 20; `npm ci`; set `giscus.repo`; install ImageMagick and nbconvert; `JEKYLL_ENV=production bundle exec jekyll build`; `purgecss`; publish `_site` to `gh-pages`. Pull requests build but do not deploy.
- **Manual deploy:** `bin/deploy` is the manual `gh-pages` build with purgecss and a force-push. CI normally deploys (CLAUDE.md:28).
- **After a deploy:** `broken-links-site.yml` runs on each completed "Deploy site" run.

## What writes to the repo by itself

Read from each workflow file. The example commits come from `git log`.

| Workflow                 | Trigger                                                                        | Writes                                                                                                                                | Branch                                    | Example commit              |
| ------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- | --------------------------- |
| `update-citations.yml`   | Mon, Wed, Fri at 00:00 UTC; manual                                             | `_data/citations.yml`; "Update Google Scholar citations"                                                                              | default branch                            | `e916c20` (2026-08-28)      |
| `star-history.yml`       | push to `main` (not pushes that touch only the SVGs); Mon 04:17 UTC; manual    | `assets/img/star-history-{light,dark}.svg`; "chore: refresh star history chart [skip ci]"                                             | `main`; up to 3 rebase-and-retry attempts | `9b55c63` (2026-08-31)      |
| `update-screenshots.yml` | manual; called by `release.yml`                                                | `readme_preview/`; "chore: refresh README screenshots [skip ci]"                                                                      | default branch; rebase-and-retry          | `e25f178` (2026-08-09)      |
| `update-tocs.yml`        | push to `main` that changes root `*.md` or `docs/*.md`; manual                 | regenerates TOC blocks, runs Prettier on the changed files, auto-commits "Auto update markdown TOC" (CLAUDE.md:44)                    | `main`                                    | `5808e06`                   |
| `render-cv.yml`          | push to `main` that changes `_data/cv.yml` or `assets/rendercv/*.yaml`; manual | renders the CV, runs `git add -A`, commits "chore: render the latest CV", pushes                                                      | `main`                                    | not checked against history |
| `prettier-html.yml`      | manual                                                                         | formats `*.html`, commits "Formatted HTML files"                                                                                      | `gh-pages`                                | not checked against history |
| `release.yml`            | manual                                                                         | creates a tag and a GitHub Release; refuses to run from a branch other than the default (lines 60-62); calls `update-screenshots.yml` | tags                                      | not applicable              |

Notes:

- A push that touches root `*.md` starts `update-tocs.yml` and `deploy.yml`. Both run on `main`.
- `prettier.yml` does not commit. On a failed pull request it dispatches to `prettier-comment-on-pr.yml`.
- `deploy-image.yml` pushes a Docker image (`push: true`, line 42). It does not commit.
- `lighthouse-badger.yml` checks out `master` (line 19), and this repo's branch is `main`. Whether it runs or writes is UNVERIFIED.
- `.github/workflows/schedule-posts.txt` is not a workflow. GitHub runs only `.yml` and `.yaml` files in that folder. As tracked, it does nothing.

## Rules the code keeps

- **Thin starter.** No layouts, includes, Sass, scripts, Tailwind or webfonts in this repo. `npm run lint:style-contract` fails CI if one appears (AGENTS.md:26-34; CLAUDE.md:36).
- **Two lists agree.** A plugin must be in both `Gemfile` and `_config.yml`. In only one, it is inert (AGENTS.md:43).
- **Features fail silently.** A feature renders only when its gem is loaded, its flag is on, and the page opts in. Otherwise its Liquid tag emits an empty string, with no warning (AGENTS.md:42).
- **No bar under the scene; CV is a trail stop.** `ridge-walk`'s `scene.css` visually hides the home page's `<nav aria-label="Site">` while the scene runs (`rw-on`), and the scene draws a CV trail sign as a third stop (D21). The `<nav>` stays in `_pages/home.html` for the plain page and as the source of the GitHub, Google Scholar and CV links the scene opens in new tabs.
- **Names.** Repo directories use hyphens (`al-folio-core`); gem and plugin ids use underscores (`al_folio_core`) (AGENTS.md:43).
- **Docker output.** Build output goes to container-local `/tmp/_site`, not the bind-mounted `_site`, because writing `_site` back across the mount caused write deadlocks (CLAUDE.md:32).
- **Gem pins are read from the `Gemfile`,** not from version numbers quoted in prose (CLAUDE.md:48).

## How to add a feature

1. Find the owner in the routing table in AGENTS.md (AGENTS.md:9-24). Content and data go in this repo. Runtime behavior goes in the owning gem. A feature with no owner starts as a plugin proposal issue (AGENTS.md:22).
2. For a markup change that should apply to this site only, copy the gem template to `_overrides/includes/` and keep `_includes/` absent (D18). `al-folio upgrade overrides audit` does not scan `_overrides/`, so re-diff the copy when bumping the owning gem.
3. To enable a plugin or flag, change `Gemfile` and `_config.yml` together (AGENTS.md:43).
4. To test a gem fix against this site, point the `Gemfile` at a sibling checkout, and revert the pin before committing (CLAUDE.md:48).
5. Run `npm run lint:prettier`, `npm run lint:style-contract`, `bundle exec jekyll build --baseurl /al-folio`, and the integration scripts for the area you changed (AGENTS.md:46-72).
6. Record the decision in `DECISIONS.md`. It stays a draft until the maintainer confirms it.

## Known gaps and conflicts

- **baseurl.** AGENTS.md:44 says `_config.yml` sets the baseurl to `/al-folio`. `_config.yml` leaves `baseurl` blank (line 23) and sets `url` to `https://coltonkawamura.github.io` (line 22). AGENTS.md:44 also says a plain `bundle exec jekyll build` is correct, which is what `deploy.yml` runs. Not resolved here.
- **Visual baseline.** CLAUDE.md:41 names a `v0.16.3` baseline worktree. `visual-regression.yml` (lines 71-91) and `test/visual/parity.spec.js` (lines 4-15) use the production deployment, per commit `be00de0`. CLAUDE.md:41 is stale. It was not edited here.
- **Lighthouse badger.** Checks out `master`, not `main` (line 19). UNVERIFIED whether it runs.
- **Name clash.** `docs/ARCHITECTURE.md` is the starter's file. This is the root `ARCHITECTURE.md`.

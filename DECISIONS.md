# Site decisions

Seeded 2026-11-29 from repo history; draft until the maintainer confirms.

Each entry gives the decision, the reason (quoted or closely paraphrased from the source, or "reason not recorded" when the repo gives none), and the source: a tracked file with line numbers, or a commit hash. The architecture is in [ARCHITECTURE.md](ARCHITECTURE.md). The requirements are in [SPEC.md](SPEC.md).

## Structure and starter

### D1. Runtime code stays in the al-folio gems

- **Decision:** layouts, includes, Sass, Liquid tags and feature code are not in this repo. They come from the pinned al-folio gems. This repo holds wiring, content and config.
- **Why:** the starter's stated reason: "so you pick up fixes and features by bumping a pinned version in your `Gemfile` instead of merging theme internals into your site." (README.md:9).
- **Source:** `AGENTS.md:5-7`, `AGENTS.md:26-36`; `README.md:9`.

### D2. Each `al-*` gem is pinned to an exact released version

- **Decision:** the `Gemfile` pins every `al-*` gem to an exact released version. The `al_math` pin stays on a released version, not a git branch.
- **Why:** from commit `57e8d18` (adopting al_folio_core 1.0.15): "Without this the fix is merged in core but invisible here, since the `Gemfile` pins an exact release."
- **Source:** `57e8d18` (body); `CLAUDE.md:46-48`; `CLAUDE.md:36`.

### D3. The `Gemfile` and the `plugins:` list in `_config.yml` must agree

- **Decision:** a plugin is listed in both `Gemfile` and `_config.yml`, or it is not used.
- **Why:** "A plugin in only one of them is inert." (AGENTS.md:43).
- **Source:** `AGENTS.md:43`; `_config.yml` (`plugins:`, line 252).

### D4. No runtime paths in this repo, enforced by the style contract

- **Decision:** `_layouts/`, `_includes/`, `_sass/`, `_scripts/`, `assets/tailwind/`, `tailwind.config.js` and `assets/webfonts/` must not exist here. `npm run lint:style-contract` fails CI when one does. The rule applies to this repo only.
- **Why:** reason not recorded. The rule's scope is stated: "This restriction applies to **this repo only**." (AGENTS.md:36).
- **Source:** `AGENTS.md:26-36`; `CLAUDE.md:36`; `test/style_contract.js`.

### D5. AGENTS.md is the short, authoritative entry point

- **Decision:** `AGENTS.md` is the authoritative agent entry point. It links to the one place each longer fact lives, and does not restate them.
- **Why:** "It is intentionally short and tool-neutral; it links to the one place each longer-form fact lives." (AGENTS.md:3). Commit `5678c07` (subject: "make AGENTS.md authoritative") says that "Every claim was verified against the repo, the workflows, or the installed gem before being changed."
- **Source:** `AGENTS.md:3`; `5678c07`.

### D18. The related-posts heading is a site-local include override

- **Decision:** the heading of the related-posts section under each blog post reads "Other posts:". It is served by a site-local copy of the gem-owned template at `_overrides/includes/related_posts.liquid`. `_config.yml` sets `includes_dir: _overrides/includes`, so Jekyll searches that directory before the theme's includes and `_includes/` stays absent (D4 still holds).
- **Why:** Colton asked for the text change (chat, 2026-12-08). The heading is a hard-coded string in `al_folio_core` 1.0.15, so a site-side copy is the only route short of a gem release. The documented override path is `_includes/`, which `lint:style-contract` rejects in this repo; `docs/ARCHITECTURE.md:135` records that conflict as an open maintainer decision. Consequence: `al-folio upgrade overrides audit` only scans `_includes/`, `_layouts/`, `_sass/` and `assets/`, so this override is not tracked in `.al-folio-overrides.yml`. Re-diff it against the gem when bumping `al_folio_core`. The durable fix is a configurable heading in the gem.
- **Source:** `_config.yml` (`includes_dir`); `_overrides/includes/related_posts.liquid`; `al_folio_core-1.0.15/_includes/related_posts.liquid:9`.

### D19. The home page is a scene from its own repo; the old home page is at /about/

- **Decision:** `_pages/home.html` serves `/`. It holds the headings and links as plain HTML and loads `scene.css` and `scene.js` from the `ridge-walk` repo's Pages site, on the same origin. The page that was at `/` is unchanged at `/about/` and joins the nav bar. All of it is one commit, so one `git revert` brings the old home page back.
- **Why:** Colton asked for a moving 2D picture of his family with a physics desk and a software desk as the home page, and for a way back at any point (chat, 2026-12-29). The scene is runtime code, which D1 and D4 keep out of this repo. Consequence: a change published in `ridge-walk` is live on the home page at once, without a deploy here.
- **Way back:** the tag `classic-source-2026-12-29` is this repo just before the change, and `classic-live-2026-12-29` is the exact pages that were live.
- **Tests:** the checks that used the home page as an ordinary al-folio page now read `/about/`. The visual parity check skips `/about/` while production answers 404 for it, and compares it from then on.
- **Source:** `_pages/home.html`; `_pages/about.md`; `https://github.com/ColtonKawamura/ridge-walk`.

### D20. The benches on the home page are filled from tags

- **Decision:** the tags `physics` and `software` decide what each bench on the home page lists: projects first, then blog posts, newest first. Both tags puts an item on both benches; neither keeps it off. Other tags are topics and only show on the blog. The hand-picked links that were on the benches are gone; the ones that were not projects or posts are in the row under the scene.
- **Tags are YAML lists** (`tags: [physics, granular materials]`). They used to be plain strings, which Jekyll splits at every space, so "granular materials" was two tags with two pages.
- **Why:** Colton asked for a Projects and a Blog posts section on each bench, by tag, and approved the tag for each item (chat, 2026-12-29). Consequence: the tag pages for the split words (such as `/blog/tag/granular/`) no longer exist.
- **Source:** `_pages/home.html`; the `tags:` lines in `_posts/` and `_projects/`.

### D21. The home page's link row is hidden in the scene; CV is a trail sign stop

- **Decision:** `_pages/home.html` keeps its `<nav aria-label="Site">` row unchanged (About, Projects, CV, Blog, Bookshelf, GitHub, Google Scholar), but the scene no longer shows it: `scene.css` in `ridge-walk` visually hides `.rw-on > nav` (it stays keyboard-reachable). CV is reached on the ridge: a wooden arrow sign ("CV") beside the trail is a third stop next to the two desks, with a caption and a click that opens `/cv/` in a new tab (`ridge-walk` decision 21). Without the scene the plain page shows the row as before.
- **Why:** Colton asked to "get rid of the menu bar except for my CV", clarified he meant the bar at the bottom of the 2D home page, and then: "make it so there is no nav bar in the 2d game homepage, but it's incorporated somewhere in the hike … like a trail post" (chat, 2026-12-29). Keeping the `<nav>` in the page lets the plain version and the scene's `LINKS` (GitHub, Scholar, CV) carry on working.
- **Source:** `_pages/home.html`; `ridge-walk` `scene.css`, `src/ridge.js` (`CVX`, `trailSign`), `src/main.js` (`STOPS`, `CAPTIONS.cv`, `LINKS.cv`).

## Build, deploy and tests

### D6. Docker builds to a container-local directory

- **Decision:** `docker compose up -d` serves with `bin/entry_point.sh`, and the build output goes to container-local `/tmp/_site`, not the bind-mounted `_site`.
- **Why:** "writing `_site` back across the host bind mount caused write deadlocks." (CLAUDE.md:32).
- **Source:** `CLAUDE.md:30-32`; `bin/entry_point.sh`.

### D7. Visual checks compare against the production deployment

- **Decision:** `visual-regression.yml` and `test/visual/parity.spec.js` compare the candidate build with the production origin (`BASELINE_URL`), not with a `v0.16.3` worktree.
- **Why:** commit `be00de0` (body): "13 of the 54 checks failed on the v0.16.3 baseline before this PR changed anything, and the only way to force them green was to keep raising thresholds until the check could no longer detect a real regression."
- **Source:** `be00de0`; `.github/workflows/visual-regression.yml:71-91`; `test/visual/parity.spec.js:4-15`. **Note:** `CLAUDE.md:41` still describes the old `v0.16.3` baseline. Not edited here.

### D8. Ruby is pinned to the 3.2 series on ubuntu-26.04 runners

- **Decision:** every workflow's Ruby pin is relaxed to the 3.2 series.
- **Why:** "The ubuntu-26.04 runners no longer ship prebuilt images for the Ruby versions the pre-modernization config used." And: "Relax every pin to the '3.2' series, which builds there, so the reverted site and its CI both run." (`590809f`, body; `1b575d0` makes the same change for the deploy step.)
- **Source:** `590809f`; `1b575d0`.

### D9. Deploy by Actions on push to `main`; `bin/deploy` is the manual path

- **Decision:** a push to `main` that touches site files builds with `JEKYLL_ENV=production`, purges unused CSS, and publishes `_site` to `gh-pages` through `deploy.yml`. `bin/deploy` is the manual path.
- **Why:** reason not recorded. The repo states: "`bin/deploy` is the manual `gh-pages` build + purgecss + force-push path; CI normally deploys." (CLAUDE.md:28).
- **Source:** `.github/workflows/deploy.yml`; `CLAUDE.md:27-28`.

### D10. The table of contents is regenerated and formatted on push

- **Decision:** `update-tocs.yml` regenerates TOC blocks in changed root and `docs/` Markdown files, runs Prettier on them, and auto-commits.
- **Why:** the workflow's own comment: "Without this step the auto-commit lands unformatted and prettier.yml immediately goes red on main. Prettier gets the last word." (`update-tocs.yml`, normalize step).
- **Source:** `.github/workflows/update-tocs.yml`; `CLAUDE.md:44`.

### D11. Releases are cut by a manual workflow from the default branch

- **Decision:** a release is created by `release.yml`, which creates the tag on the runner, not from a local clone. It refuses to run from a branch other than the default branch.
- **Why:** "Cutting a release means creating a tag and a GitHub Release. Doing that from a local clone requires pushing to `refs/tags/*`, which not every environment is permitted to do, so the tag is created here instead." (`release.yml:3-6`).
- **Source:** `.github/workflows/release.yml:3-6`, `:60-62`.

## Automation

### D12. Scheduled bot commits rebase and retry instead of failing

- **Decision:** the star-history chart refresh rebases onto the new `main` tip and retries (up to three attempts) when a push is rejected. Screenshot refresh does the same.
- **Why:** commit `876f47e` (body): "That is a plain non-fast-forward, not a permissions problem, so rebase onto the new tip and retry instead of failing the run."
- **Source:** `876f47e`; `.github/workflows/star-history.yml`; `.github/workflows/update-screenshots.yml`.

### D13. Google Scholar citations are refreshed on a schedule

- **Decision:** `_data/citations.yml` is refreshed by `update-citations.yml` on Monday, Wednesday and Friday, and committed as "Update Google Scholar citations".
- **Why:** reason not recorded.
- **Source:** `.github/workflows/update-citations.yml` (`on:` schedule); example commit `e916c20`.

## Content

### D14. Personal email removed from the public site

- **Decision:** the personal email address is cleared from `_data/cv.yml` and `_data/socials.yml`.
- **Why:** reason not recorded. The commit records the change and that the address was "removed from public site".
- **Source:** `eaedc93` (body). The address is not copied here.

### D15. Unused social entries are commented out, not deleted

- **Decision:** the leftover "Custom Social" entry is commented out in `_data/socials.yml`.
- **Why:** "matching the file's existing convention of commenting out unused entries" (`9eccad6`, body).
- **Source:** `9eccad6`; `_data/socials.yml`.

### D16. Prettier exemption removed for five personal content files

- **Decision:** the `.prettierignore` exemption for five personal content files is removed, so CI checks their formatting.
- **Why:** "Reverting the one-off exemption — CI will flag any remaining formatting issues and we resolve them on main." (`7ea3f59`, body).
- **Source:** `7ea3f59`.

### D17. A ModelLeague project card: added, fixed, then removed

- **Decision:** a ModelLeague card was added to `_projects/` (`691cda1`), its description was quoted to fix a YAML error (`0e36536`), and the card was removed from the projects page (`c9218b7`).
- **Why:** `691cda1` (body): the card follows "the exact shape of the other personal entries". `0e36536`: "Quote it, matching the other project entries." `c9218b7` (closely paraphrased): the card and its blurb are removed because the project is being pulled off the personal site; the other entries stay.
- **Source:** `691cda1`; `0e36536`; `c9218b7`.

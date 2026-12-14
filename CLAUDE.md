# CLAUDE.md

Guidance for working in this repository.

## What this is

The website of **Re-Curation Lab**, a Colorado nonprofit corporation, published at
https://re-curation-lab.github.io/ from the GitHub repository
`Re-Curation-Lab/Re-Curation-Lab.github.io`. It is a small Hugo site: one home page
built from front-matter data, custom layouts, one stylesheet, no theme, no JavaScript.
It started as a copy of the Open Science Coalition Hugo site and was rebuilt in the visual
style of Re-Curation Watch (https://metadata-game-changers.github.io/recuration-watch/).

**Mission wording is legal text.** The `mission` block in `content/_index.md` is taken from
Article IV of the Articles of Incorporation. Do not reword, reorder, or "improve" it without
Ted. The `team` list comes from Form 1023 Part I line 9 and the Articles; change it only on
request.

## Where things live

- `content/_index.md` — **all home-page content**, as YAML front matter (the body is empty):
  `hero`, `mission` (lead + items), `work` (What we do cards), `guides`, `toolGroups`
  (DataCite repositories / Crossref journals and publishers / Retrieve identifiers, each with
  its own `home` link and `tools` cards), `team`. `toolsHome` is the Re-Curation Watch URL the
  Tools intro links to.
- `hugo.toml` — site title, `params.description` (meta description), `params.footer`
  (the footer line), `params.github`, and the top-bar `[[menu.main]]` entries. Menu URLs
  that start with `#` are turned into home-page anchors by `layouts/partials/topbar.html`.
- `layouts/` — templates: `_default/baseof.html` (head, Google Fonts Inter + Montserrat,
  topbar/footer partials), `index.html` (the home page: Mission, What we do, Guides, Tools,
  Our team sections in that order), `_default/single.html` (any future content page: hero
  title + prose), `404.html`, `partials/topbar.html`, `partials/footer.html`.
- `static/css/site.css` — the whole stylesheet. Colors are CSS variables in `:root`
  (`--accent` purple family, matching Re-Curation Watch). One responsive breakpoint at 820px
  (plus 640px for the guides grid).
- `static/images/` — static assets (`cc-by.png` is currently unused; the footer links the
  CC BY text instead).
- `.github/workflows/` — CI (see Deploy). `actions.lock` pins the actions and is verified
  in CI; `dependabot.yml` bumps actions and npm monthly; `zizmor.yml` / `.pre-commit-config.yaml`
  lint the workflows (actionlint + zizmor).
- `lychee.toml` / `.lycheeignore` — link-checker config for the PR check.

The Guides and Tools sections are **cross-posted from Re-Curation Watch**. When a tool is
added, renamed, or retired on that site, update the matching entries here (title, kicker, URL,
one-sentence description) so the two stay in sync: the DataCite group mirrors its `index.html`,
the Crossref group mirrors `crossrefTools.html` (in the `recuration-watch` repo), and the two
Retrievers appear on both. Link checking in CI will catch a broken URL but not a stale name.

## Running locally

Requires **Hugo Extended 0.139.4** (the version CI pins; `hugo.toml` as a config filename
needs ≥ 0.110) and **Node 24** (`.nvmrc`; needs nvm on the PATH).

```
nvm use
npm ci
hugo server --disableFastRender
# open http://localhost:1313/
```

`npm run dev` runs the same server. `.claude/launch.json` (untracked) holds a `hugo`
configuration for the Claude Code browser preview.

Machine-specific notes (where Hugo lives, what is or is not installed, push credentials)
go in `CLAUDE.local.md`, which is untracked and read automatically by Claude Code. Keep
this file true for everyone who works on the site.

Production build (what CI runs, with `--baseURL` derived from the repo name):

```
npm ci
hugo --gc --minify
```

Output goes to `public/`.

## Deploy

GitHub Actions only. `deploy.yml` runs on push to `main`: it calls the shared `build.yml`
(Node 24, `npm ci`, Hugo 0.139.4 extended, `hugo --gc --minify`, uploads `public/`) and
publishes with `actions/deploy-pages`. Pull requests run `checks.yml`: pre-commit
(actionlint, zizmor), `actions.lock` verification, the same build, a lychee link check over
`public/`, and htmlproofer (images and scripts only). **There is no PR preview site**; check
rendering locally.

Never commit `public/`, `resources/`, `.hugo_build.lock`, `node_modules/`, `.DS_Store`,
or `.claude/` (all in `.gitignore`).

## Git / PRs

- Two people (Ted and Erin) work on this site, each with Claude Code on their own Mac.
  **Pull `main` before starting a change** — most of the site's text lives in
  `content/_index.md`, so stale checkouts conflict there.
- Branch off `main` for changes; keep PRs scoped to one logical change; the other
  person reviews/merges.
- Check `CLAUDE.local.md` for whether this machine's Claude Code environment can push.
  If it cannot, commit locally and give the push command plus a
  `https://github.com/Re-Curation-Lab/Re-Curation-Lab.github.io/compare/main...<branch>` URL
  and a suggested PR title/body for the person to open via GitHub Desktop.
- End commit messages with: `Co-Authored-By: Claude Fable 5.1 <noreply@anthropic.com>`
- Don't commit `.claude/`, `CLAUDE.local.md`, or `.DS_Store`.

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
  `hero`, `mission` (lead + items), `work` (What we do cards), `guides`, `tools`, `team`.
  `toolsHome` is the Re-Curation Watch URL the Tools section links to.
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
added, renamed, or retired on that site (its `index.html` in the `recuration-watch` repo),
update the `guides`/`tools` entries here (title, kicker, URL, one-sentence description) so
the two stay in sync. Link checking in CI will catch a broken URL but not a stale name.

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

On Ted's Mac the Homebrew `hugo` in `/usr/local/bin` is 0.74 and cannot read `hugo.toml`;
Hugo 0.139.4 Extended is installed at `~/.local/bin/hugo` (downloaded from the gohugoio
release, checksum verified) and `.claude/launch.json` points at that path. Node 24 / nvm
are not installed there; the site builds without them (no PostCSS pipeline is used yet).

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

- Branch off `main` for changes; keep PRs scoped to one logical change.
- This Claude Code environment has **no GitHub credentials** (no `gh`, HTTPS prompts are
  disabled, no SSH key registered). Commit locally; Ted pushes and opens/merges PRs via
  GitHub Desktop. Give the push command and a
  `https://github.com/Re-Curation-Lab/Re-Curation-Lab.github.io/compare/main...<branch>` URL
  plus a suggested PR title/body.
- End commit messages with: `Co-Authored-By: Claude Fable 5.1 <noreply@anthropic.com>`
- Don't commit `.claude/` or `.DS_Store`.

# Re-Curation Lab website

Hugo site for Re-Curation Lab. It started as a copy of the [Open Science Coalition site](https://github.com/open-science-coalition/open-science-coalition.github.io) and now uses its own layouts, styled after [Re-Curation Watch](https://metadata-game-changers.github.io/recuration-watch/).

## Editing the site

* Home page text (hero, mission, what we do, guides, tools, team): `content/_index.md`
* Top bar links and footer line: `hugo.toml`
* Page templates: `layouts/`
* Styles: `static/css/site.css`

## Prerequisites

* [Hugo Extended](https://gohugo.io/installation/) 0.139.4
* [Node.js](https://nodejs.org/) 24 (`nvm use`)

## Run locally

```bash
nvm use
npm ci
hugo server --disableFastRender
```

Open http://localhost:1313/.

## Production build

```bash
npm ci
hugo --gc --minify
```

Output goes to `public/`. Do not commit `public/`, `resources/`, or `.hugo_build.lock`.

## Deploy

GitHub Actions builds the site and publishes it to GitHub Pages on push to `main` (`.github/workflows/deploy.yml`). Pull requests get a build and link check (`.github/workflows/checks.yml`) but no preview site.

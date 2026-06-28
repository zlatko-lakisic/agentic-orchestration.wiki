---
layout: default
title: GitHub Pages publish
permalink: /GitHub-Pages-publish/
---

# Publishing docs on GitHub Pages

This repository is the **source** for the Agentic Orchestration documentation site. Markdown pages at the repo root are built with [Jekyll](https://jekyllrb.com/) and the [Slate theme](https://github.com/pages-themes/slate); GitHub Actions deploys the result to Pages.

**Live site:** [https://zlatko-lakisic.github.io/agentic-orchestration.wiki/](https://zlatko-lakisic.github.io/agentic-orchestration.wiki/)

## One-time setup (repo maintainer)

1. Open the wiki repo on GitHub: [agentic-orchestration.wiki](https://github.com/zlatko-lakisic/agentic-orchestration.wiki).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Push to `master` (or run the **Deploy docs to GitHub Pages** workflow manually). The first deploy may take a minute; refresh **Settings → Pages** for the public URL.

## Editing content

1. Edit the `.md` files at the repo root (same page names as the former GitLab/GitHub wiki).
2. Use Jekyll pretty-permalink links between pages, e.g. `[Architecture](Architecture/)`.
3. If you paste legacy wiki links (`[Architecture](Architecture/)`), run the converter before committing:

   ```bash
   python scripts/convert_wiki_links.py
   python scripts/add_jekyll_front_matter.py
   ```

4. Commit and push to `master`. The workflow in `.github/workflows/pages.yml` rebuilds and publishes the site.

## Local preview

Requires Ruby and Bundler:

```bash
bundle install
bundle exec jekyll serve
```

Open [http://127.0.0.1:4000/agentic-orchestration.wiki/](http://127.0.0.1:4000/agentic-orchestration.wiki/) (the `baseurl` from `_config.yml` is included locally).

## Theme

The site uses the official GitHub Pages [**Slate**](https://github.com/pages-themes/slate) theme via `remote_theme: pages-themes/slate@v0.2.0` in `_config.yml`. To customize styles, add `assets/css/style.scss` as described in the Slate README.

## Naming and links

- **Home page:** `index.md` (permalink `/`).
- **Other pages:** one file per topic, e.g. `Architecture.md` → `/Architecture/`.
- **Internal links:** prefer `[Architecture](Architecture/)` in source.
- **Anchors:** link to headings with `[section](Architecture/#heading-slug)` — Jekyll/kramdown generates slugs from heading text.
- **Assets:** images live under `assets/` and are referenced as `assets/1.png`.

## Updating

When you add agent YAMLs or MCP entries, update [Agent provider catalog](Agent-provider-catalog/) and [MCP providers](MCP-providers/) (or regenerate lists from `config/`). When dependencies change, update [Third-party projects](Third-party-projects/) and root `THIRD_PARTY_NOTICES.md` in the main repository.

## CI workflow

The deploy workflow uses GitHub's `actions/jekyll-build-pages` action (same stack as Pages). Output is published automatically after each push to `master`.

To rebuild without content changes, use **Actions → Deploy docs to GitHub Pages → Run workflow**.

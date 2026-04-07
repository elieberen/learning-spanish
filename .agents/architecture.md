# Project Architecture

## Overview

This is a MkDocs Material site for Spanish A2 learning materials, deployed on GitHub Pages. The content follows **castellano** (peninsular Spanish) conventions — _vosotros_ forms, peninsular vocabulary — with occasional notes on Latin American / Canary Islands variants.

## Project Structure

```
spanish/
├── docs/                          # MkDocs source → published website
│   ├── index.md                   # Landing page
│   ├── grammar/                   # Grammar rules (tenses, ser/estar, etc.)
│   │   ├── index.md               # Section overview
│   │   └── tenses/                # Verb tenses
│   ├── topics/                    # Practical themed content
│   │   └── index.md               # Section overview
│   └── expressions/               # Phrases and idioms
│       └── index.md               # Section overview
├── practice/                      # .gitignored — private practice files (local only)
├── .agents/                       # AI-oriented internal docs (not published)
├── .github/workflows/deploy.yaml  # GitHub Actions → Pages deployment
├── mkdocs.yaml                    # Site configuration, navigation, theme
├── requirements.txt               # Python: mkdocs, material, gfm-admonition
├── package.json                   # Node: markdownlint-cli2, oxfmt, husky, lint-staged
├── .markdownlint.yaml             # Markdown lint rules
├── .husky/pre-commit              # Git pre-commit hook (runs lint-staged)
├── .nvmrc                         # Pins Node.js version (22)
├── AGENTS.md                      # AI entry point → points here
└── README.md                      # Human-readable project overview
```

## Key Concepts

### Public vs Private Content

- Everything under `docs/` is published to the website.
- The `practice/` folder is `.gitignored` and stays local — it contains personal homework and diary entries.
- The `.agents/` folder is in the repo but not published (it's outside `docs/`).

### How MkDocs Works

1. Markdown files in `docs/` are the source content.
2. `mkdocs.yaml` defines navigation, theme, plugins, and extensions.
3. `mkdocs build` generates a static site in `site/`.
4. `mkdocs serve` runs a local dev server with live reload.

### Deployment

- GitHub Actions workflow (`.github/workflows/deploy.yaml`) triggers on push to `master`.
- It builds the site with `mkdocs build --strict`, runs lint checks, and deploys to GitHub Pages.
- The site URL will be `https://<username>.github.io/<repo-name>/`.
- The repo must be public for GitHub Pages Free.

### Navigation

- Navigation is defined explicitly in the `nav:` section of `mkdocs.yaml`.
- When adding a new page, you must both create the `.md` file AND add it to the nav.
- Section index pages use Material's `navigation.indexes` feature — placing `index.md` inside a section folder makes it the section's landing page.

### Cross-linking

- **Tags:** Each page has a `tags:` list in its YAML frontmatter. Tags generate automatic index pages via the Material tags plugin.
- **Related links:** Each page ends with a `## Relacionado` section containing explicit links to related pages using relative Markdown paths.

### Code Quality

- **markdownlint-cli2:** Lints Markdown files in `docs/`. Config in `.markdownlint.yaml`.
- **oxfmt:** Formats Markdown, YAML, and JSON files. Run via `npm run fmt` or `npm run fmt:check`.
- **husky + lint-staged:** Runs markdownlint and oxfmt automatically on staged files before each commit. Installs automatically with `npm install`.
- **`mkdocs build --strict`:** Catches broken links, missing nav entries, and other site issues. Run in CI.

## Local Development

```bash
# First time setup
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
nvm use                         # Uses .nvmrc → Node 22
npm install                     # Also installs git hooks via husky

# Development
source venv/bin/activate
mkdocs serve                    # Local server at http://127.0.0.1:8000/
mkdocs build --strict           # Build and validate

# Quality checks
npx markdownlint-cli2 'docs/**/*.md'
npm run format:check               # oxfmt on md/yaml/json
```

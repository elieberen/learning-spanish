# Español A2 — Learning Materials

A website with Spanish A2 learning materials, built with [MkDocs](https://www.mkdocs.org/) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).

## Content Sections

- **Gramática** (Grammar) — verb tenses, ser/estar/haber usage, and more
- **Temas** (Topics) — practical content by situations: daily routine, family, vacations…
- **Expresiones** (Expressions) — useful phrases, idioms, and everyday expressions

## Local Development

```bash
# First-time setup
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
npm install          # also installs git hooks via husky

# Dev server
source venv/bin/activate
mkdocs serve
# Open http://127.0.0.1:8000/
```

## Adding Content

See `.agents/content-guide.md` for templates and naming conventions.

## Deployment

The site is automatically deployed to GitHub Pages on every push to `master`.

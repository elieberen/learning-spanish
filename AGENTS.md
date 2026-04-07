# AI Agent Instructions

This is a Spanish A2 learning materials site built with MkDocs + Material theme.

## Internal Documentation

Detailed guides for working with this project are in `.agents/`:

- [Architecture](.agents/architecture.md) — project structure, deployment, local dev setup
- [Content Guide](.agents/content-guide.md) — how to add content, links to [templates](.agents/templates/index.md)
- [Style Guide](.agents/style-guide.md) — formatting rules, language mixing, frontmatter conventions

## Quick Reference

- **Published content lives in:** `docs/`
- **Site config:** `mkdocs.yaml`
- **Build:** `mkdocs build --strict` (requires venv activated)
- **Serve locally:** `mkdocs serve`
- **Lint:** `npx markdownlint-cli2 'docs/**/*.md'`
- **Format:** `npm run format:check`
- **Deployment:** Automatic via GitHub Actions on push to `master`

## Post-completion follow-up

After summarizing work and reporting "done", stop and ask the user for next instructions.

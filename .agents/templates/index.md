# Content Templates

Templates for creating new pages. Each template includes the complete file structure with YAML frontmatter, sections, and placeholders.

## Templates

| Template                          | When to use                                                             |
| --------------------------------- | ----------------------------------------------------------------------- |
| [Grammar Tense](grammar-tense.md) | New verb tense page (e.g., pretérito pluscuamperfecto, futuro simple)   |
| [Grammar Topic](grammar-topic.md) | Non-tense grammar rules (e.g., ser/estar/haber, prepositions, por/para) |
| [Topic](topic.md)                 | Practical themed content (e.g., daily routine, vacations, family)       |
| [Expression](expression.md)       | Phrases, idioms, and useful everyday expressions                        |

## After Creating a Page

1. Add the page to the `nav:` section in `mkdocs.yaml`.
2. Update the corresponding section index page (e.g., `docs/grammar/index.md`).
3. Run `mkdocs build --strict` to verify no broken links.

## Naming Conventions

- **Folder names:** English (`grammar/`, `topics/`, `expressions/`, `tenses/`)
- **File names:** Spanish, slug-friendly, lowercase, hyphens (`preterito-perfecto.md`, `rutina-diaria.md`)
- **Tags:** Spanish, lowercase, hyphens (`pretérito-perfecto`, `tiempos-verbales`, `gramática`)
- **Headings:** Spanish (content language of the site)
- **Nav labels:** Spanish (UI language of the site)

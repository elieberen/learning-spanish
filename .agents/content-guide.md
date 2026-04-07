# Content Guide

How to add and edit content for the Spanish A2 learning site.

## Templates

Content templates are in [`.agents/templates/`](templates/index.md). Each template has the full file structure, a checklist, and instructions for where to place the file.

| Type            | Template                                    | Location               |
| --------------- | ------------------------------------------- | ---------------------- |
| Verb tense      | [grammar-tense](templates/grammar-tense.md) | `docs/grammar/tenses/` |
| Grammar rule    | [grammar-topic](templates/grammar-topic.md) | `docs/grammar/`        |
| Practical topic | [topic](templates/topic.md)                 | `docs/topics/`         |
| Expressions     | [expression](templates/expression.md)       | `docs/expressions/`    |

## Updating Navigation

When adding a new page, update the `nav:` section in `mkdocs.yaml`:

```yaml
nav:
  - Inicio: index.md
  - Gramática:
      - grammar/index.md
      - Tiempos verbales:
          - Pretérito perfecto: grammar/tenses/preterito-perfecto.md
          - <New tense>: grammar/tenses/<new-tense>.md
      - <New grammar topic>: grammar/<new-topic>.md
  - Temas:
      - topics/index.md
      - <New topic>: topics/<new-topic>.md
  - Expresiones:
      - expressions/index.md
      - <New group>: expressions/<new-group>.md
```

## Naming Conventions

- **Folder names:** English (`grammar/`, `topics/`, `expressions/`, `tenses/`)
- **File names:** Spanish, slug-friendly, lowercase, hyphens (`preterito-perfecto.md`, `rutina-diaria.md`)
- **Tags:** Spanish, lowercase, hyphens (`pretérito-perfecto`, `tiempos-verbales`, `gramática`)
- **Headings:** Spanish (content language of the site)
- **Nav labels:** Spanish (UI language of the site)

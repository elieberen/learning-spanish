# Style Guide

Formatting and content conventions for the Spanish A2 learning site.

## Language

- **Primary content language:** Spanish
- **Spanish dialect:** Castellano (peninsular Spanish / español de España). This means:
  - Use **vosotros** forms (not _ustedes_ for informal plural)
  - Peninsular vocabulary and expressions by default
  - Occasional notes about Latin American variants are welcome, especially Canary Islands (Canarias) specifics — mark these clearly with `> [!TIP]` blocks
- **Navigation and UI labels:** Spanish
- **Annotations and notes:** Ukrainian (🇺🇦) or English (🇬🇧) where helpful
- **Code comments, configs, and technical docs:** English

## Multilingual Annotations

Use GFM blockquote alerts for language-specific notes. This syntax is portable (works on GitHub and in MkDocs via the `markdown-gfm-admonition` extension):

```markdown
> [!NOTE]
> 🇺🇦 Пояснення українською мовою тут.

> [!TIP]
> 🇬🇧 English explanation here.

> [!TIP]
> 🇮🇨 En Canarias / Latinoamérica se usa "ustedes" en lugar de "vosotros".
```

Do NOT use MkDocs-specific `!!! note` syntax — it doesn't render on GitHub and is not portable.

## Frontmatter

Every content page must have YAML frontmatter with at least a `tags` list:

```yaml
---
tags:
  - <primary-topic-tag>
  - <section-tag>
---
```

## Headings

- Use `#` (H1) for the page title — one per page.
- Use `##` (H2) for major sections.
- Use `###` (H3) for subsections within a section.
- Keep heading text in Spanish.

## Tables

- Tables are heavily used for verb conjugations. Use standard Markdown pipe tables.
- Align numbers/endings to the right using `-----:` syntax where it aids readability.
- Header row is always present.

## Links

- Use relative paths for internal links: `[Pretérito perfecto](../tenses/preterito-perfecto.md)`
- Always link to the `.md` file, not the built `.html` — MkDocs resolves this automatically.

## Related Pages Section

Every content page should end with:

```markdown
## Relacionado

- [Page title](relative-path.md)
- [Another page](another-path.md)
```

## Lists

- Use `-` (hyphen) for unordered lists (not `*` or `+`).
- Use `1.` for ordered lists.

## File Structure Conventions

- One topic per file. Keep files focused.
- If a file grows beyond ~150 lines, consider splitting into sub-topics.
- Use the templates in `content-guide.md` for new pages.

## Formatting

- **Bold** for key terms on first use or emphasis.
- _Italic_ for translations or metalanguage.
- No inline code backticks for Spanish words (they're not code).
- Use backticks only for actual commands, file paths, or technical terms.

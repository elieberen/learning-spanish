# Topic Template

Use for practical, situation-based content (daily routine, vacations, family, telling time, describing location, etc.).

**Where to create:** `docs/topics/<topic-slug>.md`

## Template

```markdown
---
tags:
  - <topic-slug>
  - temas
---

# <Nombre del tema>

## Vocabulario clave

| Español | English | Українська |
| ------- | ------- | ---------- |
|         |         |            |

## Frases útiles

- ...

## Ejemplos / textos

### <Contexto 1>

<Short text or dialogue in Spanish>

### <Contexto 2>

<Another example>

## Notas

> [!NOTE]
> 🇺🇦 <Ukrainian annotation if applicable>

## Relacionado

- [Related page](relative-path.md)
```

## Checklist

1. Create the file in `docs/topics/`
2. Fill in key vocabulary table (Spanish + English + Ukrainian where helpful)
3. Write useful phrases for the situation
4. Add example texts or dialogues
5. Add cross-links in `## Relacionado`
6. Add to `nav:` in `mkdocs.yaml` under "Temas"
7. Update `docs/topics/index.md` to list the new topic
8. Run `mkdocs build --strict`
